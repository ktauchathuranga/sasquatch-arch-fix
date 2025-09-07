# sasquatch-arch-fix

A fix for building the sasquatch package on Arch Linux, addressing signal handler compilation errors.

## Problem

The sasquatch AUR package fails to build on modern Arch Linux systems due to incompatible signal handler function signatures. The error occurs because:

- `sigwinch_handler()` and `sigalrm_handler()` are declared as `void function()`
- Modern GCC expects signal handlers to be `void function(int)` (matching `__sighandler_t`)
- The `-Wincompatible-pointer-types` warning is treated as an error

## Solution

This repository provides a patched PKGBUILD that fixes the signal handler signatures.

## Files

- `PKGBUILD` - Modified PKGBUILD with patch integration
- `fix-signal-handlers.patch` - Patch file that corrects the function signatures
- `README.md` - This documentation

## Usage

1. Clone this repository:
   ```bash
   git clone https://github.com/ktauchathuranga/sasquatch-arch-fix.git
   cd sasquatch-arch-fix
   ```

2. Build and install:
   ```bash
   makepkg -si
   ```

## What the patch does

The patch modifies `squashfs-tools/unsquashfs.c`:
- Changes `void sigwinch_handler()` to `void sigwinch_handler(int sig)`
- Changes `void sigalrm_handler()` to `void sigalrm_handler(int sig)`

This makes the function signatures compatible with the POSIX signal handler requirements.

## Original Error

```
unsquashfs.c:2701:26: error: passing argument 2 of 'signal' from incompatible pointer type [-Wincompatible-pointer-types]
 2701 |         signal(SIGWINCH, sigwinch_handler);
      |                          ^~~~~~~~~~~~~~~~
```

## Contributing

Feel free to submit issues or pull requests if you encounter any problems or have improvements.

## License

This fix maintains the same GPL-2.0-or-later license as the original sasquatch project.
