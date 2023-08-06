# YAML files. YAML files everywhere <a id='yaml_files'></a>

Most of our work will be done within 3 specific files:

- domain.yml (located in the root folder)
- nlu.yml (located in data folder)
- rules.yml (located in data folder)

First of all lets talk about the format - .yml or .yaml. It is basically just a text file with some added rules. Some characters such as ":" or "-" have a special meaning in yaml and in general this type of format is used when you want your text file to be more structured. That's it.

In our files the structure will be quite repetitive - some category name followed by ":" and then members of this category enumerated using "-".

## domain.yml ☑️ <a id='domain.yml'></a>
The two big parts of this file that are of interest to us are:
- intents
- responses

Domain serves a bit like a big list of things. When we create a new intent, it should always be on the list of intents inside domain.
The same idea goes for responses - we should list all the possible responses our chatbot has at its disposal inside the responses part. When we make a new one, we should include it here.

```
version: '3.1'
intents:
- bot_challenge
- capacity_of_chatbot
- goodbye
- gratitude
- greet
- office_hours
- doctor
- canteen

responses:
  utter_greet:
  - text: Hey! I am Gerrit but you can call me Desi. How can I help?
  utter_goodbye:
  - text: Bye
  utter_iamabot:
  - text: I am a bot, powered by Rasa.
  utter_functionality:
  - text: At the moment I can only tell you when are the office hours of ESN CU.
```
You can always repeat the same naming patterns based on what is already in the file, you don't have to remember it.

## nlu.yml 🎨 <a id='nlu.yml'></a>

Each intent that we have listed inside our domain should be also defined in nlu.yml file along with examples of what kind of sentences will trigger this intent. The examples should ideally reflect what real people will be asking. We do not know that yet, so we just guess and try to add whatever we feel might be the right example.

These examples will be used by our AI to learn and predict correct intents (intentions) of even unseen input. Whenever a person asks a similar thing a different way, our AI (chatbot) should be able to recognize this similarity even if it is not too evident. The main point is that there should always be at least some examples for each intent we created, otherwise, our robot will not have anything to learn from.
```
version: "3.1"
nlu:
- intent: greet
  examples: |
    - hey
    - hello
    - hi
    - hello there
    - good morning
    - good evening
    - moin
    - hey there
    - let's go
    - hey dude
    - goodmorning
    - goodevening
    - good afternoon
    - sup
    - whatsup
    - how you doin'
- intent: goodbye
  examples: |
    - cu
    - good by
    - cee you later
    - good night
    - bye
    - goodbye
    - have a nice day
    - see you around
    - bye bye
    - see you later
- intent: bot_challenge
  examples: |
    - are you a bot?
    - are you a human?
    - am I talking to a bot?
    - am I talking to a human?
```
Each intent represent some topic that people might ask our chatbot about. In ideal world we would love to answer all the questions. However, we do not aim that high. For now we will be happy if we cover [FAQ of international students of Charles University](https://esncuprague.cz/faq) compiled by ESN CU Prague. Then we might take a  look at what are international students asking on Instagram account of ESN CU Prague and discover even more topics to cover with our intents. 

Eventually we will make our chatbot more complex and more helpful. For now we will be satisfied with a simple question-answer model for conversations.

## rules.yml 📐 <a id='rules.yml'></a>

They bring intents and responses together - in this file we simply declare which recognised intent will get which answer. For now we will be using a simple rule based
communication with one intent being tied to one response. However one day we might want to switch to a more complicated format like dialog trees.
```
version: "3.1"

rules:

- rule: Present yourself when the user greets you
  steps:
  - intent: greet
  - action: utter_greet

- rule: Say goodbye anytime the user says goodbye
  steps:
  - intent: goodbye
  - action: utter_goodbye
```
The text which directly follows the "rule:" is just a description of what this rule should be doing - feel free to be as descriptive as you want. 

If we do not define the relationship of the intents and responses, our chatbot might be able to recognise intents correctly, but will not know what to answer when he does so. Making it totally useless.

