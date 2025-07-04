## Component types

Most APIs that work with components accept a `Class<T>` also provide overloads using `ComponentType<T, R>`. 
Component types are used by the library to both carry type information (`T`, `R`) and 
information about the type itself, such as it's `Class<?>`.

The type parameters `T` und `R` correspond to a single instance of that component (`T`), and potentially
multiple instances of that component `R`. If a component type describes a collection of components, the `R`
can differ from the `T`. 
This is the case for non-exclusive relations or wildcard types.  In most other cases, both types refer to the same value.

### Retrieving a component type

The most common component types are simple POJO types. These correspond to the APIs accepting a `Class<T>` and are
converted into a `ClassType<T>`. To retrieve a component type instance, `ComponentType` provides several factory methods.

> [!NOTE]
> The different types are explained in more detail in [Built-in types](#built-in-types).

| Type | Factory method |
| --- | --- |
| `ClassType<T>` | `ComponentType.component(Class<T>)` |
| `ComponentRelationType<R, T>` | `ComponentType.relation(Class<R>, Class<T>)` |
| `ExclusiveComponentRelationType<R, T>` | `ComponentType.exclusiveRelation(Class<R>, Class<T>)` |
| `EntityRelationType<R>` | `ComponentType.relation(Class<R>)` |
| `ExclusiveEntityRelationType<R>` | `ComponentType.exclusiveRelation(Class<R>)` |

| Type | Factory method |
| --- | --- |
| `ComponentSetType<T, P>` | `MyComponentSet.TYPE` (static field on generated interface) |
| `EntityRelationFetchType<R, T>` | `ComponentType.relation(Class<R>, ComponentType<T>)` |
| `ExclusiveEntityRelationFetchType<R, T>` | `ComponentType.exclusiveRelation(Class<R>, ComponentType<T>)` |

| Type | Factory method |
| --- | --- |
| `DataTypeN<...>` | `DataType.get(...)` |
| `WildcardClassType<T>` | `WildcardType.wildcard(Class<T>)` |
| `WildcardComponentRelationType<R, T>` | `WildcardType.wildcardRelation(Class<R>, Class<T>)` |
| `WildcardEntityRelationType<R>` | `WildcardType.wildcardRelation(Class<R>)` |
| `WildcardEntityRelationFetchType<R, T>` | `WildcardType.wildcardRelation(Class<R>, ComponentType<T>)` |

### Using component types

Component types are used in several APIs. The most common use cases include [component mappers](#component-mappers),
[compositions](#compositions) and [archetypes](#archetypes).

When you pass a `ComponentType<T, R>` to such an API, it usually uses one of the type parameters to either require
additional arguments to match it, or returns a type that includes one or more of those type parameters. In many cases
there are also overriden methods that accept a specialized component type, such as `ClassType<T>` to return a more speciliazed
return value.

#### Component mappers

Component mappers were explained in [[Components|Components#component-mappers]] using only the `Class<?>` based API.
When using `world.getComponents`, you can also pass a `ComponentType<T, R>` as well. 

`World` provides a number of overloads of `getComponents` to a more specific component mapper type depending on the used component type.

| ComponentType | ComponentMapper | Notes |
| --- | --- | --- |
| `ComponentType<T, R>` | `Components<T, R>` |  |
| `RegularComponentType<T, R>` | `RegularComponents<T, R>` | Specialized type combining POJO and relation components |
| `ClassType<T>` | `ComponentMapper<T>` |  |
| `ClassType<T extends Pooled>` | `PooledComponentMapper<T>` | use `getPooledComponents` if `T extends Pooled` |
| `ComponentRelationType<R, T>` | `ComponentRelationMapper<R, T>` |  |
| `ExclusiveComponentRelationType<R, T>` | `ExclusiveComponentRelationMapper<R, T>` | `R extends Exclusive` |
| `EntityRelationType<R>` | `EntityRelationMapper<R>` |  |
| `ExclusiveEntityRelationType<R>` | `ExclusiveEntityRelationMapper<R>` | `R extends Exclusive` |

| ComponentType | ComponentMapper | Notes |
| --- | --- | --- |
| `ComponentSetType<T, ?>` | `ComponentSetMapper<T>` | `P` not used |
| `EntityRelationFetchType<R, T>` | `EntityRelationFetchMapper<R, T>` |  |
| `ExclusiveEntityRelationFetchType<R, T>` | `ExclusiveEntityRelationFetchMapper<R, T>` | `R extends Exclusive` |

| ComponentType | ComponentMapper | Notes |
| --- | --- | --- |
| `CustomComponentType<T, R, C>` | `C` | `C` extends `CustomComponentMapper` |

Of particular note is the more complex type parameters for `CustomComponentType`. By carrying the type of its `CustomComponentMapper`,
the API can return the exact mapper through the API. Since most component types are created using a factory method and are directly
passed to the API, the actual types of component types are rarely seen.

#### Compositions

[[Compositions|Composition]] are the main way to iterate entities and provide efficient component access by utilizing
`ComponentType<?, R>` to declare a functional interface for `process`, `inserted` and `removed` when accessing a single component.

When accessing multiple components, `ComponentSetType` and `DataType2` (and up to `DataType8` as of writing) are utilized as these types
carry the type information for the functional interface used for `process`, `inserted` and `removed`.

When creating a `CompositionData<P>` using `createComposition(Composition.Builder, ...)`, the type parameter `P` will describe the
functional interface. `P` is decided depending on the used overload.

| ComponentType | CompositionData | Notes |
| --- | --- | --- |
| `ComponentType<?, R>` | `CompositionData1<R>` |  |
| `ComponentSetType<?, MyComponentSet>` | `CompositionData<MyComponentSet.Processor>` |  |`
| `DataType2<?, R1, ?, R2>` | `CompositionData2<R1, R2>` | Up to `DataType8` |

Additionally there are overloads accepting 2 to 8 `ComponentType<?, R>`. For example a `CompositionData2<Position, Velocity>`
is returned for all of these:

```java
world.createComposition(builder, Position.class, Velocity.class);
world.createComposition(builder, component(Position.class), component(Velocity.class));
world.createComposition(builder, DataType.get(component(Position.class), component(Velocity.class)));
```

#### Archetypes

TODO

#### Others

TODO

### Built-in types

The built-in types can be separated into two categories: regular and non-regular.

#### Regular component types

Regular component types describe components that can be directly added to an entity. These include the regular POJO components and relations.

| Type | Description |
| --- | --- |
| `ClassType<T>` | Describes class, enum and record types, such as `Position` |
| `ComponentRelationType<R, T>` | Describes a component relation, such as `ComponentRelation<Keybind, Action>` |
| `ExclusiveComponentRelationType<R, T>` | Describes an exclusive component relation, such as `ComponentRelation<Birthplace, Position>` |
| `EntityRelationType<R>` | Describes an entity relation, such as `EntityRelation<Parent>` |
| `ExclusiveEntityRelationType<R>` | Describes an exclusive entity relation, such as `EntityRelation<DockedTo>` |

#### Additional component types

Non-regular component types usually describe a collection of other component types.

They cannot be directly added to an entity, but are useful when reading component data and are the
basis for processing entities using [[Compositions|Composition]]. `ComponentSetType` and `DataTypeN` provide
the fastest option when processing entities, as they allow the library to directly pass components to a method.

| Type | Description |
| --- | --- |
| `ComponentSetType<T, P>` | Describes a component set |
| `EntityRelationFetchType<R, T>` | Describes an entity relation, along with the data to fetch for the related entities |
| `ExclusiveEntityRelationFetchType<R, T>` | Describes an exclusive entity relation, along with the data to fetch for the related entity |
| `CustomComponentType<T, R, C>` | Extension point for custom component types |

Some plugins provide additional component types using `CustomComponentType`.

| Type | Description |
| --- | --- |
| `DataType2<T1, R1, T2, R2>` | A generic alternative to component sets, goes up to `DataType8` currently |
| `WildcardClassType<T>` | Describes all `ClassType<? extends T>`, such that the class type extends the bound of this wildcard |
| `WildcardComponentRelationType<R, T>` | Describes all component relations such that the relationship and target extend the bounds |
| `WildcardEntityRelationType<R>` | Describes all entity relations such that the relationship extends the bound |
| `WildcardEntityRelationFetchType<R, T>` | Same as `WildcardEntityRelationType`, but also fetches the data for the related entities |

### Custom component types

TODO
