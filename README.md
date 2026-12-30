# Personal Vault Windows

Personal Vault stores records in an encrypted local vault. Pair it with [Personal Vault Android](https://github.com/grochef/PersonalVaultAndroid) to exchange encrypted updates through a shared folder.

## Downloads

This is the public distribution repository. No installer has been published here yet. Future production builds, checksums and version notes will appear under [Releases](https://github.com/grochef/PersonalVaultWindows/releases).

## Requirements

64-bit Windows with the Microsoft Edge WebView2 Runtime and .NET Framework 4.6.2 or later.

## Connect your devices

1. Keep an encrypted backup of each vault before updating. If both devices already sync, keep the connected folder.
2. For a new device, restore an encrypted backup from the first device before adding records. Independent vaults have different encryption salts even with the same password.
3. In Sync, select the same private folder on both devices. Keep the folder out of public file sharing.
4. Use Sync now to check the connection. Automatic checks run after unlock and saved edits while the vault is open. A successful local write can precede completion of the cloud upload.

Keep your master password safe. Never post vault files, sync updates, passwords, recovery material or screenshots containing personal records in GitHub issues.
