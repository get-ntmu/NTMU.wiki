This page will go over the process of submitting a pack to the official NTMU repo.

1. Make a fork of the [get-ntmu.github.io](https://github.com/get-ntmu/get-ntmu.github.io) repository.
2. Edit `data/packs.yml` to add the basic metadata about your pack.
3. Create a folder in `data` for your pack, alongside a `pack.yml`, a `thumbnail.png`, and also a `README.md`.
4. Copy your zipped pack to the folder, with the name format `<id>-<version.zip`. (e.g. the pack `gameux` version `1.0.0` would be `gameux-1.0.0.zip`).
5. Submit a pull request to the repository. In the PR, you should state your pack's name and what it does.

## Schema

**packs.yml**:
```yml
  # The pack ID. data must be stored in the data/<id> directory.
- id: example-pack
  # The following data must be the same here and in your pack's pack.yml:
  name: Example Pack
  author:
    username: ghost # GitHub username
    display: John Doe # Name to be displayed
  # Use the same date as the latest version of your pack.
  # Must be expressed in UTC.
  date: 1970/01/01 00:00
```

**Your pack's pack.yml**:
```yml
name: Example Pack
author:
  username: ghost # GitHub username
  display: John Doe # Name to be displayed
# A list of images to display on the pack's page
images:
  - thumbnail.png
# A list of versions. Should be listed newest to oldest, like below.
# Each version needs to have a corresponding ZIP file, which the path of needs to be:
# data/<id>/<id>-<version>.zip
versions:
  - version: 1.0.1
    date: 1970/01/01 00:00
  - version: 1.0.0
    date: 1969/12/31 20:00
```

**Other notes**:
- To display a description on the pack's page, create a README.md file in the pack's directory.
- Each pack needs a thumbnail.png in its directory for the thumbnail on the packs page.

## Updating an existing pack
If you are updating an existing pack, simply:
1. Add the new version to the pack's folder.
2. Update the pack's `pack.yml` file to add the new version (versions should be listed newest to oldest).
3. Update `data/packs.yml` to reflect the date of the pack's new version.