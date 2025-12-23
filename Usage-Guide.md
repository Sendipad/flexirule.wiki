
## Usage Guide

FlexiRule integrates into Frappe/ERPNext to automate rules on document events. Rules are triggered on doctypes like Customer or Item during events such as Before Save or On Submit.

### Creating a Rule
1. Go to Rule List (search for "Rule" in desk).
2. Create new Rule:
   - Set `rule_name` (unique).
   - Choose `document_type` (e.g., "Customer").
   - Select `trigger_event` (e.g., "Before Save").
   - Optionally set `trigger_condition` as JSON logic (compiles to Python expr).
   - Enable `is_active`.
   - Set `execution_mode` (Synchronous for immediate, Asynchronous for background).
3. Add Actions in the child table:
   - Set `action_type` (e.g., "Process").
   - For Process: Link `process_method` (from synced methods).
   - Configure `method_config` as JSON based on the method's config_schema.
   - Set connections: `next_step_if_true`, `next_step_if_false` (for Conditions).
   - Optional: `input_mapping`/`output_mapping` JSON to map context vars/doc fields.
4. Save and test via button or API `test_rule`.

### Using the Rule Builder
- On Rule form, click "Visual Builder" button (from rule.js).
- Drag/drop actions, connect nodes, edit configs visually.
- Positions saved in `position_x/y`.

### Triggering Rules
- Rules auto-execute on events via hooks (e.g., `execute_rules(doc, method="before_save")`).
- Skips if doctype excluded (e.g., Process Method itself is excluded).
- Manual trigger: Set event to "Manual", call via code or API.

### Monitoring
- View `Rule Execution Log` for executions (status, duration, path).
- Stats on Rule: execution_count, last_executed.
- Clear cache: Button or `clear_rule_cache()`.

### Advanced Usage
- Async Actions: Set `is_async` on Action for parallel (non-transactional only).
- Error Handling: Set `on_error` (Retry with `retry_count`).
- Variables: Store results in `return_variable`, use in mappings.
- Sub-Rules: Call another Rule as action.
- Conditions: Build JSON logic (compiled for eval).

Example: Enrichment on Insert
- Rule on "Lead", "After Insert".
- Action: Process "set_default_value", config={"field": "status", "default_value": "Open"}.