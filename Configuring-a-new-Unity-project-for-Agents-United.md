In this tutorial we will create a new Unity project and import the required assets to hook it up with Agents United. Although we have [several Unity demo projects already available](https://github.com/AgentsUnited/unityproject), you may want to start with a fresh project that you can tweak to your needs. After completing this tutorial you can [create new ASAP agents and add them to your scene](Adding-an-ASAP-agent-to-a-Unity-scene).

# Create a new 3D project

From your Unity Hub create a new 3D project. This tutorial was created with Unity 2017 2017.4.40f1 LTS in mind. However, we have also tested with recent Unity 2017.4 LTS and Unity 2019.4 LTS.

(Optional) You should configure Unity to render and play a scene in the background even if the Unity editor does not have focus. This helps when you are debugging issues and have to alt-tab between many open windows. From the main menu go to ` Edit -> Project Settings -> Player -> Resolution and Presentation` and check `Run In Background`.

# Import assets required for ASAP agents

First, download and import 3rd party [UMA 2 (Unity Multipurpose Avatar)](https://assetstore.unity.com/packages/3d/characters/uma-2-unity-multipurpose-avatar-35611) assets into your project. This is the avatar system that is used by ASAP. For Unity 2019 you should try with the latest version available from the asset store. For older Unity versions you can browse through the [older releases](https://github.com/umasteeringgroup/UMA/releases/) to find a compatible version. For Unity 2017.4.40 [UMA v2.8 RC3](https://github.com/umasteeringgroup/UMA/releases/tag/v2.8rc3) seems to work fine.

To integrate UMA with ASAP and Agents United you need to add assets [ASAPToolkitUnity](https://github.com/ArticulatedSocialAgentsPlatform/ASAPToolkitUnity) and [assets-unity](https://github.com/AgentsUnited/unity-assets) to your project. You can download from GitHub and unzip the files manually into your project's `Assets` folder.

Alternatively, if you use Git for your project, you can add the assets as a submodule. Open a terminal and navigate to your project's `Assets` folder. Then add each submodule:

- `git submodule add https://github.com/ArticulatedSocialAgentsPlatform/ASAPToolkitUnity.git`
- `git submodule add https://github.com/AgentsUnited/unity-assets.git`

Open your Unity project and the new assets will automatically be imported. You may see some warnings, but there should be no errors in the console when the import process is done. If you do see errors try to fix them before you continue.

# Import assets required for GRETA agents

TODO: Where to find the required assets

# Configure the essential game objects and scripts

Now we need to add and configure several game objects and scripts to your scene to prepare it for integration with other modules of the full Agents United platform.

## WoZ user interface

A basic Wizard-of-Oz user interface can be shown across the top of the game screen, which shows the various available moves for each agent during the dialogue. Drag the `/unity-assets/Prefabs/UIMiddleware/Canvas` prefab to your scene hierarchy. This creates a new game object "`Canvas`" in your scene, with various nested game objects.

By default the interface connects to UI updates through ActiveMQ running on `localhost:61616`. You can change these properties in the game object `Canvas -> UIMiddlewareMoves` in the component `AMQ Middleware`.

## ASAP Toolkit

The ASAPToolkit connects your UMA agents to a running ASAP Realizer. Drag the `/unity-assets/Prefabs/ASAPToolkit` to your scene hierarchy. This creates a new game object "`ASAPToolkit`" with nested `AudioStreaming` and `BML` objects.

There are several components that you may configure:

- The main `ASAPToolkit` object uses component `UDP Multi Client Middleware` to listen for a stream of avatar joint rotations from ASAP Realizer. By default it listens on localhost on port 6652.
- Audio (e.g. text-to-speech output) is streamed through `ASAPToolkit -> AudioStreaming` using a similar `UDP Multi Client Middleware` component. By default it listens on localhost to port 6669.
- Optionally, you can send BML and receive BMLFeedback directly from your Unity editor. This may be useful for debugging. This is configured in `ASAPToolkit -> BML` which uses component `AMQ Middleware` to connect to a running ASAP Realizer. By default it connects to an ActiveMQ server on localhost.

## UMA DCS

UMA used the Dynamic Character System (DCS) to generate avatars at runtime based on a predefined recipe ([more information](http://umadocs.secretanorak.com/doku.php?id=knowledgebase:dynamic_character_system)). Drag the `UMA/Getting Started/UMA_DCS` prefab to your scene hierarchy. You don't need to edit any settings for now.

## GRETA

TODO: How to configure the ports and the object trackers etc

# Make a basic scene

Now you should probably add some 3D game objects to your scene, like a ground plane, table, chairs etc. There are many great tutorials out there, a good place to start is the official [Unity Learn](https://learn.unity.com/) hub. 

3D models and other assets can be bought and downloaded from the [Unity asset store](https://assetstore.unity.com/), or created in 3D modelling tools like [Blender](https://www.blender.org/). The University of Twente's Interaction Lab has made a growing collection of [open source assets](https://github.com/utwente-interaction-lab/unity-assets) available that are created by students, feel free to use these in your project.

# Next steps

- [[Adding an ASAP agent to a Unity scene]]