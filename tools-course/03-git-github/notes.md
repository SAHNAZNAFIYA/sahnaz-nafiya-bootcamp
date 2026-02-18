# Git Setup Notes
## Binary File Policy

Do not commit:
- media files
- zip/tar archives
- compiled binaries
- database dumps

Reason:
Git stores full history.
Binary files inflate repository size.
Binary files cannot be diffed efficiently.
