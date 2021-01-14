In this tutorial we will design a new UMA agent, add it to your scene and configure it to be controlled by ASAP. Before starting this tutorial, make sure you have [set up your Unity scene](Configuring-a-new-Unity-project-for-Agents-United) with the required assets and game objects. When completed you can [configure the agent as an actor](Configuring-a-Unity-agent-as-a-dialogue-actor) in one of your DAF or WOOL dialogues.

# Creating an UMA agent

Documentation of the basic concepts is available from the [UMA wiki](http://umadocs.secretanorak.com/doku.php?id=knowledgebase:basic_concepts). UMA agents are generated based on a recipe, which specifies the following aspects:

- DNA: Physical properties of the agent (e.g. size of nose, position of eyes, length of arms, weight, etc.)
- Wardrobe: any default items that are assigned to certain slots on the agent, this includes clothing, accessories, hair, etc.
- Colours: the configurable colours of the agent and any wardrobe items (e.g. shirt/pants colour, hair/eyes/skin colour, etc.)

A recipe is designed for a specific race (Human, Elf, Goblin, etc) and gender (Male or Female) and are generally not interchangeable. By default the UMA package comes with several items of basic clothing, which you can use for free. You can also purchase additional clothing packs on the asset store or design your own.

## Designing the agent's appearance

From within your unity project open this scene that is included in the UMA package: `UMA/Examples/DynamicCharacterSystem Examples/UMA DCS Demo - Simple Setup`. This scene can be used to configure an agent's DNA, wardrobe and colours and export the resulting recipe file. When you play the scene you should see a naked agent and some buttons. 

[[images/unity/uma-simple-setup.png]]

Customize your agent with the buttons and sliders. When you are satisfied with your agent, keep the scene playing and continue to the next step.

[[images/unity/uma-simple-setup-2.png]]

## Exporting the recipe

With the scene still playing, select the `UMADynamicCharacterAvatar` in the project hierarchy.

[[images/unity/uma-save-recipe.png]]

Then from Unity main menu select `UMA -> Load and Save -> Save DynamicCharacterAvatar(s) asset (optimized)` and save the asset somewhere in your project's Assets folder (you should probably give it an easily recognisable name like `agent fdkjfd final FINAL 2 (copy).asset` or `my_first_agent.asset` so you can find it back again later). You can now stop the scene.

[[images/unity/uma-save-recipe-2.png]]

# Adding an UMA agent to your scene

Now open your own scene again. Drag the prefab `unity-assets/Prefabs/DynamicCharacterAvatar` to your scene hierarchy. You should now see a grey outline of an agent appear in the scene. 

[[images/unity/uma-in-scene.png]]

A new game object `DynamicCharacterAvatar` has been created in your project hierarchy with several components:

**Dynamic Character Avatar**<br>
This is the core UMA script that loads the agent when the game runs. It relies on the `UMA_DCS` game object being present in your scene.

- Make sure that the `Active Race` matches the race of your recipe (HumanMaleDCS or HumanFemaleDCS)
- Select your customised agent recipe in `Advanced Options -> Uma Recipe`

**Dynamic UMA Skeleton**<br>
This maps the UMA skeleton onto the skeleton representation of an ASAP agent. You do not need to change this.

**UMA Bone Pose Face**<br>
This maps the face bones for facial animations. You do not need to change this.

<a name="basic-character"></a>
**Basic Character**<br>
This component links a specific ASAP agent to this UMA agent. It listens for joint rotations from the ASAP Realizer which it translates to the corresponding joints on the UMA skeleton.

- The `Agent Id` is the crucial mapping between ASAP and UMA. The ID that you set here must match a corresponding ASAP characterID that you [configure in the intent planner module](Configuring-a-Unity-agent-as-a-dialogue-actor). Enter something memorable like `MY_FIRST_AGENT`.

Now you can play your scene and you should see your agent standing there.

[[images/unity/uma-in-scene-2.png]]

# Next steps

- [[Configuring a Unity agent as a dialogue actor]]