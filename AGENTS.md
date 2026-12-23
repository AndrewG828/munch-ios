# Munch!

SwiftUI iOS app for receipt splitting and food reviews (`Munch!.xcodeproj`, scheme target `Munch!`). Dependencies via Swift Package Manager: Alamofire, GoogleSignIn.

## Facts

- The backend is a separate repo: `yufanhao/munch-backend` (Flask + SQLite).
- `NetworkManager.mainUrl` is a hardcoded LAN address on port 5001. Point it at your backend to run, and leave that edit out of commits.
- Paths contain `!`; quote them with single quotes in a shell.

To prove a change works, follow `.claude/skills/verify/SKILL.md`.

Product: `docs/PRODUCT.md`. Design: `docs/DESIGN.md`.
