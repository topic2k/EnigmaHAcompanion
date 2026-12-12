# HACS and GitHub releases

[Deutsch](Releases.md) · **English**

This guide covers packaging and publishing. See [installation](Installation.en.md)
for user setup and [development](Development.en.md) for local tests.

## Initial preparation

Commit the project, including `.github/workflows/release.yml`, `hacs.json`,
`package-lock.json` and `custom_components/`, to the default branch of the public
`topic2k/EnigmaHAcompanion` repository. Enable GitHub Actions. The release job uses
the workflow's `contents: write` permission; no extra token or secret is needed.
Organization policies must permit this permission. Version changes go through the
normal pull request process for protected branches; the release job needs permission
to write the release tag. It does not bypass branch or tag rules.

HACS detects `custom_components/enigmaha_companion/`. `hacs.json` selects
`zip_release: true` with the fixed asset name `enigmaha_companion.zip`. Its files
are at the ZIP root because HACS extracts it into the integration directory.
The versioned manual-install ZIP includes `custom_components/enigmaha_companion/`.
Both contain the same complete integration, shared protocol, German and English
translations, and logo. Entity icons come from the installed HA frontend at
runtime; no MDI catalog is shipped.

## Package licenses

All four installation packages include the GPLv2 text in `LICENSE` and the
`GPL-2.0-or-later` grant with a third-party license overview in `NOTICE`, inside
the integration or plugin directory. The IPK also declares
`License: GPL-2.0-or-later` in its metadata.
The HA ZIPs retain `brand/NOTICE` and `brand/LICENSE-enigma2-connect.txt` for
the separately Apache-2.0-licensed branding artwork.
The Poppins font and its OFL license text are development sources only;
the font file is not shipped in the installation packages.

The matching `v<version>` repository tag provides the release's corresponding
source, including build and installation scripts. Keep this source accessible
alongside the packages.

## Reproduce a release from source

`tools/build.py` needs only the Python standard library and builds all packages
from the sources of the `v<Version>` tag:

- **HA packages:** `custom_components/enigmaha_companion/` plus a copy of
  `protocol/enigmaha_protocol/` as the `enigmaha_protocol/` subpackage. The
  integration already imports it relatively (`from .enigmaha_protocol …`).
- **Receiver packages:** `enigma2/Plugins/Extensions/EnigmaHACompanion/` with
  `enigma2/companion/` as `companion/` and a second copy of the protocol as
  `enigmaha_protocol/`. Only in the `companion` modules does the build replace
  `from enigmaha_protocol` with `from ..enigmaha_protocol` so they work below the
  plugin directory. In the source tree, tests find the protocol through
  `protocol/` on `sys.path`.
- Both packages include `LICENSE` and `NOTICE`; `__pycache__` and `.pyc` files
  are skipped. `dist/unpacked/` contains the generated package trees.

Rebuild and compare with a published release, here 1.5.1:

```console
git clone --branch v1.5.1 https://github.com/topic2k/EnigmaHAcompanion.git
cd EnigmaHAcompanion
python3 tools/build.py
mkdir ../release && cd ../release
for file in SHA256SUMS.txt enigmaha_companion.zip enigmaha-companion-ha-1.5.1.zip \
    enigma2-plugin-extensions-enigmahacompanion_1.5.1_all.ipk enigmaha-companion-enigma2-1.5.1.tar.gz; do
  curl -LO "https://github.com/topic2k/EnigmaHAcompanion/releases/download/v1.5.1/$file"
done
cd ../EnigmaHAcompanion/dist
sha256sum --check ../../release/SHA256SUMS.txt
```

The IPK and TAR rebuild byte for byte: the tar archives use sorted paths,
timestamp 0, user and group 0, and gzip without a timestamp. The ZIP files,
however, contain the build time and therefore have different checksums;
`sha256sum` reports them as `FAILED`. Compare
their contents unpacked against the published files:

```console
mkdir -p ../../zip-release ../../zip-local
unzip -q ../../release/enigmaha_companion.zip -d ../../zip-release
unzip -q enigmaha_companion.zip -d ../../zip-local
diff -r ../../zip-release ../../zip-local
```

If `SOURCE_DATE_EPOCH` is set, the build uses that time and permissions `0644`
for all ZIP entries. The release workflow sets it to the commit time. Releases
built this way rebuild byte for byte, including the ZIPs. To do so, run this in
the project root instead of the first `python3 tools/build.py`:

```console
SOURCE_DATE_EPOCH="$(git log -1 --format=%ct)" python3 tools/build.py
```

Without the variable, the previous behavior is unchanged.

An IPK is an `ar` archive containing `debian-binary`, `control.tar.gz` (metadata
and `postinst`) and `data.tar.gz` (plugin files):

```console
mkdir ../../ipk && cd ../../ipk
ar x ../release/enigma2-plugin-extensions-enigmahacompanion_1.5.1_all.ipk
tar -xzf control.tar.gz && cat control postinst
mkdir data && tar -xzf data.tar.gz -C data
diff -r data/usr ../EnigmaHAcompanion/dist/unpacked/enigma2/usr
```

## Start a release

1. Create a working branch and run `python tools/release_version.py --bump patch`
   (or `minor`/`major`). For an explicit version, use
   `python tools/release_version.py --version 1.3.0` instead.
2. Commit the five changed version files, open a PR to `main`, and merge it after
   the required checks pass.
3. Open **GitHub → Actions → Release → Run workflow**, select `main`, and enter the
   same merged version in **Version**. Optionally enable prerelease
   publishing.
4. Choose **Run workflow**.

The preparation script's automatic versioning uses the highest version from
`package.json` and existing `vMAJOR.MINOR.PATCH` release tags. Starting at `1.0.2`,
patch gives `1.0.3`, minor `1.1.0` and major `2.0.0`. Minor resets patch; major
resets minor and patch. The maintainer selects the increment; changes are not
classified automatically.

An explicit version must be at least the project version and higher than every
existing release tag.
Only `MAJOR.MINOR.PATCH` without `v` or suffix is accepted. The prerelease checkbox
sets GitHub/HACS's beta flag and also requires a new version number.

The workflow synchronizes `package.json`, both `package-lock.json` version fields,
the HA manifest, `const.py` and the shared component version in
`protocol/enigmaha_protocol/compatibility.py`, then builds packages and runs Python/frontend
tests. Only then does the separate release job receive write permissions. It
checks SHA256 sums and the tested source tree. The version change must already be
committed to the selected branch; otherwise, the workflow stops. The release job
publishes only the `v<Version>` tag for that tested commit and uploads the tested
packages. If the branch changed during the build, it stops; rerun against the
updated branch. Afterwards, update the local branch with `git pull --ff-only`.

Before the release job runs, a separate job without repository write access checks
the tested packages against `SHA256SUMS.txt` again and creates signed GitHub
artifact attestations (SLSA build provenance) for all five files. It needs only
`id-token: write` and `attestations: write`.

Assets are first uploaded to a draft. The release is published only after all
uploads succeed. Existing tags/releases are not overwritten. Prereleases are
not marked Latest.

| File | Purpose |
| --- | --- |
| `enigmaha_companion.zip` | HACS installation and updates |
| `enigmaha-companion-ha-<Version>.zip` | Manual HA installation |
| `enigma2-plugin-extensions-enigmahacompanion_<Version>_all.ipk` | OpenATV receiver |
| `enigmaha-companion-enigma2-<Version>.tar.gz` | Alternative receiver installation |
| `SHA256SUMS.txt` | Checksums for the four packages |

Users add the repository once as a HACS custom **Integration** and install a
published release. The development branch is hidden because
the build bundles the shared protocol. Enable beta versions in HACS to see
prereleases. Inclusion in HACS's default catalog is a separate process.

## Verify release files

`SHA256SUMS.txt` is part of the same release as the packages. Checksums detect
damaged or mixed-up downloads but do not prove where the files came from on their
own: anyone able to replace the packages could replace the checksum file as well.
Attestations therefore add provenance. They confirm that a file with exactly this
content was built by this repository's release workflow.

In the folder containing the downloaded files, run with the
[GitHub CLI](https://cli.github.com/):

```console
sha256sum --check --ignore-missing SHA256SUMS.txt
gh attestation verify enigma2-plugin-extensions-enigmahacompanion_<Version>_all.ipk --repo topic2k/EnigmaHAcompanion
```

`gh attestation verify` works for every release file, including `SHA256SUMS.txt`.
Add `--signer-workflow topic2k/EnigmaHAcompanion/.github/workflows/release.yml`
to also pin the producing workflow. Attestations are also listed at
<https://github.com/topic2k/EnigmaHAcompanion/attestations>.
Releases published before this step was added have no attestations. During
updates, the receiver still checks size, SHA-256 and package metadata; it does
not check attestations.

## Troubleshooting

- **Run workflow missing:** The workflow file must be on the default branch;
  starting a run requires repository write access.
- **Invalid or low version:** Use `MAJOR.MINOR.PATCH` without a prefix or suffix;
  it must be at least the project version and higher than all existing tags. Enter
  the version already merged to the branch in the release workflow.
- **Branch changed during build:** Rerun the workflow.
- **Release version is not on the branch yet:** Update the version files through a
  PR, wait for the required checks, merge it, and rerun the release workflow with
  the same version.
- **Tag/release already exists:** Increase the version. After a failed publish,
  inspect any remaining draft under Releases. Clean up only a confirmed
  unpublished failed attempt; leave published tags and packages unchanged. If the commit
  version PR was already merged, the number remains reserved; the preparation
  script selects the next version when using automatic versioning.
- **403 publishing:** Check Actions/repository policies for `GITHUB_TOKEN` and
  `contents: write`.
- **HACS cannot find the package:** Check public repository access, a published
  release and `enigmaha_companion.zip`. GitHub-generated source archives lack the
  protocol module added by the build.

## Release notes

The coordinated HACS/IPK workflow offers published stable releases only. The
HACS ZIP, IPK and `SHA256SUMS.txt` must use the names above in the same release.
Keep published assets and checksums unchanged: a started transaction pins its
receivers and target version. Both components must first be installed with the
update feature before the coordinated workflow becomes available.

Revise the automatically generated release notes after the workflow completes.
Include only short summaries of changes, grouped into **General**,
**Home Assistant** (HA only) and **Receiver** (receiver only). Omit empty groups.
Within each group, list user-visible changes first and avoid extensive technical
detail. Highlight backward-incompatible changes separately under **Breaking changes**
and briefly state required migrations or reconfiguration. Keep requirements,
known issues and limitations brief and include them only when they affect usage.
Do not include reports of executed tests, test
results or links to test reports. Store new update and functional test reports
under `.work/`. Use `.local_info/` for files intended for permanent local retention
and leave existing files there. Do not publish either directory.

The project is published. Consider backward compatibility with published versions
and provide required migrations. Briefly describe migrations and any necessary
reconfiguration in the release notes. Do not delete existing user data without
authorization. Continue installing the HA integration and receiver plugin from
the same release.

References: [HACS integration structure](https://www.hacs.xyz/docs/publish/integration/),
[HACS release ZIPs](https://www.hacs.xyz/docs/publish/start/),
[manual workflow runs](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow).
