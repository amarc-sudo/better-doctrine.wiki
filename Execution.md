# Runtime execution

- One-liner: `StaticProcedureRunner::call($connection, 'proc_name', ['param' => 'value']);`
- Adapters handle CALL/EXEC syntax per platform; parameter placeholders are bound with `executeStatement`.
- Platform overrides (if defined) are resolved automatically from the current `Connection`.
