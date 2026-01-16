# Nous App Releases

Release notes and download pointers for internal distributions of the Nous app. Update this page with each cut so product, QA, and stakeholders have a single source of truth.

## Latest release

- Version: vX.Y.Z
- Date: YYYY-MM-DD
- Build: <commit SHA / CI run>
- Platforms: macOS (Apple Silicon/Intel), Windows, Linux

### Highlights

- ✨ Headline feature or improvement
- 🛠️ Key fix or stability improvement
- 🔒 Security: note if security relevant; otherwise state "No security-impacting changes"

### Downloads

- macOS: [dmg link](#) (Apple Silicon), [dmg link](#) (Intel)
- Windows: [msi/exe link](#)
- Linux: [AppImage/deb/rpm link](#)
- Checksums: [SHA256 manifest](#)

### Install / upgrade

- macOS: drag the app to Applications; approve Gatekeeper if prompted.
- Windows: run installer; allow code-sign prompt.
- Linux: install package type above; ensure executable bit is set for AppImage.
- Data compatibility: note if migrations run or if rollback requires backups.

### Verification

- Code signing: verify signature matches Nous certificate.
- Integrity: compare installer hash against the published SHA256 manifest.
- Smoke: launch, sign in, basic navigation, sync, and any new surface in this release.

### Known issues

- Issue 1 (scope/impact/workaround)
- Issue 2

## Full changelog

| Version | Date | Notes |
| --- | --- | --- |
| vX.Y.Z | YYYY-MM-DD | Summary of changes; link to PRs/issues |
| vX.Y.(prev) | YYYY-MM-DD | … |

## How to publish a new release

1) Draft notes using the template above; include screenshots or gifs only if they aid clarity.  
2) Export installers/artifacts from CI and upload to the links section.  
3) Generate SHA256 manifest for all binaries and attach.  
4) QA signs off on smoke checklist; note any known issues.  
5) Tag the repository (e.g., `git tag vX.Y.Z && git push --tags`) and update this page.

## Support

- Report blocking issues to the mobile/desktop squad channel.  
- For urgent incidents, page the on-call engineer.
