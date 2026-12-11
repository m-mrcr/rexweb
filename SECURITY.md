# Security model (work in progress)

RexWeb is a local development browser, not a hardened daily browser.

## Phase 1

- Separate nonpersistent WebKit data store per pane; popups inherit the originating pane's configuration.
- Reject cookie import and injection at the API; remove Chrome cookie-reading and CLI import code.
- Limit explicit local file loading to the selected file rather than the filesystem root.

## Remaining risks

The local API's shared token authorizes automation across panes. Same-user processes may read it; pane IDs are not credentials. Existing upstream site data remains on disk. App Sandbox, transport security, navigation policy, screenshot paths, token handling, URL exposure, and agent authorization need further review. Nonpersistent storage is not a guarantee that the OS never writes data to disk.

## Verification checklist (macOS)

- Run `make clean build`, `bash -n bin/rexweb`, and `./install.sh` in a test environment.
- Open two independent panes to the same test origin. Set a harmless cookie and localStorage value in one; verify neither appears in the other.
- Verify a sign-in popup retains its originating pane's test session.
- Close and reopen a pane; restart RexWeb; verify test cookies and localStorage are gone.
- Verify `rexweb cookies import` and `rexweb cookies set` fail without requesting Keychain access. Authenticated direct requests to both former cookie endpoints must return HTTP 403.
- Open a local HTML file and check that sibling and out-of-directory file fetches cannot read contents through the granted access; verify ordinary localhost and HTTPS previews still work.
- Verify overlay, pane resize, navigation, snapshot and screenshot behavior on a supported Rex version.

These changes are not a completed security audit.
