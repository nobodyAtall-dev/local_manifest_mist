# Build LineageOS with the Mist source kernel

Set up the LineageOS 23.2 workspace using the [ROM manifest guide](../README.md).
Use a second directory outside the ROM workspace for the kernel manifest.

```bash
mkdir -p ~/android/mist-kernel
cd ~/android/mist-kernel
repo init -u https://github.com/nobodyAtall-dev/local_manifest_mist.git \
  -b lineage-23.2 -m kernel/default.xml
repo sync -c --no-clone-bundle --no-tags -j6
```

The manifest pins the Mist MSM kernel and independent Qualcomm module
projects. The extra module repo contains the Bluetooth, IPA, RMNET, RMNET
extensions, DSP, graphics, and video source used in the Mist build. Those
seven directories came from the [Sky module snapshot at `06b4edd`][sky].
The reference group holds the Android Common Kernel 6.6.118 snapshot and
Kleaf rules for reference. The LineageOS Make build uses the MSM tree.

From the LineageOS workspace, stage the kernel sources and the additional
module directories. Use a fresh source staging directory on the first run.

```bash
cd ~/android/lineage
mist_source=kernel/xiaomi/mist-source
mkdir -p "$mist_source/vendor/qcom/opensource"
rsync -a --exclude=.git --exclude=.repo --exclude=/extra-modules/ \
  "$HOME/android/mist-kernel/" "$mist_source/"
rsync -a --exclude=.git "$HOME/android/mist-kernel/extra-modules/" \
  "$mist_source/vendor/qcom/opensource/"
touch "$mist_source/.find-ignore"
```

Install the Linux x86-64 Android Clang 18 toolchain based on revision
[`r510928`][clang] at `kernel/xiaomi/mist-source/clang-r510928`.
Check that its `bin/clang --version` and `bin/ld.lld --version` run on
the build host.

```bash
bash device/xiaomi/mist/rebuild/apply.sh "$PWD" --source-kernel
export MIST_BUILD_FROM_SOURCE=true WITH_GAPPS=false OUT_DIR=out-vanilla-source
source build/envsetup.sh
lunch lineage_mist-bp4a-userdebug
m -j6 bacon
```

The build compiles the Linux 6.6.118 kernel Image and the supported vendor
modules from source. It uses the tested stock DTB, DTBO, Bionic-compatible
UAPI headers, and stock-only modules such as the touchscreen drivers.
The output ZIP and matching images are under
`out-vanilla-source/target/product/mist/`.

[sky]: https://github.com/once-human/android_kernel_xiaomi_sm4450-modules/tree/06b4edd09f679b8599226f0e609379cf984577f1/qcom/opensource
[clang]: https://android.googlesource.com/platform/prebuilts/clang/host/linux-x86/
