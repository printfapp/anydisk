# Changelog

## 0.1.0

- AnyDisk keeps a catalog of your disks: the names, sizes and dates of their files, read only. It never writes to a disk it scans, and never opens your files.
- Search every disk at once, unplugged ones too: results say which disk to plug in. Three letters or more match anywhere in a path, the disk's name included; one or two match the start of file names.
- New disks are noticed when you plug them in. Settings › New disks: ask every time, ask only for larger disks, add automatically, or don't ask. "Never ask about this disk" remembers a disk by its ID, so renaming it never makes it look new.
- Scans run in the background and pick up where they stopped. Scanning a disk again keeps it searchable until the new scan is done.
- AnyDisk Pro: any number of disks (Free holds 3), the duplicates report (identical files across your disks, biggest saving first; it never deletes anything), the MCP server for AI assistants, and the HTTP server (`anydisk serve`).
- The `anydisk` command searches, lists disks, scans and reports duplicates from a terminal.
- Light and dark, following your system or chosen in Settings; keyboard shortcuts; a menu-bar icon that keeps watching for disks with the window closed.
