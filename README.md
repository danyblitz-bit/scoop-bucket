# Odd Studios · Scoop bucket

Use [Scoop](https://scoop.sh/) on Windows x64 to install command-line tools from [Odd Studios](https://github.com/danyblitz-bit). Each file below tells Scoop which release to download and how to verify it.

## Install with Scoop

If you already have Scoop, open PowerShell and add this bucket once. The example installs Photo MetaClean and displays its help.

```powershell
scoop bucket add odd-studios https://github.com/danyblitz-bit/scoop-bucket.git
scoop install odd-studios/photo-metaclean
photometaclean --help
```

| Package | Release | Command | Purpose |
| --- | --- | --- | --- |
| [photo-metaclean](bucket/photo-metaclean.json) | [1.1.1](https://github.com/danyblitz-bit/photo-metaclean/releases/tag/v1.1.1) | `photometaclean` | Remove selected JPEG and PNG metadata without re-encoding images |
| [pdf-metaclean](bucket/pdf-metaclean.json) | [1.0.2](https://github.com/danyblitz-bit/pdf-metaclean/releases/tag/v1.0.2) | `pdfmetaclean` | Inspect and remove PDF document information and catalog XMP |
| [site-auditor](bucket/site-auditor.json) | [1.0.1](https://github.com/danyblitz-bit/site-auditor/releases/tag/v1.0.1) | `siteauditor` | Check web page metadata, response times and internal links |

Use the package name in place of `photo-metaclean` in the install command. If you already added the bucket under another name, use that name in place of `odd-studios`. To update an installed tool, run `scoop update` and `scoop update photo-metaclean`. Check the installed version with `photometaclean --version`.
