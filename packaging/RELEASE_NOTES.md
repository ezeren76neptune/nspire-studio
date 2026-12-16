**Nspire Studio 1.1.1**: make notes for your TI-Nspire CX / CX II on your computer and send them over USB.

### Fixed
- Fill-in equations with *>0* ticked no longer show a negative answer when there is no positive one. For example, `x+2=0` now says "No solution". Thanks to the Reddit user who reported it.

Send your documents to the calculator again after updating to get the fix.

## Also new since 1.0.0

### New
- **Fill-in equations**: an equation with a box for each variable. Fill in every box but one and the calculator solves for the empty one.
- **List inputs**: type numbers with commas and use them as a list, like `mean(z)` or `sum(z^2)`.
- **Menu key** on the calculator jumps to any tab or heading.
- **Graphs** can pick their y-range automatically.
- More LaTeX commands work in equations, such as `\color`.

### Changed
- Outputs and graphs update when you pause typing, so typing on the calculator doesn't lag.
- The document's angle mode is always set, so radian documents no longer pick up the calculator's degree default.

### Downloads
| System | File |
|---|---|
| Fedora 44+ | `nspire-studio-*.x86_64.rpm`: `sudo dnf install ./nspire-studio-*.rpm` |
| Debian 13+ / Ubuntu 25.04+ | `nspire-studio_*_amd64.deb`: `sudo apt install ./nspire-studio_*.deb` |
| Windows 10/11 | `NspireStudio-*-Setup.exe` (installer) or `NspireStudio-*-Windows-portable.zip` |

**Windows:** the calculator needs the WinUSB driver (one-time, using Zadig). See [Windows USB driver](https://github.com/ezeren76neptune/nspire-studio#windows-usb-driver) in the README.
