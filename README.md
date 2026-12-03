# app-object-detection

Finds everyday objects in a photograph. You give it an image; it writes the
same image with boxes drawn around what it found, and a `detections.json` file
listing each object, how confident the model is, and where it is. It runs
once and exits: a **batch** app, for working through a folder of images on a
cluster.

It uses YOLO11 (`yolo11n.pt`), a general-purpose model that knows 80 common
kinds of object: people, vehicles, animals, furniture, food, household items.
The model is built into the image, so nothing is downloaded when it runs.

It is also OSP's smallest complete example of an app: one program, one
`Dockerfile`, and the shared workflow that publishes it for Docker and for
Apptainer. To explore results interactively first, use its siblings, which
run the same program with the same model:
[a notebook](https://github.com/OneSciencePlace/app-object-detection-jupyter)
and [a desktop](https://github.com/OneSciencePlace/app-object-detection-novnc-pcmanfm).

This repository builds the image `ghcr.io/onescienceplace/app-object-detection`
and its Apptainer copy, `ghcr.io/onescienceplace/app-object-detection-sif`.

## Try it

You need Docker. In a terminal, from a folder with a photo in it:

```bash
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/data" \
  ghcr.io/onescienceplace/app-object-detection:latest --image photo.jpg
```

It writes two files next to the photo: `photo_detected.jpg`, with the boxes
drawn on it, and `detections.json`. `-v "$PWD:/data"` makes the current folder
the container's working directory, which is where it reads and writes.

On a cluster, with Apptainer:

```bash
apptainer pull app-object-detection.sif oras://ghcr.io/onescienceplace/app-object-detection-sif:latest
apptainer run app-object-detection.sif --image photo.jpg
```

## Options

| Option | Default | What it does |
|---|---|---|
| `--image FILE` | (required) | the photo to look at |
| `--conf N` | `0.25` | report only objects the model is at least this confident about, from 0 to 1. Higher: fewer, surer detections |
| `--output-dir DIR` | `.` | where to write the two result files |
| `--model FILE` | `/app/yolo11n.pt` | other YOLO weights (also settable as `APP_MODEL`) |

To find a good `--conf` for your images, try a few values on a handful of them
in the notebook or desktop app, then use it here for the whole set.

## What `detections.json` holds

```json
{
  "image": "photo.jpg",
  "count": 2,
  "detections": [
    {"class": "dog", "confidence": 0.9123, "bbox_xyxy": [12.0, 40.5, 310.2, 388.0]}
  ]
}
```

`bbox_xyxy` is the box's left, top, right and bottom edges, in pixels.
Confidence is rounded to 4 decimal places, the box to 1. A photo with none of
the 80 kinds of object in it correctly comes back with `"count": 0`.

## On OSP

On OSP you submit it from the portal as a job, with your photo as the input.
When the job ends, `photo_detected.jpg` and `detections.json` are in its
outputs. To set the app up in a portal yourself, follow
[docs/osp-app-setup.md](docs/osp-app-setup.md); how OSP runs the image is in
[docs/osp-portal.md](docs/osp-portal.md).

## Make your own batch app from this one

Only two files know what the program is: the `Dockerfile` installs it, and the
last line of `entrypoint.sh` runs it. Replace `run.py` and its packages with
your program (in any language), change those two files, and the rest (the
workflow, the image names, how it runs on a cluster) stays the same.
Step by step, including how to change the command it runs:
[docs/build-your-own.md](docs/build-your-own.md).

## More documentation

| Document | For |
|---|---|
| [docs/build-your-own.md](docs/build-your-own.md) | making your own app from this one: your program, your packages, the command it runs |
| [docs/local-testing.md](docs/local-testing.md) | building the image and running it on your own computer, with Docker or Apptainer |
| [docs/osp-app-setup.md](docs/osp-app-setup.md) | setting the app up in an OSP portal, step by step |
| [docs/osp-portal.md](docs/osp-portal.md) | how OSP runs the image: the run options, the token, versions |
| [docs/osp-staff.md](docs/osp-staff.md) | for OSP staff: testing and validation before a release |
| [docs/how-it-works.md](docs/how-it-works.md) | the design: the build and publish workflow, scratch space, the pinned versions |
| [OVERVIEW.md](OVERVIEW.md) | the short description shown to users |
| [app-template](https://github.com/OneSciencePlace/app-template) | the rules every OSP app follows (`CONVENTIONS.md`) |

## Files

| File | What it is |
|---|---|
| `Dockerfile` | the image: Python, CPU-only torch, Ultralytics, the weights at `/app/yolo11n.pt` |
| `requirements.txt` | Python packages, pinned |
| `run.py` | the program; reads and writes relative to the working directory |
| `entrypoint.sh` | starts `run.py`, passing on its options |
| `.github/workflows/build-and-push.yml` | builds the image and its `.sif` on every commit to `main` and every release; the same file in every `app-*` repository |
| `docs/` | the documentation above |
