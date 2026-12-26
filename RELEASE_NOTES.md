UCI Capture 1.1.0 adds support for the K-Core Fusion 64 and keeps recordings in sync.

- Colors straight from the stream with a K-Core Fusion 64 (3.24 or later): the app starts its palette stream on UDP port 11003, and palettes that change within a picture are shown and recorded line by line. No VPL file is needed.
- The K-Core's sound plays and records at its exact 48000 Hz.
- Recordings stay in sync when sound is lost on the way: silence fills the gap.
- Streams that start again, for example after the viewer was reopened, are picked up at once.
- Clearer messages when the REST API is off or a password is needed.

For the Ultimate 64, palette polling over FTP, its sound rates and the recording options are unchanged. The new version was tried with a K-Core Fusion 64 in PAL; it has not been tried again with an Ultimate 64 yet. If something no longer works there, please open an issue.

Windows x64 ZIP and Linux x86-64 archive: extract the archive and run `UCI-Capture.exe` on Windows or `./UCI-Capture` on Linux. See the bundled README for setup instructions and the third-party notices for bundled dependencies.
