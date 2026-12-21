# Release Process

## Versioning

The project uses semantic versioning (`MAJOR.MINOR.PATCH`). Version is defined in the workspace `Cargo.toml` and synced to `Cargo.lock`.

## Release steps

1. **Confirm `main` is clean and CI is green**
   - All tests pass: `cargo test -p img2svg-core`
   - CI workflows succeed on `main`
   - No open PRs with failing checks

2. **Bump version**
   - Update `version` in `Cargo.toml` (workspace root)
   - Commit: `chore: bump version to X.Y.Z`
   - Push to `main`

3. **Tag the release**
   - Create annotated tag: `git tag vX.Y.Z`
   - Push tag: `git push origin vX.Y.Z`
   - The tag triggers the release workflow

4. **Release workflow**
   - `.github/workflows/release.yml` runs on tag push
   - Creates GitHub release with auto-generated notes
   - Release is published at `https://github.com/aliasfoxkde/img2svg/releases/tag/vX.Y.Z`

5. **Deploy to hosts**
   - **GitHub Pages**: `.github/workflows/deploy-pages.yml` builds and deploys on push to `main`
   - **Cloudflare Pages**: Manual deploy with `npx wrangler pages deploy crates/web/dist --project-name img2svg-aliasfoxkde --branch main`
   - Both hosts serve the same wasm build

## Build artifacts

- **Web app**: `crates/web/dist/` (assembled by `scripts/assemble-web-dist.sh`)
  - `img2svg-web_bg.wasm`: main wasm module (optimized with wasm-opt)
  - `img2svg-web.js`: wasm-bindgen glue
  - `jxl-decode_bg.wasm`: on-demand JPEG XL decoder
  - `styles.css`, `index.html`, samples, icons

## Verification

After release:
- Check GitHub Pages: `https://aliasfoxkde.github.io/img2svg/`
- Check Cloudflare Pages: `https://img2svg-aliasfoxkde.pages.dev/`
- Verify wasm hash matches local build: `sha256sum crates/web/dist/img2svg-web_bg.wasm`
- Test trace functionality on both hosts

## Rollback

If a release has issues:
1. Delete the GitHub release and tag
2. Revert the version bump commit
3. Re-deploy previous working build to Cloudflare Pages
4. GitHub Pages will serve the previous build until cache refreshes

---

**Navigation:** [Home](https://github.com/aliasfoxkde/img2svg/wiki/Home) · [Getting started](https://github.com/aliasfoxkde/img2svg/wiki/Getting-Started) · [Usage](https://github.com/aliasfoxkde/img2svg/wiki/Usage) · [Engines](https://github.com/aliasfoxkde/img2svg/wiki/Engines) · [Development](https://github.com/aliasfoxkde/img2svg/wiki/Development) · [FAQ](https://github.com/aliasfoxkde/img2svg/wiki/FAQ) · [Source](https://github.com/aliasfoxkde/img2svg) · [Live demo](https://aliasfoxkde.github.io/img2svg)
