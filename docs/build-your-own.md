# Making your own batch app from app-object-detection

A batch app runs once, writes its results into the job directory, and exits.
This repository is the smallest complete one: a program (`run.py`), the
`Dockerfile` that installs it, and `entrypoint.sh`, which runs it. Copy it to
package a program of your own, in any language. For a skeleton with nothing in
it, start from [app-template](https://github.com/OneSciencePlace/app-template)
instead.

## 1. Copy the repository

```bash
git clone https://github.com/OneSciencePlace/app-object-detection app-<software>
cd app-<software>
rm -rf .git && git init -b main
```

Name it after the program, lowercase, words joined by hyphens (OSP's naming
conventions, in
[osp-conventions](https://github.com/OneSciencePlace/osp-conventions)).

## 2. Your program and its packages

Only two files know what the program is: the `Dockerfile` installs it, and the
last line of `entrypoint.sh` runs it.

- **The base image**, on the `Dockerfile`'s `FROM` line: `python:3.14-slim`
  here. Use `r-base` for R, `ubuntu` for compiled or vendor software;
  app-template's `Dockerfile` lists choices.
- **Python packages** go in `requirements.txt`, one per line, pinned
  (`name==version`). Remove `ultralytics`, and the `Dockerfile` step that
  installs CPU-only torch, if you don't need them. Other languages use their
  own list of packages (`renv.lock`, `package.json`, `environment.yml`),
  installed by a `RUN` step in the `Dockerfile`.
- **System packages** go in the `apt-get install` step.
- **Your program** is copied in with `COPY`, to `/app`. Here,
  `COPY run.py entrypoint.sh /app/`.
- **Data or model weights** are downloaded at build time, to a fixed path
  under `/app`, as the weights are here (`/app/yolo11n.pt`). On a cluster the
  image is read-only and the machine is often offline: nothing can be
  downloaded when the program runs.
- **Keep the setuid strip** at the end of the `Dockerfile`, after your
  installs.

## 3. The command it runs

The last line of `entrypoint.sh` runs the program and passes on every option
the job gives it:

```sh
exec python3 /app/run.py "$@"
```

Change it to your program, keeping `exec` (so the program receives signals,
and a canceled job stops it) and `"$@"` (so the options reach it):

```sh
exec Rscript /app/run.R "$@"          # R
exec /app/bin/solver "$@"             # a compiled program
```

Leave the rest of `entrypoint.sh` as it is: it finds a writable scratch
directory and gives the run its own home and cache folders.

Your program should:

- **read its inputs and write its outputs relative to the current
  directory**, which is the job directory on OSP; files built into the image
  by their full path under `/app`;
- **take its settings as command-line options** (`--image`, `--conf` here),
  with sensible defaults, and print a short help with `--help`;
- **put large temporary files in `$TMPDIR`**, never `/tmp`, which is small and
  private on OSP;
- **exit with status `0` when it worked**, and anything else when it didn't,
  with the reason on stderr.

## 4. The command on OSP

On OSP, each option the user sets becomes an element of the app's form, of
type *Command line argument*, with the option as its prefix: `--image` for the
input file here ([osp-app-setup.md](osp-app-setup.md), step 2). A new option in
your program is a new element in the form.

## 5. Test it, publish it

1. Build and run it on your own computer, with Docker and then Apptainer
   under OSP's batch run profile: [local-testing.md](local-testing.md).
2. Put it on GitHub under `OneSciencePlace`: every push to `main` builds and
   publishes `ghcr.io/onescienceplace/<repository>` and its `.sif`. The
   workflow needs no change.
3. Release it with a git tag, `v1.0.0` for the first.
4. Rewrite `README.md` and `OVERVIEW.md` for your program.
5. Tell OSP staff, who run it under the batch profile before it is used on
   their systems ([osp-staff.md](osp-staff.md)).
