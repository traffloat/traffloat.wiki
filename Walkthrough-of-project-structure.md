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

## Types
Basic (non-semantic, independent of ECS) data types are defined in the `traffloat_types` crate, including:

- Scalar unit types (`ratio_def.rs`, `units.rs`)
- Linear algebra types (`space.rs`)
- 3D primitive "unit" shapes (cube, cylinder, sphere) (`geometry.rs`)
  - The `Unit` here means that it is a unit shape (e.g. unit cube, unit sphere).
    Although confusingly named, it has nothing to do with the `Unit` trait defined in `ratio_def.rs`)
- Game rule definition types (refactoring soon)

## Safety
The `safety` crate provides a `safety::Safety` blanket trait,
which helps avoid the use of `as` conversions
between primitive types in the main crates
in favor of more explicit conversion methods.
See the documentation of each trait for details.

## Codegen
The `codegen` crate provides a wrapper attribute around `#[legion::system]` with better ergonomics for Traffloat.
The [example in the documentation](https://traffloat.github.io/api/master/codegen/attr.system.html) should be self-explanatory.

Other types in the codegen module are related to improvements to the ECS system
that are independent of the game logic in Traffloat,
such as time measurement and component dependency documentation.

## Common
The `traffloat` crate (`common/`) contains the main game simulation logic.
