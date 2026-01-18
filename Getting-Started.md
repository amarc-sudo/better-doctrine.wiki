# Getting started

- Install: `composer require amarc-sudo/doctrine-stored-procedure`
- Place procedures in `src/Procedure` (or your configured folder).
- Each file returns a `StoredProcedure`, `ProcedureEntityInterface`, or `PlatformAwareProcedureEntityInterface`.
- Call them at runtime with `StaticProcedureRunner::call($connection, 'proc_name', ['param' => 'value']);`.
- For migrations, extend `AutoProcedureMigration` (recommended) or wire `ProcedureMigrationGenerator` manually.
