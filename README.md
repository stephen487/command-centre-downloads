# Command Centre downloads

Official installers for **Command Centre** by Enki Labs UK LTD (company 17365113).
Website: https://command-centre.uk

Get the latest installer from the **Releases** page on the right.

You need a licence key to use the app. Buy one at https://command-centre.uk

## Windows says "Windows protected your PC"

The installer is not code-signed yet. Click **More info**, then **Run anyway**.

**No "Run anyway" button?** That is Smart App Control. See the next section.

## Windows blocked it completely ("Smart App Control")

Some PCs have a Windows feature called Smart App Control turned on. It can block the installer with no "Run anyway" button. This happens because we are a new, small maker and the installer is not code-signed yet. We are working on a Microsoft Store version, which will not be blocked.

**The easiest fix: email us** at hello@enkilabs.co.uk and we will help you get it working.

**If you choose to, you can turn Smart App Control off yourself.** It is your PC and your decision. Before you do, know this:

- Smart App Control is a protection against unknown programs. With it off, your antivirus (Microsoft Defender) still runs.
- On up-to-date Windows 11 you can turn it back on later in the same place. On older versions of Windows, the only way back on is to reset Windows.

Steps:

1. Press the Windows key, type **Smart App Control**, and press Enter.
2. Click **Smart App Control settings**.
3. Choose **Off**, then click **Yes**.
4. Run the installer again.

## Check your download (optional)

Each release lists the SHA-256 fingerprint of its installer in `SHA256SUMS.txt`.
In PowerShell: `Get-FileHash .\CommandCentre-painter-Setup-1.0.0.exe`

## Help

hello@enkilabs.co.uk

This repository contains installers only. The app's source code is not published here.
