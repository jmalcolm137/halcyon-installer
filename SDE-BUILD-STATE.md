# SDE ISO build state

## 0.1.28 (linux-halcyon 7.3.7, Ladybird SDE 20261204)

```
/home/jmalcolm/Projects/halcyon-installer/halcyon-linux-x86_64-LIVE-20261207-sde.iso
```

- Size: 2100723712 bytes (2.0 GiB)
- SHA-256: 4d3ff2c6b4c429feabc08333ea192d787bc05444cff4b74d51e2f1b7b8ba3e42
- Volume ID: HALCYON_LIVE
- Release tag: 0.1.28
- GitHub release asset headroom: 46,759,936 bytes under the 2 GiB limit.

- `linux-halcyon` / `linux-halcyon-devel` 7.3.7-r0: rebased onto CachyOS
  `cachyos-7.3.7-2`, the newest release supported by both CachyOS and
  Chimera's `linux-stable` 7.3.7. CachyOS has a 7.3.8 release, but Chimera
  has not packaged 7.3.8 yet. The Halcyon patch set and x86_64 config are
  synced with the 7.3.7 base and retain the CachyOS zswap/zram tuning and
  Apple T2/MacSMC support.
- Live modules rebuilt for the new ABI: `linux-halcyon-bcachefs-bin`
  1.39.7.7.3.7-r0 and `linux-halcyon-broadcom-wl-bin`
  6.30.223.271.7.3.7-r0. Their vermagic is `7.3.7-0-generic`.
- `ladybird-sde` / `ladybird-engine` 0.1.0_git20261204-r0 (Ladybird SDE
  `3660f9a`): the per-browser `XDG_RUNTIME_DIR` and session Pulse socket
  handling remain. `ladybird-engine-without-avx` 20261204-r0 is available in
  `halcyon-extra` for pre-AVX x86-64 machines.
- Carries the same `serenity` 0.1.0-r18 desktop, base-files 0.2-r6,
  halcyon-setup 0.1.0-r25, herdr 0.9.5-r0, and opencode 2.2.5-r2.

- Verified: the ISO rootfs contains `linux-halcyon` 7.3.7-r0,
  `linux-halcyon-bcachefs-bin` 1.39.7.7.3.7-r0,
  `linux-halcyon-broadcom-wl-bin` 6.30.223.271.7.3.7-r0,
  `ladybird-sde`/`ladybird-engine` 0.1.0_git20261204-r0, and the expected
  SDE/base package versions. QEMU/KVM live boot reached the login prompt with
  kernel 7.3.7. The full install test was not rerun for this build.

## 0.1.27 (SDE r18 and Ladybird SDE r2)

```
/home/jmalcolm/Projects/halcyon-installer/halcyon-linux-x86_64-LIVE-20261204-sde.iso
```

- Size: 2100498432 bytes (2.0 GiB)
- SHA-256: 010eaa8fe50598f3b0b345909b9ac9d38ed77fe1ad7830850432df891da18bbb
- Volume ID: HALCYON_LIVE
- Release tag: 0.1.27
- GitHub release asset headroom: 46,985,216 bytes under the 2 GiB limit.

- `serenity` 0.1.0-r18 (SDE `0de241c`, libgui-wayland `19bfb8e`):
  the xdg-desktop-portal backend now receives the session `WAYLAND_DISPLAY`,
  fixing the file picker. The desktop also carries the AT-SPI accessibility
  manager, `liblagom-accessibility`, `sde-supervise-applet`, the event-driven
  idle loop, and the updated 3D File Viewer default-model patch.
  `serenity-desktop` depends on `at-spi2-core` 2.62.1.
- `ladybird-sde` and `ladybird-engine` 0.1.0_git20261202-r2: the engine host
  runs with its own per-browser `XDG_RUNTIME_DIR`, and the package depends on
  `fonts-liberation`, so a stale profile lock or a missing monospace font no
  longer leaves the frontend waiting for the engine. The engine remains the
  AVX-optimized build. `ladybird-engine-without-avx` is published in
  `halcyon-extra` for pre-AVX x86-64 machines (a 2009 Core 2 MacBook Pro) and
  replaces the optimized engine at the same paths.
- Carries base-files 0.2-r6, halcyon-setup 0.1.0-r25, herdr 0.9.5-r0, and
  at-spi2-core 2.62.1-r0.

- Verified: the ISO rootfs contains `serenity-desktop`, `serenity-lagom`, and
  `serenity-apps` 0.1.0-r18, `ladybird-sde`/`ladybird-engine`
  0.1.0_git20261202-r2, and the expected base-files/setup/herdr/at-spi2-core
  versions. The full QEMU boot and install test was not rerun for this build.

## 0.1.26 (3D File Viewer: LibSoftGPU default and shared models)

```
/home/jmalcolm/Projects/halcyon-installer/halcyon-linux-x86_64-LIVE-20261130-sde.iso
```

- Size: 2089502720 bytes (1.9 GiB)
- SHA-256: 592d164462cb8fdb9c9525ad65dc43de3981a165ddd05dd198c9f81ee2e7dc50
- Volume ID: HALCYON_LIVE
- Release tag: 0.1.26
- GitHub release asset headroom: 57,980,928 bytes under the 2 GiB limit.

- `serenity` 0.1.0-r16: LibGL no longer auto-selects the Mesa/EGL backend for
  `GL::create_context`; **LibSoftGPU** is the default again and
  `LIBGL_GPU_DRIVER=eglgpu` remains the opt-in for hardware/EGL setups. This
  removes the 3D File Viewer segfault at Mesa EGL initialization
  (`Could not get DRI3 device`) on systems/VM without a usable EGL device.
- 3D models are installed at `/usr/lib/sde/share/res/3D Models`; the viewer
  defaults to the shared `teapot.obj` and the man page names the same path.
- Carries base-files 0.2-r6, halcyon-setup 0.1.0-r25, `herdr` 0.9.5-r0, and
  the live/installed shell PATH fix.

- Verified in QEMU/KVM, live and installed:
  - 3DFileViewer opens `/usr/lib/sde/share/res/3D Models/teapot.obj` and
    renders the teapot via LibSoftGPU (no Mesa error, no crash).
  - `echo $PATH`, `sh -lc`, `sh -ic`, `bash -lc` and `bash -ic` all report
    `/usr/local/bin:/usr/gnubin:/usr/bin`.
  - A full install completes and the installed disk boots to the SDE desktop.

## 0.1.25 (shell PATH for live and installed, shared 3D models)

```
/home/jmalcolm/Projects/halcyon-installer/halcyon-linux-x86_64-LIVE-20261129-sde-r5.iso
```

- Size: 2089482240 bytes (1.9 GiB)
- SHA-256: e5aee3c072a6de41dccb63bcd6b2edc9a45947045d9983229396caac35973f89
- Volume ID: HALCYON_LIVE
- Release tag: 0.1.25
- GitHub release asset headroom: 58,001,408 bytes under the 2 GiB limit.

- `base-files` 0.2-r6 installs the shell configuration instead of relying on
  the live overlay: `/etc/profile`, `/etc/environment` (`ENV=/etc/mkshrc`),
  `/etc/mkshrc`, `/etc/bash/bashrc`, a `/usr/lib/profile.d` fallback, and the
  `/usr/local/bin/halcyon-shell` wrapper registered in `shells.d`.
- `serenity` 0.1.0-r15 exports `ENV` from the SDE session launcher and installs
  the 3D models under `/usr/lib/sde/share/res/3D Models`. 3D File Viewer
  defaults to the shared `teapot.obj` and the man page names the same path.
- `halcyon-setup` 0.1.0-r25 creates users with `/usr/local/bin/halcyon-shell`,
  which exports `ENV=/etc/mkshrc` and execs `/bin/sh` (the SDE Terminal drops
  `ENV`, so this mirrors the live image's `live-sh`).

- Verified live: `echo $PATH`, `sh -lc`, `sh -ic`, `bash -lc` and `bash -ic`
  all report `/usr/local/bin:/usr/gnubin:/usr/bin`.
- Verified installed: `$SHELL=/usr/local/bin/halcyon-shell`,
  `$ENV=/etc/mkshrc`, and the same PATH in interactive/login mksh and bash;
  the full install completes and the installed disk boots to the SDE desktop.
- Models verified in live and installed systems at
  `/usr/lib/sde/share/res/3D Models` (`teapot.obj`, `teapot.bmp`,
  `ladyball.obj`, `tuba.obj`), and the viewer binary defaults to that path.
  QEMU has no DRI device, so the viewer segfaults at Mesa GL initialization in
  the VM; rendering could not be visually confirmed there.

## 0.1.24 (serenity 0.1.0-r14, installer desktop launch and mount fix, herdr)

```
/home/jmalcolm/Projects/halcyon-installer/halcyon-linux-x86_64-LIVE-20261129-sde-r2.iso
```

- Size: 2088613888 bytes (1.9 GiB)
- SHA-256: 728ef33744b9061a9821f4e66120fdb446c9a2870f816dd08283bacf6d0c8823
- Volume ID: HALCYON_LIVE
- Release tag: 0.1.24
- GitHub release asset headroom: 58,869,760 bytes under the 2 GiB limit.

- The live image carries `serenity-desktop`, `serenity-apps`, `serenity-lagom`
  and `serenity-desktop-man` 0.1.0-r14, plus `halcyon-setup` 0.1.0-r24.
- Frameless windows now hide their menu bar (LibWM `window_menubar_visible()`
  returns false while frameless); Eyes' "Show Window Frame" action hides both
  the frame and its menu bar.
- WindowServer implements `serenity_toplevel.set_position` (protocol v6) and
  the HiDPI pointer/pre-show placement fixes.
- The FileManager executes executable desktop launchers directly, so the live
  desktop's `Install Halcyon Linux` icon starts the installer instead of
  opening the script in Text Editor.
- `halcyon-setup` r24 releases target partitions itself (swapoff, then
  `umount -f`, then a lazy umount) instead of failing when Partition Editor
  left them mounted.
- `herdr` 0.9.5-r0 is installed in the live image.

- Verified in QEMU/KVM: the desktop icon opens Halcyon Setup; the live root's
  `/usr/lib/apk/db/installed` lists the r14 packages, `halcyon-setup` r24 and
  `herdr`; a full installation on a blank 16 GiB disk reaches "Setup complete
  — Halcyon Linux has been installed successfully"; the installed disk boots
  to the SDE desktop.

## 0.1.23 (serenity 0.1.0-r13: opacity and window-frame fixes)

```
/home/jmalcolm/Projects/halcyon-installer/halcyon-linux-x86_64-LIVE-20261129-sde.iso
```

- Size: 2043238400 bytes (1.9 GiB)
- SHA-256: 53e04bde153e1756eba786fad6d57091bda55e5fd71b6cb8cbec24d6dd7ff6fb
- Volume ID: HALCYON_LIVE
- Release tag: 0.1.23
- GitHub release asset headroom: 104,245,248 bytes under the 2 GiB limit.

- The live image carries `serenity-desktop`, `serenity-apps`, `serenity-lagom`
  and `serenity-desktop-man` 0.1.0-r13.
- Opacity: WindowServer keeps the area behind alpha clients transparent, so
  Terminal's background opacity blends with the desktop; LibWM reloads a
  config domain when another process rewrites it, so a running Terminal
  follows opacity changes from Terminal Settings.
- Window frame: `serenity_toplevel.set_frameless` (protocol version 5) lets
  `Window::set_frameless` drive the compositor frame; Eyes' "Show Window
  Frame" action now removes and restores the frame.
- The SerenityOS pin is the rebased pre-wallpaper commit `cd727267`.
- The package split is unchanged: desktop programs in `serenity-desktop`,
  applications in `serenity-apps`, shared libraries in `serenity-lagom`.

## 0.1.22 (installer dialog and table layout fix)

```
/home/jmalcolm/Projects/halcyon-installer/halcyon-linux-x86_64-LIVE-20261126-sde-r2.iso
```

- Size: 2103265280 bytes (2.0 GiB)
- SHA-256: 9e5dd99b4bbf5301470545d40d06dc6d2024d755ba4fc574007277cfd807302f
- Volume ID: HALCYON_LIVE
- Release tag: 0.1.22
- GitHub release asset headroom: 44,218,368 bytes under the 2 GiB limit.

- Fixes the Accounts page Add User button: the user table grew after its
  model was populated, which moved the buttons below it, and the moved
  widgets' hit areas no longer matched where they were painted (clicks had
  to land about 50px below the button). The user and mount tables now have
  fixed heights so the rows below them stay put.
- Fixes dialogs opening behind the wizard. The compositor does not reliably
  keep a new dialog above its parent (the click can re-raise the parent),
  which left the dialog hidden and the wizard looking frozen. The Add User
  dialog and warning boxes are marked always-on-top once shown.
- `halcyon-setup` 0.1.0-r23.
- The online `halcyon-core` repository was updated with `halcyon-setup`
  0.1.0-r23.

- Verified in QEMU/KVM: clicking the drawn Add User button opens the dialog
  in front (one taskbar entry) on the Accounts page; the Mount points page
  lays out correctly with its fixed-height table.

## 0.1.20 (installer repository-file fix)

```
/home/jmalcolm/Projects/halcyon-installer/halcyon-linux-x86_64-LIVE-20261124-sde-r3.iso
```

- Size: 2097977344 bytes (2.0 GiB)
- SHA-256: 06e96b59f78531c0dcfbf60b01ce9b7237e84b9a9dbf41db7efdb3191b05c258
- Volume ID: HALCYON_LIVE
- Release tag: 0.1.20
- GitHub release asset headroom: 49,506,304 bytes under the 2 GiB limit.

- Fixes `halcyon-setup` failing with "The target is missing the
  20-halcyon-core.list repository file." `apk add` does not restore files
  of a package that is already in the target database, so a live copy
  without `/etc/apk/repositories.d/20-halcyon-core.list` or
  `21-halcyon-extra.list` stayed broken. The installer now writes the
  missing lists before installing `halcyon-repo-core`/`halcyon-repo-extra`,
  which also lets apk reach the repository when the packages are absent.
- `halcyon-setup` 0.1.0-r19, built from the current source commit; the
  wizard-polish patch is gone because that work is merged. `libwm.so` is
  added to `ignore_shlibs` (it comes from `serenity-lagom`).
- The online `halcyon-core` repository was updated with `halcyon-setup`
  0.1.0-r19.

- Verified in QEMU/KVM with a full GUI installation to a blank disk: the
  "Configuring the package repositories" step passes, the installation
  completes, and the installed system's `/etc/apk/repositories.d` contains
  `00-chimera.list`, `20-halcyon-core.list` and `21-halcyon-extra.list`.
  Also verified separately that `apk add` leaves the files missing when
  they are deleted from a target, and that writing them restores the
  expected configuration.

## 0.1.19 (uutils overlay corrected to /usr/gnubin)

```
/home/jmalcolm/Projects/halcyon-installer/halcyon-linux-x86_64-LIVE-20261124-sde-r2.iso
```

- Size: 2097977344 bytes (2.0 GiB)
- SHA-256: 89c680d5e5025caf3ac8f12db9871baa11882f0ac0ab46981b705604d35177e7
- Volume ID: HALCYON_LIVE
- Release tag: 0.1.19
- GitHub release asset headroom: 49,506,304 bytes under the 2 GiB limit.

- Corrects the overlay directory from `/usr/gnulib` to `/usr/gnubin`.
  `uutils-coreutils` 0.13.0-r1 and `uutils-findutils` 0.11.0-r1 install the
  Rust utilities there, and `gnu-compat` 0.1.0-r2 adds its GNU links to the
  same directory.
- `base-files` 0.2-r3 puts `/usr/gnubin` on PATH after `/usr/local/bin` and
  before `/usr/bin`.
- No `/usr/bin/gnu` or `/usr/gnulib` remains.
- The online `halcyon-core`/`halcyon-extra` repositories were updated with
  `base-files` 0.2-r3, `uutils-coreutils` 0.13.0-r1, `uutils-findutils`
  0.11.0-r1 and `gnu-compat` 0.1.0-r2 before this release.
- Supersedes 0.1.18, which used `/usr/gnulib`.

- Verified in QEMU/KVM: `PATH=/usr/local/bin:/usr/gnubin:/usr/bin`; `ls`,
  `find`, `awk` and `tar` all resolve to `/usr/gnubin`; `ls --version` is
  `uutils coreutils 0.13.0`, `find --version` is `0.11.0`; `/usr/bin/gnu` and
  `/usr/gnulib` do not exist; the installed packages are `base-files`
  0.2-r3, `uutils-coreutils` 0.13.0-r1, `uutils-findutils` 0.11.0-r1 and
  `gnu-compat` 0.1.0-r2.

## 0.1.18 (uutils overlay in /usr/gnulib)

```
/home/jmalcolm/Projects/halcyon-installer/halcyon-linux-x86_64-LIVE-20261124-sde.iso
```

- Size: 2097977344 bytes (2.0 GiB)
- SHA-256: a5382c43fcd07cfb6b84434cd395d558502bdfdbb2ac03ac1196c921a85a70de
- Volume ID: HALCYON_LIVE
- Release tag: 0.1.18
- GitHub release asset headroom: 49,506,304 bytes under the 2 GiB limit.

- The uutils userland overlay moved from `/usr/bin/gnu` to `/usr/gnulib`.
  `uutils-coreutils` 0.13.0 installs the multicall binary and its symlinks
  there, no longer depends on the GNU packages, and no longer links the GNU
  fallbacks.
- New `uutils-findutils` 0.11.0 installs `find`, `locate`, `updatedb` and
  `xargs` into `/usr/gnulib`.
- New `gnu-compat` 0.1.0-r1 depends on the GNU tools uutils does not provide
  (not GNU `findutils`) and links them into `/usr/gnubin`; it also depends on
  `uutils-coreutils` and `uutils-findutils`.
- `base-files` 0.2-r2 is built from `halcyon-core` (the upstream
  `main/base-files` is unchanged because cbuild reads it for its chroot
  passwd/group). It inserts `/usr/gnulib` into PATH after `/usr/local/bin` and
  before `/usr/bin` in `profile.path`, and installs a bashrc.d snippet so
  interactive bash gets the same fixup.
- The live `/etc/mkshrc` applies the same fixup for the SDE Terminal.
- The online `halcyon-core`/`halcyon-extra` repositories were updated with
  `base-files` 0.2-r2, `uutils-coreutils` 0.13.0-r0, `uutils-findutils`
  0.11.0-r0 and `gnu-compat` 0.1.0-r1 before this release.

- Verified in QEMU/KVM: the live `anon` session has
  `PATH=/usr/local/bin:/usr/gnulib:/usr/bin` in both the SDE Terminal and a
  login shell; `/usr/bin/gnu` does not exist; `ls` and `find` resolve to
  `/usr/gnulib` (`uutils coreutils 0.13.0`, `find 0.11.0`); `/usr/gnubin`
  contains the GNU links; `awk`, `tar` and `m4` resolve from `/usr/bin`.

## 0.1.17 (pre-T2 Broadcom Wi-Fi fix)

```
/home/jmalcolm/Projects/halcyon-installer/halcyon-linux-x86_64-LIVE-20261123-sde-r2.iso
```

- Size: 2095028224 bytes (2.0 GiB)
- SHA-256: b9f64a9c05a58d3da1681bea93235e368f36d219baf44aa3a15fb799b975bfa4
- Volume ID: HALCYON_LIVE
- Release tag: 0.1.17
- GitHub release asset headroom: 52,455,424 bytes under the 2 GiB limit.
- The online repositories were updated before this release: `broadcom-wl`
  6.30.223.271-r3, `halcyon-setup` 0.1.0-r17/r18 and `partition-editor`
  0.1.0-r0 (required by `halcyon-setup` r18) had not been published.

- Fixed Wi-Fi on pre-T2 Broadcom Macs (reported on a 2009 MacBook Pro,
  BCM4322). The initramfs `ORDER` runs `init-top/udev` before
  `init-top/000-halcyon-wifi`, so udev loaded `ssb`/`b43` (or `bcma`) for the
  card before the runtime blacklist existed and `wl` could not bind. This
  regressed in 0.1.12, when the static blacklist was replaced by runtime
  selection.
- `broadcom-wl` 6.30.223.271-r3: its initramfs hook bakes a static blacklist of
  `b43`, `b43legacy`, `bcm43xx`, `bcma`, `brcm80211`, `brcmfmac`, `brcmsmac`
  and `ssb` into the initramfs (valid on T2 too, which defers `brcmfmac` there
  anyway). On non-T2 machines `wifi-select --apply` also unloads any of those
  drivers that claimed the card and reloads `wl`.
- The driver itself is unchanged: the patch series is identical to Arch
  `broadcom-wl-dkms` 6.30.223.271-50, and `wl.ko` matches the 7.3.1 kernel's
  `Module.symvers` (134 symbols, no CRC mismatches).
- Removed `initramfs-tools/hooks/broadcom-wl` from this repository. It shadowed
  the package's hook of the same name during the image build, and
  `cleanup_initramfs` then deleted the package's file from the live root.
- `networkmanager` is now listed explicitly in the SDE image.
- Verified in QEMU/KVM: boots straight to the desktop; the initrd contains
  `/etc/modprobe.d/halcyon-wifi-initramfs.conf`; `wl` is loaded and none of the
  blacklisted drivers are; the `networkmanager` dinit service is STARTED and
  connected. Not yet verified on BCM4322 hardware.

## 0.1.16 (boot directly to the desktop)

```
/home/jmalcolm/Projects/halcyon-installer/halcyon-linux-x86_64-LIVE-20261123-sde.iso
```

- Size: 2095026176 bytes (2.0 GiB)
- SHA-256: 03cd4e8a41e3c5a2cf4f1999fab1c9dfe5bf24798cb6f4181e4f277b8e38edda
- Volume ID: HALCYON_LIVE
- Release tag: 0.1.16
- GitHub release asset headroom: 52,457,472 bytes under the 2 GiB limit.

- SDDM autologin now reaches the SDE desktop without the greeter. The
  `sddm-autologin` PAM stack runs `pam_shells`, and the live user's shell
  (`/usr/local/bin/live-sh`) was not in `/etc/shells`, so autologin failed and
  SDDM showed the greeter. The live initramfs now adds the live user's shell to
  the live root's `/etc/shells`; the installer still regenerates the target's
  copy from the `shells.d` links.
- The live `anon` and `root` passwords are now `action` (previously `chimera`).
- Packages are unchanged from 0.1.15.
- Verified in QEMU/KVM: the ISO boots straight to the SDE desktop as `anon`;
  `su` accepts `action` for `anon` and `root` and rejects `chimera`.

## 0.1.15 (partition-editor rename and fixes, halcyon-setup Win95 UX polish)

```
/home/jmalcolm/Projects/halcyon-installer/halcyon-linux-x86_64-LIVE-20261122-sde.iso
```

- Size: 2095026176 bytes (2.0 GiB)
- SHA-256: e20dfda9c70fbbe2517fea7773aa787c6b1c070e06a54fb0344325ead14b2694
- Volume ID: HALCYON_LIVE
- Release tag: 0.1.15
- GitHub release asset headroom: 52,457,472 bytes under the 2 GiB limit.

- Renamed `sparted` to `partition-editor` (`0.1.0-r0`) with fixes for the Create
  Partition Table use-after-move crash, clipped dialog warnings, File System
  Support table display, 1 MiB partition alignment, newly created partition
  formatting, unsafe start-move resizing, device filtering (`fd*`/`sr*`/`zram*`),
  and launcher environment handling.
- Updated `halcyon-setup` to `0.1.0-r18` (depends on `partition-editor`) with
  Windows 95 wizard UX polish: etched grooves and sidebar gradient, dynamic
  per-step header subtitles, fixed Finish/Cancel/Remove button states, floppy
  and optical device filtering, double-click mount assignment, and immediate
  POSIX username validation.
- Updated `serenity-desktop` to `0.1.0-r5` (`libglvnd` dependency) and
  `serenity-lagom` `0.1.0-r4`.

## 0.1.14 (package-managed repository configuration)

```
/home/jmalcolm/Projects/halcyon-installer/halcyon-linux-x86_64-LIVE-20261112-sde.iso
```

- Size: 2094974976 bytes (2.0 GiB)
- SHA-256: 7b52db9ee616ed6fc55b9046bbd8d1aa5b58ea3afb23736fd542a36c16a2db67
- Volume ID: HALCYON_LIVE
- Release tag: 0.1.14
- GitHub release asset headroom: 52,508,672 bytes under the 2 GiB limit.

- The Halcyon repository configuration is package-managed. The live image
  includes `halcyon-repo-core` and `halcyon-repo-extra`; the installer adds
  both to the target world. They install
  `/etc/apk/repositories.d/20-halcyon-core.list`,
  `/etc/apk/repositories.d/21-halcyon-extra.list`, and the Halcyon key.
- x86_64 uses `linux-halcyon` 7.3.1-r1. `linux-halcyon-devel` is installed on
  the target from the online repo for CKMS.
- The live image includes precompiled bcachefs/Broadcom modules for the live
  session. The target removes them and builds the modules from
  `bcachefs-ckms`/`broadcom-wl-ckms` during initramfs creation.
- `/etc/shells` is regenerated and verified in the target.
- `halcyon-setup` 0.1.0-r16.
- `crush` is not installed in the image.
- The online repositories were updated with the kernel, devel, repository
  packages, and image packages before this release.

## 0.1.13 (online repos, CKMS target modules)

```
/home/jmalcolm/Projects/halcyon-installer/halcyon-linux-x86_64-LIVE-20261111-sde.iso
```

- Size: 2094979072 bytes (2.0 GiB)
- SHA-256: 29967911ef0ebf549dcffd3cca8e317787c91cae0b59a64ebe6f58906688b403
- Volume ID: HALCYON_LIVE
- Release tag: 0.1.13
- GitHub release asset headroom: 52,504,576 bytes under the 2 GiB limit.

- The live session and installed target use the online
  `halcyon-core`/`halcyon-extra` repositories from
  `live-overlay/etc/apk/repositories.d`. The installer writes the same files
  explicitly into the target, so the configuration survives reboot.
- x86_64 uses `linux-halcyon` 7.3.1-r1. `linux-halcyon-devel` is installed on
  the target from the online repo so CKMS can build modules.
- The live image includes the precompiled bcachefs/Broadcom modules for the
  live session. The installer removes them, installs `bcachefs-ckms` and
  `broadcom-wl-ckms`, resets CKMS state, and builds both modules during the
  target's initramfs creation.
- `/etc/shells` is regenerated and verified in the target.
- `halcyon-setup` 0.1.0-r15.
- `crush` is not installed in the SDE image.
- The online repositories were updated with the kernel, devel, ladybird, and
  image packages before this release.

## 0.1.12 (r19)

```
/home/jmalcolm/Projects/halcyon/halcyon-linux-x86_64-LIVE-20261111-sde-r19.iso
```

- Size: 2116790272 bytes (2.0 GiB)
- SHA-256: 43e038dcbbe018e3ef49c6444593a40b419c7e572f53b720ccbbc480b31addac
- Volume ID: HALCYON_LIVE
- Release tag: 0.1.12

## Kernel and hardware support

- `linux-halcyon` 7.3.1-r1 is the x86_64 kernel (CachyOS patches, Apple T2
  drivers).
- `linux-halcyon-bcachefs-bin` 1.39.7.7.3.1-r0.
- `broadcom-wl` 6.30.223.271-r2 with runtime Wi-Fi driver selection.
- `linux-halcyon-broadcom-wl-bin` 6.30.223.271.7.3.1-r0.
- `firmware-apple` 20221231-r0 (includes the BCM4377b T2 firmware).
- `t2fanrd` 0.1.0 and `tiny-dfr` 0.3.8 are installed and enabled by default.
- No ZFS packages.
- No static `brcmfmac` blacklist. `/usr/lib/halcyon/wifi-select` detects T2 via
  PCI `106b:1801` with a DMI fallback, and the initramfs `000-halcyon-wifi`
  writes the selection before udev. The `halcyon-wifi` dinit service applies it
  after the real root is mounted.

## Setup wizard

- `halcyon-setup` 0.1.0-r14.
- Options page offers `t2fanrd` and `tiny-dfr` checkboxes, both default on.
- The finished page has an **Eject and restart** button that ejects optical
  media and reboots into the installed system.

## Verified

- The ISO boots through limine on a BIOS/QEMU virtual machine.
- Live boot completes without dinit service errors (the `halcyon-wifi` and
  `zram` services are valid `scripted` services).
- SDDM starts and presents the session selector with the SDE session.
- Rootfs contains `linux-halcyon`, both out-of-tree module packages,
  `firmware-apple`, `t2fanrd`, `tiny-dfr`, `halcyon-setup`.
- `/usr/lib/halcyon/wifi-select`,
  `/usr/share/initramfs-tools/scripts/init-top/000-halcyon-wifi`,
  `/usr/lib/dinit.d/halcyon-wifi` and its `boot.d` link are present.
- The initrd contains `wl.ko`, `brcmfmac.ko`, `brcmutil.ko`,
  `000-halcyon-wifi` and `wifi-select`.
- The SDE `.md` manuals are decompressed in the image so Help can read them.
- NVIDIA GPU firmware is kept out of the initrd (it stays in the rootfs), which
  keeps the ISO under GitHub's 2 GiB release asset limit.

## Not exercised in this build

- Automated SDDM login: the greeter prompts for the live user password, so the
  desktop was not entered during the headless boot test (fixed in 0.1.16).
- Real T2 hardware. Wi-Fi selection was unit-tested with a fake sysfs tree:
  T2 blacklists `wl` and loads `brcmfmac`; non-T2 blacklists `brcmfmac` and
  loads `wl`.
