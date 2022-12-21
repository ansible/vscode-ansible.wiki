# MacOS Troubleshooting

In order to be able to use containers on MacOS, you need to be sure that you installed podman correctly, as the default options will not grant you a podman that can mount volumes, something that we rely on.


## 1. Install podman

If you do not already have brew, follow instructions from [brew.sh](https://brew.sh/) as installing and configuring it is outside our scope. We also install `jq` as we later need it to ease the editing of the VM configuration.

```shell
brew install podman jq
```

## 2. Create a podman machine with special options

If you already had a machine created, you should stop it and remove it as it will mostly likely not work.

```shell
# if you already have an older podman machine
podman machine stop || true
podman machine rm || true

# create a new VM with custom settings
podman machine init --cpus=4 --memory=4096 -v $HOME:$HOME -v /private/tmp:/private/tmp -v /var/folders/:/var/folders/
```

* Feel free to tune the `cpus` and `memory` to your system needs, likely 2 cpu and 2048 should also be enough
* The 3 volume mounts are critical, as `ansible-runner` needs all of these in order to start execution environments

## 3. Correct podman machine mount types

Due a [known bug with podman](https://github.com/containers/podman/discussions/16102#discussioncomment-3839390) you need to edit the VM configuration to change `security_type` of the volume mounts to `none`.

```shell
sed -i '' 's/security_model=mapped-xattr/security_model=none/' $(podman machine inspect | jq --raw-output '.[0].ConfigPath.Path')
```

## 4. Start podman machine

```shell
podman machine start
```

## Things to remember

- As running `podman machine info` will not tell you the options used for creating that machine, the only way to establish if your existing podman machine supports volume mounts, is to attempt to do some.
- You will not be able to mount directories outside your MacOS home directory, so don't try to open workspaces hosted on other disks or network drivers, as podman will not be able to mount them.

## How to test that podman supports volume mounts

```bash
# test 1, default mounting options:
podman run -v $PWD:$PWD -it bash bash -c "[ -w $PWD ] && echo 'Mounts working' || { echo 'Mounts not working'; exit 1; }"
# test 2, with z (historically needed by podman on macos)
podman run -v $PWD:$PWD:z -it bash bash -c "[ -w $PWD ] && echo 'Mounts working' || { echo 'Mounts not working'; exit 1; }"
```

If mounts are not working, you will have to recreate your podman machine (VM) with the correct mount options. First remove it using `podman machine rm` and after this go to step 2.

## Is rootfull needed?

It is not clear yet if we have any reasons to set rootfull mode, but this is how you enable it
```
podman machine set --rootful
```
