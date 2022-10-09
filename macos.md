# MacOS Troubleshooting

In order to be able to use containers on MacOS, you need to be sure that you installed podman correctly, as the default options will not grant you a podman that can mount volumes, something that we rely on.

1. Install podman using brew `brew install podman`
2. Create a podman machine with special options `podman machine init --now --cpus=4 --memory=4096 -v $HOME:$HOME`, the volume mount there is critical as without it, podman will not be able to perform volume mounts.

## Things to remember

- As running `podman machine info` will not tell you the options used for creating that machine, the only way to establish if your existing podman machine supports volume mounts, is to attempt to do some.
- You will not be able to mount directories outside your MacOS home directory, so don't try to open workspaces hosted on other disks or network drivers, as podman will not be able to mount them.

## How to test that podman supports volume mounts

```bash
podman run -v $HOME:/root -it bash bash -c 'test -f /root/.DS_Store && echo "Mounts working" || echo "Mounts not working"'
```

If mounts are not working, you will have to recreate your podman machine (VM) with the correct mount options. First remove it using `podman machine rm` and after this go to step 2.

## Is rootfull needed?

It is not clear yet if we have any reasons to set rootfull mode, but this is how you enable it
```
podman machine set --rootful
```
