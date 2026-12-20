+++
title = "How I Fixed macOS GStreamer Library Path Issues in Rust Releases"
date = "2025-09-02"

[taxonomies]
tags = ["gstreamer", "macos", "rust"]
+++

My Rust app ran fine in development, then crashed immediately on macOS release builds whenever a user double clicked it:

```bash
objc[43583]: Class GstCocoaApplicationDelegate is implemented in both
/Library/Frameworks/GStreamer.framework/Versions/1.0/lib/libgstreamer-1.0.0.dylib
and /Users/user/app/gstreamer/lib/libgstreamer-1.0.0.dylib
```

## <span style="color:orange;">The problem</span>

My GitHub Actions script was calling `install_name_tool` to rewrite `@rpath` entries so the app would load the bundled GStreamer instead of the system one. Those calls were failing silently.

By default, Rust binaries on macOS do not reserve enough Mach-O header padding for `install_name_tool` to rewrite longer library paths.

## <span style="color:orange;">The fix</span>

Add this linker flag to your macOS Rust builds:

```bash
export RUSTFLAGS="$RUSTFLAGS -C link-arg=-Wl,-headerpad_max_install_names"
```

That reserves the maximum header space so `install_name_tool` can actually rewrite the paths instead of quietly bailing out.

* **Before:** `@rpath` stayed broken, so macOS loaded both system and bundled GStreamer and crashed on duplicate Obj-C classes.
* **After:** Paths rewrite cleanly and only the bundled libraries load.

Also, check exit codes on `install_name_tool` in CI. Silent failures waste hours.