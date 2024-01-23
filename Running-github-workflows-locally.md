It is possible to run github workflows locally using a tool called Act https://github.com/nektos/act

To do this you will need a local docker instance, and github cli

## Rootless docker

If you are on a Diamond workstation without root, you can install rootless docker:
https://docs.docker.com/engine/security/rootless/
(Click the installation tab "without packages")

```
curl -fsSL https://get.docker.com/rootless > rootless
SKIP_IPTABLES=1 sh ./rootless
systemctl --user status docker

```

You may also need to edit the daemon config  to put the data dir on the scratch folder:
```
vim ~/.config/docker/daemon.json

{
  "data-root": "/scratch/ws/docker/docker-root"
}
```

## Github cli

https://cli.github.com/manual/

If you don't already have it, you can install prebuilt version with conda

https://confluence.diamond.ac.uk/display/SSCC/How+to+use+Conda+at+Diamond

```
module load mamba
mamba create --prefix /scratch/conda/conda-env
conda activate /scratch/conda/conda-env
conda install gh --channel conda-forge
```

Then install `act` into GH cli:
```
conda install gh --channel conda-forge
gh extension install https://github.com/nektos/gh-act
```

## Using

When running `act`, it will expect the current directory to be a checked-out repository, so it is best to run against a separate cloned repo so that your dev repo is the upstream. After that:

```
gh auth login

cd <path-to-hyperion-repo>

gh help act

```

For information on available workflow actions, consult github workflow documentation:
https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows

Changes are written to the overlay file system, to see the "live" working tree, you need to shell into the docker container:

```
docker container ls

CONTAINER ID   IMAGE                            COMMAND               CREATED          STATUS          PORTS     NAMES
80af536078e4   catthehacker/ubuntu:act-latest   "tail -f /dev/null"   21 minutes ago   Up 21 minutes             act-pre-release-workflow-pin-dependency-versions-c2252e748e6f7f7d9c295ad8eb1d5f2231befc8d042db1a7e4d623530c0f859b

docker container exec -t -i 80af536078e4 /bin/bash

```


