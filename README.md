# OpenShift client tools

This repository stores the OpenShift client binaries with Git LFS because `oc`
and `kubectl` exceed GitHub's normal 100 MB file size limit.

After cloning, make sure Git LFS is installed and pull the binary contents:

```sh
git lfs pull
```

Verify the extracted binaries against `SHA256SUMS`:

```sh
sha256sum -c SHA256SUMS
```
