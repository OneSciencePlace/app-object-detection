# How OSP runs app-object-detection

For people who write the Tapis app definition or release the image. To build
and try the image yourself, see [local-testing.md](local-testing.md).

## The path from the portal to the results

A user submits the app on an OSP site with a photo as its input. The portal
submits a Tapis job; Tapis copies the photo into the job directory and runs
the container there, under the batch run profile, with the app's options as
its arguments (`--image photo.jpg`, and `--conf` if the user set one). The
container writes `<stem>_detected.jpg` and `detections.json` into the job
directory and exits; Tapis archives them as the job's outputs.

The image holds no secret and serves nothing: there is no token, no port and
no Satellite proxy.

## The run profile

The flags go, unchanged, into the Tapis app definition (the owning module's
`tapis/apps/`, or `site-<osp-site>/tapis/apps/` for an app of one OSP site).
They are never built into the image. `${JobWorkingDir}` is Tapis's macro for
the job directory.

In the portal's app form, the flags go in **Parameters** -> **Container launch
arguments**, with `${PWD}` for the job directory (the launcher starts the
container there), and every environment variable goes in **Parameters** ->
**Environment variables**, as `NAME=value`, never as `--env` in the launch
arguments ([osp-app-setup.md](osp-app-setup.md)).

**Apptainer / Singularity**, batch:

```
--contain --cleanenv --no-mount bind-paths,cwd --pwd ${JobWorkingDir} --bind ${JobWorkingDir}:${JobWorkingDir}
```

with `TMPDIR=${JobWorkingDir}/tmp` as an environment variable (in the form,
`TMPDIR=${PWD}/tmp` under **Environment variables**). The launcher unsets
`APPTAINER_BIND`, `APPTAINER_BINDPATH`, `SINGULARITY_BIND` and
`SINGULARITY_BINDPATH`.

**A system's batch additions.** Where batch jobs share hosts with interactive
sessions, a system may require more flags for every batch app (on the AWS test
system, `--pid --ipc`). They are recorded with the system's validation in
`osp-ops` (`inventory/validations.yml`, `batch_additions`) and go into every
batch app definition targeting that system. Adding them to an existing Tapis
app makes a new app version.

Never add a bind of a scratch parent such as `/scratch`: it shows the job every
other job directory of the same account. Set `TMPDIR` as above instead. For a
shared, read-only dataset, a system may add `--bind <dataset>:<dataset>:ro`.

More on each flag: [app-template's `CONVENTIONS.md`](https://github.com/OneSciencePlace/app-template/blob/main/CONVENTIONS.md#2a-security-model-shared-accounts), §2a.

## Images and versions

| Image | What it is | Pinned by |
|---|---|---|
| `ghcr.io/onescienceplace/app-object-detection` | the Docker (OCI) image | Docker app definitions |
| `ghcr.io/onescienceplace/app-object-detection-sif` | the Apptainer `.sif` | Apptainer app definitions, validation records |

The two have different digests. App definitions pin `<version>@sha256:<digest>`,
never `latest`. Versions are semver from `1.0.0`; a release is a git tag
`v<version>`. The Python pins move together with the notebook and desktop
apps', so the three give the same results.
