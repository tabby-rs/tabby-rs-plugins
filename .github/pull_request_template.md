<!-- Adding or updating a plugin: fill in the sections below. For other changes, describe them and delete the sections. -->

## Plugin

- Id:
- Repository: <!-- the `repository` of registry/<id>.toml, where the source and the releases are; it cannot change after the first listing -->
- Versions added:
- Release: <!-- link to the release the package is attached to -->

## What it does

<!-- A few lines for the reviewer: what the plugin is for and how it is used. -->

## Capabilities that need a reason

<!-- For each of these the plugin declares, explain why it needs it and what it runs, reads or connects to; delete the ones it does not declare. -->

- `process` (`process_programs`):
- `ssh-exec` (`ssh_programs`):
- `files`:
- `network` with a wildcard in `network_hosts` (`*` or `*.<domain>`):

## Checklist

- [ ] `tabby-plugin check <package>` passes for each package added
- [ ] Each `url` is the package attached to the release, and `sha256` and `size` are those of that file
- [ ] The new versions are higher than those already listed, and the listed versions are unchanged
- [ ] The package is built from the source in the repository at the release's tag
