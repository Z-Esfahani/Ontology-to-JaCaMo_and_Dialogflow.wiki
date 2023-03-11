# About Ontology-to-JaCaMo_and_Dialogflow
Having a tool that enables agents to communicate through Dialogflow ([Dial4JaCa](https://github.com/smart-pucrs/Dial4JaCa)), together with the tool which is responsible of making queries on the Ontology file (Onto4JaCa), provides an infrastructure capable of reasoning on what the system knows as a wise agent, before answering to the user.

By translating the requests and responses for the two parties, Dial4JaCa works as a bridge between a chatbot and an expert system. But a lot of hand made encoding is required to make all the components (intents, plans of triggers) of these two parties consistent.

This is time consuming and raises the risk of errors, being entirely manual. Automatising some of these manual steps is the goal of Ontology-to-JaCaMo_and_Dialogflow.

The proposed tool, is responsible of reading the **customised domain-specific ontology**, and of generating the files (**jason agent file and zip file**) to feed the parties.

# Tools and set-ups

* Ontology-to-JaCaMo_and_Dialogflow is implemented in Java language using Eclipse Version 2021-12, and gradle as the builder.

* After installing the jason plugin for Eclipse, [JaCaMo](https://github.com/jacamo-lang/jacamo), Jade, owlapi, and other repositories should be introduced to the build.gradle file in order to develop a MAS system in JaCaMo, which is responsible of reasoning on the Dialogflow requests.

* The ontology is developed in Desktop Protégé 5.5.0, and Dialogflow ES is the platform to build the chatbot agent.

* ngork is used to generate a forwarding URL in order to connect to the local web service.

Thus, Any developer intending to create a reasoning chatbot utilizing Ontology-to-JaCaMo_and_Dialogflow to make the development robust, needs to use the tools below in sequential order:

1. Protégé to make the ontology.

2. Ontology-to-JaCaMo_and_Dialogflow to generate files.

3. Dialogflow to complete chatbot.

4. JaCaMo (that uses Dial4JaCa and Onto4JaCa) to complete the agents.

# Use the generator
## Execute
## Load the Ontology and give path

<img width="543" alt="Onto2ConvInterface1" src="https://user-images.githubusercontent.com/92604734/224511028-bc3a493d-1888-465b-bbcf-559315a206e1.png">

## Make files

<img width="510" alt="Onto2ConvInterface2" src="https://user-images.githubusercontent.com/92604734/224511030-465cd62c-af8a-467e-8857-61c9963dea68.png">
<img width="610" alt="Onto2ConvInterface3" src="https://user-images.githubusercontent.com/92604734/224511032-50699980-0fa6-4eda-9155-66a23393792e.png">
<img width="590" alt="Onto2ConvInterface4" src="https://user-images.githubusercontent.com/92604734/224511034-f110a827-55de-4c75-87bb-63931a257626.png">
<img width="500" alt="Onto2ConvInterface5" src="https://user-images.githubusercontent.com/92604734/224511035-43202d9a-53c9-48a2-b83e-27f923873314.png">
<img width="450" alt="Onto2ConvInterface6" src="https://user-images.githubusercontent.com/92604734/224511036-a43f0ec8-0ccc-4eff-9f62-bf90a8458729.png">

## Use files

To explain how to use the generated files, an example is explained step by step.

### Onto development
donnaMAMi.owl ontology available in the repository is an example of the Ontology to be fed to the Generator. This ontology has a focus on the domestic violence against women. It is utilised to build a proof of concept for the methodology in which Ontology-to-JaCaMo_and_Dialogflow plays its role.
 
### Generate files
Ontology-to-JaCaMo_and_Dialogflow tool is run and generates donnaMAMi.zip and donnaMAMi.asl (both available in the repository).

### Chatbot development
A chatbot agent is created by Dialogflow, and donnaMAMi.zip file is imported into the chatbot agent, and the following modifications are made:

<img width="410" alt="DialogflowExampleIntent1" src="https://user-images.githubusercontent.com/92604734/224511776-684bbf2d-b03b-462c-9931-2899c06c07e9.png">
<img width="680" alt="DialogflowExampleIntent2" src="https://user-images.githubusercontent.com/92604734/224511780-397b1c6f-74a0-4c09-a992-0d74183037e8.png">

1. Editing the Intents:

* Control whether the intent’s webhook needs to remain on. If the intent is supposed to utilize the reasoning system (irrespective of having responses), in the fulfillment section, “enable webhook call for this intent” should be on.

* If there will be plans in the donnaMAMi onto agent of JaCaMo project attempting to unify the **literal values of a specific parameter** with **variables** in order to make queries on them, for that parameter,
    * The required field must be toggled on.
    * Besides, at least one prompt has to be set for these entities to oblige the user to provide required parameters.

* The Default value of entities should remain “none”, unless the parameter is required.

* The input context of the intent, should also be set in cases JaCaMo agent is expected to return a response containing a context which has to lead the chatbot to this specific intent.

2. Editing the entities:

* It is crucial to define synonyms for each entity especially in cases that the intent related to that entity requires the entity value to be sent to donnaMAMi-reasoning. Since donnaMAMi-reasoning is supposed to compare the entity value with those inside the ontology, this parameter should have the reference value rather than its synonyms.

_Adding and deleting intents are not allowed as it is in contrast with the consistency goal. In addition, adding any Entity or Entity value, is problematic since it perturbs the operations of reasoning service by looking for an instance which does not belong to the ontology._

3. Setting fulfillment URL:

The developer only needs to provide details for the webhook service in the form in section Fulfillment of Dialogflow. An https URL is generated in the terminal with the command ngrok http 8080, after the session is set, and can be pasted in the corresponding field by enabling fulfillment tick-box, as shown below. This is the tunnel by which the RESTful HTTP Request and Response can be communicated. The other fields may be left empty.

Once the agent is saved, the response request message transfer is enabled for the intents with fulfillment option on.

### Agents development
donnaMAMi.asl file is imported into a JaCaMo project called donnaMAMi-reasoning, edited according to the [sample_agent](https://github.com/smart-pucrs/Dial4JaCa/blob/master/src/agt/sample_agent.asl).

### The output


