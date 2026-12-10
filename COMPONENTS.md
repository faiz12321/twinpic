# Bundled components: TwinPic v1.0.1

Release candidate Windows executable SHA-256: `c91c78e65a5b79607106103fa50b6c9d23f69988e236285e985ecbd4b1bab7c1`

| Component | Version | Evidence |
| --- | --- | --- |
| CPython | 3.12.10 | Version resource in `python312.dll` |
| PyInstaller bootloader | 6.22.3 | Build log installed PyInstaller 6.22.3; the executable contains its embedded archive. |
| OpenSSL | 3.0.16 | `libcrypto-3.dll` and `libssl-3.dll` version resources |
| Microsoft VC runtime | 14.42.34438.0 | `VCRUNTIME140.dll` version resource |
| Windows Universal CRT | 10.0.26100.1742 | Version resource in `ucrtbase.dll`. |
| Pillow | 13.0.0 | Build log installed Pillow 13.0.0; its extensions and `PIL._version` are in the executable archive. |
| libjpeg-turbo; libtiff; zlib-ng | 3.2.0; 4.7.2; 2.3.3 | Version strings in Pillow's Windows extension |
| libwebp; Little CMS; libavif | 1.6.0; 2.19.1; 1.4.2 | Pillow 13.0.0 Windows build manifest; corresponding extension modules are bundled |

This inventory is not a complete software bill of materials or a security guarantee. Verify against the binary for each new release.
