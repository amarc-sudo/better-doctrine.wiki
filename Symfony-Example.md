# Symfony example

- Sample app scaffold: `examples/procedure-symfony/`
- Config: `config/better_doctrine_stored_procedure.yaml` points to `src/Procedure`.
- Procedure entity: `src/Procedure/PublishUser.php` shows platform overrides (MySQL/PostgreSQL/SQL Server).
- Service call: `src/Service/ProcedureCaller.php` uses `StaticProcedureRunner::call(...)`.
- For migrations, either extend `AutoProcedureMigration` or use the custom template so `doctrine:migrations:diff` generates migrations that already extend it.
