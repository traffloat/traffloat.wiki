## Overview
Traffloat is currently a singleplayer game built into a wasm module loaded on a webpage.
It uses the [`legion`](https://traffloat.github.io/api/master/legion/) ECS framework,
with slightly modified macro syntax to improve ergonomics.

## The ECS framework
ECS stands for Entity-Component-System, which are the three core concepts of this framework.

Each entity consists of multiple components, which are identified by type.
Typically, a component is a very small type (e.g. a newtype wrapping a `f64`),
because this allows the compiler to vectorize operations,
and it also helps to avoid CPU cache misses.
One can think of an entity as a SQL table row,
and a component type as a SQL table column,
so each component is a table cell.
If a component is a collection (e.g. a building has multiple liquid tanks),
each item is usually stored in its own entity,
then the parent entity has a component that wraps the type
<code>[SmallVec](https://traffloat.github.io/api/master/smallvec/)&lt;[Entity; N]&gt;</code>,
where `N` is a rough estimate of the *usual* maximum number of children.
`Entity` is the data type that stores an entity ID,
which is used to reference other entities directly.

Each system reads/writes only specific types of components,
and *buffers* entity creation/deletion requests.
In a multi-threaded environment, this helps to schedule systems on different threads,
although this ability is currently unused in Traffloat
because of the difficulty to leverage threading (through web workers) in rustwasm.

In Traffloat, an entity may be one of the following objects
(indentation means there is a *logical* parent-child relationship,
but this relationship does not affect the ECS framework in any ways):

- A node (a building instance)
  - The storage for a cargo type in a node
  - A liquid tank in a node
  - The storage for a gas type in a node
- An edge (a corridor between two nodes)
  - An electricity cable in an edge
  - A vehicle rail in an edge
  - A liquid pipe in an edge
- An inhabitant

An exhaustive list of entities and components *should* be listed in the implementor list of
[`codegen::RequiredComponent`](https://traffloat.github.io/api/master/codegen/trait.RequiredComponent.html#implementors) and
[`codegen::OptionalComponent`](https://traffloat.github.io/api/master/codegen/trait.OptionalComponent.html#implementors),
but this list is currently not validated in any way,
so it is likely that one forgets to update this list when refactoring components.