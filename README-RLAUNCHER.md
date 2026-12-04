# Horizon client for RLauncher

This repository is an independent, public working copy of [rdbtCVS/horizon](https://github.com/rdbtCVS/horizon),
source snapshot `8c402229c92778294e2a729623355f8427372a3c` (2026-11-30). It is not a fork in GitHub's fork network:
the `RochaProjects` account already has an unrelated repository named `BorizonServer`, which remains untouched.

The intended RLauncher integration runs the native Rust client, never a JVM. Horizon supports Minecraft 26.3;
each player must have a legitimate local Minecraft Java Edition 26.3 install so `horizon-prepare` can prepare
that player's resources. No Minecraft jar, assets, or prepared data belong in this repository or its releases.

Microsoft accounts keep the signed Microsoft session. Offline profiles launch without a session and pass their
local nickname using `--name`; this enables local single-player and servers configured with `online-mode=false`.
It does not impersonate a Microsoft identity or make authenticated online servers accept an offline profile.

Initial release targets are Linux x86-64 and Windows x86-64. There is no 32-bit target in this integration.
Official Horizon source/build workflows also use private runners holding the maintainers' Minecraft installation;
this repository must not reuse those workflows as public CI or publish their private game data.

License and upstream notices remain in `LICENSE`, `LICENSES/`, and `THIRD_PARTY_NOTICES.md` (LGPL-3.0-or-later
with the existing per-file notices). Changes made here should remain compatible with those terms.
