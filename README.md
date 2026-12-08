<h2 align="center">Build LineageOS 23.2</h2>
<p align="center">Redmi Note 17 5G · Mist</p>

This manifest fetches the Mist device, vendor and prebuilt kernel trees, the Xiaomi hardware HALs,
the matching Qualcomm audio headers and MindTheGapps for Android 16. Vanilla is the default.
The Core GApps build includes Google Services Framework, Google Play services and the Play Store,
with their required permission and sysconfig files.

## Prepare Linux

Use a 64-bit Ubuntu or Debian build host. Allow at least 300 GB free and 16 GB RAM plus swap.
The [LineageOS build prerequisites][prereqs] recommend 400 GB free and 64 GB RAM for recent
branches. Install the build tools and initialize Git LFS for your user. The following package
names are for Ubuntu 24.04. Check the prerequisites for your distribution if a name differs.

```sh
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
chmod a+x ~/bin/repo
export PATH="$HOME/bin:$PATH"
```

## Sync a fresh workspace

```sh
mkdir -p ~/android/lineage
cd ~/android/lineage
repo init -u https://github.com/LineageOS/android.git -b lineage-23.2 --git-lfs
git clone https://github.com/nobodyAtall-dev/local_manifest_mist.git .repo/local_manifests
repo sync -c --no-clone-bundle --no-tags -j"$(nproc)"
bash device/xiaomi/mist/rebuild/apply.sh "$PWD"
```

The last command applies two Mist audio UAPI patches. Run it after a fresh sync or after restoring
those projects to upstream. If Git LFS leaves pointer files in `vendor/gapps`, run
`git -C vendor/gapps lfs pull` before building Core GApps.

## Build either variant

From `~/android/lineage`, set the variant in the environment before selecting the product.
Keep that value exported through the build.

```sh
export WITH_GAPPS=false
source build/envsetup.sh
breakfast mist
get_build_var LINEAGE_BUILDTYPE
mka bacon
```

This selects the **VANILLA** build. To switch an existing output directory to **GAPPS**:

```sh
export WITH_GAPPS=true
source build/envsetup.sh
breakfast mist
get_build_var LINEAGE_BUILDTYPE
m installclean
mka bacon
```

Run `m installclean` before switching back to Vanilla in the same output directory. ROM ZIPs and
recovery images are under `out/target/product/mist/`.

## Install on Mist

Use the matching Lineage Recovery and sideload the ROM ZIP for the variant you want. The Mist
images use EROFS. This build's supported Google apps installation is the integrated `-GAPPS-`
ROM ZIP. External GApps sideload packages that write to the Android partitions cannot install
onto these read-only images.

Back up your data before switching variants. In Lineage Recovery, use **Factory reset** →
**Format data / factory reset** when switching between Vanilla and Core GApps. This erases apps
and internal storage. Sideload the chosen variant and boot it after installation succeeds.

[prereqs]: https://wiki.lineageos.org/devices/bluejay/build/
