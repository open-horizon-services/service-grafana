# service-grafana


This is an Open Horizon configuration to deploy a vanilla instance of the open-source [Grafana](https://grafana.com/docs/grafana/latest/setup-grafana/installation/docker/) software.  The Grafana UI is designed to run in a web browser, so you will need to navigate to <http://localhost:3000/> to use the software once it has been deployed.

## Service Structure

This service follows the standard Open Horizon service structure created by `hzn dev service new`. All service definition files are organized in the `horizon/` directory:

```
service-grafana/
├── horizon/
│   ├── dependencies/             # Service dependencies (if any)
│   ├── deployment.policy.json    # Deployment policy (for publishing to Exchange)
│   ├── hzn.json                  # HZN CLI configuration with metadata variables
│   ├── node.policy.json          # Example node policy
│   ├── service.definition.json   # Core service definition
│   ├── service.policy.json       # Service policy for policy-based deployment
│   └── userinput.json            # User input variable values
├── Makefile                      # Build and deployment automation
└── README.md                     # This file
```

## Prerequisites

**Management Hub:** [Install the Open Horizon Management Hub](https://open-horizon.github.io/quick-start) or have access to an existing hub in order to publish this service and register your edge node.  You may also choose to use a downstream commercial distribution based on Open Horizon, such as IBM's Edge Application Manager.  If you'd like to use the Open Horizon community hub, you may [apply for a temporary account](https://wiki.lfedge.org/display/LE/Open+Horizon+Management+Hub+Developer+Instance) and have credentials sent to you.

**Edge Node:** You will need an x86 computer running Linux or macOS, or a Raspberry Pi computer (arm64) running Raspberry Pi OS or Ubuntu to install and use Grafana deployed by Open Horizon.  You will need to install the Open Horizon agent software, anax, on the edge node and register it with a hub.

**Optional utilities to install:**  With `brew` on macOS (you may need to install _that_ as well), `apt-get` on Ubuntu or Raspberry Pi OS, `yum` on Fedora, install `gcc`, `make`, `git`, `jq`, `curl`, `net-tools`.  Not all of those may exist on all platforms, and some may already be installed.  But reflexively installing those has proven helpful in having the right tools available when you need them.

## Installation

Clone the `service-grafana` GitHub repo from a terminal prompt on the edge node and enter the folder where the artifacts were copied.

  NOTE: This assumes that `git` has been installed on the edge node.

  ``` shell
  git clone https://github.com/jwende/service-grafana.git
  cd service-grafana
  ```

Run `make clean` to confirm that the "make" utility is installed and working.

Confirm that you have the Open Horizon agent installed by using the CLI to check the version:

  ``` shell
  hzn version
  ```

  It should return values for both the CLI and the Agent (actual version numbers may vary from those shown):

  ``` text
  Horizon CLI version: 2.30.0-1491
  Horizon Agent version: 2.30.0-1491 
  ```

  If it returns "Command not found", then the Open Horizon agent is not installed.

  If it returns a version for the CLI but not the agent, then the agent is installed but not running.  You may run it with `systemctl horizon start` on Linux or `horizon-container start` on macOS.

Check that the agent is in an unconfigured state, and that it can communicate with a hub.  If you have the `jq` utility installed, run `hzn  list | jq '.configstate.state'` and check that the value returned is "unconfigured".  If not, running `make agent-stop` or `hzn unregister -f` will put the agent in an unconfigured state.  Run `hzn  list | jq '.configuration'` and check that the JSON returned shows values for the "exchange_version" property, as well as the "exchange_api" and "mms_api" properties showing URLs.  If those do not, then the agent is not configured to communicate with a hub.  If you do not have `jq` installed, run `hzn  list` and eyeball the sections mentioned above.

NOTE: If "exchange_version" is showing an empty value, you will not be able to publish and run the service.  The only fix found to this condition thus far is to re-install the agent using these instructions:

``` shell
hzn unregister -f # to ensure that the  is unregistered
systemctl horizon stop # for Linux, or "horizon-container stop" on macOS
export HZN_ORG_ID=myorg   # or whatever you customized it to
export HZN_EXCHANGE_USER_AUTH=admin:<admin-pw>   # use the pw deploy-mgmt-hub.sh displayed
export HZN_FSS_CSSURL=http://<mgmt-hub-ip>:9443/
curl -sSL https://github.com/open-horizon/anax/releases/latest/download/agent-install.sh | bash -s -- -i anax: -k css: -c css: -p IBM/pattern-ibm.helloworld -w '*' -T 120
```

## Usage

To manually run Grafana locally as a test, enter `make`.  This will open a browser window, but it may do so before Grafan is completely ready.  If you get a blank web page, wait about 10 seconds or so and reload the page.  Running `make attach` will connect you to a prompt running inside the container, and you can end that session by entering `exit`.  When you are done, run `make stop` in the terminal to end the test.
The initial user is 'admin' with password 'admin'.

To create [the service definition](https://github.com/open-horizon/examples/blob/master/edge/services/helloworld/CreateService.md#build-publish-your-hw), publish it to the hub, and then form an agreement to download and run Grafana, enter `make publish`.  When installation is complete and an agreement has been formed, exit the watch command with Control-C.  You may then open a browser pointing to Grafana by entering `make browse` or visiting [http://localhost:3000/](http://localhost:3000/) in a web browser.

## Passing configuration to a deployment

There are two different times at which values are set, and they go in different files. Mixing them up is the usual reason a value appears to be ignored.

### Publish-time values (the `$VARIABLES` in `horizon/service.definition.json`)

`horizon/service.definition.json` contains `$VARIABLES` that are substituted from the environment when the definition is published. They come from the `Makefile` (for example `HZN_ORG_ID`, `SERVICE_NAME`, `SERVICE_VERSION`, `ARCH`, `DOCKER_IMAGE_BASE`, `DOCKER_IMAGE_VERSION`, `DOCKER_VOLUME_NAME`) and can be overridden per publish:

```shell
make check      # shows every variable, its default and the rendered definition
DOCKER_IMAGE_VERSION=13.2.4 SERVICE_VERSION=0.1.0 make publish-service
```

Changing the definition itself (image, ports, binds, environment) requires republishing, and a new `SERVICE_VERSION` if the old one is already in the Exchange.

### Agreement-time values (`userInput`)

Values a deployer chooses per node/agreement are declared under `userInput` in `horizon/service.definition.json`. This service currently declares exactly one:

| Name | Type | Default | Used for |
|---|---|---|---|
| `MY_TIME_ZONE` | string | `America/New_York` | Local runs: `make run` passes it to the container as `TZ`. |

The deployer supplies the value in the node policy `userInput` array; `horizon/userinput.json` in this repo uses the same shape for `make deploy-check` and manual testing. Edit the `value` there, e.g.:

```json
{
    "name": "MY_TIME_ZONE",
    "value": "Europe/Berlin"
}
```

**Known gap:** `MY_TIME_ZONE` is declared but is not referenced anywhere in the `deployment` section of `horizon/service.definition.json`, so in a Horizon deployment it is recorded but never reaches the container. Local `make run` does pass it (`-e TZ=$(MY_TIME_ZONE)`).

### Passing a new configuration value to Grafana

To get a value into the Grafana process in a Horizon deployment, all three steps are needed:

1. Declare it under `userInput` in `horizon/service.definition.json` (copy the `MY_TIME_ZONE` entry and rename it).
2. Reference it from the deployment `environment` array, for example closing the gap above with `"TZ=$MY_TIME_ZONE"`, or a Grafana setting such as `"GF_SECURITY_ADMIN_PASSWORD=$GRAFANA_ADMIN_PASSWORD"`. Declare config you do *not* want deployers to choose directly in the definition/environment instead, not as `userInput`.
3. Republish with a bumped `SERVICE_VERSION` (`make publish-service`), then set the value per node (node policy `userInput`, or `horizon/userinput.json` for deploy-check).

For a purely local test the equivalent is a `make` variable: `MY_TIME_ZONE=Europe/Berlin make` (see `make check`).

Note that `userInput` environment values only cover settings the Grafana image reads from its environment. Pre-connecting a data source or pre-loading a dashboard is **not** an environment value: it needs Grafana provisioning files mounted into the container (a `binds` entry plus `GF_PATHS_PROVISIONING` pointing at it). The current definition mounts only the data volume (`$DOCKER_VOLUME_NAME:/var/lib/grafana`), so provisioning requires definition changes — a new bind and the provisioning files — not just a `userInput` value.

## Keeping the pinned Grafana version current

`.github/workflows/check-grafana-release.yml` runs daily (06:17 UTC, and on manual `workflow_dispatch`) and compares the `DOCKER_IMAGE_VERSION` pinned in the `Makefile` against the newest candidate tag on Docker Hub (`grafana/grafana`). Candidate tags are `X.Y.Z` and `X.Y.Z-security-NN` only; `nightly`, minor aliases and `-slim`/`-ubuntu`/`-distroless` variants are ignored, and a security build on an older release line does not count as newer.

When a newer release exists it opens exactly one issue labelled `grafana-update` (titled "Update pinned Grafana version to X.Y.Z", or prefixed `Security:` for security builds). That issue is the only notification. A newer plain release edits the existing issue in place; a security release opens a new issue and closes the older one as superseded. The run fails visibly if the pin is not a version tag (for example still `latest`) or Docker Hub cannot be reached.

Note: GitHub disables scheduled workflows in public repositories after 60 days without repository activity; re-enable the workflow if the daily run stops.

## Advanced details

### Debugging

The Makefile includes several targets to assist you in inspecting what is happening to see if they match your expectations.  They include:

`make log` to see both the event logs and the service logs.

`make check` to see the values in your environment variables and how they compare to the default values.  It will also show the service definition file with those values filled in.

`make deploy-check` to see if the properties and constraints that you've configured match each other to potentially form an agreement.

`make test` to see if the web server is responding.

`make attach` to connect to the running container and open a shell inside it.

> **Note** The Grafana container by default runs in un-privileged mode, but it may require privileged conditions in certain cases. In that case you can manually add "--privileged" flag in the Makefile under `docker-run` command.

### All Makefile targets

* `default` - init run browse
* `init` - optionally create the docker volume
* `run` - manually run the container locally as a test
* `browse` - open the UI in a web browser
* `check` - view current settings
* `stop` - halt a locally-run container
* `dev` - manually run it locally and connect to a terminal in the container
* `attach` - connect to a terminal in the container
* `test` - request the web UI from the terminal to confirm that it is running and available
* `clean` - remove the container image and docker volume
* `distclean` - clean (see above) AND unregister the node and remove the service files from the hub
* `build` - N/A
* `push` - N/A
* `publish-service` - Publish the service definition file to the hub in your organization
* `remove-service` - Remove the service definition file from the hub in your organization
* `publish-service-policy` - Publish the [service policy](https://github.com/open-horizon/examples/blob/master/edge/services/helloworld/PolicyRegister.md#service-policy) file to the hub in your org
* `remove-service-policy` - Remove the service policy file from the hub in your org
* `publish-deployment-policy` - Publish a [deployment policy](https://github.com/open-horizon/examples/blob/master/edge/services/helloworld/PolicyRegister.md#deployment-policy) for the service to the hub in your org
* `remove-deployment-policy` - Remove a deployment policy for the service from the hub in your org
* `agent-run` - register your agent's [node policy](https://github.com/open-horizon/examples/blob/master/edge/services/helloworld/PolicyRegister.md#node-policy) with the hub
* `publish` - Publish the service def, service policy, deployment policy, and then register your agent
* `agent-stop` - unregister your agent with the hub, halting all agreements and stopping containers
* `deploy-check` - confirm that a registered agent is compatible with the service and deployment
* `log` - check the agent event logs
