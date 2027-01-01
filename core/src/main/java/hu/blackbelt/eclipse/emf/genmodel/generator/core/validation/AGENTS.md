# AGENTS.md — `core/src/main/java/hu/blackbelt/eclipse/emf/genmodel/generator/core/validation`

Declarative validator skeleton for the GenModel package. It currently has no active checks.

| File | Purpose |
| --- | --- |
| `BasicConstraints.xtend` | `AbstractDeclarativeValidator` for `GenModelPackage` with `isLanguageSpecific()` false. All `@Check` methods (`check_Model`, `check_Class`, `check_Property`) are inside a block comment, so it validates nothing. Bound as an eager singleton by AbstractGenModelGeneratorModule in the engine package. |
