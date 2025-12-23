# FlexiRule Wiki

## Architecture Overview

FlexiRule is an advanced rule and orchestration engine built as a Frappe/ERPNext app. It enables dynamic rules, master data management (MDM), and process automation within the Frappe framework.

### Key Components
- **Rule Coordinator**: Entry point for rule execution. Hooks into Frappe document events (e.g., `before_save`, `validate`) via `hooks.py`. Caches active rules per doctype/event and checks eligibility using compiled trigger filters.
- **Rule Engine**: Core execution logic in `core/engine.py`. Executes graph-based workflows defined by Rule Actions. Supports conditions, processes, sub-rules, loops, waits, and stops. Includes timeout protection, cycle detection, and error handling (continue, rollback, escalate).
- **Condition Compiler**: In `core/compiler.py`, compiles JSON conditions into safe Python expressions for evaluation. Supports operators, groups (AND/OR), collections (any/all), and field resolution.
- **Process Methods**: Reusable functions in `methods/` directory (e.g., `validation.py`, `deduplication.py`). Decorated with `@flexirule.processmethod` for registration. Categories include Validation, Enrichment, Deduplication, etc. Synced to `Process Method` doctype via `core/registry.py`.
- **Field Resolver**: In `utils/field_resolver.py`, handles dot-notation field access (e.g., `items.qty`), aggregates (e.g., `items.qty:sum`), and nested resolution.
- **Utilities**: Include graph validation (`graph_validator.py`), schema validation (`schema_validator.py`), import/export (`import_export.py`).
- **Data Models**: Doctypes like `Rule`, `Rule Action`, `Process Method`, `Rule Execution Log`, `Data Review Task`.

### Interactions
1. On document events, `hooks.py` calls `ruleflow.hooks.execute_rules`.
2. Coordinator fetches/caches applicable rules, checks eligibility.
3. For eligible rules, Engine initializes context (doc, old_doc, vars) and executes graph starting from entry action.
4. Each action may evaluate conditions (compiled expr), execute processes (with input/output mapping), or branch.
5. Process methods modify doc, call external, or return values stored in vars.
6. Logs execution to `Rule Execution Log`.

### Core Design
- **Graph-Based**: Rules are directed graphs of actions (nodes) with true/false branches.
- **Security**: Restricted frappe API, allowed modules for methods, safe_eval for expressions.
- **Performance**: Caching (Redis/local), blocking for dedup, batch processing.
- **Extensibility**: Decorator for new methods, sub-rules for composition.
- **MDM Focus**: Built-in dedup, normalization, review tasks.

## Data Model

Key doctypes/classes from code:

### Rule
- **Fields**:
  - `rule_name`: Data (unique, required).
  - `is_active`: Check (default: 1).
  - `priority`: Int (default: 100, required).
  - `document_type`: Link to DocType (required).
  - `trigger_event`: Select (options: Manual, Before Naming, Before Insert, Before Save, Validate, Before Submit, After Insert, After Save, On Submit, Before Cancel, On Cancel, On Trash, On Update After Submit, On Change; required).
  - `trigger_condition`: Code (JSON; JSON-based logic).
  - `trigger_condition_expression`: Code (PythonExpression; compiled Python expr, read_only).
  - `apply_to_child_tables`: Check (default: 0).
  - `execution_mode`: Select (options: Synchronous, Asynchronous; default: Synchronous, required).
  - `max_execution_time`: Int (default: 30).
  - `debug_mode`: Check (default: 0).
  - `skip_for_roles`: Table MultiSelect of Has Role.
  - `description`: Text.
  - `actions`: Table of Rule Action.
  - `execution_count`: Int (default: 0, read_only).
  - `last_executed`: Datetime (read_only).
  - `last_error`: Text (read_only).
- **Relationships**: Has many Rule Action (child table). Linked to Process Method via actions.

### Rule Action
- **Fields**:
  - `action_id`: Data (required, read_only).
  - `action_type`: Select (options: Condition, Process, Loop, Stop, Switch, Wait, Sub-Rule; required, in_list_view).
  - `action_label`: Data (required, in_list_view).
  - `rule`: Link to Rule (depends_on: action_type=='Sub-Rule').
  - `is_enabled`: Check (default: 1, in_list_view).
  - `priority`: Int (default: 0).
  - `is_async`: Check (default: 0).
  - `condition_expression`: Code (PythonExpression; depends_on: action_type=='Condition', read_only).
  - `condition_json`: Code (JSON; depends_on: action_type=='Condition', hidden).
  - `process_method`: Link to Process Method (depends_on: action_type=='Process').
  - `configures`: Button (depends_on: process_method!=='', in_list_view, in_preview).
  - `method_config`: Code (JSON).
  - `on_error`: Select (options: Stop, Continue, Retry, Rollback, Escalate; default: Stop, depends_on: action_type=='Process').
  - `retry_count`: Int (default: 0, depends_on: on_error=='Retry').
  - `timeout`: Int (default: 30, depends_on: action_type=='Process').
  - `input_mapping`: Code (JSON).
  - `output_mapping`: Code (JSON).
  - `next_step_if_true`: Data.
  - `next_step_if_false`: Data (depends_on: action_type=='Condition').
  - `return_variable`: Data.
  - `position_x`: Int (hidden).
  - `position_y`: Int (hidden).
  - `description`: Text.
  - `is_entry_action`: Check (default: 0).
  - `prev_action_id`: Data (depends_on: is_entry_action==0, mandatory_depends_on: is_entry_action==0).
- **Relationships**: Child of Rule. Links to Process Method.

### Process Method
- **Fields**:
  - `method_name`: Data (read_only, required).
  - `module`: Link to Module Def (read_only).
  - `category`: Select (options: Validation, Enrichment, Notification, Deduplication, Transformation, Integration, Custom; read_only, required).
  - `is_enabled`: Check (default: 1, in_list_view).
  - `icon`: Icon.
  - `method_path`: Data (read_only, required, unique, set_only_once).
  - `return_type`: Select (options: None, Boolean, String, Integer, Float, Object, List, Dict; default: None, read_only).
  - `requires_permission`: Link to Role (read_only).
  - `version`: Data (default: 1.0, read_only).
  - `side_effects`: Select (options: Pure, Modifies Doc, External Call; default: Pure, read_only).
  - `transactional`: Check (default: 0, read_only).
  - `creates_new_docs`: Check (default: 0, read_only).
  - `is_managed`: Check (default: 0, read_only).
  - `config_schema`: Code (JSON, read_only).
  - `usage_example`: Code (JSON, read_only).
  - `description`: Text Editor (read_only).
  - `input_schema`: Code (JSON, read_only).
  - `output_schema`: Code (JSON, read_only).
  - `execution_count`: Int (default: 0, read_only).
  - `last_executed`: Datetime (read_only).
  - `average_execution_time`: Float (read_only, precision: 2).
- **Relationships**: Referenced by Rule Action.

### Rule Execution Log
- **Fields**:
  - `rule`: Link to Rule (required, in_list_view).
  - `status`: Select (options: Success, Failed, Stopped; required, in_list_view, in_standard_filter).
  - `duration`: Float (read_only).
  - `reference_doctype`: Link to DocType (in_list_view).
  - `reference_docname`: Dynamic Link (options: reference_doctype, in_list_view).
  - `executed_by`: Link to User (read_only).
  - `message`: Small Text (read_only).
  - `execution_path`: Code (JSON, read_only).
  - `context_snapshot`: Code (JSON, read_only).
  - `error_trace`: Code (Text, read_only).
- **Relationships**: Linked to Rule.

### Data Review Task
- **Fields**:
  - `task_type`: Select (options: Duplicate Review, Data Quality, Merge Request, Validation Error; required, in_list_view, in_standard_filter, depends_on: task_type==="Duplicate Review").
  - `status`: Select (options: Open, In Progress, Resolved, Rejected; default: Open, required, in_list_view, in_standard_filter).
  - `priority`: Select (options: Low, Medium, High, Critical; default: Medium, in_list_view, in_standard_filter).
  - `source_doctype`: Link to DocType (required, in_standard_filter).
  - `source_document`: Dynamic Link (options: source_doctype, required).
  - `rule`: Link to Rule (in_standard_filter).
  - `context_json`: Code (JSON).
  - `similarity_score`: Percent (in_list_view, depends_on: task_type==='Duplicate Review').
  - `process_method`: Link to Process Method.
  - `method_inputs`: Code (JSON).
  - `description`: Text Editor.
  - `related_documents`: Table of Data Review Related Document.
  - `resolution_notes`: Text.
  - `resolved_by`: Link to User (read_only).
  - `resolved_on`: Datetime (read_only).
- **Relationships**: Linked to Rule, Process Method. Has many Data Review Related Document.

### Data Review Related Document
- **Fields**:
  - `related_doctype`: Link to DocType (required, in_list_view).
  - `related_document`: Dynamic Link (options: related_doctype, required, in_list_view).
  - `similarity_score`: Percent.
  - `reason`: Small Text.
- **Relationships**: Child of Data Review Task.

Relationships: Rule → Rule Action (1:N), Rule Action → Process Method (N:1), Rule Execution Log → Rule (N:1), Data Review Task → Rule (N:1).

## API Endpoints

Internal whitelisted APIs from `ruleflow/api.py` (frappe.whitelist):

- `get_doctype_fields(doctype, filters=None)`: Returns parent/child/system fields with filters (include_child_fields, fieldtypes, etc.).
- `test_rule(rule_name, doctype, docname)`: Tests rule on a document, returns success, message, execution_log.
- `clear_cache(doctype=None)`: Clears rule cache for doctype or all.
- `get_process_methods(category=None)`: Returns enabled process methods with fields.
- `get_operator_config()`: Returns fieldtype_operators and operator_labels for Condition Builder.
- `get_schema_field_options(schema_field, parent_doctype, current_values=None)`: Dynamic options for schema fields.
- `get_rule_versions(rule_name, limit=20)`: Version history.
- `restore_rule_version(rule_name, version_name)`: Restore previous version.
- `export_rule(rule_name)`: Export to JSON.
- `import_rule(import_data, overwrite=False)`: Import from JSON.
- `get_action_context_schema(rule_name, action_id)`: Context variables for action (doc_fields, predecessor_outputs).

From `rule/rule.py`: `test_rule(rule_name, doctype=None, docname=None, document_json=None)` for testing.

From `process_method.py`: Dashboard data for linked Rules.

No REST endpoints; all are internal whitelisted for desk/JS calls.

## Rule Engine

Rules are stored as `Rule` doctypes, with `actions` as a graph of `RuleAction`.

### Definition
- Create Rule doc, specify document_type, trigger_event.
- Add actions: Condition (branches on expr), Process (executes method), Sub-Rule (calls another rule), Loop, Stop, Switch, Wait.
- Actions connected via next_step_if_true/false (action_id refs), prev_action_id for non-entry.
- Conditions: JSON tree (and/or, conditions with left/op/right).
- Use Rule Builder page (Vue/JS) for visual editing.

### Storage
- Rule: doctype with compiled trigger_condition_expression (Python expr).
- Actions: child table with configs, mappings, positions.

### Execution
1. On event, Coordinator gets active rules for doctype/event (cached).
2. Checks eligibility (active, event match, trigger_condition_expression eval).
3. For eligible, Engine builds action maps, initializes context (doc, old_doc, vars, safe_frappe).
4. Executes from start (is_entry_action), follows branches.
5. For Process: resolves method, maps input/output, executes with timeout/retry.
6. Logs to RuleExecutionLog (status, path, error).
7. Async rules enqueued.

### Graph-Based
- Nodes: Actions with ID, type, branches.
- Validation: No cycles (except Loop), no orphans, conditions have both paths.
- Execution: DFS-like with visit counts for loops.

## Process Methods

Built-in methods from `methods/` (decorated, synced to doctype):

Process methods are registered using the `@flexirule.processmethod` decorator, which sets metadata like category, side_effects, return_type, config_schema, input_schema, output_schema, description. The `sync_process_methods` function in `core/registry.py` scans allowed_modules (from hooks.py), finds decorated functions, and upserts them into Process Method doctype with the metadata. Prunes orphaned managed methods if not used in rules.

### Validation
- `validate_required_fields(context, fields=None, **kwargs)`: Checks fields have values. Config schema: {"fields": [{"fieldname": "fields", "fieldtype": "MultiDocField", "label": "Required Fields", "reqd": 1, "options": "parent.document_type"}]}.
- `validate_field_pattern(context, field=None, pattern=None, pattern_type=None, error_message=None, **kwargs)`: Regex/pattern match. Config schema: fields for field, pattern_type (Email/Phone/etc.), pattern, error_message.
- `validate_value_in_range(context, field=None, min_value=None, max_value=None, **kwargs)`: Numeric range. Config schema: field, min_value, max_value.
- `validate_unique_field(context, field=None, ignore_cancelled=True, **kwargs)`: Uniqueness. Config schema: field, ignore_cancelled.
- `validate_conditional_required(context, condition_field=None, condition_value=None, required_fields=None, **kwargs)`: Conditional required. Config schema: condition_field, condition_value, required_fields.
- `on_field_change(context, watched_fields=None, match_mode="Any", store_result=None, **kwargs)`: Checks changes. Config schema: watched_fields, match_mode (Any/All), store_result. Returns Boolean, side_effects: Pure.

### Advanced Validation
- `validate_child_table_rows(context, child_table=None, validations=None, **kwargs)`: Row validations (not equal, required, etc.). Config schema: child_table, validations table with type (fields_not_equal, etc.), field1, field2, value, error_message.
- `check_duplicate_with_child_fields(context, parent_fields=None, child_table=None, child_fields=None, match_mode='any', error_message=None, **kwargs)`: Composite uniqueness. Config schema: parent_fields, child_table, child_fields, match_mode, error_message.

### Deduplication
- `find_similar_records(context, overall_threshold=0.8, minimum_fields_matched=1, stop_after_first_match=False, fields_config=None, fields=None, similarity_threshold=80, **kwargs)`: Fuzzy/exact/phonetic matching with weights. Config schema: overall_threshold, minimum_fields_matched, stop_after_first_match, fields_config table (fieldname, algorithm, weight, threshold, tolerance, normalize, included_in_filters). Input schema: object with fields_config array, etc. Returns List.

### Enrichment
- `set_default_value(context, field=None, default_value=None, overwrite=False, **kwargs)`: Sets if empty. Config schema: field, default_value, overwrite. Input schema: field, default_value, overwrite. Returns Object.
- `calculate_field_value(context, target_field=None, formula=None, **kwargs)`: Eval formula. Config schema: target_field, formula. Input schema: target_field, formula.
- `autocomplete_from_linked_doc(context, source_link_field=None, field_mapping=None, **kwargs)`: Copies from linked. Config schema: source_link_field, field_mapping table (source_field, target_field). Input schema: source_link_field, field_mapping. Returns Dict.
- `copy_from_template(context, template_doctype=None, template_name=None, field_list=None, **kwargs)`: Copies from template. Config schema: template_doctype, template_name, field_list. Input schema: template_doctype, template_name, field_list. Returns Dict.
- `apply_naming_series(context, naming_series=None, **kwargs)`: Sets series. Config schema: naming_series. Input schema: naming_series. Returns String.

### Normalization
- `normalize_field(context, source_field, transformations, target_field=None, **kwargs)`: Applies trims, cases, etc. Config schema: source_field, target_field, transformations (MultiSelect).
- `normalize_field_to_context(context, source_field, transformations, context_key=None, **kwargs)`: Stores normalized in vars. Config schema: source_field, context_key, transformations. Returns String.
- `normalize_multiple_fields(context, field_config, store_in_context=False, **kwargs)`: Batch normalize. Config schema: field_config table (fieldname, transformations), store_in_context. Returns Dict.
- `normalize_for_comparison(context, source_field, transformations, **kwargs)`: Returns normalized. Config schema: source_field, transformations. Returns String.

### Notifications
- `send_email_notification(context, recipients=None, subject=None, message=None, attach_document=False, **kwargs)`: Sends email. Config schema: recipients, subject, message, attach_document.
- `create_todo(context, assigned_to=None, description=None, priority='Medium', **kwargs)`: Creates ToDo. Config schema: assigned_to, description, priority.
- `create_notification_log(context, for_user=None, subject=None, message=None, **kwargs)`: In-app notification. Config schema: for_user, subject, message.
- `create_comment(context, comment_text=None, comment_type='Comment', **kwargs)`: Adds comment. Config schema: comment_text, comment_type.

### Logging
- `system_log(context, message=None, level="Info", **kwargs)`: Logs to console.
- `create_system_log(context, message=None, type="Info", **kwargs)`: Creates Note log.

### MDM
- `create_data_review_task(context, task_type='Duplicate Review', description=None, priority='Medium', similarity_score=None, related_document=None, process_method=None, method_inputs=None, **kwargs)`: Creates review task. Config schema: task_type, priority, description. Returns String.
- `find_duplicates_and_create_task(context, fields_config=None, overall_threshold=0.8, task_type='Duplicate Review', priority='Medium', max_tasks=5, **kwargs)`: Finds dupes, creates tasks. Config schema: overall_threshold, fields_config table, task_type, priority, max_tasks. Returns List.
- `normalize_all_documents(context, doctype=None, field=None, target_field=None, transformations=None, batch_size=100, filters=None, **kwargs)`: Batch normalize. Input schema: doctype, field, target_field, transformations, batch_size, filters. Returns Integer.

Each has input/output/config_schema in decorator. Usage: In RuleAction as Process, with config/mappings.

## Frontend/UI

- **Rule Builder Page**: `ruleflow/page/rule_builder/rule_builder.js` loads `rule_builder.bundle.js` (bundled Vue/JS app).
- Integrates with backend via whitelisted APIs (get_doctype_fields, get_process_methods, etc.).
- Visual graph editor for actions, connections, conditions.
- Form scripts: `rule/rule.js` adds buttons (Visual Builder, Test Rule, Clear Cache), JSON formatting.
- `public/js/rule.js`: Likely custom form script for Rule doctype.

No separate Vue modules; bundled into rule_builder.bundle.js.

## Installation & Setup

- Requirements: Python 3, Frappe bench (from pyproject.toml/package.json if present, but standard Frappe deps).
- Clone: `bench get-app https://github.com/Sendipad/flexirule`
- Install: `bench --site [site] install-app flexirule`
- Migrate: `bench migrate` (runs after_migrate hook to sync process methods).
- Environment: Frappe/ERPNext v14+, libraries like rapidfuzz, jellyfish (from dedup), jsonschema.

From hooks.py: app_include_js = "/assets/flexirule/js/rule_builder.bundle.js"

## Deployment

- Production: Standard Frappe (supervisor/gunicorn, Redis, MariaDB).
- Config: Set `flexirule_allowed_modules` in site_config.json or hooks for custom methods.
- Dependencies: Frappe core, no external services.
- Run: `bench start` or production setup.
- Scheduler: Daily `clear_old_logs` from tasks.py.

## Examples

### Sample Rule: Validate Required Fields on Save
- Rule: document_type="Customer", trigger_event="Before Save".
- Action: Process, process_method="validate_required_fields", method_config={"fields": ["customer_name", "email"]}.

Code:
```python
# In custom script or hook
frappe.get_doc({
    "doctype": "Rule",
    "rule_name": "Customer Validation",
    "document_type": "Customer",
    "trigger_event": "Before Save",
    "is_active": 1,
    "actions": [{
        "action_type": "Process",
        "process_method": "validate_required_fields",
        "method_config": '{"fields": ["customer_name", "email"]}'
    }]
}).insert()
```

### Use Process Method
In Engine: method(context, **config)

Example Test:
```python
context = {'doc': frappe.get_doc("User", "Administrator")}
result = frappe.get_attr("flexirule.ruleflow.methods.validation.validate_required_fields")(context, fields=["name"])
```

### Extend: New Method
In custom.py:
```python
@flexirule.processmethod(category="Custom", description="My Method")
def my_method(context, param1=None):
    return param1
```
Add "custom" to flexirule_allowed_modules in hooks.py.

## Developer Guide

- **Contributing**: Fork repo, PR to develop branch. Follow Frappe standards. Use .pre-commit-config.yaml, .eslintrc.
- **Extending Actions**: Add to RuleAction action_type options, update Engine handler_map.
- **New Process Methods**: Decorate with @flexirule.processmethod, add module to allowed_modules. Sync runs on install/migrate.
- **Coding Standards**: Python: PEP8, use frappe._ for strings. JS: ESLint. Use docstrings, type hints.
- **Testing**: Use repro_compiler.py for conditions. Add to tests/ folder.
- **Custom Modules**: Extend via app hooks for allowed_modules, excluded_doctypes.