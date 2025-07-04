## World

The main API of this Library is the interface `World`, which you can use to manage your entities and their components. 

To start using the library you need to add a dependency for `de.schosin.ecs:ecs-worlds`. This will automatically include all required dependencies, as well as a couple of useful plugins.

### Obtaining a `World`

To obtain an instance of a world, you can use the builder provided on the interface `World`, or when using `ecs-worlds`, use the static factory method or builder on `DefaultWorld`. 

```java
import de.schosin.ecs.worlds.DefaultWorld;

var world = DefaultWorld.create();
```

> [!NOTE]
> This documentation will assume the use of `DefaultWorld` unless otherwise stated.

### Working with the `World`

The interface `World` should be seen as a base API and not as a complete ECS library. This interface mainly allows you to create and delete entities and to retrieve component mappers (e.g. `ComponentMapper`) to add and remove components from entities.

The interface `DefaultWorld` adds a few additional plugins, which enhance API with efficient ways to create single and batches of entities, and to process entities given a specific `Composition` (think `Aspect` in artemis-odb or `Family` in Ashley).

```java
public class MyClass {

    public static void main(String[] args) {
        // Create a world
        DefaultWorld world = DefaultWorld.create();
        
        // Create an entity with a Position
        int entityId = world.createEntity(new Position(0f, 0f));

        // Retrieve the component mapper for Position
        ComponentMapper<Position> posM = world.getComponents(Position.class);
        
        // Retrieve the position of our entity
        Position pos = posM.get(entityId);
        
        // Add a velocity
        ComponentMapper<Velocity> velocityM = world.getComponents(Velocity.class);
        velocityM.add(entityId, new Velocity(10f, 0f));

        // Delete the entity
        world.deleteEntity(entityId);
        
        // Process the world (flush deletion)
        world.process();
    }

}
```