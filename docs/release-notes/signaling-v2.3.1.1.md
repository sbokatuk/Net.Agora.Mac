## What's changed

`Net.Agora.Signaling.Mac` advances to **2.3.1.1**: the native SDK moves from `AgoraRtmKit` 2.3.0 to
**2.3.1** (the `AgoraRtm_Apple` tag of 2026-11-16), and the binding revision resets to 1 with it.
This is the bump the daily upstream check asked for in
[#13](https://github.com/sbokatuk/Net.Agora.Mac/issues/13). The managed API doesn't change.

## What 2.3.1 brings

A patch release with one addition and nothing removed. Comparing the 2.3.0 and 2.3.1 frameworks:

- **Online status.** `-[AgoraRtmPresence getUserOnlineStatus:completion:]` asks whether a user has
  an active RTM login, and answers with a new `AgoraRtmUserOnlineStatus` (`userId`, `online`). The
  C++ API gets the same query. The exported symbols differ only by that one class.
- Nothing else in the headers changed, and the module map is identical.

This binding doesn't bind presence, as it didn't before, so the new query isn't exposed. Nothing
that is bound moved.

## `aosl`

Still staged out of the RTC archive, `AgoraRtcEngine_macOS` 4.7.0, so it's **1.3.16** and
byte-identical to the copy `Net.Agora.Video.Mac` and `Net.Agora.Voice.Mac` 4.7.0.1 ship.
`AgoraRtm_Apple` 2.3.1 still pairs with `aosl` 1.3.5, and the newer copy covers it: all 116 `aosl`
symbols `AgoraRtmKit` 2.3.1 imports, on both arm64 and x86_64, are exported by the staged 1.3.16.

Use the pair together:

| With | Use |
| --- | --- |
| `Net.Agora.Video.Mac` or `Net.Agora.Voice.Mac` 4.7.0.1 | `Net.Agora.Signaling.Mac` 2.3.1.1 (or 2.3.0.2) |
| `Net.Agora.Video.Mac` or `Net.Agora.Voice.Mac` 4.6.2.x | `Net.Agora.Signaling.Mac` 2.3.0.1 |

## Checksum

`build/checksums.txt` replaces its `AgoraRtmKit.xcframework_2.3.0` entry with

```
AgoraRtmKit.xcframework_2.3.1 8b40e9352776f07a8184f1a23b85c2a160f74d85a7c5230b992f6e0ad3826fe1
```

computed from the download and matching the checksum `AgoraRtm_Apple`'s own `Package.swift`
declares for the same asset at the 2.3.1 tag.

## Cross-platform consumers

[`Net.Agora.iOS`](https://github.com/sbokatuk/Net.Agora.iOS) and
[`Net.Agora.Android`](https://github.com/sbokatuk/Net.Agora.Android) are still on RTM 2.2.6, so the
macOS package stays a minor version ahead of them, as it was with 2.3.0.

## Verified

- `build/fetch-signaling.sh` stages both frameworks against the new checksum, and the binary reports
  `2.3.1`.
- Packed on both SDK bands. `tests/Net.Agora.Mac.PackageTests` passes, including the `aosl` byte
  identity check against `Net.Agora.Video.Mac`.
- The host smoke suite passes on `net8.0-macos15.0`, `net9.0-macos15.0` and `net10.0-macos26.0`.
- Live, on a secured Agora project with tokens signed for the run: two separate processes logged
  in, subscribed to a channel of their own and exchanged messages both ways, on `net8.0-macos15.0`
  and `net10.0-macos26.0`. `DidReceiveLinkStateEvent` reported `Connecting`, then `Connected`, then
  `Idle` after logging out.

## Packages

| Package | Version | Native |
| --- | --- | --- |
| `Net.Agora.Signaling.Mac` | 2.3.1.1 | `AgoraRtmKit` 2.3.1 + `aosl` 1.3.16 (from `AgoraRtcEngine_macOS` 4.7.0) |

Target frameworks: `net8.0-macos15.0`, `net9.0-macos15.0`, `net10.0-macos26.0`.
