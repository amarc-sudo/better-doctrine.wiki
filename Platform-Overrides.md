# Platform-specific procedures

- Use `PlatformAwareProcedureEntityInterface` to declare a default procedure plus overrides per DB platform.
- The platform is resolved from `Connection->getDatabasePlatform()`; overrides are keyed by platform class (e.g. `PostgreSQLPlatform::class`).
- At runtime and during migrations, `ProcedureDefinition::resolve()` picks the right body/signature for the current platform.
