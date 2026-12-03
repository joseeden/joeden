---
title: "Speeding Up the Docusaurus Build"
description: "Why the joseeden.com build takes around 30 minutes and how to shorten it"
slug: speeding-up-docusaurus-build
tags:
  - Docusaurus
  - Github Actions
sidebar_position: 51
---


## Overview

The GitHub Actions workflow that deploys joseeden.com takes around 17 to 27 minutes per run. That is long for a simple content update.

This page covers why the build is slow, what can be done about it, and what was changed first.


## The Issue

Every push to `master` runs the **Deploy to GitHub Pages** workflow. Most runs finish between 17 and 27 minutes, and some go past that.

The workflow has two jobs:

1. **Build**, which checks out the repo, runs `npm ci`, and runs `npm run build`.
2. **Deploy**, which uploads the `build` folder as a Pages artifact and publishes it.

The goal is to bring the total down to around 10 minutes or less.


## Why It Takes So Long

The slowness comes from a few things that add up.

### 1. The Site Is Built Twice

The config in `docusaurus.config.ts` sets two locales:

```ts
i18n: {
  defaultLocale: "en",
  locales: ["en", "es"],
}
```

Docusaurus builds every locale in full. Pages that are not translated fall back to the English content, so they still get compiled again.

The repo has about 1,750 doc pages and 240 files in `writings`, but only 66 files in `i18n/es`. Even so, roughly 2,000 pages are compiled once for each locale.

### 2. The Output Is Very Large

The static files are heavy:

| Folder         | Size    | Notes                                  |
| -------------- | ------- | -------------------------------------- |
| `static/gif`   | 964 MB  | 214 GIF files                          |
| `static/img`   | 670 MB  | Mostly PNG files, about 5,600 in total |
| `assets`       | 366 MB  | Images used by components              |
| `static` total | 1.6 GB  | Copied into `build` for each locale    |

All of this gets copied into the build output, compressed into a Pages artifact, uploaded, and then deployed. Handling a multi-GB artifact likely takes several minutes on its own.

### 3. Full Git History Is Fetched

The workflow uses `fetch-depth: 0` because `showLastUpdateTime: true` needs the commit history. The git pack is about 3.3 GB with roughly 4,300 commits.

This makes checkout slower, and Docusaurus also runs `git log` for each of the 1,750 docs.

### 4. Smaller Factors

- The Jupyter plugin and the ideal-image plugin add some build time.
- Broken link checking runs because `onBrokenLinks` is set to `throw`.
- There is no webpack or Docusaurus cache between runs.

**Note**: The `npm ci` step is already cached through `setup-node`, so it is not a big factor.


## Recommendations

These are ordered from the biggest expected gain to the smallest.

| #   | Change                              | Expected gain                                      |
| --- | ----------------------------------- | -------------------------------------------------- |
| 1   | Move heavy media out of the repo    | 5 to 10 minutes on artifact, upload, and deploy    |
| 2   | Enable Docusaurus Faster            | 2x to 3x faster compile, about 5 to 10 minutes     |
| 3   | Build only `en` on most deploys     | Cuts the build roughly in half                     |
| 4   | Cache the build                     | A few minutes                                      |
| 5   | Add `paths-ignore` to the workflow  | Skips runs that do not change the site             |

### Move Heavy Media Out of the Repo

Host the GIFs and large PNGs on a CDN or object storage such as Cloudflare R2 or S3, or in a separate assets repo, and reference them by URL.

It also helps to convert GIFs to MP4 or WebM, and PNGs to WebP or AVIF. This shrinks the site output and the repo at the same time.

### Enable Docusaurus Faster

`@docusaurus/faster` swaps the slow parts of the build for faster tools, which are Rspack, SWC, and Lightning CSS.

### Build Only English on Most Deploys

Run `docusaurus build --locale en` in CI and build `es` only when files in `i18n/**` change. Pages deploys the whole artifact, so this needs a cached `es` output that gets merged back in.

### Cache the Build

Use `actions/cache` for `node_modules/.cache` and `.docusaurus`. The `fetch-depth: 0` setting is only needed if the last updated time is kept.

### Skip Unneeded Runs

Use `paths-ignore` so changes to files like `README.md`, `AGENTS.md`, or `backend/**` do not trigger a deploy.


## Can It Reach 10 Minutes?

It is likely, but it needs more than one change. These are rough estimates:

- Docusaurus Faster and caching alone should land around 12 to 15 minutes.
- Adding the media move should bring it down to about 6 to 10 minutes.

Before changing more, it helps to time each step in a workflow run, which are checkout, install, build, upload, and deploy. That shows how much each fix will really save.


## What Was Changed First

The first change was enabling Docusaurus Faster.

1. Add the package to `package.json`:

    ```json
    "@docusaurus/faster": "3.10.1"
    ```

    The version is pinned because it must match the installed `@docusaurus/core` version.

2. Add the `future` flags in `docusaurus.config.ts`. This is the final working setup, and the reasons for each choice are in the Troubleshooting section:

    ```ts
    future: {
      faster: {
        swcJsLoader: true,
        swcJsMinimizer: true,
        swcHtmlMinimizer: true,
        lightningCssMinimizer: true,
        mdxCrossCompilerCache: true,
        rspackBundler: false,
      },
    },
    ```

3. Install the package and update the lockfile:

    ```bash
    npm install
    ```

4. Commit the updated `package-lock.json`, since CI uses `npm ci` and fails when the lockfile is out of sync.


## Caching the Spanish Build

The site has two locales, and Docusaurus builds both on every run. Only 66 files are translated, so most Spanish pages are just English fallbacks that get compiled again for nothing.

The workflow in `.github/workflows/deploy.yaml` now caches the built Spanish site and reuses it.

1. A cache step restores `.es-build`. The key is a hash of `i18n/**`, `docusaurus.config.ts`, and `package-lock.json`.
2. On a **cache miss**, the workflow runs the full build and saves `build/es` into the cache.
3. On a **cache hit**, the workflow builds only English and copies the cached Spanish output back into `build/es`.

```yaml
- name: Restore Spanish build cache
  id: es-cache
  uses: actions/cache@v4
  with:
    path: .es-build
    key: es-build-${{ hashFiles('i18n/**', 'docusaurus.config.ts', 'package-lock.json') }}

- name: Build website (all locales)
  if: steps.es-cache.outputs.cache-hit != 'true'
  run: |
    npm run build
    rm -rf .es-build
    cp -r build/es .es-build

- name: Build website (English only)
  if: steps.es-cache.outputs.cache-hit == 'true'
  run: |
    npm run build -- --locale en
    cp -r .es-build build/es
```

GitHub Pages deploys the whole `build` folder. Because of that, the cached Spanish output has to be copied back, or the `/es` pages would disappear from the live site.

The config file and the lockfile are part of the key on purpose. A Docusaurus upgrade or a config change then rebuilds Spanish as well.

:::warning

Untranslated Spanish pages can go stale. They are English fallbacks, so they keep the cached content until a file in `i18n/**` changes. A scheduled weekly run that clears the cache would fix this if it matters.

:::

**Note**: GitHub removes caches that were not used for 7 days. The next run then does a full build, so nothing breaks and it is only slower.


## Caching the Build Files

Docusaurus keeps compiled files in `node_modules/.cache` and `.docusaurus`. A fresh runner starts with neither, so every run compiles everything from scratch.

The workflow now caches both folders with `actions/cache`:

```yaml
- name: Cache Docusaurus build files
  uses: actions/cache@v4
  with:
    path: |
      node_modules/.cache
      .docusaurus
    key: docusaurus-${{ runner.os }}-${{ hashFiles('package-lock.json') }}-${{ github.sha }}
    restore-keys: |
      docusaurus-${{ runner.os }}-${{ hashFiles('package-lock.json') }}-
      docusaurus-${{ runner.os }}-
```

Here is how the key works:

- **The key ends with the commit SHA.** It is new on every run, so a new cache is saved each time.
- **`restore-keys` finds the latest older cache.** The first prefix prefers one with the same lockfile, and the second is a fallback.
- **The lockfile hash is in the prefix.** After a dependency change, the old cache is still used as a fallback, and the build refreshes it.

The step must come after `npm ci`, because `npm ci` deletes `node_modules` and would remove a cache restored before it.

**Note**: The `.docusaurus` folder is regenerated on each build, so most of the gain comes from `node_modules/.cache`. It is cached anyway because it is cheap and harmless.

The `fetch-depth: 0` setting in the checkout step stays as it is. Docusaurus needs the full history for `showLastUpdateTime`, which shows the last updated date on each doc. Remove both if the dates are not needed, and the checkout becomes much faster.


## Validation

1. Run `npm run build` locally and compare the time against the old build.
2. Run `npm run serve` and check that the pages, images, and styles still load.
3. Push the change and compare the workflow duration against earlier runs.

Some plugins may not work well with Rspack, so these are worth checking:

- `@datalayer/jupyter-docusaurus-plugin`
- `@docusaurus/plugin-ideal-image`
- `docusaurus-plugin-sass`
- The `streamPolyfill` plugin in the config


## Troubleshooting

Enabling Faster hit five errors in CI, one after another. Each one is covered below in the order it happened.

| # | Error                                                 | Cause                                          | Fix                                              |
| - | ----------------------------------------------------- | ---------------------------------------------- | ------------------------------------------------ |
| 1 | `Missing: @docusaurus/faster from lock file`          | The lockfile was not regenerated               | Run `npm install` and commit `package-lock.json` |
| 2 | `experimental_faster has been renamed`                | The config key changed in Docusaurus 3.10      | Use `future.faster`                              |
| 3 | `Cannot read properties of undefined (reading 'set')` | The Jupyter plugin uses `webpack.DefinePlugin` | Set `rspackBundler: false`                       |
| 4 | `requires the flag rspackBundler`                     | The `v4` flag turns on `rspackPersistentCache` | Remove `v4: true`                                |
| 5 | `Unexpected character '!' before name`                | The `v4` flag breaks HTML comments in Markdown | Remove `v4: true`                                |


### Lockfile Out of Sync in CI

After the change was pushed, the workflow failed at the `npm ci` step:

```text
npm error `npm ci` can only install packages when your package.json and package-lock.json
npm error or npm-shrinkwrap.json are in sync. Please update your lock file with `npm install`
npm error Missing: @docusaurus/faster@3.10.1 from lock file
```

The package was added to `package.json`, but `package-lock.json` was not regenerated. Since `npm ci` only installs what the lockfile lists, it stopped right away.

The long list of `ERESOLVE overriding peer dependency` warnings above the error is not the cause. They come from `@datalayer/jupyter-docusaurus-plugin`, which depends on Docusaurus 2.4.3 and React 17 peers, and they were already there before this change.

To fix it:

1. Run `npm install` in the repo root.
2. Confirm that `package-lock.json` now includes `@docusaurus/faster`.
3. Commit and push both files:

    ```bash
    git add package.json package-lock.json
    git commit -m "Update lockfile for Docusaurus Faster"
    git push
    ```

**Note**: If `npm install` fails with real peer dependency errors, use `npm install --legacy-peer-deps`, and add the same flag to the `npm ci` step in the workflow.


### Renamed Config Key

The next run failed during config validation:

```text
[ERROR] Error: The Docusaurus config `future.experimental_faster` has been
renamed to `future.faster`. Please update your Docusaurus config.
```

In Docusaurus 3.10, `experimental_faster` became `faster`. The old name was used by mistake, so the fix was to rename the key in `docusaurus.config.ts`.


### Rspack and the Jupyter Plugin

With `faster: true`, the build started but crashed in the `en` locale:

```text
[ERROR] Error: × TypeError: Cannot read properties of undefined (reading 'set')
  │     at node_modules/webpack/lib/DefinePlugin.js:418:37
  │     at node_modules/@rspack/core/dist/index.js:10438:29
```

Rspack replaces webpack as the bundler. However, `@datalayer/jupyter-docusaurus-plugin` still calls `new webpack.DefinePlugin(...)` from the real `webpack` package in `lib/index.js`. Rspack cannot run that plugin, so the build failed.

The fix was to turn Rspack off and keep the other parts of Faster, which are SWC, Lightning CSS, and the MDX cache:

```ts
future: {
  faster: {
    swcJsLoader: true,
    swcJsMinimizer: true,
    swcHtmlMinimizer: true,
    lightningCssMinimizer: true,
    mdxCrossCompilerCache: true,
    rspackBundler: false,
  },
},
```

**Note**: Rspack gives the biggest speedup, so the gain is smaller without it. Rspack can be turned back on if the Jupyter plugin is removed.


### Persistent Cache Needs Rspack

After Rspack was turned off, config validation failed again:

```text
[ERROR] Error: Docusaurus config flag `future.faster.rspackPersistentCache`
requires the flag `future.faster.rspackBundler` to be turned on.
```

The `v4: true` flag turns on `rspackPersistentCache` by default, but that option only works with Rspack. Setting `rspackPersistentCache: false` would work around it, but the next error showed that `v4` was a bigger problem.


### HTML Comments Fail in MDX

Once the config was valid, the build failed on many docs with the same MDX error:

```text
[ERROR] Client bundle compiled with errors therefore further build is impossible.
Error: MDX compilation failed for file ".../docs/005-Linux/002-RHCSA-Practice/Practice-Test-01.md"
Cause: Unexpected character `!` (U+0021) before name, expected a character that can start a name
(note: to create a comment in MDX, use `{/* text */}`)
```

The failing lines look like this:

```md
<!-- ![](/img/docs/notes-sidebars-edit-both.png) -->
<!-- ***************************************************** -->
```

Docusaurus supports HTML comments in Markdown through its MDX 1 compatibility mode. The `v4: true` flag turns that off, and MDX itself does not accept `<!-- -->`. About 144 files in `docs` and `writings` use these comments, so many pages failed at once.

The fix was to remove `v4: true` from the config. That also removed the need for `rspackPersistentCache: false`.

The other option was to convert all the comments to `{/* */}`, but that means editing 144 files and gives no speed benefit.

**Note**: Do not enable `future.v4` on this site until the HTML comments are converted.
