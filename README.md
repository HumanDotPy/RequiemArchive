# Requiem Archive

**Requiem Archive** (`requiem_archive`) is a pure-Blood, fail-closed archive core library built for **Requiem Arcade** and **WinBlood Files**.

## Highlights

- **Pure Blood, zero FFI, zero external dependencies** — only requires `.Clock`, `.Fs`, and `.Scheduler` capabilities (no `.Process`, no `.Stdio`, no C FFI).
- **Native ZIP64 + Zstd / Deflate / Store** — supports full ZIP64 archives, deterministic sorted directory walks, multi-source archive creation (`create_zip64_sources`), streaming large entries (`>= 16 MiB`), atomic `.zrqtmp` commits, and Explorer / .NET-compatible Deflate archives.
- **Adaptive Hybrid Parallel Engine** — storage-aware concurrency & memory governor (`planner.blood`) with parallel small-file compression/extraction and mid-stream chunk cancellation (`HybridControl`) that cleans up partial `.zrqpart` artifacts.
- **Fail-Closed Extraction Safety (`L5-02`)**:
  - Rejects path traversal (`..`), absolute/drive/UNC paths, NUL/control characters, Windows reserved device names (`CON`, `NUL`, `COM0`–`COM9`, `LPT0`–`LPT9`, including trailing space/dot/extension forms like `CON .txt`), depth `> 64`, and path lengths `> 4096`.
  - Rejects Unix symlinks (`0xA000`), Windows reparse points (`0x0400`), encrypted entries, case-insensitive path collisions, and file-vs-directory collisions.
  - Verifies destination ancestry and target paths against real Windows NTFS directory junctions / symlinks via `std.sys.Fs.stat` / `read_link` / `resolve` before writing.
  - Enforces overflow-safe entry count, total uncompressed size, compression ratio, bounded Zstd decoder window (`reject_large_window: true`), and streaming byte-overrun guards.
- **Game Hibernation Receipts & Restore Planning** — in-process `.zrq-hibernated.json` restore planning and verified hybrid directory restore with zero subprocess spawning.

## Usage

Pin `requiem_archive` in your `package.blood` (Blood `0.0.26`):

```blood
Dep {
    name: "requiem_archive"
    source: .Git {
        url: "https://github.com/HumanDotPy/RequiemArchive.git"
        rev: "<commit-sha>"
    }
    caps: [.Clock, .Fs, .Scheduler]
}
```

## Development & Verification

```powershell
blood check
blood test
```

## License

MIT — see [LICENSE](LICENSE).
