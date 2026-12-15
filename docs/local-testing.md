# Building and testing app-object-detection on your own computer

How to build the image from this repository and run it the way OSP does,
without GitHub or the registry. For the design, see
[how-it-works.md](how-it-works.md); for how OSP runs it, see
[osp-portal.md](osp-portal.md).

You need Docker, and Apptainer for the second half (Linux only; on a Mac or
Windows, use a Linux VM or a cluster login). Have a JPEG with something in it
to detect, as `photo.jpg`.

## Build and run with Docker

```bash
docker build -t app-object-detection:dev .   # add --platform linux/amd64 on Apple Silicon
docker run --rm --user "$(id -u):$(id -g)" \
  -v "$PWD:/data" app-object-detection:dev --image photo.jpg --conf 0.4
```

### Why `--user`

Without `--user`, Docker runs the container as root, and anything it writes
into the mounted folder is owned by `root` on your disk and needs `sudo` to
delete. `--user "$(id -u):$(id -g)"` makes the container write as you, which is
also how Apptainer always runs it.

To reclaim files a run as root left behind:

```bash
sudo chown -R "$(id -u):$(id -g)" .
```

Your uid then has no entry in the container's `/etc/passwd`, so `whoami` fails
and `ls -l` shows numbers. Nothing breaks (only code that calls `getpwuid()`
notices), and Apptainer makes the entry itself, so this never happens on OSP.
If you want a name locally, show the container your own identity:

```bash
docker run --rm --user "$(id -u):$(id -g)" \
  -v /etc/passwd:/etc/passwd:ro -v /etc/group:/etc/group:ro ...
```

## Run with Apptainer, as OSP does

Test the `.sif`, not just the Docker image: problems with a read-only file
system never show up under `docker run`. `apptainer build` from a saved image
needs neither root nor fakeroot.

```bash
docker save app-object-detection:dev -o aod.tar
apptainer build aod.sif docker-archive://aod.tar

mkdir -p tmp
apptainer run \
  --contain --cleanenv --no-mount bind-paths,cwd \
  --pwd "$PWD" --bind "$PWD:$PWD" --env TMPDIR="$PWD/tmp" \
  aod.sif --image photo.jpg --conf 0.4
```

The flags are OSP's batch run profile ([osp-portal.md](osp-portal.md#the-run-profile)):
a private `/tmp`, `/var/tmp` and `$HOME`, none of your environment, and only
the current folder mounted. To try a published image instead of your own
build:

```bash
apptainer pull aod.sif oras://ghcr.io/onescienceplace/app-object-detection-sif:latest
```

## What to check

- The run exits with status `0`.
- `photo_detected.jpg` and `detections.json` are in the folder, and look right
  when opened.
- Nothing of the run is left running, and nothing was written outside the
  folder and `tmp/`.
- It works with no network: the model is built in.
