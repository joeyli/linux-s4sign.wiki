This is the home page for developing hibernation encryption and authentication in Linux kernel:
[LKML mail loop](https://lkml.org/lkml/2018/5/23/218)

TODO:
- Hibernation snapshot encryption:
    - Using AES to encrypt data pages in snapshot image. [WIP]
        - [draft patch for snapshot encryption](https://github.com/joeyli/linux-s4sign/commit/6a9a0113bb221c036ebd0f6321b7191283fe4929)
- Adapt to key retention service: 
  Using the KMK (Kernel Master Key) in keyring to create encrypted key for encryption and authentication.
    - Kernel: Using KMK and Encrypted-key in kernel, put the encrypted key to snapshot header [WIP]
- Support different KMK types:
    - Trusted Key and User Key: Modify systemd and dracut, enroll KMK to kernel before S4 resume.
    - EFI KMK: Using EFI boot variable to keep/reload 64 bytes KMK
        - Rescue mechanism: EFI KMK may lost when firmware update or firmware recovery.
    - The rescue mechanism of EFI Root Key:
        - Using the public key in kernel strusted keyring (e.g. embedded key or MOK) to encrypt the EFI Root Key for user backup.
            - The ["5.1 Encryption and decryption primitives" in PKCS#1](https://tools.ietf.org/html/rfc3447#section-5.1) must be implemented in RSA in kernel.
        - Kernel expose a symmetric key as a session key to encrypt ERK as a envelope.
            - The session key will be exposed by a RO sysfs interface.
            - The session key will be changed every time after user space read the sysfs interface.
        - Export: Using one of kernel trusted public keys to encrypt the ERK envelope to user space.
        - Import: User space uses the session key to AES encrypts ERK as a ERK envelope, then sign by private key with PKCS#7 format.
            - The backup ERK envelope can only be used for rescue mode.

Current Result:

[Hibernation snapshot verification HMAC edition 20171221](https://github.com/joeyli/linux-s4sign/wiki/Hibernation-snapshot-verification-HMAC-edition-20171221)

[Signature verification of hibernate snapshot v3 2013](https://github.com/joeyli/linux-s4sign/wiki/Signature-verification-of-hibernate-snapshot-v3) 
