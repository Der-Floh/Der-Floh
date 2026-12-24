---
paths:
  - "**/*.cs"
---

# Platform-Specific Code in .NET

When code targets more than one OS or runtime, platform-specific APIs
(registry, native paths, process launching, OS interop) must never run on a
platform that doesn't support them.

## Guard at runtime, then annotate

- Branch on `OperatingSystem.IsWindows()` / `IsLinux()` / `IsMacOS()` /
  `IsBrowser()` to pick a platform-appropriate path.
- Annotate platform-only members with `[SupportedOSPlatform("...")]` so the
  analyzer enforces guarded call sites. The runtime check and the attribute go
  together — the attribute documents intent; the check makes it safe.
- A method that requires a platform but is reachable from shared code should
  throw `PlatformNotSupportedException` when invoked on the wrong OS (unless an
  explicit fallback is requested).

## Always provide a graceful fallback

Prefer cross-platform abstractions in shared code and reach for platform-native
APIs only inside a guarded branch. Where a capability is unavailable, degrade to
a portable alternative rather than failing hard.

## Respect constrained runtimes

Some targets (e.g. single-threaded WASM) don't support background threads,
thread-pool queues, or blocking waits. Don't assume a full threading model in
shared code; guard APIs that rely on it and provide a synchronous or
main-thread-safe alternative for constrained runtimes.

## Keep host-specific settings in host projects

Manifests, icons, output types, and other platform-host configuration belong in
the corresponding host/entry-point project — keep shared libraries free of
host-only settings.
