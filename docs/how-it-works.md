# How app-object-detection works

The design of the image and of the workflow that publishes it, for people
changing it or using it as the model for a batch app.

## One program, one entrypoint

| File | What it does |
|---|---|
| `Dockerfile` | installs Python, CPU-only torch, Ultralytics and the weights |
| `run.py` | the program: reads `--image` relative to the working directory, writes `<stem>_detected.jpg` and `detections.json` to `--output-dir` (default: the working directory) |
| `entrypoint.sh` | the image's entry point: sets up scratch space, then `exec`s `run.py` with `"$@"` |

`entrypoint.sh` is what keeps this repository the same shape as every other
`app-*` repository: swap its last line for `Rscript`, `node`, a compiled
program or a vendor tool, and nothing else about the pipeline changes. `exec`
makes the program the container's main process, so it receives signals;
`"$@"` passes on Tapis's arguments.

## From a commit to two images

```
Dockerfile  ->  GitHub Actions  ->  ghcr.io/onescienceplace/app-object-detection       (Docker image)
                                ->  ghcr.io/onescienceplace/app-object-detection-sif   (Apptainer .sif)
```

`.github/workflows/build-and-push.yml` runs on pushes to `main`, on `v*` tags,
and when started by hand; nothing else.

1. **The `docker` job** builds the `Dockerfile` and pushes it to GitHub's
   container registry, tagged `latest` (on `main`), `sha-<short>`, and
   `<version>` for a `v<version>` git tag.
2. **The `sif` job** installs Apptainer from its upstream release `.deb`,
   pulls the image the first job pushed, converts it with `apptainer build`,
   and pushes the `.sif` as an ORAS artifact under the `-sif` package, with the
   same tag. The `.sif` is therefore the same layers as the Docker image, not a
   second build.

Both jobs use the automatic `GITHUB_TOKEN`; there are no secrets to set up.
The repository needs **Settings > Actions > Workflow permissions > Read and
write**, or the `permissions:` blocks already in the workflow. The workflow is
the same file in every `app-*` repository; why it looks as it does is in
[app-template's `CONVENTIONS.md`](https://github.com/OneSciencePlace/app-template/blob/main/CONVENTIONS.md#5-the-workflow-and-why-it-looks-like-that),
§5.

## Read-only image, private scratch

Under Apptainer the image is read-only, which is why the weights are at an
absolute path, `/app/yolo11n.pt`, and nothing is downloaded at run time.

`HOME`, `XDG_CACHE_HOME`, `YOLO_CONFIG_DIR` and `MPLCONFIGDIR` point at fixed
places under `/tmp` in the image, so something is writable. While those values
are still in effect, `entrypoint.sh` gives each run its own: the home in a
fresh folder under `/tmp` (`osp-run-XXXXXXXX`), the caches in a folder of the
same name under `$TMPDIR`. So runs that share a machine's `/tmp` never collide.
A value the job sets itself is kept.

`TMPDIR` is for large temporary files. If an inherited one is not reachable in
the container (a scheduler's `/scratch/$USER/job.N` that Apptainer did not
bind), `entrypoint.sh` falls back to `/tmp`, then `$HOME`, and says so on
stderr. On OSP the app definition sets `TMPDIR=<job directory>/tmp`; never
bind a scratch parent such as `/scratch` to make an inherited one work.

The image strips setuid and setgid bits at build and warns if any remain: an
image with them fails its validation.

## CPU-only torch

PyPI's default torch wheel for Linux is the CUDA build, roughly 2 GB of GPU
libraries that a CPU node never uses and that the `.sif` would carry to every
compute node. The `Dockerfile` installs torch and torchvision from PyTorch's
CPU index in a step of its own, before `requirements.txt`, so Ultralytics finds
them already there. The GPU route is a commented block in the same
`Dockerfile`.

## Pinned versions

| What | Version | Where |
|---|---|---|
| Base image | `python:3.14-slim` | `Dockerfile` |
| Ultralytics | `8.4.131` | `requirements.txt` |
| torch / torchvision | `2.13.0` / `0.28.0`, CPU-only | `Dockerfile` |
| Model weights | `yolo11n.pt` | built in |
| Apptainer | `1.5.2` | `APPTAINER_VERSION` in the workflow |
| Actions | checkout v6, buildx v4, login v4, metadata v6, build-push v7 | the workflow |

Actions are pinned to a major version, so minor and patch updates arrive by
themselves; a major bump is a deliberate edit in every repository. Apptainer
is installed from its release `.deb` rather than a marketplace action: the
`.deb` carries the AppArmor profile that allows unprivileged user namespaces
on Ubuntu 24.04 and later, and a plain `run:` step can't be broken by GitHub
retiring a Node.js version.

The Python pins are the same in the notebook and desktop apps, on purpose:
bump them in all three, or they stop giving the same results.
