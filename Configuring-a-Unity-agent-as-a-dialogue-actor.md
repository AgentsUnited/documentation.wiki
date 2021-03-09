In this tutorial you will set up the [intent planner](https://github.com/AgentsUnited/intent-planner) to link an agent in your Unity scene with an actor in your DGEP or WOOL dialogue. In this way, the actor's speech and gestures will be carried out by the agent as the dialogue progresses. 

We assume you have [set up your Unity scene](Configuring-a-new-Unity-project-for-Agents-United) and have [added an UMA agent and configured it for ASAP](Adding-an-ASAP-agent-to-a-Unity-scene). Furthermore, we assume you have downloaded and [built the intent planner](https://github.com/AgentsUnited/intent-planner#build) module and [have DAF running](https://github.com/AgentsUnited/daf).

# Configuring ASAP to control your Unity agent

Internally, ASAP has a representation of multiple active agents and their positions relative to each other. It uses this information to execute and synchronise multi-agent behaviours in a coherent way. We need to make sure that the ASAP Realizer is aware of our agent in the Unity scene. 

ASAP agents are initialised through an "agentspec" file, an XML configuration file that specifies various properties of the agent. In Agents United we store the agentspec files in [`/intent-planner/resource/MultiAgentSpecs/uma`](https://github.com/AgentsUnited/intent-planner/tree/master/resource/multiAgentSpecs/uma). 

For your agent you need to copy one of the existing xml files as a starting point. Copy `UMA1.xml` and rename it to something that you can remember (e.g. `MY_FIRST_AGENT.xml`). You can now [configure certain aspects of your agent](https://github.com/AgentsUnited/intent-planner#asap-agents), like its text-to-speech voice and the supported gestures.

Now we must tell ASAP to load your agentspec file during startup. The default launch configuration file is [`resource/couchlaunch.json`](https://github.com/AgentsUnited/intent-planner/blob/master/resource/couchlaunch.json). Open this file, remove the existing agent specs and add your own: 

```json
{
	"instance": "MY ASAP",
	"agents": [
		{ "charId": "MY_FIRST_AGENT", "spec": "multiAgentSpecs/uma/MY_FIRST_AGENT.xml"}
	]
}
```

The `charId` (character ID) must match the `Agent Id` of the Unity UMA agent, which is [configured](Adding-an-ASAP-agent-to-a-Unity-scene#user-content-basic-character) in the `Basic Character` component of your Unity scene's  `DynamicCharacterAvatar` game object.

## Verify if it works

Now we should verify that the UMA agent in your Unity scene is indeed connected to the ASAP Realizer, and that its behaviour can be controlled correctly.

First, open a terminal or command prompt and navigate to the root of your `intent-planner` directory. Enter the following command to start the ASAP Realizer:

```
ant run -Drun.main.class=eu.couch.hmi.starters.AsapCouchStarter -Dlogback.configurationFile=logconf.xml -Drun.argline="-audioport 6669 -launchspecfile couchlaunch.json"
```

> **_NOTE:_**  [`ant`](https://ant.apache.org/manual/install.html) is an external tool that downloads required dependencies and launches the program with the necessary parameters. Ant should already be available on your PC if you followed the [build instructions](https://github.com/AgentsUnited/intent-planner#build) for the intent planner.

This launches ASAP and tells it to send audio on port 6669, and to load all the agents that are defined in the `couchlaunch.json` file that you edited earlier. ASAP now tries to connect to Unity to figure out which agents are present.

Next, play your unity scene and wait for your agent to appear. You will notice that ASAP and Unity now exchange information about the agent, like the number of bones in its skeleton and face. Your terminal that is running ASAP should look similar to this:

[[images/asap/asap-console-unity-connected.png]]

Your console in Unity may have some warnings but you should not see any errors at this point:

[[images/unity/unity-console-asap-connected.png]]

Note that your agent looks pretty much the same as it did before and is not yet doing anything particularly interesting. Now, we need to send some behaviour commands to your agent. Leave everything running, load a new command prompt or terminal and navigate to the root of your `intent-planner` directory. Enter the following command:

```
ant run -Drun.main.class=eu.couch.hmi.starters.BmlWindowStarter -Drun.argline="-title \"ASAP BML CONTROL\" -requesttopic COUCH/BML/REQUEST/ASAP -feedbacktopic COUCH/BML/FEEDBACK/ASAP -scriptdir couchdemobml"
```

A small graphical window should appear where you can enter some [BML commands](https://projects.cs.ru.is/projects/behavior-markup-language/wiki). Copy and paste the following code and press `PLAY`. Note that your agent's ID is referenced in the `characterId` attribute of the `<bml>` node.

```xml
<bml id="bml1" xmlns:bmlt="http://hmi.ewi.utwente.nl/bmlt" xmlns="http://www.bml-initiative.org/bml/bml-1.0" characterId="MY_FIRST_AGENT">
	<gesture id="behaviour1" lexeme="wave" start="2"/>
	<speech id="speech1" start="behaviour1:start+1"><text>Hello world!</text></speech>
</bml>
```

SUCCESS! Your agent should wave and speak "hello world". If it does not, check the various console windows for any errors. 

You can leave Unity and ASAP running while you continue to the next step.

Potential issue #1: If errors are mentioning that you could not connect, make sure that [DAF is running](https://github.com/AgentsUnited/daf#build-and-run).

Potential issue #2: If you cannot find any errors in the various console windows, and you checked all the changes you made for spelling errors, and it is still not working, it might be an issue with [the Microsoft Speech API TTS](https://github.com/hmi-utwente/HmiASAPWiki/wiki/MS-API-Voices). Check all the tips there or configure your agentspec to [use MaryTTS](https://github.com/AgentsUnited/intent-planner#asap-agents) instead.

[[images/unity/hello-world.png]]

# Linking your agent to an actor in the dialogue

In the Agents United platform the [intent planner](https://github.com/AgentsUnited/intent-planner) module is responsible for connecting various other modules together, in order to orchestrate running a dialogue. Now we will add your agent to the intent planner and configure it to execute the moves of an actor in a dialogue.

By default, the scripts for the intent planner are located in [`intent-planner/resource/couchtemplates`](https://github.com/AgentsUnited/intent-planner/tree/master/resource/couchtemplates). The scripts responsible for loading the actors and linking them to agents are in `DialogueLoader.xml`. Open that file and look for the node `<is name="dialogue">`, which contains the dialogue configuration. The `availableActors` contains a list of all actors and their agent representation. In most cases you will have a "User" actor and several agent-actors. Now add your agent and link it to an actor in your dialogue (e.g. "MrBean"):

```
"MrBean": { "bml_name":"MY_FIRST_AGENT", "engine":"ASAP", "identifier":"MY_FIRST_AGENT", "dialogueActorClass":"UIControllableActor", "priority": 0.5 }
```

The `bml_name` and `identifier` must match the character ID of the ASAP agent (and equivalent the `Agent Id` in Unity). Since our agent is controlled by the ASAP Realizer, we enter `ASAP` as the `engine`. The property `"dialogueActorClass":"UIControllableActor"` indicates that the available moves from an actor should be displayed in the Unity interface.

# Next steps
In this tutorial you have configured the Intent Planner to control your agent in the Unity scene through the ASAP behaviour realiser.
To test your actor you should have an actual WOOL or DGEP dialogue in DAF, and it should be made available through the Topic Selection Engine. Creating and configuring those modules is covered in other tutorials (TODO). 

As a next step, install the [WOOL Editor Desktop](https://github.com/woolplatform/wool/tree/master/html5) and [create your first WOOL dialogue](https://www.woolplatform.eu/documentation/wooleditor/wooleditor-authoring-first-dialogue.php). Then, [install the WOOL Web Services](https://github.com/woolplatform/wool/tree/master/java/WoolWebService) (note: it works with Java 8) and [configure it](https://www.woolplatform.eu/documentation/java/webservice-setup.php) to add a (test) account for an end-user who will interact with your system and add your authored WOOL dialogues. 

Then, make sure you [update your configuration](https://github.com/AgentsUnited/documentation/wiki/Configuring-Intent-Planner-and-DAF-to-connect-with-WOOL-Web-Services) for Intent Planner and DAF.
