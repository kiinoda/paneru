# Paneru setup

This setup uses Paneru (a scrolling tiling window manager) in place of yabai and skhd. Karabiner (configured with goku) sends the keys to Paneru.

## Files

| Item | Location |
|---|---|
| Paneru configuration (Lua) | `~/.dotfiles/.paneru.lua`. The file `~/.paneru.lua` is a symbolic link to it. |
| Karabiner rules (the only source) | `~/.dotfiles/code/opt/goku/karabiner.edn`. The file `~/.config/karabiner.edn` is a link to it. Run `goku` after each change. |
| Paneru script state | `~/.local/state/paneru/script-state.json`. It keeps the last desktop for the Fn tap and the time of the last focus tap. |
| Paneru log | `/tmp/com.github.karinushka.paneru_$(id -u).err.log` |
| Old yabai Karabiner rules | The goku branch `archive/yabai` (on GitHub) |

## Keys

These keys are for the built-in keyboard with the Colemak layout.

- **Fn tap:** go to desktop 1. On desktop 1, go back to the last desktop.
- **Fn hold (300 ms):** start Wispr Flow.
- **Left Ctrl tap:** go to desktop 2.
- **Left Option tap:** go to desktop 3. This tap does not work in Drafts, Alacritty, or the remote desktop client.
- **Left Ctrl hold (Paneru layer):**
  - 1–5: go to that desktop.
  - `[` `]`: move the window left or right.
  - `-` `=`: make the window narrower or wider.
  - `,` `.`: go to the previous or next desktop.
  - F: change the window between floating and tiled.
  - Space: make the window full width.
- **Left Ctrl + Shift hold:** 1–5 move the window to that desktop.
- **Shift tap:** move the focus left (left Shift) or right (right Shift).
- **Esc hold:**
  - 1, 2, 3: select Colemak, QWERTY, or no layout.
  - Caps Lock: set Caps Lock on or off.
  - F1–F12: send the standard function keys.
- **Function keys (no Esc):** send the system keys of the older Apple layout (brightness, Mission Control, Launchpad, keyboard light, media, volume). The macOS setting "Use F1, F2, etc. keys as standard function keys" must stay on. Karabiner changes only the physical keys.
- **Desktops 4 and 5:** all windows float. The script in `.paneru.lua` does this.

## Patched Paneru binary

Homebrew installed Paneru from the main branch (`brew install --HEAD paneru`, commit `f10cae2`). A local build with three patches replaces the Homebrew binary.

The source is in `~/code/epic/paneru`. It has two remotes:

- `origin`: the upstream repository, `karinushka/paneru`.
- `fork`: the fork, `kiinoda/paneru`. All four branches are on the fork.

Each patch is on its own branch from `f10cae2`. The branch `local/combined` has all three patches. The installed binary comes from this branch. There are no upstream pull requests.

| Branch | Change |
|---|---|
| `fix/front-switch-during-focus-verify` | Paneru makes sure that a keyboard focus change is complete within 300 ms. If a different application comes to the front during this time, Paneru ignores it and focuses the requested window again, one time. Chromium applications (Chrome, Vivaldi, Signal) caused the problem: they come back to the front about 30 ms after they lose focus. The fix is for all applications. It decreases the focus bounces but does not stop all of them. The private API that Paneru uses to focus a window can also be a cause. `.paneru.lua` has a second correction. |
| `feat/send-cmd-call` | Adds `paneru.command(name, fn)` in Lua and `paneru send-cmd call <name>`. With these, a Karabiner `shell_command` can run script code. The Fn, Left Ctrl, and Left Option taps use this. |
| `fix/empty-desktop-jump` | When you went to an empty desktop, macOS made Finder the active application. Paneru then focused a Finder window on a different desktop and moved you to that desktop. Now Paneru ignores an application that comes to the front with a window that is not on the screen. |

### Install the patched binary again

CAUTION: The command `brew upgrade paneru` replaces the patched binary without a message. After each upgrade, do these steps.

1. Go to the source directory:

   ```sh
   cd ~/code/epic/paneru
   ```

2. Select the branch with the three patches. If you want the new upstream code, rebase the branch on it first.

   ```sh
   git checkout local/combined
   ```

3. Build the binary:

   ```sh
   cargo build --release
   ```

4. Copy the binary over the Homebrew binary and sign it:

   ```sh
   B=$(brew --prefix paneru)/bin/paneru
   chmod u+w "$B" && cp target/release/paneru "$B" && codesign --force -s - -i paneru "$B"
   ```

5. Start Paneru again:

   ```sh
   launchctl kickstart -k gui/$(id -u)/com.github.karinushka.paneru
   ```

6. Open System Settings > Privacy & Security > Accessibility.
7. Remove `paneru` from the list.
8. Click **+** and add the binary again.

NOTE: Each new build needs steps 6 to 8. macOS does not keep the permission when the binary changes.

## macOS settings and services

- **Desktop & Dock:** "When switching to an application, switch to a Space with open windows for the application" is off.
- **Accessibility > Motion:** "Reduce motion" is on.
- **Globe (Fn) key:** "Do Nothing" (`AppleFnUsageType = 0`).
- **Services:** skhd and JankyBorders are stopped. yabai is not installed as a service. Paneru starts from its launch agent, `~/Library/LaunchAgents/com.github.karinushka.paneru.plist`.

## Open items

- Upstream: send the three patches as pull requests.
- Upstream: `SCRIPTING.md` shows the event `space_current_changed`, but this build does not have it.
