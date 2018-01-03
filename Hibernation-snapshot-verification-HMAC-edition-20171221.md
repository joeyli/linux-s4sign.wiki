New patches are pushed to [s4sign-hmac-v3-v4.15-rc4](https://github.com/joeyli/linux-s4sign/tree/s4sign-hmac-v3-v4.15-rc4).

Next steps:

- Using encrypted key in hibernation signature verification.
  - [PM / hibernate: proof of concept for using encrypted key as the signing key](https://github.com/joeyli/linux-s4sign/commit/c2ec5082c211d957b977141d2e862e9dc06d5067)

- EFI secret key adapts to keyring as a trusted key or master key.
  - [A MOK and EFI SB root key protected EFI storage for KMK](https://github.com/joeyli/linux-s4sign/wiki/A-MOK-and-EFI-SB-root-key-protected-EFI-storage-for-KMK)

- Protect master key in keyring.