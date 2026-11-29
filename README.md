# Claudilla download site

This is the Claudilla static download site, with banner artwork in `assets/`. For GitHub Pages, put the contents of this folder at the root of a public website repository. Do not upload `downloads/*.apk`; the `.gitignore` keeps those local archives out of Git.

On GitHub Pages, the release list is fetched from the public repository's GitHub Releases API. The APK assets stay attached to releases instead of bloating the Pages deployment. On other hosts, the site falls back to `versions.json`.

## Link Netlify once

From the Unity project folder, run:

```powershell
npx netlify-cli login
npx netlify-cli init
```

Choose **Create & configure a new site**, select the account/team, set the site name, and set the publish directory to `NetlifySite`. Netlify writes `.netlify/state.json` with the site ID. Keep the CLI login on this Windows account; the Unity post-build hook uses it for later deployments.

The build hook increments Android's version code, archives the APK locally under `NetlifySite/downloads/`, updates the local `versions.json`, then creates a GitHub Release and uploads the APK when configured. Old builds remain available as GitHub Releases.

## Enable automatic GitHub releases

1. Create a **public** GitHub repository for the website and copy the contents of this folder into its repository root. Leave the local `downloads/` APK files out of Git.
2. Enable GitHub Pages for that repository. The page automatically detects the repository from its `github.io` URL and lists published APK releases.
3. Create a fine-grained GitHub token limited to that repository with **Contents: Read and write** permission. Do not put the token in this repository or in the APK.
4. Set these Windows environment variables, then fully restart Unity:
   - `CLAUDILLA_GITHUB_REPOSITORY` = `owner/repository`
   - `CLAUDILLA_GITHUB_TOKEN` = the fine-grained token

The next successful Quest APK build will publish a versioned GitHub Release and upload the APK automatically. Each APK is about 460 MB, so keep APKs as release assets rather than Pages files.
