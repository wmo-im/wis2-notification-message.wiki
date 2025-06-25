# WMN Release Process

## Overview

The WNM is managed in GitHub as a working area upstream of the WMO publication process.
## Release version convention

The convention used is `x.y.z`, where `x.y.z` is the version (e.g. `2.0.0`)

## Steps

The following steps are taken when creating a WNM release:

1. Update release version in `main` branch
- Edit `standard/index.adoc`
  - update the `:version:` tag/marker
  - update the :copyright: tag/marker (i.e. 2024-2025, 2024-2026, etc.)
- Edit `standard/sections/clause_5_conventions.adoc`
  - NOTE: The schema document will only be published on https://schemas.wmo.int/wnm/x.y.z once the standard has been approved.
- Edit `standard/sections/annex_b_schemas.adoc`
- Edit `kpi/index.adoc`
  - update the `:version:` tag/marker
- Edit `kpi/README.md`
  - WNM schema: https://schemas.wmo.int/wnm/x.y.z/schemas/wis2-notification-message-bundled.json
- Edit `schemas/wis2-notification-message-bundled.json`
  - update the `$id` property
- Commit to `main` branch
  - `git commit -m 'update release version x.y.z' standard/index.adoc kpi/index.adoc schemas/wis2-notification-message-bundled.json`
2. Create release tag
- ensure you are working in the release branch (i.e. `x.y.z`)
  ```bash
  git tag -a x.y.z -m 'tagging release x.y.z'
  git push --tags
  ```

3. Create release zip
```bash
# build specification documents
cd standard
make pdf
cd ../kpi
make pdf
cd ..
# setup release
mkdir -p release/x.y.z
cd release/x.y.z
mkdir examples kpi schemas standard
cd ../..
cp examples/* release/x.y.z/examples
cp schemas/wis2-notification-message-bundled.json release/x.y.z/schemas/wis2-notification-message-bundled.json
cp standard/wis2-notification-message.pdf release/x.y.z/standard/wnm-x.y.z.pdf
mv /tmp/README.txt release/x.y.z
cp kpi/wis2-notification-message-kpi.pdf release/x.y.z/kpi/wis2-notification-message-kpi-x.y.z.pdf
cd release
zip -r wis2-notification-message-x.y.z.zip x.y.z
```

4. Deploy release on schemas.wmo.int server
  - copy zipfile to server
  - cd to directory corresponding to https://schemas.wmo.int/wnm
  - run `unzip wis2-notification-message-x.y.z.zip`

5. Create a release on GitHub.

- Go to https://github.com/wmo-im/wis2-notification-message/releases
- Click 'Draft a new release'
- Under 'Tag Version' add the relevant release tag (x.y.z)
- Release title should be `x.y.z`
- upload zipfile created in Step 3
- add release description
  - click 'Generate release notes' comparing to previous release
- Click 'Publish release'
- Send WMO Secretariat a link to the release