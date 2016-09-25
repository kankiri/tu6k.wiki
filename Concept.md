The francine project covers the development of an open source self-aware and intelligent android.
This artificial being has general intelligence and is able to understand its environment as well as its own presence within this environment.
Its actions are a combination of reflexes and planned interventions.
It can really comprehend basic words and understand sentences.
It expresses its inner feelings, describes events in nature and prompts people to do things.
It controls its actions both consciously and unconsciously.
It is developed following the example of the human brain's cognitive functionality.

The android is named Francine after René Descartes' daughter, Francine Descartes.

# Road Map

An android consists of a physical body and software to control it.

At first, development will focus on Francine's basic software.
Therefore, development will happen from the highest control levels downwards (outwards).
These parts of the software are called Francine's brain.

# Francine's Brain

The brain is a software program with defined input and output interfaces.
It's purpose is to process incoming information on the environment and control Francine's external actors.
A basic scheme can be found in this [image](images/external_interface_model.svg).
The "Black Box" rectangle corresponds to the brain.
It is exclusively connected with the environment through two directional channels.
These channels can, however, transport information from different origins and to different destinations.

## Abilities And Properties

* The brain can receive and process information about the environment and react accordingly.
* It recognises distinct objects within the enviornment.
* It issues commands to external actors to change the environment as required.
  It must be able to predict how its actions will influence the incoming signals in order to achieve that.
* It recognises and remembers complex correlations between its input and output signals, even if they originate from various senses.
* It can plan its actions some time in advance.
* It has a detailed and up-to-date model of its surroundings.
  It knows its own place within this model.
* It can make reasonable chioces when confronted with options.
* It can recapitulate information received in the past.
  The details of the stored information decrease over time, while the abstraction level rises.
* It can take care of multiple simple tasks at once.
* It defines (alternating) goals and pursues them.
  These goals or desires can be influenced from outside of the brain.
* It can find ways around opstacles to achieve its goals.
* It updates its knowlegde to match changes in the environment.
* It can transform information into another medium.
* It can distinguish between import and common events.
* It recognises inputs that are different but have a similar meaning.
* It can explain the difference between objects.

## Architecture

The purpose of the brain is to process incoming information on the environment and control Francine's external actors.
The incoming as well as the outgoing information is divided into different channels.
These channels have different sources or end destinations.
The brain provides a data processing module for each channel.
These modules form the first and lowest layer.
They send a combination of processed and original information to modules of higher layers.
On the other hand, they also receive additional information from modules of the same and higher layers.
Modules of higher layers follow the same rules but combine input from different channel-modules.
All the layered modules form a loose pyramid in which the information flows upwards, downwards and sidewards in parallel.
Superior modules have a bigger impact on the brain's activity.
One of the responsibilities of a module is to interpret the incoming information and categorize it into a known abstract class.
This process is usually executed by a large number of submodules in parallel.


## Road Map

As with the whole project, the brain's development happens from the highest layers downwards.
These layers contain highly integrated modules that work on very abstract concepts.
They are called Francine's mind.
A prototyp of the mind is developed on the [proto](../../tree/proto) branch.
The mind's documentation can be found on a seperate wiki [[page|Mind]].
