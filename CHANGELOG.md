# Changelog

## 0.3.0

- **Folders and your computer's drive.** Add any folder (Disks › Add a folder…, or drag one in) or your computer's own drive, beside your disks. Folders don't count toward Free's 3 disks.
- Each disk and folder's ⋯ menu: check for changes, scan again, choose what to leave out, or remove it. A folder that moved can be located again.
- Disks scanned by 0.2 are kept up to date from their next full scan, so upgrading doesn't rescan them all at once.
- Organize: drop a folder from Finder or VS Code onto a folder field, see paths in full, and clear folders that are gone from "Used before".
- AnyDisk Pro: `anydisk scan` adds a folder, and `anydisk refresh` checks a disk or folder for changes.

## 0.2.0

- **Organize: rules that move files.** A rule says what goes where, for example "videos in Downloads go to Movies". Make one by answering a few questions, start from a ready-made one, or write it in TypeScript in the built-in editor, which suggests as you type and catches a misspelled name. The folders come in when it runs, so one rule works for Downloads today and Desktop tomorrow.
- Try it shows what a rule would move as you change it. Run shows every move first and moves only what it showed. A file is never deleted or overwritten: a name already taken gets "name (2)", or the file is skipped.
- History keeps every run, and Undo puts the files back. Moving to another disk copies each file, checks the copy, and keeps the originals until you choose Remove originals. A disk that isn't plugged in gets its files when it is (Transfers).
- Run remembers each rule's last folders and offers the ones it ran with before; Run again repeats a past run, with its preview first.
- AnyDisk Pro: watches, rules that run by themselves when files arrive, on a schedule, or when a disk is plugged in. A watch that would move files back and forth is kept off. Each run is in History with Undo.
- AnyDisk Pro: rules from the command line (`anydisk rules check`, `preview`, `run`, `history`, `undo`) and for AI assistants through the MCP server. An assistant can write a rule and show you its preview; it runs only a preview you have seen.
- Text in the app can be selected and copied. Primary buttons are easier to read in dark mode, and Settings use the window's width.
- Windows and Linux: a disk is recognised again when you plug it back in. It used to be known only until it was unplugged, so a disk scanned before could come back as a new one. Disks already in your catalog keep their files: the next time you plug one in, AnyDisk finds its old entry by its drive letter or device then, or by its name.
- The `anydisk` command line is now part of AnyDisk Pro, with the MCP server. Pro licences bought before include it.

## 0.1.0

- AnyDisk keeps a catalog of your disks: the names, sizes and dates of their files, read only. It never writes to a disk it scans, and opens a file only to confirm a duplicate.
- Search every disk in milliseconds, unplugged ones too: results say which disk to plug in. Three letters or more match anywhere in a path, the disk's name included; one or two match the start of file names.
- New disks are noticed when you plug them in. Settings › New disks: ask every time, ask only for larger disks, add automatically, or don't ask. "Never ask about this disk" remembers a disk by its ID, so renaming it never makes it look new.
- Scans run in the background and pick up where they stopped. Scanning a disk again keeps it searchable until the new scan is done.
- AnyDisk Pro: any number of disks (Free holds 3), the duplicates report (identical files across your disks, biggest saving first; it never deletes anything), the MCP server for AI assistants, and the HTTP server (`anydisk serve`).
- The `anydisk` command searches, lists disks, scans and reports duplicates from a terminal.
- Light and dark, following your system or chosen in Settings; keyboard shortcuts; a menu-bar icon that keeps watching for disks with the window closed.
