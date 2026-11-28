# Document Workflow 1.0.2

### Security

- The companion image requires patched Debian PAM and `libzstd1` packages. The build checks the installed versions.
- CI removes checkout credentials before it runs project checks.

### Changed

- The README explains how to install the store extension and companion and where each component stores document data.
