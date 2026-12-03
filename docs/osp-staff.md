# app-object-detection: for OSP staff

What OSP staff test and validate before OSP offers this image, and when. The
procedures are in OSP's internal `osp-ops` repository
(`runbooks/validate-system.md`, with the scripts in `tools/`); this page has
what is particular to this image. How OSP runs the image is in
[osp-portal.md](osp-portal.md); how to set it up in the portal, in
[osp-app-setup.md](osp-app-setup.md).

## Validation

Batch images are not gated the way interactive ones are, but each release is
run under the batch profile (part B) and on each system with its additions
(part C), and recorded in `osp-ops`, so the inventory shows where it has been
run.

## Testing before a release

No tests of its own beyond running it ([local-testing.md](local-testing.md)).
Part B runs from an `osp-ops` checkout, on the branch image (`sha-<short>`)
and again on the release, with any JPEG that has something in it to detect, as
`photo.jpg`:

```bash
bash tools/validate.sh app --kind batch \
  --image ghcr.io/onescienceplace/app-object-detection-sif:<tag> \
  --batch-input photo.jpg --batch-args "--image photo.jpg" \
  --batch-expect detections.json --batch-expect photo_detected.jpg \
  --by "<your name>"
```

On a system, the pairing adds the system's batch additions
(`validate.sh pairing --kind batch … --batch-extra "--pid --ipc"` on the AWS
test system). The order of a release, and what every repository runs:
`osp-ops`, `runbooks/validate-system.md`, "What to run, per repository".
