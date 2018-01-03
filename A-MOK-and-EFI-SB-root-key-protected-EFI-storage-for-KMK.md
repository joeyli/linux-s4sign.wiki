A MOK and EFI SB root key protected EFI storage for KMK
================================================================================

EFI secure boot and boot service variable
--------------------------------------------------------------------------------

This topic is derived from hibernate signature verification project. In the hibernate signature verification, Jiri Kosina provided a idea that kernel uses a secret key that it's created by EFI stub and stored in EFI boot service variable before ExitBootService. When EFI secure boot is enabled, the boot variables are secure because all execution code in boot time must be signed by the keys in db.





