# sariosileo — Sileo tweaks repository

A static APT repository for Sileo, hosted on GitHub Pages.

## Repository URL

After enabling GitHub Pages, add this source in Sileo:

`https://YOUR-GITHUB-USERNAME.github.io/sariosileo/`

Replace `YOUR-GITHUB-USERNAME` with your GitHub username.

## Publish on GitHub Pages

1. Create a **public** GitHub repository named `sariosileo`.
2. Extract this ZIP archive.
3. Upload **all files and folders inside the `sariosileo` folder** to the repository root (not the ZIP itself).
4. Open **Settings → Pages**.
5. Under **Build and deployment**, select **Deploy from a branch**.
6. Choose branch `main` and folder `/ (root)`, then save.
7. Wait for the Pages deployment to finish.

## Add a tweak

1. Build a valid Debian package (`.deb`) with a `DEBIAN/control` file.
2. Put the `.deb` file in `debs/`.
3. Commit and push the change to `main`.
4. GitHub Actions automatically regenerates `Packages`, `Packages.gz`, and `Release`.
5. Wait for the workflow in the **Actions** tab to finish, then refresh Sileo.

Minimum useful fields in `DEBIAN/control`:

```text
Package: com.example.mytweak
Name: My Tweak
Version: 1.0.0
Architecture: iphoneos-arm64
Description: Short description of the tweak.
Maintainer: Your Name <you@example.com>
Section: Tweaks
```

Use a unique reverse-domain `Package` identifier. Set `Architecture` to the architecture your package actually supports. Do not claim compatibility you have not tested.

## Files

- `debs/` — `.deb` packages.
- `Packages` and `Packages.gz` — generated APT indexes.
- `Release` — repository metadata.
- `icons/repo.png` — source icon.
- `depictions/` — optional package depiction pages.
- `.github/workflows/repository.yml` — automatic index builder.

**Note:** The initial package indexes are empty because no `.deb` tweaks have been added yet. This is expected; the workflow fills them after you upload your first package.

Only distribute packages you created or are authorized to redistribute.
