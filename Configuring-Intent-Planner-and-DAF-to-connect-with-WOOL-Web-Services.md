In this tutorial we will configure the [Intent Planner](https://github.com/AgentsUnited/intent-planner) and [DAF](https://github.com/AgentsUnited/daf) components so that they connect to the correct WOOL Web Services (WWS) endpoint.

The WWS is used in Agents United to authenticate an end-user (the person who is interacting with the agents). You can store and retrieve variables and run a specific dialogue for this user. End-users do not use the WWS directly; their interactions with the system (through Unity) are processed by the Intent Planner and DAF, who in turn interface with the WWS to update variables and progress through the WOOL dialogue automatically. 

This tutorial assumes you have downloaded and [built the intent planner](https://github.com/AgentsUnited/intent-planner#build) module and [have DAF running](https://github.com/AgentsUnited/daf). Furthermore, it assumes you have installed and configured [WOOL Web Services](https://www.woolplatform.eu/documentation/java/webservice-setup.php) and the [Topic Selection Engine](https://github.com/AgentsUnited/documentation/wiki/Configuring-your-own-Topic-Selection-Engine-%28TSE%29) on your own machine.

# Configuring the Intent Planner

The HTTP POST and GET endpoints for the WWS are configured in [`intent-planner/resource/couchtemplates/Environment.xml`](https://github.com/AgentsUnited/intent-planner/blob/master/resource/couchtemplates/Environment.xml). At the top of this file is a large JSON configuration in `<is name="env">`. This stores configuration for an array of "environments" (see `env.environmentSpec.environments`) used elsewhere in the intent planner. Each environment is uniquely identified by an `id` field. The `params` field holds additional parameters for each environment, such as various middlewares. Modify the middleware configurations for the following environments that use the WWS:

* Environment `authEnv` does the user authentication. Modify the `params.AuthServiceMiddleware.properties.HTTPRequestURL` to point to your local WWS instance. For example: `http://localhost:8080/wool/v1/auth/login`. Also modify the `params.username` and `params.password` to match the username and password of the end user that you [configured for your WWS](https://www.woolplatform.eu/documentation/java/webservice-setup.php#adding-users) to have them filled automatically in the user interface.
* Environment `skb` stores and retrieves user variables. Modify the `params.set-variables.properties.HTTPRequestURL` and `params.get-variables.properties.HTTPRequestURL` to point to your local WWS instance. For example: `http://localhost:8080/wool/v1/variables`
* Environment `cce` retrieves the next topic from the [topic selection engine](https://github.com/AgentsUnited/topic-selection-engine). Modify the `params.get-new-topic.properties.HTTPRequestURL` to point to your local TSE. For example: `http://localhost:8080/topic-selection-engine/get-new-topic`

These new endpoints should now be loaded the next time you start the intent planner.

(Note: the `authEnv` also has `params.SSOCCEMiddleware` with a `HTTPRequestURL`. This can be ignored since it is not currently used.)

# Configuring DAF

DAF uses the WWS to retrieve variables and to start/progress through a WOOL dialogue. The endpoints are configured as part of the `utterance generator` and `wool` modules within DAF. 

Modify each of the following python files:

* [`daf/daf-core/modules/utterance_generator/src/content/variable_manager.py`](https://github.com/AgentsUnited/daf/blob/master/daf-core/modules/utterance_generator/src/content/variable_manager.py) on [line 8](https://github.com/AgentsUnited/daf/blob/d7ee9fd187a64466f56515ef881aa7b17a6ad8da/daf-core/modules/utterance_generator/src/content/variable_manager.py#L8) modify the variable `_content_location` to point to the local WWS instance. For example: `http://<IP-address>:8080/wool/v1` 
* [`daf/daf-core/modules/wool/src/handlers/request.py`](https://github.com/AgentsUnited/daf/blob/master/daf-core/modules/wool/src/handlers/request.py) on [line 30](https://github.com/AgentsUnited/daf/blob/d7ee9fd187a64466f56515ef881aa7b17a6ad8da/daf-core/modules/wool/src/handlers/request.py#L30) modify the variable `self.server` to point to your local WWS. For example: `http://<IP-address>:8080/wool/v1/dialogue/`

Stop any running instance of DAF (for example by pressing `CTRL+C` in the console window) and start DAF again by double-clicking the [`run.bat`](https://github.com/AgentsUnited/daf/blob/master/run.bat).

## Running DAF and WWS on same machine

If you run Docker on the same machine as the Wool Web Service, you need some additional configuration to allow Docker containers to reach the services running on the host (`localhost` does not work for this). Some relevant StackExchange discussions [here](https://stackoverflow.com/questions/24319662/from-inside-of-a-docker-container-how-do-i-connect-to-the-localhost-of-the-mach) and [here](https://stackoverflow.com/questions/31324981/how-to-access-host-port-from-docker-container/43541732#43541732). What seems to work is to add the following configuration to the `controller`, `dgep`, `wool` and `utterance_generator` containers in [`daf/daf-core/docker-compose.yml`](https://github.com/AgentsUnited/daf/blob/master/daf-core/docker-compose.yml):

```
extra_hosts:
- "host.docker.internal:host-gateway"
```

Then use hostname `host.docker.internal` as the hostname in the WWS endpoint URI, for example `http://host.docker.internal:8080/wool/v1`. You may need to update your firewall on the host to allow network traffic from the Docker containers.