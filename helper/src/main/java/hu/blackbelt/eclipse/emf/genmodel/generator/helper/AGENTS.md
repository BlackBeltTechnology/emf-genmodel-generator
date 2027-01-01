# AGENTS.md — `helper/src/main/java/hu/blackbelt/eclipse/emf/genmodel/generator/helper`

Workflow entry points of the helper generator: the mwe2 file and the composite workflow component that reads the model and runs the generator.

| File | Purpose |
| --- | --- |
| `HelperGenerator.mwe2` | mwe2 workflow: `ModelHelperGeneratorStandaloneSetup` bean with `doInit = true`, reads `modelDir` (default `model`) and writes to `javaGenPath` (default `src-gen`). Sets only `javaGenPath` in the config. |
| `HelperGeneratorWorkflow.xtend` | `HelperGeneratorWorkflow` composite component with `javaGenPath`, `modelDir`, `slot`, `generateUuid` (default `true`) and `printXmlOnError`. `preInvoke()` builds a `HelperGeneratorConfig` and adds a Reader and a GeneratorComponent. `HelperGenerator.mwe2` does not set `generateUuid`. |
