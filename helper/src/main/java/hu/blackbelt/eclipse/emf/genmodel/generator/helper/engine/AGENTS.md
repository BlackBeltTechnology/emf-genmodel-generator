# AGENTS.md — `helper/src/main/java/hu/blackbelt/eclipse/emf/genmodel/generator/helper/engine`

Helper-generator wiring: config bean, Guice module and standalone setup that connect the generator to the core engine.

| File | Purpose |
| --- | --- |
| `HelperGeneratorConfig.xtend` | `HelperGeneratorConfig` extends `GeneratorConfig` and adds `generateUuid`, default `true`. The ModelResourceSupport template reads `generateUuid` to emit UUID code. |
| `ModelHelperGeneratorModule.java` | Guice module: `bindIGenerator2()` returns `ModelHelper`. No other binding is added; the rest comes from `AbstractGenModelGeneratorModule`. |
| `ModelHelperGeneratorStandaloneSetup.java` | `setConfig(HelperGeneratorConfig)` stores `helperConfig`. The inherited `setConfig(GeneratorConfig)` fills a field that `getDynamicModule()` never binds. `getGenModelModule()` returns a new `ModelHelperGeneratorModule` (the auto-generated TODO comment is a leftover). |
