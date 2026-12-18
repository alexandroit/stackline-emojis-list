# Stackline changelog

## 1.0.6 - 2026-12-18

- Development and build dependencies moved to fixed releases: `css-what` 8.1.0 (CVE-2026-141401).
- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities (previously 4).

## 1.0.5 - 2026-11-04

- Make npm select the Stackline README by giving upstream documentation a distinct filename.
- Check the README selected by the actual npm publication parser before release.

## 1.0.4 - 2026-11-04

- Publish the Stackline README with the correct package version.
- Preserve the original upstream README separately; runtime files remain unchanged.
- Verify the README inside the exact npm artifact before publication.

## 1.0.3 - 2026-11-04

- Remove obsolete HTTP/logging/bundling/lint dependencies from the generator, use native fetch and tests, and pin the maintained HTML parser.
- Keep the published emoji data unchanged and use patched Node.js for release verification.

## 1.0.0

- Adopt maintenance from `emojis-list@3.0.0` with preserved source history and license.
- Maintenance adoption with preserved runtime payload. No runtime defect correction is claimed. Reports remain visible for subsequent targeted reproduction.
- Add tested, reproducible artifact publication with npm provenance and immutable release evidence.
