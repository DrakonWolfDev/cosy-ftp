# Linux single-instance support

This is the source of tauri-plugin-single-instance 2.5.4 from crates.io.
The original licences and upstream revision are included. Cosy FTP uses a
local Cargo patch because upstream's zbus 5 requirement excludes the fix for
[RUSTSEC-2026-0724](https://osv.dev/vulnerability/RUSTSEC-2026-0724).

The Linux dependency now requires zbus 6.9.0 or later within major version 6.
The Linux implementation and its private bus test use zbus::block_on for the
asynchronous API. Validate the bus name before building the connection because
zbus 6 defers builder errors until build. A missing session bus still permits
startup. Windows and macOS sources are unchanged.

From src-tauri, run the plugin regression test separately on Linux.

```sh
dbus-run-session -- cargo test --manifest-path vendor/tauri-plugin-single-instance/Cargo.toml --test dbus_errors -- --ignored
```

Remove this directory and its patch entry when the upstream plugin supports
a patched zbus. Check the lockfile and repeat the single-instance tests.
