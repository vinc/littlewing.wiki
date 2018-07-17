# Compiling from GNU/Linux

```bash
cargo build --release
```

## Cross compilation

```bash
systemctl start docker
cross build --target x86_64-pc-windows-gnu --release
cross build --target armv7-linux-androideabi --release
```

## Building archive

```bash
export LITTLEWING="littlewing-$(git describe)"
mkdir $LITTLEWING
cp README.md $LITTLEWING
cp CHANGELOG.md $LITTLEWING
cp LICENSE $LITTLEWING
cp target/release/littlewing "$LITTLEWING/$LITTLEWING-linux-64bit"
cp target/armv7-linux-androideabi/release/littlewing "$LITTLEWING/$LITTLEWING-android-32bit"
cp target/x86_64-pc-windows-gnu/release/littlewing.exe "$LITTLEWING/$LITTLEWING-windows-64bit.exe"
tar -zcvf $LITTLEWING.tar.gz $LITTLEWING
```