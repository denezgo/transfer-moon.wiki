you need to make your ca cert trustable for WP

1. Import your certificate on the WP device via "Tap to .pem file > Install"
2. Get access to WP registry (by loading `(drive letter):\Windows\System32\config\REGISTRY` as hive or using Reigstry app)
3. Go to `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\SystemCertificates\ROOT\Certificates\` (if you use `regedit.exe` on the PC, you need to replace `SOFTWARE` to your imported hive name)
4. Find your certificate (take SHA1 fingerprint of your CA)
5. Export the certificate folder (not `Blob` registry!)
6. Edit your `.reg` file and clone your certificate folder to `...\SystemCertificates\AuthRoot\Certificates\` and `...\SystemCertificates\Windows Live ID Token Issuer\Certificates\` and save
7. Import editied `.reg` file
8. Ready