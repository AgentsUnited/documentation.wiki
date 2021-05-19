# Introduction

The Topic Selection Engine is a web service that selects and returns a new topic for conversation. Originally, this component was developed for a virtual coaching application where each coach (agent) would have their own set of topics. 
After this tutorial, you will have a component that returns a new topic to discuss based on the information that is stored in the WOOL Web Service (WWS) for your user.

_Please note: [Installing the WOOL Web Service](https://www.woolplatform.eu/documentation/java/webservice-setup.php) before starting this tutorial is strongly recommended since the TSE won't work without it._

# Table of contents

[1. Getting started](#1-getting-started)
* [1.1. Technical set-up / installation](11-technical-set-up--installation)
* [1.2. Main classes](#12-main-classes)
* [1.3. Testing and debugging the TSE](#13-testing-and-debugging-the-tse)

[2. Building your own](#2-building-your-own)
* [2.1. Defining a new topic agent](#21-defining-a-new-topic-agent)
* [2.2. Do I want automatic topic selection or scripted topic selection?](#22-do-i-want-automatic-topic-selection-or-scripted-topic-selection)
* [2.3. Building your own](#23-buildingdefining-your-own)
* [2.3.1. Defining your own scripted topic selection](#231-defining-your-own-scripted-topic-selection)
* [2.3.2. Defining your own automatic topic selection](#232-defining-your-own-automatic-topic-selection)

# 1. Getting started

## 1.1. Technical set-up / installation

The code for the TSE can be found [here](https://github.com/AgentsUnited/topic-selection-engine).
There are instructions for setting up the TSE in the ReadMe. You may notice that the installation requirements and process are almost the same as for the WOOL Web Service. This is because the WWS and the TSE used to be part of one larger application. If installing on the same computer, they can both use the same instance of Tomcat.

The TSE needs access to the WWS to work. That is, the TSE uses variables to determine which topic it will return and those variables and their values are stored in the WWS. Therefore, you need to set the path to your installation of the WWS in the TSE’s `gradle.properties` file (the `ceconfigWoolServiceUrl` parameter, for example: `http://localhost:8080/wool/v1/` when using a local host). 

## 1.2. Main classes

_Service manager_

The main class in the TSE is the service manager. If a request is made for a new topic (for a user), the service manager will check if there is an active user service for that user (using the `userId `sent to the endpoint). If there is, it will select it. If there is not, a new user service is created. 

_User service_

A user service handles the topic selection for a specific user. It contains a data controller (used to retrieve variable values from the WOOL Web Service; using the _X-Auth-Token_ send to the endpoint) and one or more Topic Agents. The idea is that each topic agent mirrors a conversational agent in the application that you are building. All agents share the same topic selection algorithm, but since defined topics and settings may differ the resulting topic selection can behave differently for each agent. 

_Topic agent_

As stated above, the idea is that each topic agent corresponds to an agent in your application. A topic agent can have two types of topic representation. We will refer to these as ‘automatic’ and ‘scripted’. 

_Service controller_

In the service controller class, the endpoints for the TSE service are defined. 

## 1.3. Testing and debugging the TSE

Testing for the TSE can be done by accessing the Swagger interface at, for example, `http://localhost:8080/topic-selection-engine`. To use this interface, you need to enter the `X-Auth-Token` for the user account that you are testing with at the top right using the green _Authorize_ button. You get this token by calling the `auth/login` endpoint of the WWS (e.g., using the WWS Swagger interface). The token is then used to access that user’s variable store in the WOOL service. 

The logs for the TSE can be found in the `/log` subfolder of the directory that is defined for the `ceconfigDataDir` in the TSE’s `gradle.properties` file. You can add to these logs from the main classes by adding `logger.info()` lines to the code. For example, `logger.info(e.toString);` can be used to print the actual error message in the catch of a try-catch.

# 2. Building your own

As stated previously, a topic agent in the TSE can be defined to either select topics in an automatic way or from a script. By setting up a topic agent, you can finetune this process to your preferences. 

## 2.1. Defining a new topic agent
The code you pulled from git contains a number of example topic agents, which are used in the demonstrator of the Agents United platform (topic agents to match a set of 5 coaches, specifically). If you go to the `UserService` class (`{TSE}/src/main/java/eu/agentsunited/topicselectionengine/topicselection/UserService.java`), you can see that on lines 44-49 there are a number of `addTopicAgent` lines. The first 5 are agents that will only use the automatic selection mechanism. The last one is an agent that will only do scripted selection. We will go into choosing one or the other in section 2.2. 

To define a new agent you can create a new line here. However, since you probably want to use the `get-new-topic-for-domain` endpoint to request a new topic, this agent will need a unique domain. The available domains are defined in the domain class (`topicselection/model/`), and you can add one there (note that you need to use the full caps domain name when calling the endpoint).

The second parameter for a new topic agent defines the data controller. If you are using the WOOL Web Service, the standard one should be fine. Just set this to `this.datacontroller`. 

The third parameter defines the balance between a scripted or intelligent selection (0-100). This parameter defines the chance at scripted selection, so if you want your agent to only do automatic topic selection you set this to 0, and if you want to do 100% scripted selection you set this to 100. If you set a value in between, the agent will decide which one it will use randomly every time you ask for a new topic. 

Finally, the fourth and fifth parameters are used to set a topic structure (needed for automatic selection) and a topic script (needed for scripted selection). If you set your `scriptedSelectionProbability` to 0, you **need** to have a topic structure. If you set it to 100, you **need** a script. 

## 2.2. Do I want automatic topic selection or scripted topic selection?

There are two ways in which topics can be selected: automatic or scripted. You can let your topic agent use one or a mix of both (as stated in the previous secton, you can set this with the `scriptedSelectionProbability `setting). To help you choose, we will first shortly explain how both approaches work in general.

We will use a working example: Say your virtual coach has dialogues available (as separate WOOL files or dialogue games) for four topics. They can talk about two social topics: _introduction_ and _share a background story_. They can also talk about two coaching topics: _goal-setting_ and _feedback_. 

### 2.2.1. Automatic topic selection
If you decide to implement automatic topic selection, these topics are included in a hierarchical structure (a topic tree), for example: 

![Image of an example topic structure.](https://github.com/AgentsUnited/documentation/blob/master/demonstrator/topic-selection-engine/example_topicstructure.png)

The automatic topic selection algorithm will then start at the top of this structure (‘Start’) and select either Social or Coaching based on their computed relevance (weighted average of that topic’s selection parameters). Then, it will select one of that node’s subtopics in the same way. If there are no further subtopics, that topic is the topic that will be returned as ‘the selected topic’. 

In this automatic topic selection, the relevance of topics will change based on the selection parameters and their values. While each parameter can define a simple rule (e.g., Has the dialogue been completed already? How long has it been since we last gave feedback? Is step data available to give feedback on?), the emergent behaviour from those rules combined can seem quite intelligent.

### 2.2.2. Scripted topic selection

In scripted topic selection, you can define a list of topics that will be discussed sequentially. That is, for example, you can indicate that the ‘Introduction’ topic should be completed first, then the ‘goal-setting’ topic, then the ‘share a background story’ topic and finally the ‘feedback’ topic. 

### 2.2.3. Starting a ‘menu’ dialogue

Alternatively, both automatic and scripted topic selection can be used to start a ‘menu’ dialogue, in which you simply ask users what they want to discuss and their responses linking to different dialogue files. If you define a topic structure or script with a `menu` topic as the only topic, their behaviour will be the same. 

## 2.3. Building/defining your own

### 2.3.1. Defining your own scripted topic selection
For scripted topic selection, you need to define a list of topics and a set of selection parameters. A basic `TopicScript` class can be found in `topicselection/model/`. You can extend this class to define your own script. For an example of such an extension you can look at the `TopicScriptGeneral` class.

In your new class you add topics to a list in a specific order and the TSE will check if they should be selected in that order.

**2.3.1.1. Defining topics**

A new topic can be defined, for example, as follows: 

`TopicNode nodeIntroduction = new TopicNode(TopicName.INTRODUCTION, 0.0, 0.0);`

`nodeIntroduction.setTopic(new Topic(Domain.GENERAL, TopicName.INTRODUCTION));`

`this.topicNodes.add(nodeIntroduction);`

Each topic is represented as a `TopicNode`. This node is given the same name as the topic that it represents (`TopicName`). A `TopicName `is the name of the topic, which is also what will be returned as the selected topic (if the topic is selected). If you want to add new topic names, you can adjust the `TopicName `class, which contains a enumeration of all topic names. 

The two numbers that you add when creating a new `TopicNode` (e.g., 0.0 and 0.0 in the code above) represent an `aprioriValue` and `aprioriWeight`. You can set these to 0.0 (these are used in the automatic topic selection algorithm when calculating a topic’s relevance, so they are not really relevant for scripts).

In addition to the `TopicName`, you also add a `Topic` object to the node that you are defining. This topic has a domain (usually equal to that of the topic agent that you are building the script for) and the previously set topic name.

Finally, you add the node to the list of topic nodes. 

**2.3.1.2 Defining selection parameters**

We need to know if the topics in the list are still relevant to discuss or if they have been discussed. Therefore, we add selection parameters to each topic. For a topic script, we will just add a parameter to check if the dialogue was completed. For example when adding an `is the introduction completed?'-parameter to the Introduction `TopicNode`:

`CategoricalSelectionParameter introductionCompleted = new CategoricalSelectionParameter("paUserCompletedIntroduction", 1.0);`

`introductionCompleted.addToValueMap("true", 0.0);`

`introductionCompleted.addToValueMap("false", 1.0);`

`this.addSelectionParameterToNode(TopicName.INTRODUCTION, introductionCompleted);`

Selection parameters can be continuous (0.0-1.0) or categorical (e.g., true/false, or man/woman/unknown). If the parameter is categorical, we map it to values between 0 and 1 (because computing relevance works with numbers). When defining if a dialogue has been completed, we will use a true/false categorical variable that we add to the node that it is relevant for. In this case, we have defined a ‘introductionCompleted’ parameter to determine if the introduction topic is still relevant and we add it to the introduction topic node. 

Finally, for each parameter that we add to a script or structure, we need to make sure that it’s value will be looked up correctly in the WOOL Web Service. Therefore, we add these parameters to the SelectionParameterMapping class, which translates our internal variable names to the value names that need to be looked up in the WWS. For example, for our ‘introduction completed’ parameter we add: 

`if(parameterName.equals("paUserCompletedIntroduction")) {`

    `if (this.getValueForVariable("paUserCompletedIntroduction").equals("true")) {`

        `valueMap.put(parameterName, "true");`

    `}`

    `else {`

        `valueMap.put(parameterName, "false");`

    `}`

`}`

In this case it might seem too much to map a variable to the same name, but it is be useful when defining variables for automatic topic selection where the same parameter might be used to boost one topic's relevance and restrict another's. 

If you have defined all your topics and selection parameters and you have added your topic agent in the user service, you can test your script through the `get-new-topic-for-domain` endpoint. In our case, we will have added the user’s `X-Auth-Token` to our request, and we will use ‘GENERAL’ as the domain and the user’s email for ‘user’ (please note that that email is only used to keep track of users in the user service; the X-Auth-Token indicates for which user the variables will be retrieved).  

### 2.3.2 Defining your own automatic topic selection

For automatic topic selection, you need to define a topic structure and add selection parameters to each of the topics in that structure. A basic `TopicStructure `class can be found in `topicselection/model/`. You can extend this class to define your own topic structure. Examples can be found in `TopicStructureChronicPain`, `TopicStructureCognition`, `TopicStructurePeer`, `TopicStructurePhysicalActivity` or `TopicStructureSocial`. 

In your new class you will add topics as nodes to a tree-structure and set parameters that influence the selection of each of these topics. The selection parameters and their values (retrieved from the WOOL Web Service) will be used to compute the relevance of a topic. For example, if we have two subtopics for the (obligatory) ‘Start’ node, and topic A has relevance 0.8 and topic B has relevance 0.9, the algorithm will select topic B since it had a higher relevance. 

_Please note: In our example, we state that the topic with the higher relevance will be chosen, but a topic agent has a ‘getExplorationProbability’ function that returns a value between 0-100 (similar to the scriptedSelectionProbability in the user service). This probability represents the exploration-exploitation balance for the automatic topic selection. The probability’s standard value is 0, which means that the default behaviour of a topic agent is to always select the node with the highest relevance (exploitation). If you would set this value to 100, the next topic is selected from a chance distribution that is based on the topics’ relevance (e.g., 8/17 chance at topic A and 9/17 chance at topic B for our previous example). This allows the algorithm to sometimes just select a topic with a bit of randomness (exploration). Since selection is recursively performed per layer in the topic structure, this exploration-exploitation choice is also made when selecting a topic at every layer in the structure._

### 2.4.1. Defining topics

Defining topics for a topic structure goes in a similar manner as when defining them for a script. The main difference is that you also add nodes as subtopics to other nodes. For example:

`TopicNode nodeIntroduction = new TopicNode(TopicName.INTRODUCTION, 0.0, 0.0);`

`nodeIntroduction.setTopic(new Topic(Domain.PHYSICALACTIVITY, TopicName.INTRODUCTION));`

`this.topicNodes.add(nodeIntroduction);`

`this.startNode.addChild(nodeIntroduction);`

### 2.4.2. Defining selection parameters

Defining selection parameters for automatic topic selection is also similar to defining them for scripts. However, for automatic topic selection, you can add as many as you’d like. For example, we can add a variable that increases a topic’s relevance if the introduction has not been completed: 

`CategoricalSelectionParameter introductionCompletedEnabling = new CategoricalSelectionParameter("paUserCompletedIntroductionEnabling", 1.0);`

`introductionCompletedEnabling.addToValueMap("true", 0.0);`

`introductionCompletedEnabling.addToValueMap("false", 1.0);`

`this.addSelectionParameterToNode(TopicName.INTRODUCTION, introductionCompletedEnabling);`

While for other topics, you might want to decrease their relevance if the introduction has not been completed: 

`CategoricalSelectionParameter introductionCompletedLimiting = new CategoricalSelectionParameter("paUserCompletedIntroductionLimiting", 1.0);`

`introductionCompletedLimiting.addToValueMap("true", 1.0);`

`introductionCompletedLimiting.addToValueMap("false", 0.0);`

`this.addSelectionParameterToNode(TopicName.GOALSETTING, introductionCompletedLimiting);`

`this.addSelectionParameterToNode(TopicName.FEEDBACK, introductionCompletedLimiting);`

`this.addSelectionParameterToNode(TopicName.GATHERINFORMATION, introductionCompletedLimiting);`

In your selection mapping, you can retrieve the values for both versions of the 'introductionCompleted' parameter with a joined bit of code:

`if(parameterName.equals("paUserCompletedIntroductionEnabling") || parameterName.equals("paUserCompletedIntroductionLimiting")) {`

    `if (this.getValueForVariable("paUserCompletedIntroduction").equals("true")) {`

        `valueMap.put(parameterName, "true");`

    `}`

    `else {`

        `valueMap.put(parameterName, "false");`

    `}`

`}`

Make sure that you have added all of your topics and parameters (both in the structure and in the parameter mapping), and you have set up a topic agent with your structure in the user service. Once you have done this, you need to redeploy your TSE. Once deployment has finished, you can test your structure through the `get-new-topic-for-domain` endpoint. In our case, we will have added the user’s `X-Auth-Token` to our request (or in the field under 'Authenticate' in the Swagger interface), and we will use ‘PHYSICALACTIVITY’ as the domain and the user’s email for ‘user’.

That’s all for this tutorial. Good luck!