1. Get all the key changes merged into `main`.
2. Update all relevant versions in `Cargo.toml`s.
3. Create a new PR labeled `release`. **Filing this PR will immediately start the release process.**
4. If the release works, then merge and you're good.

Note: if you change the toolchain or otherwise make breaking changes, you may need to update the `mdbook-aquascope` dependency in `mdbook-quiz`!