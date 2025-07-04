## Component sets

A component set is a read-only container type for components that uses code generation
to provide type-safety and arbitrary sizes:

```java
public interface PhysicsComponentSet extends ComponentSet<PhysicsComponentSet.Processor> {

    ComponentSetType<PhysicsComponentSet, Processor> TYPE = ComponentType.componentSet(PhysicsComponentSet.class, Processor.class);

    Position position();

    Velocity velocity();
    
    // additional fields, methods and types

}
```

This extract of a generated component set contains the two relevant elements of a component set:

- **TYPE**: The generated constant TYPE can be passed to a number of APIs, including when retrieving component mappers or creating compositions
- **position(), velocity()**: The getters for the components of this component set

### Define a component set

> [!NOTE]
> To use component sets, annotation processing needs to be enabled for the dependency `de.schosin.ecs.buildtools:ecs-build-tools-codegen-apt`.
> In most cases it is enough to define it as an `<optional>true</optional>` dependency in Maven or as an `annotationProcessor` in Gradle.

To define a component set, you must annotate a method such as the `processEntity` method from [[Composition]] with `@ComponentSetConfig("PhysicsComponentSet")`.
This method must have an int (preferably named `entityId`) as the first parameter and components after that.

```java
@ComponentSetConfig("PhysicsComponentSet")
private void processEntity(int entityId, Position pos, Velocity velocity) {
    // logic
}

```

The annotation processor will then generate the interface `PhysicsComponentSet`. The name of the getters match the parameter names,
which will result in the record-like getters.

### Using a component set

A component set is mainly intended as a read-only container for its components (here `Position` and `Velocity`).
The main benefit comes when combined with [[Compositions|Composition]]. When creating a composition, we can pass
the generated `PhysicsComponentSet.TYPE` after our `Composition.all(...)` and use the returned type with our `processEntity`.

```java
public class MySystem {

    private final CompositionSet<PhysicsComponentSet.Processor> composition; // <3>

    public MySystem(DefaultWorld world) {
        this.composition = world.createComposition(Composition.all(Position.class, Velocity.class), PhysicsComponentSet.TYPE); // <2>
    }

    public void process() {
        composition.process(this::processEntity);
    }

    @ComponentSetConfig("PhysicsComponentSet") // <1>
    private void processEntity(int entityId, Position pos, Velocity velocity) {
        // logic
    }

}
```

Compared to the example in [[Compositions|Composition]], we have now annotated the method (<1>) and are only passing `PhysicsComponentSet.TYPE`
when creating our composition (<2>). Lastly we changed the type of the composition (<3>). 
Because of the code generation we have removed the need to delcare `Position` and `Velocity` in the type, and we can even just remove, reorder 
or add components to `processEntity` and it will just work.

### Performance

`CompositionSet` and `CompositionDataX` are the fastest way process entities and should be the default for implementing systems.
Currently there is no noticible performance difference between the two, but future changes could utilize the code generation to
produce optimized code for component sets, so it is suggested to use them.
