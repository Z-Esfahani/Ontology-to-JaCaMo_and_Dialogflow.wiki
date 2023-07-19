# About Ontology-to-JaCaMo_and_Dialogflow
Having a tool that enables agents to communicate through Dialogflow ([Dial4JaCa](https://github.com/smart-pucrs/Dial4JaCa)), together with the tool which is responsible of making queries on the Ontology file (Onto4JaCa), provides an infrastructure capable of reasoning on what the system knows as a wise agent, before answering to the user.

By translating the requests and responses for the two parties, Dial4JaCa works as a bridge between a chatbot and an expert system. But a lot of hand made encoding is required to make all the components (intents, plans of triggers) of these two parties consistent.

This is time consuming and raises the risk of errors, being entirely manual. Automatising some of these manual steps is the goal of Ontology-to-JaCaMo_and_Dialogflow.

The proposed tool, is responsible of reading the **customised domain-specific ontology**, and of generating the files (**jason agent file and zip file**) to feed the parties.

# Tools and setup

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

The interface java file is created by windowbuilder and it is located in the folder of the project. By running FileGeneratorInterface.java, the main window of the generator opens.

## Load the Ontology and give path

<img width="543" alt="Onto2ConvInterface1" src="https://user-images.githubusercontent.com/92604734/224511028-bc3a493d-1888-465b-bbcf-559315a206e1.png">

## Make files

<img width="490" alt="Onto2ConvInterface2" src="https://user-images.githubusercontent.com/92604734/224511030-465cd62c-af8a-467e-8857-61c9963dea68.png">
<img width="590" alt="Onto2ConvInterface3" src="https://user-images.githubusercontent.com/92604734/224511032-50699980-0fa6-4eda-9155-66a23393792e.png">
<img width="560" alt="Onto2ConvInterface4" src="https://user-images.githubusercontent.com/92604734/224511034-f110a827-55de-4c75-87bb-63931a257626.png">
<img width="500" alt="Onto2ConvInterface5" src="https://user-images.githubusercontent.com/92604734/224511035-43202d9a-53c9-48a2-b83e-27f923873314.png">
<img width="400" alt="Onto2ConvInterface6" src="https://user-images.githubusercontent.com/92604734/224511036-a43f0ec8-0ccc-4eff-9f62-bf90a8458729.png">

## Use files

To explain how to use the generated files, an example is explained step by step.

### Onto development
the developer needs to make an ontology of the domain they have in mind following specific instructions to use it as the input of generator.

donnaMAMi.owl ontology available in the repository is an example of the Ontology to be fed to the Generator. This ontology has a focus on the domestic violence against women. It is utilised to build a proof of concept for the methodology in which Ontology-to-JaCaMo_and_Dialogflow plays its role.

After making a list of Intents, Entities, Training phrases, Responses, and Entity Synonyms from the dialogue chart of the chatbot, the properties linking these classes have to be defined. The steps and point to have in mind are as below:

1. The structure of the Ontology Classes should be like this:
 
<img width="188" alt="OntologyStructureClasses" src="https://user-images.githubusercontent.com/92604734/224518911-371d2d6a-b3e8-4d57-9d6e-6108e71ca4f6.png">

In order to reuse the existing ontologies, by joining, the developer has to make sure that the new ontology still conforms to the above-mentioned structure by encapsulating the information of the existing ontology inside the Entities Class as a subclass. Additionally, After creating the other required classes for Ontology-to-JaCaMo_and_Dialogflow to perform (Intents, Training phrases, ...), the relations between "Entities" and other classes should be defined (Object property: has-entity).

2. make individuals **inside** each intent class. These individuals may represent subcategories of their class, and their only use is enabling the developer to relate them with training phrases through the property has-training.

3. while creating the ontology, we are **not allowed** to insert an entity in capital letters if that entity is supposed to take part in a JaCaMo agent’s comparison statement in which the other value comes from a Dialogflow request.

4. The sentences by which the developer wants to create the training phrases or the responses of an intent, can include **capital letters** since they are not used in JaCaMo project for any comparison.

5. Using any type of **punctuation mark should be avoided**.

6. It is possible to add individuals with **space or underscore** between the words, 

7. Using **dash character is not allowed** to create individuals.

8. After defining two categories of Object properties, called developer-designed-properties and expert-defined-properties, the developer can populate the expert-defined-properties with the gists provided by the domain expert, and defining below properties to relate the intents and entities to be further used by the generator. So the developer-designed-properties are mandatory!

<img width="258" alt="OntologyStructureProperties" src="https://user-images.githubusercontent.com/92604734/224519153-2ea53e12-0186-4d1b-8bbe-ec77e8092607.png">

<img width="550" alt="image" src="https://user-images.githubusercontent.com/92604734/224519194-4f59646e-953f-492d-a968-c2a16b9a7e59.png">


9. Although adding the individuals including space to Training Phrases class is not a problem, while relating the intents individuals to Training Phrases individuals through an Object Property called has-training, the developer should take care of inserting them with underscore instead of space character. Other individuals can be left as they are (containing underscore)
 
### Generate files
Ontology-to-JaCaMo_and_Dialogflow tool is run and generates donnaMAMi.zip and donnaMAMi.asl (both available in the repository: example.zip).

### Chatbot development
A chatbot agent is created by Dialogflow, and donnaMAMi.zip file is imported into the chatbot agent, and the following modifications are made:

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


<img width="410" alt="DialogflowExampleIntent1" src="https://user-images.githubusercontent.com/92604734/224511776-684bbf2d-b03b-462c-9931-2899c06c07e9.png">
<img width="680" alt="DialogflowExampleIntent2" src="https://user-images.githubusercontent.com/92604734/224511780-397b1c6f-74a0-4c09-a992-0d74183037e8.png">

### Agents development
donnaMAMi.asl file is imported into a JaCaMo project called donnaMAMi-reasoning, and edited according to the [sample_agent](https://github.com/smart-pucrs/Dial4JaCa/blob/master/src/agt/sample_agent.asl).

To edit the imported agent that receives the request from Dialogflow (donnaMAMi_com_agent), each plan body should be written so that it takes all the parameter values of the request, adds the desirable information to the belief base, makes the appropriate query, and sends it to the agent which reasons on the ontology (donnaMAMi_onto_agent). There should be also plans to take care of received responses from donnaMAMi_onto_agent_which contain the response sentence and/or a context to be sent to Dialogflow. The operations to reply by only a text, or a text together with a context, already exist in the Dial4JaCa sample project and are utilised by donnaMAMi_com_agent.

donnaMAMi_onto_agent employs the plans and operations of the Dial4JaCa sample project that are designed to operate on the ontology (ex. check if some individual has a specific property). In addition to these plans, and those related to receiving a query from  donnaMAMi_com_agent (followed by achieving necessary goals), other plans should be defined to infer the results drawn from the ontology.


### The output
The photos below show the gradle run window, ngrok tunnel successful, the interface of donnaMAMi-reasoning in JaCaMo during communication, and the Dialogflow agent test panel during same conversation respectively.

<img width="653" alt="expGradle" src="https://user-images.githubusercontent.com/92604734/224517899-60f8aa34-589c-4ea9-83ef-043cb9f1a673.png">

<img width="613" alt="expNgrok" src="https://user-images.githubusercontent.com/92604734/224518022-1da27486-6ea1-4c53-b298-a2e839af2bb0.png">

<img width="1008" alt="Experiment3" src="https://user-images.githubusercontent.com/92604734/224518026-4b248851-3411-42ee-b7fe-e68faa65cfdd.png">

<img width="315" alt="Experiment1" src="https://user-images.githubusercontent.com/92604734/224518068-1cff9af6-639a-4f40-bd8c-29f3cee50b4c.png">

