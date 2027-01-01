# AGENTS.md — `builder/src/main/java/hu/blackbelt/eclipse/emf/genmodel/generator/builder`

Package root of the model-builder generator: the MWE2 workflow and the Xtend composite workflow that drive the `engine` and `templates` packages.

| File | Purpose |
| --- | --- |
| `BuilderGenerator.mwe2` | MWE2 workflow. Sets `modelDir` (default `model`), `javaGenPath` (default `src-gen`), `featureModifierMethodPrefix` and `nullCheckByDefault`. Registers `ModelBuilderGeneratorStandaloneSetup` as `genModelBuilderSetup`, reads models into slot `modelBuilder` and writes to `javaGenPath`. |
| `BuilderGeneratorWorkflow.xtend` | Xtend composite workflow `BuilderGeneratorWorkflow` that mirrors the MWE2 file. Its `slot` defaults to `builderGenerator`, not `modelBuilder`. `logger` is created with the name `BuilderGeneratorWorkflow.class` and is never used. |
