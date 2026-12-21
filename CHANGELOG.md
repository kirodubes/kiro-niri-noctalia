# Changelog

## 2026.12.21

### What Changed
- **Super+Ctrl+Space opens the Variety wallpaper selector**, the same key as on ohmychadwm, every X11 TWM
  and the full desktops (Erik: "should be on all wayland"). Alt+W no longer opens it: Super+Ctrl+Space is the
  only selector key now. Ctrl+Alt+W (fastfetch-tweak-tool) is unchanged.
- Mod+Shift+W stays: Noctalia's own wallpaper panel. `niri validate` passes.

### Files Modified
- `etc/skel/.config/kiro-niri-noctalia/cfg/keybinds.kdl`
- `etc/skel/.config/kiro-niri-noctalia/keybindings.txt`

## 2026.12.20

### What Changed
- **Super+Ctrl+Shift+G opens the Gaming Tweak Tool.** The key runs `gaming-tweak-tool`; when the paid Premium is installed the same command opens Premium. It sits next to Super+Ctrl+S (kiro-keybindings) and is listed in the keybindings cheatsheet.

### Technical Details
- Added in the same syntax as the existing `kiro-keybindings` (Super+Ctrl+S) binding, directly after it; no existing Super+Ctrl+Shift+G binding was present. Cheatsheet line: `super + ctrl + shift + g  gaming-tweak-tool (Steam, GameMode, game tweaks)`.

### Files Modified
- `etc/skel/.config/kiro-niri-noctalia/cfg/keybinds.kdl`, `etc/skel/.config/kiro-niri-noctalia/keybindings.txt`

## 2026.12.08

### What Changed
- **Config folder created at login** when it is missing (a desktop installed after the user was made never got it from skel), through kiro-seed-config from kiro-system-files.
- Workspace keys work on Belgian AZERTY; Super+Shift+R reloads the config.
- Alacritty gets the noctalia colours and see-through at login.

### Technical Details
- Promoted from the testing twin kiro-niri-noctalia-nemesis (7142867): its tested files copied in, not merged, so the twin's docs and package name stay there.
- Tested on the twin on picard and riker (logins as new and existing users, break test, ATT install test 2026-12-08).

### Files Modified
- `etc/skel/.config/kiro-niri-noctalia/cfg/keybinds.kdl`
- `etc/skel/.config/kiro-niri-noctalia/keybindings.txt`
- `usr/bin/kiro-niri-noctalia-session`

## 2026.12.02

### What Changed
- **noctalia keeps the notifications at login; mako can no longer take them.** mako comes along through
  kiro-wayland-dotfiles and D-Bus starts it when an app sends a notification before noctalia is up. mako then held
  `org.freedesktop.Notifications` for the whole session: toasts in mako's style and an empty notification centre
  (riker, 2026-12-01: 5 of 9 fresh DMS logins, through kiro-news). A `mako.service` drop-in now refuses mako while
  this edition runs, like the Impasto and Caelestia editions. Other editions on the same machine keep mako.

### Technical Details
- `usr/lib/systemd/user/mako.service.d/kiro-niri-noctalia.conf`: `ExecCondition` refuses mako when the user manager's
  `NIRI_CONFIG` (set by the session script) points into `~/.config/kiro-niri-noctalia/` and `niri` runs (`pgrep -x`).
  `$(printenv NIRI_CONFIG)` instead of `$NIRI_CONFIG`, so systemd's own `$` expansion in Exec lines plays no part.
- Tested on riker (Hyprland DMS SSD, 2026-12-02) with fresh users per session: inside each session the condition of
  the own edition refuses mako (exit 1) and the other edition's allows it (exit 0); `systemctl --user start
  mako.service` leaves mako stopped and `qs` keeps the name.

### Files Modified
- `usr/lib/systemd/user/mako.service.d/kiro-niri-noctalia.conf` (new)

## 2026.11.24

### What Changed
- Super+Shift+Q now closes the focused window too, like Super+Q. Every other Kiro edition (ohmychadwm, the Hyprland
  editions, sway, river, wayfire, labwc, mango) binds both; the niri editions only had Super+Q (found on riker).

### Technical Details
- `cfg/keybinds.kdl`: `Mod+Shift+Q { close-window; }` right below `Mod+Q`; the chord was free. `keybindings.txt`
  mirrors it. `niri validate` passes and the duplicate-chord scan is clean.
- Reaches new installs only (`/etc/skel`); existing installs get it with `skell`.

### Files Modified
- `etc/skel/.config/kiro-niri-noctalia/cfg/keybinds.kdl`
- `etc/skel/.config/kiro-niri-noctalia/keybindings.txt`

## 2026.11.03

### What Changed
- Ctrl+Alt+H runs `kiro-premium-hint niri` (kiro-wayland-dotfiles) instead of an inline `sh -c` with an English
  notify-send. The notification about the premium app is now translated in 13 languages.

### Technical Details
- Same behaviour: the premium app opens when it is installed; otherwise the notification shows with its
  "Get KiroTux" button. The text and logic live once in kiro-wayland-dotfiles, which this edition depends on.

### Files Modified
- etc/skel/.config/kiro-niri-noctalia/cfg/keybinds.kdl

## 2026.10.24

### What Changed
- **New keybindings from ohmychadwm, where the key was free:** Super+Shift+B browser, Super+Shift+M Spotify, Super+Ctrl+Shift+A AI agent (`claude` in Alacritty), Super+Ctrl+A volume control and Alt+volume keys for 1% steps (`wpctl`; noctalia watches wireplumber, so its OSD shows). Super+K, Super+Ctrl+L and Super+Shift+F are niri's own window/column keys, Super+Shift+N is the noctalia notification center and the mic-mute key is noctalia's own; they stay as they are. New installs only (skel). Existing users: copy the new lines from `/etc/skel/.config/kiro-niri-noctalia/cfg/keybinds.kdl` into `~/.config/kiro-niri-noctalia/cfg/keybinds.kdl`; niri reloads the config by itself.

### Technical Details
- Each new bind sits next to its sibling (Mod+Shift+B after Mod+B, Mod+Ctrl+A after Mod+V, the Alt+volume pair after XF86AudioLowerVolume) and uses the edition's existing tools; no existing bind changed. niri `spawn` is argv, so the AI agent is `spawn "alacritty" "-e" "claude"`.
- `keybindings.txt` updated in the same commit; `niri validate` passes (it also rejects duplicate chords).

### Files Modified
- `etc/skel/.config/kiro-niri-noctalia/cfg/keybinds.kdl`
- `etc/skel/.config/kiro-niri-noctalia/keybindings.txt`
- `CHANGELOG.md`

## 2026.10.23

### What Changed
- **Keyboard layout switch moves to both Ctrl keys; Alt+Shift+N/P/T/F change the wallpaper.** With two layouts, Alt+Shift switched the layout the moment both keys were down, so Alt+Shift+N switched the layout and changed the wallpaper too. The layout switch is now left Ctrl + right Ctrl, the same on every KiroTux edition (kiro-wayfire, kiro-hyprland-dms and kiro-niri-dms got it first). Alt+Shift+N/P/T/F run the same Variety commands as Alt+N/P/T/F, so the keys match the editions where Alt+Shift+N recolours. New installs only. Existing users: change `grp:alt_shift_toggle` to `grp:ctrls_toggle` in `~/.config/kiro-niri-noctalia/cfg/input.kdl` and copy the four `Alt+Shift+` binds from `/etc/skel`.

### Technical Details
- `options "grp:ctrls_toggle,compose:caps"` in `cfg/input.kdl`; four `Alt+Shift+` Variety binds after the Variety block; keybindings.txt lists them and Ctrl+Ctrl. Config checked (Lua syntax / `niri validate`), duplicate-chord scan clean for the new keys. KiroTux Premium's Keyboard page reads the switch keys from the edition, so it shows Ctrl+Ctrl here without a change.

### Files Modified
- `etc/skel/.config/kiro-niri-noctalia/cfg/input.kdl`, `etc/skel/.config/kiro-niri-noctalia/cfg/keybinds.kdl`, `etc/skel/.config/kiro-niri-noctalia/keybindings.txt`

## 2026.10.17

### What Changed
- **Variety wallpaper keys work.** Alt + N did nothing: this edition never got the Variety block that kiro-niri-dms
  has. Alt + N / Right (next), P / Left (previous), T (trash), F (favorite), Up (pause), Down (resume) and W (selector)
  now drive Variety, which hands each wallpaper to noctalia.
- **Super + Shift + C opens the clipboard history, Super + Shift + N the notification center**, as on
  kiro-niri-dms.
- **X11 apps start again on an installed system.** VLC opened no window: the config pinned `DISPLAY=:0`, but
  SDDM's greeter Xorg keeps `:0`, so every X11 app launched from noctalia or a terminal failed to connect. niri
  now runs XWayland itself on a free display.

### Technical Details
- `cfg/autostart.kdl`: dropped `spawn-sh-at-startup "xwayland-satellite :0"`; `cfg/misc.kdl`: dropped
  `DISPLAY ":0"` from `environment {}`. niri 25.08+ starts xwayland-satellite on demand and exports `DISPLAY`
  (it took `:1` on the test box, where the autostarted `:0` copy could not bind). The `xwayland-satellite` depend stays,
  since niri needs the binary. On the test box VLC 3's Qt interface (X11-only) failed with `xcb_connection_has_error` on
  `:0` and played the file fine with `DISPLAY=:1`. Confirmed by Erik on real metal: VLC launches after
  upgrade + skell + re-login.
- `cfg/keybinds.kdl`: the nine `spawn "variety" ...` binds copied from kiro-niri-dms, after the hardware keys. No chord
  collisions; `niri validate` passes. kiro-variety-config's `set_wallpaper_kiro` already calls
  `noctalia msg wallpaper-set` when noctalia runs. Tested in QEMU on the installed system (`variety --next` self-starts Variety and rotates) and by Erik on the live ISO (Alt + N).
- `keybindings.txt`: new section 6b, same as kiro-niri-dms.
- `cfg/keybinds.kdl`: `Mod+Shift+C` → `noctalia msg panel-toggle clipboard`, `Mod+Shift+N` →
  `noctalia msg panel-toggle control-center notifications` (noctalia v5 has no separate notifications panel; the
  control center opens on its Notifications tab). Checked on real metal with screenshots; both added to section 1
  of `keybindings.txt`.

### Files Modified
- `etc/skel/.config/kiro-niri-noctalia/cfg/keybinds.kdl`
- `etc/skel/.config/kiro-niri-noctalia/keybindings.txt`
- `etc/skel/.config/kiro-niri-noctalia/cfg/autostart.kdl`
- `etc/skel/.config/kiro-niri-noctalia/cfg/misc.kdl`
- `CHANGELOG.md`

## 2026.10.16

### What Changed
- **The installer's buttons are reachable in a small VM window.** In a virtual machine Calamares floated at a fixed
  1024x900, so on a screen less than ~934 px high (QEMU 1280x800) its Back/Next buttons sat off-screen. It now opens
  85% of the screen high (651 px on 800).
- **Your installer keyboard layout is used on first login.** The layout you pick in the installer now replaces the
  shipped `us,be` in your niri config, as on kiro-niri-dms. A layout you set yourself is never overwritten.
- **Qt apps start in the dark Kvantum theme** (KvGnomeDark) unless you picked another installed Kvantum theme.
- **Super + E and Super + F2 open Sublime Text** (was VS Code, which isn't on the ISO), matching the other KiroTux
  editions.
- **The keybindings reference names this edition.** The header of `keybindings.txt` said `niri` with the old
  `~/.config/niri` source path and a June date; it now reads "Kiro Niri (Noctalia)" with the real source file.

### Technical Details
- `cfg/calamares-vm.rule`: `default-window-height { fixed 900; }` → `{ proportion 0.85; }`; width stays `fixed 1024`.
  0.85 of a 1080-px output is ~918 px, still inside the stale 952-px X screen the rule was written for. Tested live
  in QEMU (1280x800): Calamares opens 1024x651 at y=92, fully on screen. `niri validate` passes with the rule on.
  Comment in `cfg/autostart.kdl` updated. Only the live ISO uses this file.
- `cfg/autostart.kdl`: `spawn-at-startup "kiro-kvantum-default"` (from kiro-wayland-dotfiles) and
  `spawn-sh-at-startup "~/.config/kiro-niri-noctalia/scripts/keyboard-from-installer.sh"`, both copied from
  kiro-niri-dms.
- `scripts/keyboard-from-installer.sh` (new, 0755): kiro-niri-dms's script with this edition's folder. It reads
  `XKBLAYOUT`/`XKBVARIANT` from `/etc/vconsole.conf` and replaces only the untouched shipped `layout "us,be"` line; no
  stamp, so it survives `skell` (the kiro-niri-dms a613702 fix). Tested with a fake vconsole: Belgian → `layout "be"`,
  a user-edited line stays, the live ISO (no XKBLAYOUT) changes nothing.
- `cfg/keybinds.kdl`: Mod+E and Mod+F2 spawn `subl`. `niri validate` passes.
- `keybindings.txt` header: title, `Source:` path → `etc/skel/.config/kiro-niri-noctalia/cfg/keybinds.kdl`, the stale
  `Generated:` line dropped (same shape as kiro-niri-dms). The bindings below it are unchanged.
- Only `/etc/skel` changes: existing users keep their own config.

### Files Modified
- `etc/skel/.config/kiro-niri-noctalia/cfg/calamares-vm.rule`
- `etc/skel/.config/kiro-niri-noctalia/cfg/autostart.kdl`
- `etc/skel/.config/kiro-niri-noctalia/cfg/keybinds.kdl`
- `etc/skel/.config/kiro-niri-noctalia/scripts/keyboard-from-installer.sh` (new)
- `etc/skel/.config/kiro-niri-noctalia/keybindings.txt`
- `CHANGELOG.md`

## 2026.10.14

### What Changed
- Moved the edition to noctalia v5. noctalia-shell v4 (Quickshell) broke on Qt 6.12: noctalia-qs was built against Qt 6.11, so every themed widget got an undefined colour and the bar rendered as empty pills. v4 is unmaintained upstream and [cachyos] now ships v5 under the noctalia-shell name without shell.qml. Native noctalia v5.2.1 from Arch [extra] was live-tested on a real-metal test box and works.
- `Ctrl+Alt+H` opens Kirotux Niri Premium, as on kiro-niri-dms and kiro-hyprland-noctalia. Without the app it shows a notification with a link to get it.
- `config.kdl` loads Kirotux Niri Premium's `kirotux-appearance.kdl` as its last line, as on kiro-niri-dms. The app's look changes now apply straight away; before, it first asked to add the line to your config.
- **The installer tiles again on real hardware.** Calamares now floats (1024x900) only when the live ISO runs in a virtual machine, where the floating window is still needed to keep the Next button clickable. On real metal it opens as a normal tiled window.

### Technical Details
- All 20 noctalia key bindings in `cfg/keybinds.kdl` now call `noctalia msg` (panel-toggle launcher/control-center/wallpaper, settings-toggle, session lock, volume-up/-down/-mute, mic-mute, media next/previous/toggle, brightness-up/-down).
- `cfg/autostart.kdl` starts `noctalia`. The existing `debug { honor-xdg-activation-with-invalid-serial }` and the `^noctalia-wallpaper` backdrop layer-rule already match v5. `niri validate` passes. Recipe depends on `noctalia`.
- Premium bind: same `spawn-sh` line as kiro-niri-dms (`command -v kirotux-niri-premium` → run it, else `notify-send` with a Get KiroTux action). Added to `keybindings.txt` too. `niri validate` passes.
- Premium include: `include optional=true "kirotux-appearance.kdl"` with niri-dms's comment block, kept LAST so the app's values override the edition's. `optional=true` (niri 26.04+) makes a missing file fine. Matches `knp_niri.INCLUDE_LINE` exactly, so `include_present()` sees it.
- The Calamares `window-rule` moved from `cfg/rules.kdl` to the new `cfg/calamares-vm.rule` (no `.kdl`, so niri never reads it on its own). `rules.kdl` now has `include optional=true "calamares-vm.kdl"`. The live-ISO autostart line runs `systemd-detect-virt -q` and, in a VM, copies the rule to `cfg/calamares-vm.kdl`, then waits `sleep 1` while niri hot-reloads the new include before it starts `calamares_polkit`. Tested live on a real-metal box: niri accepts the include while the file is missing, picks the file up when it appears at runtime (next Calamares opens floating 1024x900), and with no VM the installer tiles. The line stays a single line inside the "Live ISO only" comment block, so kiro_final's `sed '/Live ISO only/,/calamares_polkit/d'` still strips it on install. `niri validate` passes with and without the file.

### Files Modified
- etc/skel/.config/kiro-niri-noctalia/cfg/keybinds.kdl, cfg/autostart.kdl, cfg/layout.kdl, config.kdl, keybindings.txt
- usr/share/wayland-sessions/kiro-niri-noctalia.desktop
- README.md, CLAUDE.md
- etc/skel/.config/kiro-niri-noctalia/cfg/rules.kdl, cfg/autostart.kdl, cfg/calamares-vm.rule (new)

## 2026.10.10

### What Changed
- Source repo moved from `~/KIROTUX/kiro-niri-noctalia` to `~/KIRO/kiro-niri-noctalia` and its recipe to `~/KIRO-PKG-BUILD-APPS/kiro-niri-noctalia`: ATT installs it from nemesis_repo, so it is a Kiro package, not KiroTux-only. Paths and links in the docs follow. The package itself is unchanged.
- **The installer's Next button can be clicked again:** Calamares now opens as a floating 1024x900 window. In a QEMU VM the Next button ignored mouse clicks; floating the window fixed it.

### Technical Details
- Calamares runs on XWayland (`QT_QPA_PLATFORM=xcb` from `calamares_polkit`). xwayland-satellite kept the X
  screen at 1698x952 after the VM display grew to 1920x1080, so the bottom of the 1020 px tall tiled window,
  where the buttons are, sat outside the X screen and received no clicks. New `window-rule` on
  `app-id="^calamares$"`: `open-floating true` + fixed `default-column-width`/`default-window-height`.
  Checked with `niri validate` on niri 26.04.

### Files Modified
- `CLAUDE.md`, `CHANGELOG.md`
- `etc/skel/.config/kiro-niri-noctalia/cfg/rules.kdl`

## 2026.10.05

### What Changed
- **`QT_STYLE_OVERRIDE "kvantum"` moved into the `environment { }` block** of `cfg/misc.kdl`. The Wayland ISOs keep only
  `EDITOR` in `/etc/environment` from now on (`GTK_THEME` and `BROWSER` there caused transparent GTK 4 windows and a
  browser default that couldn't be changed); the Qt variables belong to the session.

### Technical Details
- Same `KEY "value"` form as the existing lines; not validated with `niri validate` (no niri install at hand).

### Files Modified
- `etc/skel/.config/kiro-niri-noctalia/cfg/misc.kdl`

## 2026.09.27

### What Changed
- Reworded the `keybindings.txt` header: dropped "DO NOT EDIT BY HAND" and the generator name, added a line telling users it lists the default bindings and they can edit it to match their own. A user changed a binding, expected the file to update itself, and went looking for a generator that isn't part of Kiro.

### Technical Details
- `Generated:` now carries only the date, so the kiro-keybindings HTML/PDF footer (which prints everything after `Generated:`) shows a clean date. The new line is a `#` comment, which both kiro-keybindings parsers skip. Bindings unchanged.

### Files Modified
- `etc/skel/.config/kiro-niri-noctalia/keybindings.txt`

## 2026.07.09

### Docs: fix stale config path, ship-list, and dropped-conflict claim

**What Changed**
- **CLAUDE.md config path** updated `etc/skel/.config/niri/` → `kiro-niri-noctalia/` (the folder
  was namespaced on 2026.07.04).
- **CLAUDE.md "Sibling edition"** rewritten: it claimed a reciprocal
  `conflicts=('kiro-ohmyniri')` and that the two editions "can never coexist" — but the conflict
  was **dropped** (2026.07.03) and both are co-installable via namespaced folders + `NIRI_CONFIG`.
- **README "What it ships"** dropped `etc/skel/.config/noctalia/plugins.json` (moved to
  `kiro-noctalia`) and `etc/dconf/` (moved to `kiro-wayland-dotfiles`) — neither is in this
  package; noted they come from those dependencies.

**Files Modified**
- `README.md`, `CLAUDE.md`

## 2026.07.07

### Keyboard: US default + normalized Alt+Shift toggle

**What Changed**
- Flipped the layout order `be,us` → **`us,be`**: US QWERTY is now the default at login, Belgian AZERTY the secondary layout.
- Normalized the layout-switch option from `grp:alts_toggle` (press both Alts) to **`grp:alt_shift_toggle`** (Alt+Shift), matching the rest of the KIROTUX line. Options now `grp:alt_shift_toggle,compose:caps`.

**Technical Details**
- `grp:alt_shift_toggle` matches the CachyOS Calamares reference (`keyboard/Config.cpp` defaults the group switcher to it when a second layout exists). `compose:caps` (Caps = Compose) unchanged. `layout` / `options` in `cfg/input.kdl`.

**Files Modified**
- `etc/skel/.config/kiro-niri-noctalia/cfg/input.kdl`

## 2026.07.04

### Shared noctalia config extracted to `kiro-noctalia`
- Removed the `etc/skel/.config/noctalia/` folder from this package and added
  `kiro-noctalia` to `depends=()`. noctalia reads the fixed path
  `~/.config/noctalia/`, so the identical config shipped here and by
  `kiro-hyprland-noctalia` caused a pacman file conflict on
  `/etc/skel/.config/noctalia/settings.json` — the editions could not
  co-install. The shared config now has a single owner, `kiro-noctalia`.
- The niri compositor config (`~/.config/kiro-niri-noctalia/`), session, wrapper,
  hide script/hook are unchanged and still shipped here; only the shared
  `noctalia/` skel folder moved out. The golden copy at
  `/usr/share/kiro/kiro-niri-noctalia/` now contains only this edition's config.
- Files: removed `etc/skel/.config/noctalia/*`;
  `../KIROTUX-PKG-BUILD/kiro-niri-noctalia/PKGBUILD` (depends + comment).

### What Changed
- **Full namespace rename `kiro-niri` → `kiro-niri-noctalia`.** Establishes the `kiro-niri-<shell>`
  family convention (sibling `kiro-niri-mds`, niri + DankMaterialShell). The config folder, session,
  wrapper, hide script and hook all move to the `kiro-niri-noctalia` namespace so this edition and
  its niri siblings share no file paths and are co-installable. The SDDM session display name also
  becomes **"Kiro Niri Noctalia"** (was "Kiro Niri"), matching the siblings "Kiro OhMyNiri" / "Kiro
  Niri MDS".
- The package is now `kiro-niri-noctalia` (`replaces=('kiro-niri')` migrates old installs). This
  **GitHub repo keeps its `kiro-niri` name** — only the package + shipped paths were renamed.

### Technical Details
- `etc/skel/.config/kiro-niri/` → `etc/skel/.config/kiro-niri-noctalia/` (relative `./cfg/*.kdl`
  includes come along untouched).
- `usr/bin/kiro-niri-session` → `kiro-niri-noctalia-session` (`NIRI_CONFIG` →
  `~/.config/kiro-niri-noctalia/config.kdl`).
- `usr/bin/kiro-niri-hide-upstream-session` → `kiro-niri-noctalia-hide-upstream-session`;
  hook renamed to match, its `Exec` updated.
- `usr/share/wayland-sessions/kiro-niri.desktop` → `kiro-niri-noctalia.desktop` (`Exec` updated;
  `Name=` changed "Kiro Niri" → "Kiro Niri Noctalia").

### Files Modified
- `etc/skel/.config/kiro-niri/` → `etc/skel/.config/kiro-niri-noctalia/` (renamed)
- `usr/bin/kiro-niri-noctalia-session`, `usr/bin/kiro-niri-noctalia-hide-upstream-session` (renamed)
- `usr/share/wayland-sessions/kiro-niri-noctalia.desktop` (renamed)
- `usr/share/libalpm/hooks/kiro-niri-noctalia-hide-upstream-session.hook` (renamed)
- `README.md`, `CLAUDE.md`

## 2026.07.03

### What Changed
- **Own session entry + own config folder (`~/.config/kiro-niri/`).** kiro-niri and kiro-ohmyniri
  both boot the upstream `niri.desktop` and shared `~/.config/niri/`, so switching editions
  inherited the other's stale config — found live on picard, where a "Kiro Niri" login was running
  ohmyniri's swaybg/variety stack instead of noctalia. Now this edition ships **`kiro-niri.desktop`**
  ("Kiro Niri") → a **`kiro-niri-session`** wrapper that points niri at `~/.config/kiro-niri/config.kdl`
  via **`NIRI_CONFIG`**, and the whole niri config tree moved from `etc/skel/.config/niri/` to
  `etc/skel/.config/kiro-niri/` (relative `./cfg/*.kdl` includes come along untouched). The upstream
  plain "Niri" greeter entry is hidden with a `NoDisplay=true` pacman hook (same pattern as kiro-mango)
  so it can't be picked by mistake (it would read the now-unused `~/.config/niri/`).
- **Dropped `conflicts=('kiro-ohmyniri')` — the two editions can now be co-installed.** The conflict
  only existed because both shipped `etc/skel/.config/niri/`; with per-edition folders/entries/wrappers
  they share no files. Both "Kiro Niri" and "Kiro OhMyNiri" can now sit in the greeter, switchable
  per-login. The remove-hook un-hide of upstream "Niri" is guarded to only fire when the sibling
  edition is gone (else removing one would un-hide it while the other still needs it hidden).

### Technical Details
- `kiro-niri-session`: sets `NIRI_CONFIG` (both `export` and `systemctl --user set-environment`), then
  `exec niri-session`. niri-session's own `systemctl --user import-environment` propagates it into
  `niri.service`.
- Hide hook + helper (`usr/bin/kiro-niri-hide-upstream-session`, `usr/share/libalpm/hooks/…`): `.install`
  applies on first install (hook doesn't fire when niri is already present), hook re-applies after niri
  upgrades, `post_remove` strips it back out.
- Pairs with `archlinux-logout-gtk4` 26.07-07: `DESKTOP_SESSION=kiro-niri` now distinguishes the edition
  directly, so its logout uses `niri msg action quit -s` (clean systemd session exit) with no runtime probe.

### Files Modified
- `etc/skel/.config/niri/` → `etc/skel/.config/kiro-niri/` (moved)
- [etc/skel/.config/kiro-niri/config.kdl](etc/skel/.config/kiro-niri/config.kdl) (header path)
- [usr/bin/kiro-niri-session](usr/bin/kiro-niri-session) (new)
- [usr/share/wayland-sessions/kiro-niri.desktop](usr/share/wayland-sessions/kiro-niri.desktop) (new)
- [usr/bin/kiro-niri-hide-upstream-session](usr/bin/kiro-niri-hide-upstream-session) (new)
- [usr/share/libalpm/hooks/kiro-niri-hide-upstream-session.hook](usr/share/libalpm/hooks/kiro-niri-hide-upstream-session.hook) (new)
- [../KIROTUX-PKG-BUILD/kiro-niri/kiro-niri.install](../KIROTUX-PKG-BUILD/kiro-niri/kiro-niri.install)
- [../KIROTUX-PKG-BUILD/kiro-niri/PKGBUILD](../KIROTUX-PKG-BUILD/kiro-niri/PKGBUILD) (pkgrel 07 → 09)

## 2026.07.02

### What Changed
- **Became a partial consumer of `kiro-wayland-dotfiles`, for dconf only.** Previously shipped its
  own `/etc/dconf/profile/user` + `/etc/dconf/db/local.d/00-kiro.conf`, byte-identical to the
  other 8 editions — a real pacman file-conflict when co-installed with any other Kiro Wayland
  edition. Added `kiro-wayland-dotfiles` to `depends=()`; noctalia still owns everything else
  (mako/hypr/waybar are not part of this edition).

### Files Modified
- `etc/dconf/` (removed, moved to `kiro-wayland-dotfiles`)
- `CLAUDE.md` (theming bullet)

## 2026.07.01

### What Changed
- New sibling edition **`kiro-ohmyniri`** shipped (same niri compositor, kiro-hyprland's shell).
  Declared reciprocal `conflicts=('kiro-ohmyniri')` in this package's PKGBUILD — both editions
  ship the same `/etc/skel/.config/niri/**` paths and niri always reads
  `~/.config/niri/config.kdl`, so they can never usefully coexist.

### Files Modified
- `CLAUDE.md` (sibling-edition note)
- `KIROTUX-PKG-BUILD/kiro-niri/PKGBUILD` (`conflicts`)

## 2026.06.30

### What Changed
- **Initial config package** for the Kiro niri edition — the scrollable-tiling member of the
  KIROTUX Wayland line. niri compositor + noctalia-shell (Quickshell v4) as the desktop shell.
- **Catppuccin Mocha is the default look.** noctalia ships with `predefinedScheme: "Catppuccin"`
  (`useWallpaperColors: false`) plus the generated `colors.json` palette, and niri's focus ring
  is Catppuccin mauve (`#cba6f7`). Captured live from a running niri session, sanitized of
  personal paths.

### Technical Details
- niri config is modular: `etc/skel/.config/niri/config.kdl` `include`s `cfg/*.kdl`
  (`animation`, `autostart`, `keybinds`, `input`, `display`, `layout`, `rules`, `misc`),
  modelled on CachyOS's niri+noctalia settings with Kiro's SUPER-based keybind scheme and app
  defaults layered on (CTRL+ALT launchers, SUPER+F1..F12 app keys, `kiro-keybindings` on
  SUPER+CTRL+S). Keyboard layout `be,us`, Kiro-blue focus ring, Bibata-Modern-Ice cursor.
- Desktop shell is **noctalia-shell**, started by the single autostart line
  `spawn-sh-at-startup "qs -c noctalia-shell"`; launcher / lock / control center / settings /
  wallpaper / volume / brightness / media all routed through `qs -c noctalia-shell ipc call …`.
  niri's media/brightness keys carry `allow-when-locked=true`.
- `noctalia-shell` (+ `noctalia-qs`) are pulled from chaotic-aur / cachyos — no in-house
  packaging needed. GTK base look + cursor delivered via `etc/dconf/`.
- Research and decisions recorded in `Kiro-HQ/Kirotux/study-of-niri.md`.

### Files Modified
- `etc/skel/.config/niri/config.kdl` + `cfg/*.kdl` + `keybindings.txt` + `bg/kiro.jpg`
- `etc/skel/.config/noctalia/plugins.json`, `settings.json` (Catppuccin), `colors.json` (palette)
- `etc/dconf/db/local.d/00-kiro.conf`, `etc/dconf/profile/user`
- `README.md`, `CLAUDE.md`, `up.sh`, `setup.sh`, `.gitignore`
