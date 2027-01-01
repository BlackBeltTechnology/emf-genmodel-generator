# AGENTS.md — `ecore/src/main/java/org/eclipse/emf/ecore/util`

Ecore resource classes and the mwe2 workflow that regenerates the helper and builder sources.

| File | Purpose |
| --- | --- |
| `EcoreGenerator.mwe2` | mwe2 workflow: `DirectoryCleaner` empties `${rootPath}/${javaGenPath}`, then runs `HelperGeneratorWorkflow` and `BuilderGeneratorWorkflow` on `${rootPath}/${modelDir}`. Defaults are `model` and `src-gen`. Runs the `DirectoryCleaner` component before the generators. |
| `EcoreResourceFactoryImpl.java` | Empty subclass of `org.eclipse.emf.ecore.xmi.impl.EcoreResourceFactoryImpl` under the same simple name, in package `org.eclipse.emf.ecore.util`. Adds no behaviour. |
| `EcoreResourceImpl.java` | `EcoreResourceImpl(URI)` constructor only calls `super(uri)` on `XMIResourceImpl`. Adds no behaviour. |
