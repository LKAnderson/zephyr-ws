# zephyr-ws manifest

Freestanding west manifest for this workspace. This repo is checked out at
`<workspace>/manifest` and is the only tracked git repo at the workspace
level; everything else in the workspace is either west-managed or its own
independent repo.

Workspace layout:

```
zephyr-ws/
  manifest/     <- this repo: west.yml + custom board definitions
  zephyr/       <- cloned by `west update`, pinned in west.yml
  modules/      <- cloned by `west update`, pinned in west.yml
  bootloader/   <- cloned by `west update`, pinned in west.yml
  tools/        <- cloned by `west update`, pinned in west.yml
  build/        <- build output, not tracked anywhere
  apps/         <- each app is its own git repo, cloned here manually
```

## Setting up a fresh workspace

```
west init -l manifest
west update
```

## Apps

Apps are not declared in `west.yml` and are not west projects. Clone each
app's repo directly into `apps/<name>`:

```
git clone <app-repo-url> apps/<name>
```
