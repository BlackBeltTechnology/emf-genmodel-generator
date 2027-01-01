# AGENTS.md — `core/src/main/java/hu/blackbelt/eclipse/emf/genmodel/generator/core/engine`

Xtext wiring for the GenModel language: Guice module, standalone setup, resource factory, config bean, output configuration and resource validator.

| File | Purpose |
| --- | --- |
| `AbstractGenModelGeneratorModule.java` | Guice module base: `getFileExtensions()` returns `genmodel`, `bindIGenerator2()` is abstract, `bindIResourceValidator()` binds `ResourceValidatorImplExt`. `BasicConstraints` is an eager singleton. Subclasses must bind the generator. |
| `AbstractGenModelGeneratorStandaloneSetup.java` | Xtext `ISetup` base: `setConfig(GeneratorConfig)` stores the config that `getDynamicModule()` binds. `setDoInit` ignores its argument and always calls `createInjectorAndDoEMFRegistration()`, which creates the injector only once. `register()` maps `genmodel` in the global registries. |
| `GenModelResourceFactory.java` | Empty subclass of `EcoreResourceFactoryImpl` implementing `IResourceFactory`. Adds no behaviour; returned by `bindIResourceFactory()`. |
| `GeneratorConfig.xtend` | `@Accessors` bean with `javaGenPath` (no default, null unless set) and `printXmlOnError`, default `false`. Bound into Guice by the standalone setup. |
| `OutputConfigurationProvider.java` | Defines `GEN_ONCE_OUTPUT` (`gen-once`, `./src`, never overwrites, no cleanup). `DEFAULT_OUTPUT` is Xtext's `IFileSystemAccess.DEFAULT_OUTPUT`, set here to `./src-gen` (overwrites, cleans derived files). `getOutputConfigurations()` returns both. |
| `ResourceValidatorImplExt.java` | `validate()` returns an empty issue list when the first resource content is a `GenModel`, so GenModel files are not validated. An empty resource makes `get(0)` throw. |
