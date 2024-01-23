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

When running `act`, it will expect the current directory to be a checked-out repository, so it is best to run against a separate cloned repo so that any changes don't mess up your local development repo. After that:

```
gh auth login

cd <path-to-hyperion-repo>

gh help act

```

For information on available workflow actions, consult github workflow documentation:
https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows


