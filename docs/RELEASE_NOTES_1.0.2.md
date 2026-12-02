# Document Workflow 1.0.2

### Security

- The companion image requires patched Debian PAM, `libzstd1`, and `zlib1g` packages. The build checks the installed versions.
- Update the locked `ws` and `cross-spawn` dependencies to security-patched versions.
- CI removes checkout credentials before it runs project checks.

### Changed

- The README explains how to install the store extension and companion and where each component stores document data.
