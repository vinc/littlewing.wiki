# Compiling binaries from GNU/Linux

```bash
#!/bin/bash

LITTLEWING="littlewing-$(git describe)"
mkdir "$LITTLEWING"

cargo build --release
cross build --release --target x86_64-pc-windows-gnu
cross build --release --target armv7-linux-androideabi

gzip "$LITTLEWING/*"
(cd "$LITTLEWING" && shasum "$LITTLEWING/*" > shasums.txt)
cp LICENSE README.md CHANGELOG.md "$LITTLEWING"
```
Note: Docker must be running for cross compilation