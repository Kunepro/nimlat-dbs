# AnimeDb Revisions User Manual

This guide explains how to configure and maintain pre-cached Anime DB downloads using GitHub Releases.

## 1. Create GitHub Repository For DB Releases

1. Create a GitHub account if you do not already have one.
2. Create a new repository that will store DB release assets.
3. Keep this repository public.

You do not need a separate "GitHub Revisions account". The app reads standard GitHub Releases from the repository above.

## 2. Configure Hardcoded Source In This Project

Edit:
- `src/constants/main/anime-db-release-source.ts`

Set:
- `owner`: your GitHub account or organization name
- `repo`: your GitHub repository name
- `dbAssetNameIncludes`: keep `anime_data` unless you intentionally change naming
- `dbAssetNameEndsWith`: keep `.db` unless you intentionally change format

Current placeholders to replace:
- `REPLACE_WITH_GITHUB_OWNER`
- `REPLACE_WITH_GITHUB_REPO`

How to get values:
- Repo URL format is `https://github.com/<owner>/<repo>`
- Example: `https://github.com/acme/anime-db-revisions`
- owner = `acme`
- repo = `anime-db-revisions`

## 3. Prepare The Database File

Upload exactly one SQLite database asset per release:
- required format: raw `.db` file (not zip)
- recommended file name: `anime_data.db`

The downloader accepts assets that:
- include `anime_data` in the filename
- end with `.db`

## 4. Publish A Release

1. Open your DB repository on GitHub.
2. Go to `Releases` -> `Draft a new release`.
3. Set a tag/version (example: `v2026.03`).
4. Attach the DB file (example: `anime_data.db`).
5. Publish the release (do not leave it as draft).

## 5. How The App Chooses What To Download

At runtime the app:
1. Lists releases from the configured repo.
2. Skips drafts.
3. Prefers non-prerelease releases.
4. Downloads the newest release containing a matching DB asset.

## 6. Checksum Behavior

Checksum is read only from GitHub asset `digest` metadata.

- If digest is present and valid SHA-256: file is verified and mismatch fails download.
- If digest is missing/invalid: verification is skipped and a main-service error log file is written.

## 7. Auth Policy

No GitHub token is used for this flow as it is public.

This setup relies on public GitHub releases.
