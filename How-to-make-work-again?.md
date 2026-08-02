you need to make your ca cert trustable for WP

> **WARNING: please do not do this if you don't know what you do**

1. Import your certificate on the WP device via "Tap to .pem file > Install"
2. Open WPInternals
3. "Manual mode" > "Switch to Mass-Storage-mode"
4. Open `regedit.exe` on the PC and load `(drive letter):\Windows\System32\config\REGISTRY` as hive
5. Go to `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\SystemCertificates\ROOT\Certificates\` (replace `SOFTWARE` to your imported hive name)
6. Find your certificate (take SHA1 fingerprint of your CA)
7. Export the certificate folder (not `Blob` registry!)
8. Edit your `.reg` file and clone your certificate folder to `...\SystemCertificates\AuthRoot\Certificates\`, `...\SystemCertificates\CA\Certificates` and `...\SystemCertificates\Windows Live ID Token Issuer\Certificates\` and save
9. Import editied `.reg` file
10. Unload hive (skip if you don't used the registry app on pc)
11. Reboot device
12. Ready

Known issues:
- `0x806f0002` error after restart/wifi change
  - Just reinstall CA using this guide