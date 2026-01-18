# Migrations (manual and automatic)

## Automatic (recommended)
- Extend `AutoProcedureMigration`; it loads procedures from your configured folder (default `src/Procedure`), generates `up/down`, and drops unused procedures when `dropUnused=true`.
- Make `doctrine:migrations:diff` generate migrations that inherit `AutoProcedureMigration` by setting a custom template:

`config/packages/doctrine_migrations.yaml`
```yaml
doctrine_migrations:
  migrations_paths:
    'DoctrineMigrations': '%kernel.project_dir%/migrations'
  custom_template: '%kernel.project_dir%/config/migration_template_auto_procedure.tpl.php'
```

`config/migration_template_auto_procedure.tpl.php`
```php
<?php echo "<?php\n"; ?>

declare(strict_types=1);

namespace <?php echo $namespace; ?>;

use BetterDoctrine\StoredProcedure\Migration\AutoProcedureMigration;

final class <?php echo $className; ?> extends AutoProcedureMigration
{
}
```

## Manual wiring
- Build an `AdapterRegistry`, `DbalProcedureInspector`, and `ProcedureMigrationGenerator`.
- Feed your procedures (or `ProcedureDefinition` instances) to `generate($connection, $procedures, $dropUnused)`.
- Inject each SQL into your migration with `$this->addSql(...)`.
