# AI General Scheme  

Before we do anything with the AI is important to note that all scripts are protected from each other to allow real time edit.
this is done by making a DLL (shared) that has all the interfaces and non-MonoBehaviour scripts.

In a nutshell: All code inside the shared DLL must be used to allow communication bettewen scripts or information storage that is not an object inside unity ( the non-object is what make it non-MonoBehaviour ). Be prepared to use a lot of getters and setters.

Anyway, Here is the structure: (with their assembly references)
![image](https://user-images.githubusercontent.com/43395153/162635470-4b823b73-2a07-4c8e-8188-f953675e3642.png)

### Shared

The shared.dll is what all AI related Scripts must import. The point is to keep the AI as modular as possible. Only interfaces and non-monobehaviour code will be implemented here.

### Core

Core.dll is reserved for AI main functions. There are 2 examples of systems there:  

 1 - the actual AI without any of its modules (like hunger or vision)  
 2 - Core elements that rule the AI, like global rules that can be rigged by a global arbiter object (gameEngine). This object can set things like how hungry the ai gets per day, or what a day is.

### Behaviour and sensorial modules (senses and needs)

things that interfere with the AI capacity go here. Right now the AI has a crude communication system that allows the modules to pool things that the ActorController is cable of making sense of. How those things end up in the communication system is a job for the sensorial modules. Why the Actor Controller chose to do one action and not other is a job for the needs to make sense of (there is a crude decision system example half implemented: hunger pleasantness).

### interactable (Objects proprieties)
Objects proprieties are what the AI can undestand from GameObjects. If you want to make an object it's important to pre-deploy it's behaviour. The Devapple is just a simple random colored sphere with the Script that makes it usefull for the AI. 

# Expanding the AI

Here some examples to get the general feeling:

Want to make the AI Roam while idle?  
Make it a **NEED** once it has nothing better to do (like pleasantness is 0).  

want to make the AI hear stuff?  
Make a **SENSOR** that pools GameObjects into the communication system if in a set range of the AI.

Want to make the AI thrist?  
Make a **NEED** that makes it feel unpleasant and an **interactable (Objects proprieties)** that marks down GameObjects as drinkable.

Want to make the AI killable?  
Make a **NEED** call it Health make is awalys full and set it to destroy the gameObject if it reaches 0. Make an Object that shoot Bulets or something. Set the bullets as some sort of **interactable (Objects proprieties)** that trigger health loss on contact.

It **SHOULD** be possible to make almost anything using this system. 
the part where the is actual code starts at the next part, but it's quite simple.

PS: i wonder if some one manages to makes it capable of abstract tought will it become conscious. Like keeping track of food by memory/interpretation after it left the field of view.

# Unity Layers

I made 2 layers for the example sensor (eyeVision).  

 -> Entities (things that the sensor will pick up)  
 -> Solid (things that may block raycast (vision))  

Examples used: Walls are solid, DevApples are entities.