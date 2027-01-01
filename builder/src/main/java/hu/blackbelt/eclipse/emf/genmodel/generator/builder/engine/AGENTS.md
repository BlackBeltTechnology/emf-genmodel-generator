# AGENTS.md — `builder/src/main/java/hu/blackbelt/eclipse/emf/genmodel/generator/builder/engine`

Generator engine wiring for the builder generator: configuration class, Guice module and standalone setup.

| File | Purpose |
| --- | --- |
| `BuilderConfig.xtend` | Xtend class `BuilderConfig` extending `GeneratorConfig`. Fields `featureModifierMethodPrefix` (default `"with"`) and `nullCheckByDefault` (default `false`); `@Accessors` generates the getters and setters. Bound by the standalone setup in this directory. |
| `ModelBuilderGeneratorModule.java` | Guice module `ModelBuilderGeneratorModule` extending `AbstractGenModelGeneratorModule`. `bindIGenerator2()` returns the `ModelBuilder` template class as the `IGenerator2` implementation. |
| `ModelBuilderGeneratorStandaloneSetup.java` | Standalone setup with `setConfig(BuilderConfig)`. `getDynamicModule()` binds `GeneratorConfig` and `BuilderConfig` to that instance. If `setConfig` was not called, `builderConfig` is null when `getDynamicModule()` runs; nothing in the setup checks it. `getGenModelModule()` returns `ModelBuilderGeneratorModule`. |
