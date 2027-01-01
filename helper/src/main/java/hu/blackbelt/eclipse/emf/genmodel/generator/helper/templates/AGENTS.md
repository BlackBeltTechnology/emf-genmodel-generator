# AGENTS.md — `helper/src/main/java/hu/blackbelt/eclipse/emf/genmodel/generator/helper/templates`

Xtend templates that emit the Java helper source for a GenModel: the generator entry, the large support-class template, and naming helpers.

| File | Purpose |
| --- | --- |
| `ModelHelper.xtend` | `ModelHelper` implements `IGenerator2`. `doGenerate` delegates to the injected `ModelResourceSupport`; `beforeGenerate` and `afterGenerate` are empty. |
| `ModelResourceSupport.xtend` | `doGenerate` writes `<package>/support/<model>ModelResourceSupport.java` for each `GenModel`. The generated class has load, save and validation methods plus builders. `config.generateUuid` and `config.printXmlOnError` switch code on. `getDiagnostic` calls `fixEcoreUri()`, which prints a `Throwable` and continues. |
| `Naming.xtend` | Xtend extension with `packageName(GenModel)`, `packagePath`, `packageJavaName(GenPackage)`, `capitalize`, `decapitalize` and `moduleEmfName`. `packageName` uses only the first `genPackages` entry. |
