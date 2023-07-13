Each component has an unique id
To keep track of which components an entity has, we can use a bitset. The unique id of the component will be the i-th bit in this entity signature

Entity manager distributes entity IDs and keeps track of which IDs are in use

Component Array
An array of components which the entity can index into
When an entity is destroyed, its component too


In a bitset (for example 32 bits), let each component take one of the bit, so that entity can use a bitmask to represent which components it has, and systems can use bitmask to represent which components it will take in and process
For example:
Velocity - 0b001
Appearance - 0b010
Displacement - 0b100
Now an entity can define its components:
If it has velocity and displacement - 0b101
and so on
We don’t want each entity to contains its components, rather an index into a component array. The component found at the index is part of the entity.

Create a component manager, so that for each component there is an array of length MAX_ENTITY. This would allow MAX_ENTITY entities to have all components
This manager contains an additional array that contains the component mask for each entity, entity can index into it with its ID

To create an entity, loop through the mask array until the first index where the mask is none, or the first index with no components. 
To destroy an entity, we can set the mask at entity index to have no components 
To create an entity with components, you can simply modify the mask array and the corresponding index in the component array

We should probably use an entity manager too so we can keep track of which entity id’s we’ve given out

Each system will iterate upon a list of entities with a certain signature of components. The list of entities will be managed by a system manager
Since each entity is an integer/long, and are unique, we can keep track of them in a set and iterate over all elements in that set on every frame

System Manager is in charge of maintaining a record of registered systems, we can add it to a map containing all the already registered system names, so that if a duplicate occurs we won’t add it again

It will add entities to each system’s entities
When entity’s signature is changed, or if the entity is added/destroyed, the corresponding system’s list of entities needs to be updated

The coordinator will have pointer to each manager (entity, component, system) and act as a high-level manager to add/remove components/entities/systems

