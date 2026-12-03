# Setting up Object Detection in an OSP portal

We'll be building an app to find everyday objects in a photograph. You give it
an image; it gives you back the same image with boxes drawn around what it
found, plus a machine-readable list of those objects, how confident it was
about each one, and where in the picture they are.

It uses a general-purpose model trained to recognize eighty common categories:
people, vehicles, animals, furniture, food, everyday household items. It
cannot find things outside that list, so a picture with none of them in it
correctly comes back empty.

This is the batch version: it runs once, does its work, and exits. There is
nothing to click and nothing to watch.

*Creation steps, streamlined for a tutorial walk-through. The values below are
for the tutorial on Expanse; for another system, use its own system and
scheduler profile. What each value does is in [osp-portal.md](osp-portal.md).*

## 0. Put the image on the system

Log in to the system (Expanse) and pull the image into a folder under your
home directory:

```bash
mkdir -p $HOME/singularity/object-detection
cd $HOME/singularity/object-detection
singularity pull oras://ghcr.io/onescienceplace/app-object-detection-sif:latest
```

This makes `app-object-detection-sif_latest.sif` in that folder.

## 1. Create the app

Navigate to the left-hand menu -> **Create** -> **App**.

You will be taken to the "Create App" form, where you can fill in the
following values.

| Form name | Value |
|---|---|
| App Name | `<username> YOLO11` |
| App ID | `<username>.apps.tutorial.object_detection.batch.expanse` |
| App version | `0.1.0` |
| Summary | Object Detection |
| App type | Batch |
| Container runtime | Singularity |
| Singularity runtime options | Singularity run |
| Scheduler profile | Add existing -> start typing "expanse" -> select and add "Expanse scheduler profile for ospdev" |
| Container image name | `$HOME/singularity/object-detection/app-object-detection-sif_latest.sif` |
| Available system | Expanse ospdev |
| Default system | Expanse ospdev |
| Input type | Form |
| **Parameters** | |
| -> Environment variables | `TMPDIR=${PWD}/tmp` |
| -> Container launch arguments | `--contain --cleanenv --no-mount bind-paths,cwd --pwd ${PWD} --bind ${PWD}:${PWD}` |
| **Runtime resources** | |
| -> Memory | 6000 MBs |

The container launch arguments are OSP's batch run profile: the job sees only
its own job directory, and its home and `/tmp` are private and empty. Copy
them exactly.

Environment variables never go in the container launch arguments as `--env`:
each one goes in the **Environment variables** box under **Parameters**, as
`NAME=value`. `TMPDIR` puts large temporary files in the job
directory.

When all the above look OK, click **Save** at the bottom. You should get a
banner notification that the app was created and that you can now configure
the form.

## 2. Configure the app form

We will be adding just one new element to the runtime resources you should
already see listed.

a) At the top, move the selected tab name from **View** -> **Build**.

b) Select **Add Element**.

c) Select **File (OSP)** -> **Add element** and fill in the following:

| Form name | Value |
|---|---|
| Title | Image |
| Type | Command line argument |
| Command prefix | `--image` |
| Add trailing space to command prefix | Checked |
| Add trailing space to command suffix | Checked |
| Form validation | Select Required |
| Required message | Image file is required |
| **File Settings** | |
| -> Allowed file extensions | `jpg png` |

d) When finished, select **Save**.

To let users choose how confident the model must be (`--conf`, default
`0.25`), add a second element the same way: a number, as a command line
argument with the prefix `--conf`.

## 3. Test run

At the top, move the selection from **Build** back to **View**.

Upload your image in the form and enter an Allocation ID.

Then click **Submit**!

## 4. Monitor the job and view the results

After submitting, the status page shows the job's progress.

- Possible statuses include Staging, Processing inputs, Running, Finished,
  Failed.
- You can terminate a running or queued job from this page by clicking
  **Terminate Job**.
- Click **Output** to review results after completion: `<image>_detected.jpg`,
  your image with boxes drawn on it, and `detections.json`, the list of what
  was found.

If the job failed, its output has the program's messages. An error that
names `--image` usually means the Image element's command prefix is missing
or has no trailing space.
