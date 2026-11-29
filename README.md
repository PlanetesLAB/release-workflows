# release-workflows

One shared release pipeline for every PlanetesLAB crate and package.

## The rules it enforces

For a manifest (Cargo.toml or pyproject.toml) and a tag prefix, let L be the highest existing tag `<prefix>X.Y.Z`.

- Manifest version == L: normal push, tests only, no release.
- Manifest version is X.Y.(Z+1), X.(Y+1).0 or (X+1).0.0: a valid release.
- Anything else (backwards, skipping, not plain MAJOR.MINOR.PATCH, Cargo.lock out of sync): the run fails.

A valid release on the release branch runs the tests, then creates the annotated tag and the GitHub Release
(notes = commit subjects since the previous tag, limited to the crate's directory; 0.x.y are marked pre-release).
Pull requests run the same checks but never release. Commit messages are never parsed.

The workflow cannot judge whether a bump is *big enough* (that is a human decision: tell Claude or decide yourself),
only that it is a legal step. On the Free organization plan GitHub cannot block a push, so a bad version shows up as a
red run and no release.

## One-time setup

1. Create the private repo `PlanetesLAB/release-workflows` and put `.github/workflows/release.yml` from here on `main`.
   Tag it: `git tag v1 && git push origin v1`. Move the tag (`git tag -f v1; git push -f origin v1`) after later fixes.
2. In that repo: Settings > Actions > General > Access > "Accessible from repositories in the PlanetesLAB organization".
3. Create a fine-grained personal access token (resource owner PlanetesLAB, repository access: the repos used as git
   dependencies, permission Contents: read-only). Add it as an organization secret `DEPS_TOKEN` shared with the repos
   (only needed by repos that have private git dependencies).
4. In each repo add `callers/release.yml` as `.github/workflows/release.yml`, with the right branch, prefix, manifest.
   Delete the old tag-triggered `release.yml` where one exists (planetes-ext, sundials, suitesparse).

## Per repo settings

| Repo | Branch | Prefix | Manifest |
|---|---|---|---|
| limulus | master | v | Cargo.toml |
| spectre | master | v | Cargo.toml |
| scorpia (Rust) | main | v | Cargo.toml |
| scorpia (Python) | main | scorpia-py-v | python/pyproject.toml |
| kappa, planetes-ext | check | v | Cargo.toml |
| sundials / sundials-sys | check | sundials-v / sundials-sys-v | each crate's Cargo.toml |
| suitesparse / suitesparse-sys | check | suitesparse-v / suitesparse-sys-v | each crate's Cargo.toml |

Repos with two crates or packages get two jobs in the caller file, one per manifest and prefix.

## Binaries and data archives

After a release, two optional jobs attach files to the GitHub Release:

- `binaries: true` builds the executable named like the repository for `linux-x86_64` (in the
  `manylinux_2_28` container, so it runs on glibc 2.28 and newer) and attaches
  `<repo>-<version>-linux-x86_64.tar.gz`. `build-env` sets variables for that build (scorpia:
  `SCORPIA_RELEASE_BUILD=1`, which lets `scorpia update` replace the binary); `linux-packages` are
  `dnf` arguments for the container (e.g. `--enablerepo=powertools clang-devel blas-devel lapack-devel`). `build-args` adds
  cargo arguments to that build (limulus: `--features analysis,tui`).
- `resources: <folder>` attaches the folder as `<repo>-resources-<version>.tar.gz`, with the folder
  at the top of the archive; `resources-exclude` lists paths to leave out (`.DS_Store` always is).

- `python-wheels: true` builds the maturin Python extension module as an abi3 wheel for
  `linux-x86_64` (`manylinux_2_28`, with `linux-packages` installed and shared libraries such as BLAS
  copied into the wheel) and attaches it. The run fails if the wheel is not abi3 (enable pyo3's
  `abi3-pyXY` feature, so one wheel serves every Python from 3.XY on), does not carry the release
  version (use `dynamic = ["version"]` in pyproject.toml so maturin takes it from Cargo.toml), or
  cannot be imported. `python-module` names the module to import (default: the repository name).

These jobs run only on a release, never on a plain push or a pull request.

The `macos-arm64` assets are built on an arm64 Mac, after the release run, with

```sh
./macos-binary.sh <repository directory> <version>
```

It checks out the tag `v<version>` in a temporary worktree and builds what the repository's caller
file asks for, with `MACOSX_DEPLOYMENT_TARGET=13.0` (runs on macOS 13 and newer):

- `binaries: true`: the executable as the `binaries` job does (`build-env`, `build-args`,
  `--release --locked`), packed as `<repo>-<version>-macos-arm64.tar.gz`; reuses
  `target/macos-release/` between releases.
- `python-wheels: true`: the wheel with `uvx maturin`, made self-contained with `delocate-wheel`,
  checked by importing it in a fresh venv; reuses `target/macos-wheel/`. Needs uv.

Each file is attached with `gh release upload --clobber`.

## Installing the Python wheels

Collaborators with read access to the repository install a release's wheel into the active
environment (uv venv, conda env or plain venv) with `gh` and pip or uv:

```sh
gh release download v1.2.3 -R PlanetesLAB/<repo> -p '*.whl' -D /tmp/<repo>-wheels
python -m pip install --find-links /tmp/<repo>-wheels <package>==1.2.3     # pip, also in a conda env
uv pip install --find-links /tmp/<repo>-wheels <package>==1.2.3            # uv
```

`--find-links` picks the wheel for the platform. Repositories can ship an `install-python.sh` that
does this (see limulus).

## Documentation workflow

`.github/workflows/docs.yml` runs `book/build.sh` in the calling repo. That script builds the API reference
(`cargo doc`), the HTML manual (mdBook) and the PDF manual (Sphinx with LuaLaTeX). Warnings fail the run. The three
outputs are uploaded as run artifacts (`api`, `book-html`, `book-pdf`), which only repo members can download.
With `deploy: true` the HTML manual, never the API reference, is also published to GitHub Pages. The caller must
then grant `pages: write` and `id-token: write`. It runs on every push and pull request; it never releases anything.
Move the `v1` tag after adding it, as above.

### Rust API docs on Cloudflare

`.github/workflows/api-docs.yml` builds the selected Cargo library in the calling repository,
uploads the API docs as a GitHub Actions artifact, and optionally deploys that artifact to Cloudflare Workers.
With `book-dir` set, it also builds the mdBook HTML in a separate job and uploads it as a second artifact.
It publishes the crate at `docs.planeteslab.org/<path>/` and modules at `docs.planeteslab.org/<path>/<module>/`.
The build relocates rustdoc's crate directory, adjusts relative links, and adds redirects for the previous
nested URLs. The rustdoc search index and JavaScript retain their generated format. Search result links
that use an old path follow the same redirects as bookmarks. If an old URL is also the canonical URL of
a same-named module, as with `/rendezvous/rendezvous/`, it serves the module.

In the crate repository, add a caller at `.github/workflows/api-docs.yml`. The following example uses
Kappa's settings. Publish the shared workflow to `main` before pushing the callers.

```yaml
name: Documentation

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: docs-${{ github.ref }}
  cancel-in-progress: true

jobs:
  api-docs:
    uses: PlanetesLAB/release-workflows/.github/workflows/api-docs.yml@main
    with:
      package: kappa
      path: kappa
      book-dir: book
      worker: kappa-api-docs-preview
      cloudflare-account-id: ${{ vars.CLOUDFLARE_ACCOUNT_ID }}
    secrets:
      DEPS_TOKEN: ${{ secrets.DEPS_TOKEN }}
      CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
```

- Set `library` if Cargo's library target name differs from the package name with hyphens replaced by
  underscores. Use `workspace: true` to also build the other libraries in a Cargo workspace. The
  shared KaTeX header renders math in rustdoc unless the caller supplies its own `rustdoc-header`.
- Use `all-features: true` for libraries whose optional features can build together on the docs
  runner. `planetes-ext` enables it to document its complex-number aliases and Serde support.
- Citrus sets `macos: true` because its Rust build uses Apple's Accelerate framework and
  `brew-packages: cfitsio` for FITS support. Other API builds and all book builds use Ubuntu.
- For a book, point `book-dir` at a directory with `book.toml` and set `output.html.site-url` to
  `/<path>/`. The Worker is named `<path>-book` and its route is `books.planeteslab.org/<path>/*`.
- For artifact-only builds, omit `worker`, `cloudflare-account-id`, and `CLOUDFLARE_API_TOKEN`. Pass
  `DEPS_TOKEN` for private PlanetesLAB Git dependencies when required.
- For publishing, set `CLOUDFLARE_ACCOUNT_ID` as an Actions variable and `CLOUDFLARE_API_TOKEN` as an Actions
  secret accessible to the calling repository. Deployment runs only on push or manual dispatch on its
  default branch. In Cloudflare, assign `docs.planeteslab.org/<path>/*` to the selected Worker and ensure the
  `docs` and `books` hostnames have proxied DNS records. Create one proxied placeholder record per
  hostname used, then add each path as a Worker route in Cloudflare.
- When onboarding a crate, verify its landing page, open a module and a source link, and follow a
  search result. Visit an old nested URL to verify that it redirects to the corresponding shorter URL.

### Deploying the PlanetesLAB sites

1. Push this repository before the crate changes. The shared workflow and rustdoc logo are on `main`.
2. Give the seven caller repositories access to the Actions variable and secret above. Push the callers
   to their default branches and check the **Documentation** runs. Citrus, Kappa, and Spectre each
   produce a native mdBook site as well as rustdoc. [codata's API docs](https://docs.rs/codata/latest/codata/)
   are hosted on docs.rs.
3. Keep the existing proxied `docs` DNS record. Add a proxied `AAAA` record named `books` with
   address `100::` if that hostname has no record. In **Workers & Pages**, assign these routes:

   | Worker | Route |
   | --- | --- |
   | `kappa-api-docs-preview` | `docs.planeteslab.org/kappa/*` (existing) |
   | `<path>-api-docs` | `docs.planeteslab.org/<path>/*` for citrus, planetes-ext, rendezvous, spectre, suitesparse, sundials |
   | `<path>-book` | `books.planeteslab.org/<path>/*` for citrus, kappa, spectre |

4. Verify the seven API landing pages and the three books on their public hosts, then push Quartz
   on `v5`. The Quartz changes update the Software Suite links and remove the old book pages
   and `mdbook-nav`. The old book and chapter URLs can return 404.
5. Confirm that the new rustdoc logo loads, then delete the retired `PlanetesLAB/documentation`
   repository in GitHub.

### Documentation indexes

The [API index](landing-pages/docs/src/index.md) and [books index](landing-pages/books/src/index.md)
are single-page mdBook sites using its built-in Rust and Ayu themes. Update their lists when a site
is added or retired.
Give this repository access to the `CLOUDFLARE_ACCOUNT_ID` Actions variable and
`CLOUDFLARE_API_TOKEN` Actions secret. The **Documentation indexes** workflow publishes both
Workers on changes to the indexes on `main`. You can also run it manually.

After the first deploy, add these fallback routes in the Cloudflare dashboard:

| Worker | Route |
| --- | --- |
| `docs-index` | `docs.planeteslab.org/*` |
| `books-index` | `books.planeteslab.org/*` |

Retain the existing crate and book routes. Cloudflare selects the more specific route for each
crate or book. The fallback Workers also redirect crate paths without a trailing slash using the
`_redirects` files next to the index sources. Update those files when adding or retiring routes.
Verify both host roots and at least one crate path with and without a trailing slash on each host.
