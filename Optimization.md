## Performance & Optimization

TODO

### Creating entities

When creating entities, prefer using the `ArchetypePlugin` over `World#createEntity(Object[])`, even for creating single entities.
When using an archetype, some calculations can be moved to the startup time, which lowers the overhead when creating entities at runtime.
Using `world.createEntity(...)` requires analyzing the passed components, which can hurt performance when done in tight loops.

### Modifying entities

TODO

### Iteration & systems

TODO

#### Compositions

TODO

##### Component sets

> [!NOTE]
> **tl;dr**: Do not pass different implementations to compositions based on component sets.
> Make sure only one implementation of `MyComponentSet.Processor` exists for every call site (`composition.process`).

To achieve the best performance when iterating entities and accessing their components component sets must be used. 
These optimize the memory access patterns by utilizing code generation at compile time using an annotation processor.

When working with component sets, a functional interface `Processor` will be present on the generated component set type. 
To achieve the best possible results, this processor must have only one implementation.

```java
class MySystem implements BaseSystem {

    private final CompositionData<MySystemSet.Processor> composition;
    
    // constructor

    @Override
    public void process() {
        this.composition.process(this::processEntity);
    }

    @ComponentSetConfig("MySystemSet")
    private void processEntity(int entityId, Position pos, Velocity velocity) {
        // logic
    }

}
```

By providing only one implementation for `MySystemSet.Processor` (here `this::processEntity`), the JIT is able to optimize the method dispatch because it is "monomorphic". 
As soon as additional implementations exist for the same call site (`this.composition.process(...)`), the method dispatch will become "bimorphic" (two implementations) or "megamorphic" (three or more implementations).
The latter will degrade performance noticibly because the JIT won't be able to optimize method dispatches or inline the implementation.
Since this optimization is applied per call site, component sets can be shared between systems.

When implementing `MySystemSet.Processor` prefer method references (`MySystem::someMethod`, `this::someMethod`, `someVar::someMethod`) or class implementations initialized in the constructor.
Lambdas will cause additional overhead, especially when they capture variables from the outside scope.