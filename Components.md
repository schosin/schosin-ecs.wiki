## Components

Components carry the data in an ECS and should contain no logic. While some minor logic (like calculating the distance between two Positions) can be placed in components,
actual game logic belong in systems.

This library does not impose any restrictions on components other than that they have to be classes. This means a component can be a `class`, `record` or `enum`.

```java
public class Position {
    
    private float x;
    private float y;
    
    // getter / setter / toString
    
}
```

### Component mappers

To work with components you can use component mappers. These are classes that extend `Components<T, R>` and can be obtained from the world.
When retrieving a component mapper for the `Position` component, you will get a `ComponentMapper<Position>`.

This component mapper can be used to retrieve components given an `entityId`, add a component to an entity, or remove the component of an entity.

```java
int entityId = world.createEntity(new Position(0f, 0f));

ComponentMapper<Position> posM = world.getComponents(Position.class);
Position pos = posM.get(entityId);
if (posM.has(entityId)) {
    posM.remove(entityId);
    posM.add(entityId, new Position(1f, 1f));
}
```

### Pooling

When a component is removed from an entity, or an entity is deleted, its components will be discarded and collected by the GC.
To avoid the GC overhead, `class` components can implement `Pooled`. 

When a component implements `Pooled`, the library not discard the component instances, but places them in a central pool.
To retrieve a pooled instance, you can use a `PooledComponentMapper`. To fully remove the GC overhead for a component, you
must retrieve instances from the library (there are more ways than just `PooledComponentMapper`, more on that in [[Archetypes|Archetypes]]).

> [!NOTE]
> A pooled component must be public and have a public default constructor. It may override `void reset()`, which is called
> when the component is returned to its pool. For more complex cleanup logic you can use [[Compositions|Composition]].

```java
public class Position implements Pooled { 

    // fields, getter, setters omitted
   
    public Position init(float x, float y) {
        this.x = x;
        this.y = y;

        return this;
    }

}

PooledComponentMapper<Position> posM = world.getPooledComponents(Position.class);

Position pos = posM.getInstance().init(0f, 0f);
int entityId = world.create(pos);
```
