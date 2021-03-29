Currently, the Topic Selection Engine's topic message only contains the main speaker for a dialogue. However, when initialising a dialogue in the Unity Scene and in the Dialogue and Argumentation Framework, we also need to know which other speakers will have a role.
Therefore, you need to add the other speakers in your dialogue to the topic message.

This page contains some short documentation for the hack that for now can be used for that.

The TSE's topic message is instantiated from the [`ServiceController`](https://github.com/AgentsUnited/topic-selection-engine/blob/master/src/main/java/eu/agentsunited/topicselectionengine/controller/ServiceController.java)-class ({TSE}/controller). 
You can add the additional speakers for specific topics in the [`generateTopicMessage`](https://github.com/AgentsUnited/topic-selection-engine/blob/93e6bd0502738fa53f3abfcb9e470ac1a6d74ba9/src/main/java/eu/agentsunited/topicselectionengine/controller/ServiceController.java#L93) function.
There is already some code there from the demonstrator, which does this for the demonstrator dialogues. 
You can make the following changes: 
* You can add the Agent's name to the message or change their name to match your agent. Lines 99-117 show how to do this. 
* You can add additional speakers to the topic message for a specific topic. Lines 131-141 show how to do this. 
* In lines 143-254 we add additional parameters to the message, that you probably won't need (old code for the demonstrator - the Filstantiator was a predecessor of the Utterance Generator - but these lists of parameters can be empty for new projects).
* Lines 256-261 make sure that additional participants at least have an empty set of those parameters. 
* Finally, in Lines 263-265 the message is generated and returned.