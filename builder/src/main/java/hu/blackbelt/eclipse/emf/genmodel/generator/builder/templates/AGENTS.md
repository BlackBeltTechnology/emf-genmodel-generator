# AGENTS.md — `builder/src/main/java/hu/blackbelt/eclipse/emf/genmodel/generator/builder/templates`

Xtend and Java templates that emit the `<Class>Builder`, `<Package>Builders` facade and `I<Package>Builder` interface sources from an EMF `GenModel`.

| File | Purpose |
| --- | --- |
| `JavaExtensions.java` | Java helper built from a `List<GenModel>`: `fqGenJavaPackage`, `factoryInstance`, `safeSetterName` (appends `_` to `class`). `potentiallyPluralizedName` returns the name unchanged. `findGenPackageFor` throws `RuntimeException` when no `GenPackage` matches; `ePackageEquals` calls `getNsPrefix()` unchecked. |
| `ModelBuilder.xtend` | Entry `IGenerator2` class `ModelBuilder`. `doGenerate` runs the facade and interface templates for each `GenModel` in the resource. `beforeGenerate` and `afterGenerate` are empty. |
| `ModelBuilderBuilder.xtend` | Generates `<Class>Builder` for each non-abstract builder type: fields, setters, `build()`, `but()`, `create` and `use`. `but()` does not copy `m_nullCheck`. `doGenerate` renders before it sets `resource` and `javaExtension`, which the `Map$Entry` path needs. |
| `ModelBuilderExtension.xtend` | Xtend extensions shared by the templates: `packageFqName`, `packagePath`, `capitalize`, `decapitalize`, builder and interface names, `isBuilderType(EClass)`, `structuralFeatures` (sorted, no derived or read-only), `isMandatory`, `isNullCheck`. |
| `ModelBuilderFacade.xtend` | Generates the `<Package>Builders` facade per `GenPackage`, with static `new<Builder>()` and `use<Class>(instance)` methods. Overloads with a null-check flag appear only when `isNullCheck` is true. |
| `ModelBuilderInterface.xtend` | Generates `I<Package>Builder<T extends EObject>` per `GenPackage`. The Javadoc calls it a marker interface, but it declares `T build()`. |
