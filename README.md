<h2 align="center">Build LineageOS 23.2</h2>
<p align="center">Redmi Note 17 5G · Mist</p>

This local manifest adds the Mist device, vendor, and prebuilt kernel trees to the public LineageOS `lineage-23.2` source. It also fetches the Xiaomi hardware HALs, the patched Qualcomm audio headers, and MindTheGapps. Vanilla is the default build.

## 1. Prepare the build host

Use 64-bit Linux with at least 400 GB of free disk space. LineageOS recommends 64 GB of RAM for recent branches. If you have less RAM, use swap and lower the build job count. The package names below are for Ubuntu 24.04. See the [LineageOS build prerequisites][prereqs] for details.

```bash
sudo apt update
sudo apt install bc bison build-essential ccache curl erofs-utils flex \
  g++-multilib gcc-multilib git git-lfs gnupg gperf imagemagick kmod \
  protobuf-compiler python3-protobuf lib32readline-dev lib32z1-dev \
  libdw-dev libelf-dev libgnutls28-dev lz4 libsdl1.2-dev libssl-dev \
  libxml2 libxml2-utils lzop pngcrush rsync schedtool squashfs-tools \
  xsltproc xxd zip zlib1g-dev

git lfs install
mkdir -p ~/bin
curl -fsSL https://storage.googleapis.com/git-repo-downloads/repo -o ~/bin/repo
chmod +x ~/bin/repo
export PATH="$HOME/bin:$PATH"
```

## 2. Download LineageOS and the Mist trees

Run these commands in a fresh workspace. If a workspace already has local manifests, merge the Mist entries into it before syncing.

```bash
mkdir -p ~/android/lineage
cd ~/android/lineage

repo init -u https://github.com/LineageOS/android.git -b lineage-23.2 --git-lfs
git clone --branch lineage-23.2 --single-branch \
  https://github.com/nobodyAtall-dev/local_manifest_mist.git .repo/local_manifests
repo sync -c --no-clone-bundle --no-tags -j6

bash device/xiaomi/mist/rebuild/apply.sh "$PWD"
```

The last command wires the Mist audio headers into the LineageOS Qualcomm build. The audio-kernel repo already includes the other audio patch. The helper detects that change and skips reapplying it. Run the helper after a fresh sync or after restoring the Qualcomm build project to upstream.

To update an existing workspace created with this guide, run these commands from `~/android/lineage`:

```bash
git -C .repo/local_manifests pull --ff-only origin lineage-23.2
repo sync -c --no-clone-bundle --no-tags -j6
bash device/xiaomi/mist/rebuild/apply.sh "$PWD"
```

This manifest follows the current source branches. Build dates and checksums can differ from the published ZIPs.

### Updating from the older MiCode manifest

If Repo reports that the audio-kernel checkout belongs to the old MiCode project, move that checkout and its local Git metadata aside, then sync the new project. Run this once from `~/android/lineage` after pulling the updated local manifest:

```bash
audio_path=vendor/qcom/opensource/audio-kernel
backup=$(mktemp -d "$HOME/mist-audio-micode-backup.XXXXXX")
mv "$audio_path" "$backup/worktree"
mv ".repo/projects/$audio_path.git" "$backup/project.git"
repo sync -c --no-clone-bundle --no-tags "$audio_path"
```

The backup keeps your previous files and Git metadata. After the targeted sync, run the regular workspace update commands above.

## 3. Build the ROM

Run each block in a fresh Bash shell. The variants write to separate output directories so both ZIPs can be retained.

### Vanilla

```bash
cd ~/android/lineage
export WITH_GAPPS=false OUT_DIR=out-vanilla
source build/envsetup.sh
lunch lineage_mist-bp4a-userdebug
m -j6 bacon
```

### GApps

This variant includes the Play Store, Google Play services, and Google Services Framework.

```bash
cd ~/android/lineage
git -C vendor/gapps lfs pull
export WITH_GAPPS=true OUT_DIR=out-gapps
source build/envsetup.sh
lunch lineage_mist-bp4a-userdebug
m -j6 bacon
```

Find the ROM ZIP, its SHA-256 file, and the images under `out-vanilla/target/product/mist/` or `out-gapps/target/product/mist/`. If you use the same output directory for both variants, copy the first ZIP and its checksum outside that directory before switching, then run `m installclean` before building the other variant.

## 4. Install on Mist

Follow the [HyperOS 3 installation guide][install]. For your own build, use the `recovery.img` and `vendor_boot.img` from the same output as your ZIP. For the published builds, download the shared images from the [GitHub release page][releases]. Choose the integrated GApps ZIP if you want Google Play.

## Source repositories

| Component | Checkout path |
| --- | --- |
| [Mist device tree][device] | `device/xiaomi/mist` |
| [Mist vendor tree][vendor] | `vendor/xiaomi/mist` |
| [Mist prebuilt kernel][prebuilt] | `kernel/xiaomi/mist-prebuilt` |
| [Patched Qualcomm audio kernel source][audio] | `vendor/qcom/opensource/audio-kernel` |

The audio dependency is based on Xiaomi’s [MiCode `mist-w-oss` branch][audio-upstream]. The [Mist kernel source][kernel] is available separately. The default ROM build uses the prebuilt kernel. Follow the [Mist source-kernel guide](kernel/README.md) to build the kernel Image and supported vendor modules from source.

[prereqs]: https://wiki.lineageos.org/devices/bluejay/build/
[install]: https://github.com/nobodyAtall-dev/LineageOS_Releases/blob/main/Instructions/lineage-23.2%20Installation.md
[releases]: https://github.com/nobodyAtall-dev/LineageOS_Releases/releases
[device]: https://github.com/nobodyAtall-dev/android_device_xiaomi_mist/tree/lineage-23.2
[vendor]: https://github.com/nobodyAtall-dev/android_vendor_xiaomi_mist/tree/lineage-23.2
[prebuilt]: https://github.com/nobodyAtall-dev/android_kernel_xiaomi_mist-prebuilt/tree/lineage-23.2
[kernel]: https://github.com/nobodyAtall-dev/android_kernel_xiaomi_mist/tree/lineage-23.2
[audio]: https://github.com/nobodyAtall-dev/vendor_qcom_opensource_audio-kernel/tree/lineage-23.2
[audio-upstream]: https://github.com/MiCode/vendor_qcom_opensource_audio-kernel/tree/mist-w-oss
