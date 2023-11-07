These notes are aimed at anyone who wants to get more involved in Hyperion development, likely DLS staff. As such it is mostly aimed at people that are not necessarily familiar with GitHub workflows and Python 3 development.

## Development Environment
This codebase is public so you are free to clone it without any privileges. However, if you wish to make edits you must first have a GitHub account.

To get started with developing Hyperion, do the following:
* Clone this repo `git clone git@github.com:DiamondLightSource/hyperion.git`
* Use the instructions in the [README](https://github.com/DiamondLightSource/hyperion#development-installation) to get a dev environment set up


**Nb.** If you have a new system or have not connected to github with ssh before, you may get the following error message:

```
git@github.com: Permission denied (publickey).
```

in which case you need to set up ssh access to github with instructions here: [ssh](https://docs.github.com/en/authentication/connecting-to-github-with-ssh)

You can now use your chosen IDE to develop with, however vscode is the recommended IDE. This can be used at DLS by running:
```bash
cd /where/this/project/is
module load vscode
code ./.vscode/hyperion.code-workspace
```
* You should then be able to run the unit tests in vscode by going to the testing panel and pressing the run all button in the top right (note the system tests will not necessarily pass at this point but all unit tests should):
![image](https://user-images.githubusercontent.com/10086797/198995115-6e548105-7d54-485d-aab8-ed8856b719d6.png)
* Note that because Hyperion makes heavy use of [Dodal](https://github.com/DiamondLightSource/dodal) the workspace specified above contains both repos. On first running vscode you may need to change the interpretter that `dodal` is using to be the same as the Hyperion one (`.venv/bin/python`), see [here](https://code.visualstudio.com/docs/python/environments#_select-and-activate-an-environment) on how to do this.

There are then two ways of making edits to the code:
* For people making the occasional edits you can make a [fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/about-forks) and submit a PR through that
* For people working regularly on the codebase get in touch through Slack with your GH username and you can be added to the contributors list

When writing code, particularly as a regular developer, you should follow the [documented workflow](Developer-Workflow). This workflow is mostly based of the [GH Workflow](https://docs.github.com/en/get-started/quickstart/github-flow) and is a little different from the gerrit flow.

## Beamline Deployment
See [here](https://github.com/DiamondLightSource/hyperion/wiki/Creating-a-release-and-deploying-it#deploying-a-release) for instructions on deploying a new version of Hyperion. It can then be run by running the [run_hyperion.sh](https://github.com/DiamondLightSource/hyperion/blob/main/run_hyperion.sh) script from the beamline control machine as `gda2`. Alternatively, if the beamline is already running Hyperion you can just call `hyperion_restart()` from the GDA Jython console. For GDA to talk to Hyperion it needs to be switched to [this change](https://gerrit.diamond.ac.uk/c/gda/gda-mx/+/36713) and a server restart. Subsequently any Xraycentring gridscans run by GDA will use Hyperion. Details on where the logs are and other info for debugging Hyperion as a reasonably well informed user can be found [here](https://confluence.diamond.ac.uk/display/MXGDA/User+Docs).

## Background on Bluesky
The written [Bluesky tutorial](https://nsls-ii.github.io/bluesky/tutorial.html) or the [interactive one](https://mybinder.org/v2/gh/bluesky/tutorials/main) are good places to start on on how to use Bluesky, which Hyperion uses for the actual logic of how to do a scan. The other infrastructure that Hyperion uses is:
* [Flask](https://flask.palletsprojects.com/en/2.2.x/) for communication between GDA<->Hyperion
* [dataclasses_json](https://pypi.org/project/dataclasses-json/) is used to convert parameters passed to Hyperion into Python [dataclasses](https://docs.python.org/3/library/dataclasses.html)
* Hyperion attaches [callbacks](https://nsls-ii.github.io/bluesky/callbacks.html) to the Bluesky plan to perform communications with outside services:
    * [nexgen](https://github.com/dials/nexgen) for writing NeXus files
    * [ispyb](https://github.com/DiamondLightSource/ispyb-api) for registering collections into the database
    * [zocalo](https://github.com/DiamondLightSource/python-zocalo) for triggering analysis and receiving results

Hyperion uses many of the modern features of Python 3. In particular you should take some time to review:
* [Generators](https://realpython.com/introduction-to-python-generators/) - all Bluesky plans are generators
* [Decorators](https://realpython.com/primer-on-python-decorators/) - there are a number of helper decorators in Bluesky, in general Hyperion tends not to use them to increase readability but they could be used
