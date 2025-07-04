## Composition

Compositions describe a set of entities be defining the components entities must have or must not have.

```java
Composition composition = world.createComposition(Composition.all(Position.class, Velocity.class).none(Rooted.class));
```

Compositions allow for efficient iteration over entities and provide a faster way to access components 
during iteration than using `ComponentMapper#get(int)`. They are the foundation for how systems are implemented.

### Iterating entities

To iterate entities, Composition allow you to pass an `IntConsumer` to `composition.process`. The composition will
then call your passed consumer for every entity once.

```java
class MySystem {

    private final Composition composition;

    public MySystem(DefaultWorld world) {
        this.composition = world.createComposition(Composition.all(Position.class, Velocity.class));
    }
    
    public void process() {
        composition.process(this::processEntity);
    }
        
    private void processEntity(int entityId) {
        // logic
    }

}
```

### Accessing components

To access the components of entities during iteration, you could add component mappers as fields to your system
and use them in `processEntity`. This is the suggested way on how to do that in other ECS libraries and works
perfectly fine in this one as well.

But using component mappers in tight loops is somewhat slow. Instead you can define the components you want to 
access when creating a `Composition` by passing them after the `Composition.all(...)` argument:

```java
public class MySystem {

    private final CompositionData2<Position, Velocity> composition; // <2>

    public MySystem(DefaultWorld world) {
        this.composition = world.createComposition(Composition.all(Position.class, Velocity.class), Position.class, Velocity.class); // <1>
    }

    public void process() {
        composition.process(this::processEntity);
    }

    private void processEntity(int entityId, Position pos, Velocity velocity) { // <3>
        // logic
    }

}
```

Three things have changed here:

- **<1>** In the constructor we pass Position.class and Velocity.class as additional arguments to `world.ceateComposition`
- **<2>** The type of the field changed to carry the necessary type information.
- **<3>** The signature of our `processEntity` now includes the passed arguments as paramters in the same order

By using this pattern, the library is able to optimize the way the components are accessed, which can be several times faster
than using component mappers. 

By default the library comes with `CompositionData1` up to `CompositionData8`. 
In general it is suggested to use [[ComponentSets|ComponentSets]] instead, as these support arbitrary sizes and less typing
when changing the signature by adding, removing or changing processed components.

### Reacting to entities

TODO `inserted`, `removed`
