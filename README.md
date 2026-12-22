# Odd Studios · Scoop bucket

Use [Scoop](https://scoop.sh/) on Windows to install command-line tools from [Odd Studios](https://github.com/danyblitz-bit). Each file below tells Scoop which release to download and how to verify it.

## Install with Scoop

If you already have Scoop, open PowerShell and add this bucket once. The example installs Photo MetaClean and displays its help.

```powershell
scoop bucket add odd-studios https://github.com/danyblitz-bit/scoop-bucket.git
scoop install odd-studios/photo-metaclean
photometaclean --help
```

| Package | Command | Purpose |
| --- | --- | --- |
| [photo-metaclean](bucket/photo-metaclean.json) | `photometaclean` | Inspect and remove selected JPEG and PNG metadata |
| [pdf-metaclean](bucket/pdf-metaclean.json) | `pdfmetaclean` | Inspect document metadata in PDF files |
| [site-auditor](bucket/site-auditor.json) | `siteauditor` | Check a website and generate a report |

Use the package name in place of `photo-metaclean` in the install command. If you already added the bucket under another name, use that name in place of `odd-studios`. Published releases can differ from the latest source on GitHub.
