# Contributing

Thanks for wanting to help. Bug reports, ideas and pull requests are all welcome.

## Reporting a bug

Open an issue with:

- what you ran and what you expected
- the last lines of the output, or the `backup.log` file the script writes in the backup folder
  (remove hostnames or anything private first)
- your Podman version (`podman --version`), your distro, and the service type
  (compose, Quadlet or standalone)

## Before a big change

Open an issue first to talk about it. Small fixes can go straight to a pull request.

## Making a change

1. Fork the repo and create a branch.
2. Keep each script a single file with no setup: that is the main idea of the project.
3. Run the checks below. Both must pass.
4. One change per pull request. If it fixes a bug, add a test that fails without the fix.

## Checks

```bash
shellcheck VolumeBackup.sh VolumeRestore.sh tests/tests.sh
bash tests/tests.sh
```

The tests need rootless Podman. Some of them create and remove a throwaway service called
`rtest`. To run only some tests: `bash tests/tests.sh name1 name2`.
