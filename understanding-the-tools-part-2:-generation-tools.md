# generation tools
this  tools are viewed in edit mode and only work in the active armature 

![image](https://github.com/ChairmanArtgineer/unorthodox-rigging-tools/assets/114254466/46a72d13-e363-4380-99d3-1b9ed183d787)


# get custom widgets

imports the custom wgt collection that comes with the addon

# build blocks

## create ik/fk chains

creates a respective ik and fk chain for 3 selected bones. 


***

**IMPORTANT: the chain comes with an ik and fk follow system implemented already, the custom property is stored in the last bone for the original chain** 

***

when pressed the following context menu 

![image](https://github.com/ChairmanArtgineer/unorthodox-rigging-tools/assets/114254466/7ba97fcd-d36b-40d7-b6f2-64899f5d0ab8)

> prefixex:

> fk prefix is the prefix for the new fk chain
> ik prefix is the prefix for the new ik chain

> widgets:

> fk chain is for all bones in the fk chain
> ik target is for the ik effector
> pole bone is for the ik pole bone

### example

***


context menu inputs:

![image](https://github.com/ChairmanArtgineer/unorthodox-rigging-tools/assets/114254466/5f277b59-db88-44a7-ab79-f186390c6555)

bones for demonstration

![image](https://github.com/ChairmanArtgineer/unorthodox-rigging-tools/assets/114254466/29377a8d-6545-4057-ba82-57cb010e8d50)

in this case the Follow property is in Bone.002

![image](https://github.com/ChairmanArtgineer/unorthodox-rigging-tools/assets/114254466/affb4531-7d6d-436a-a654-b357614a8243)


## create crtl chain 

creates a new chain to control the selected bones using a copy transforms constraint (forward kinematics style)

when pressed the following context menu pops up: 

![image](https://github.com/ChairmanArtgineer/unorthodox-rigging-tools/assets/114254466/77a5163d-9b5c-4f91-88f0-0aef27cd47bb)

> prefix: prefix for the new chain 

> crtl space : target and owner space for the constraint

> widget for all: widget for all new ctrl bones

> use parent: when checked, the new ctrl bones parents are based on themselves. (like duplication). else, the new parents are the orginial bone parent(usefull when doing fingers)

### example

bones for demonstration

![image](https://github.com/ChairmanArtgineer/unorthodox-rigging-tools/assets/114254466/8f58c530-9d66-4855-a50a-a5d40599eb38)

context menu inputs

![image](https://github.com/ChairmanArtgineer/unorthodox-rigging-tools/assets/114254466/f603ba9f-8baa-45bb-9097-e494431c269c)

## add ik 

creates a ik system for only the selected bones (only works with 3 bones)

***

bonus: the pole bone is generated automatically and no widgets are added


***

### example:

![image](https://github.com/ChairmanArtgineer/unorthodox-rigging-tools/assets/114254466/0686080c-99a2-47f6-8b7b-0a2dd796ed2b)




# custom rigs 

the custom rigs part are for specific cases that may benefit for a automation script 

## sinewave tail 

this automated rig creates a sinewave and spiral movement for the selected chain for only the selected chain of bones


when pressed the following context menu appears: 

![image](https://github.com/ChairmanArtgineer/unorthodox-rigging-tools/assets/114254466/8cbc74ee-97ca-42cd-9a66-22809474d64b)

> displace bone a bone that will rotate the chain with a cubic profile 

> freq bone controls amplitude(x position), circular amplitude(z position) and frequency(y position) of the wave

> spiral bone drives the movement of the wave (y rotation)

> main axis defines if the main axis of movment is the X axis or the Z axis 

***

**important: if needed, all  the parameters are found in the first bone of the chain. also a ctrl bone is spawned in said bone and it works as a parent for the whole chian**

***

### example

![image](https://github.com/ChairmanArtgineer/unorthodox-rigging-tools/assets/114254466/041f55c4-1737-45f5-8c58-3b1fd0205e71)


### displace bone 

![image](https://github.com/ChairmanArtgineer/unorthodox-rigging-tools/assets/114254466/144aafd0-6fb2-43fa-b787-0b05d6aec937)

### ctrl bone


![image](https://github.com/ChairmanArtgineer/unorthodox-rigging-tools/assets/114254466/8c9795c4-c89b-484e-81bc-6bdc3ed52fa3)

### normal wave 

amp =  1 freq =  1 

![image](https://github.com/ChairmanArtgineer/unorthodox-rigging-tools/assets/114254466/92c4c1ff-ad3c-4070-876a-e50eda37de6c)

### spiral wave

amp = 1.5 freq = 1 circular amp = 1 

![image](https://github.com/ChairmanArtgineer/unorthodox-rigging-tools/assets/114254466/13554f7b-5154-49b2-b547-877fd37589f7)





















 


 





> 