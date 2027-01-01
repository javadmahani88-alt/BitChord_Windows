# BitChord source delivery

**Windows 1.10.21 · Six ZIP archives · 527 source files**

Open 00-START-HERE.html for the offline visual guide. It loads no external resources. These six archives reproduce the complete sibling github source directory.

## Archive order

| Archive | Source files | Compressed bytes |
| --- | --- | --- |
| 01-BitChord-Source.zip | 90 | 319,729 |
| 02-BitChord-Source.zip | 90 | 239,016 |
| 03-BitChord-Source.zip | 90 | 960,089 |
| 04-BitChord-Source.zip | 90 | 364,033 |
| 05-BitChord-Source.zip | 90 | 251,166 |
| 06-BitChord-Source.zip | 77 | 434,310 |

All 527 archived files were compared with the complete source by SHA-256. Every source path appears exactly once. Original repository-relative paths are preserved without an enclosing batch directory.

## Browser publication

1. Extract 01-BitChord-Source.zip into its own empty local folder.
2. At the root of your new GitHub repository, choose **Add file**, then **Upload files**.
3. Select all files and directories inside the extracted folder and drag them together into the upload area. Include .gitignore and .gitattributes when present.
4. Check the pending paths. They should begin with original source names such as desktopApp/ or README.md. No archive or extraction-folder name should appear at the start.
5. Commit to the target branch. Return to the repository root and repeat with archives 02 through 06, extracting each into a separate local folder and using the same branch.
6. Finish all six commits before building or sharing the source repository.

ZIP files are transport copies. GitHub does not automatically extract them into repository source files. Upload their extracted contents for a browsable source tree. Keep the extracted batches separate during browser upload.

This delivery README, 00-START-HERE.html and SHA256SUMS.txt stay outside the source repository. The repository has its own README and source manifest inside the archives. No installer is included.

## A complete local source tree

For GitHub Desktop, Git or local builds, extract all six archives into one empty directory so matching subdirectories merge. There are no duplicate file paths. After all six extractions, the directory is the complete repository root with 527 files and its own README.md.

You can also use the existing complete sibling github directory directly.

## Integrity

SHA256SUMS.txt records all eight other delivery files. The source manifest inside the archives records the exact source bytes. To inspect an archive hash, open PowerShell in this delivery folder and run the following command.

~~~powershell
Get-FileHash -LiteralPath ./01-BitChord-Source.zip -Algorithm SHA256
~~~

Compare the result with the corresponding line in SHA256SUMS.txt.

## Verification and limits

The source passed 328 desktop tests and 41 Rust tests. The application image built successfully with cached dependencies. The missing-font fallback also passed a separate headless check. Build products and installers are excluded.

Four SF Pro font binaries were omitted from the public-source copy. A small font-file check activates the existing system-font fallback, so clean-profile typography differs from historical release screenshots. SF Symbols redistribution rights still need review before distributing a rebuilt binary. Read docs/ASSET-LICENSING.md and THIRD-PARTY.md in the extracted source. No blanket asset-license clearance is claimed.

The visual guide shows an unedited screenshot from the historical 1.10.21 release using original demo artwork. It does not show the font-excluded rebuild.
