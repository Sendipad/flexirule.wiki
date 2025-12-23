# FlexiRule Wiki

## Complex Usage Guide with Rule Builder

The Rule Builder is a visual interface for creating and editing complex rules in FlexiRule. It is accessible from the Rule form via the "Visual Builder" button and is built as a bundled Vue.js application . This guide focuses on building advanced rules involving conditions, branches, loops, sub-rules, variables, asynchronous actions, and error handling. Assume you have basic familiarity with creating simple rules (see Usage Guide).

### Prerequisites
- FlexiRule installed and migrated (Process Methods synced).
- A Rule doctype created with document_type and trigger_event set.
- Access to Desk (admin or permitted role).

### Accessing the Rule Builder
1. Open or create a Rule document.
2. Click "Visual Builder" (added via `rule/rule.js` form script).
3. The builder loads: top sidebar for actions type selection, canvas for graph, right panel for editing selected action.


### Building a Complex Rule: Scenario
Let's build a rule for "Sales Order" on "Before Submit":
- Validate required fields.
- If total > 1000, check for duplicates and create review task if found.
- Enrich with defaults and calculate discount (conditional).
- Loop over items to normalize names.
- Handle errors: Retry API calls, rollback on critical failure.
- Use sub-rule for notification.

This involves conditions, processes, loop, sub-rule, variables.

#### Step 1: Entry Action (Validation)
- Click "Process" from top to canvas.
- set label for this node "Validate Required" . 
- Select `process_method`: "validate_required_fields".
- Edit config: with the use of dialog dynamically render inputs controls with (uses MultiDocField picker for Sales Order fields).
- Connect `next_step_if_true` to next action (auto-assigns action_id, e.g., "action-1").

#### Step 2: Condition (Check Total)
- Click "Condition".
- Connect from previous (`prev_action_id` auto-set).
- Build condition_json via builder UI (operators from `get_operator_config`):
  - Use condition builder which could translate to JSON: `{"type": "and", "conditions": [{"left": "grand_total", "operator": ">", "right": "1000"}]}`.
  - at backend it would Compiles to `condition_expression` (e.g., `doc.get('grand_total') > 1000`).
- Set branches: True → Dedup branch, False → Enrichment.

#### Step 3: Dedup Branch (Process with Output)
- Drag "Process" to True branch.
- Method: "find_similar_records".
- Config: `{"fields_config": [{"fieldname": "customer", "algorithm": "fuzzy", "weight": 0.5}, {"fieldname": "grand_total", "algorithm": "exact", "weight": 0.5}], "overall_threshold": 0.8}`.
- Output mapping: Store result in `return_variable`: "similar_orders".
- Next: Condition to check if similar found.

#### Step 4: Conditional Review Task
- Drag "Condition": `len(vars.get('similar_orders', [])) > 0`.
- True: Drag "Process" - "create_data_review_task".
  - Input mapping: `{"related_document": "vars.similar_orders[0].name", "similarity_score": "vars.similar_orders[0].score"}`.
  - Config: `{"task_type": "Duplicate Review", "priority": "High"}`.
- False: Merge to main flow.
- On error for dedup: "Retry", `retry_count=2`, `timeout=60` (if external-like).

#### Step 5: Enrichment (Parallel/Async if needed)
- From Condition False: Drag "Process" - "set_default_value".
  - Config: `{"field": "discount_amount", "default_value": 0, "overwrite": false}`.
- Next: Drag "Process" - "calculate_field_value".
  - Config: `{"target_field": "discount_amount", "formula": "grand_total * 0.05 if grand_total > 500 else 0"}`.
- Set `is_async=1` if non-transactional (enrichment is pure/modifies doc, check side_effects).

#### Step 6: Loop over Items
- Drag "Loop".
- Config: Loop over `{"collection": "doc.items", "variable": "item"}` (via input_mapping).
- Inside loop: Drag "Process" - "normalize_field".
  - Input: `{"source_field": "item.item_name", "transformations": ["trim", "uppercase"]}`.
  - Target: "item.normalized_name" (assume custom field).
- Loop exit: Condition inside, e.g., max iterations or break.
- Connect loop end to next.

#### Step 7: Sub-Rule (Notification)
- Drag "Sub-Rule".
- Link to existing Rule, e.g., "Send Approval Email".
  - That sub-rule might have "send_email_notification".
- Pass inputs: `{"recipients": "doc.owner"}`.

#### Step 8: Stop/End
- Drag "Stop" at end points (success/failure).
- Or implicit end if no next.

### Advanced Features in Builder
- **Variables/Context**: In mappings, use dot-notation (`doc.field`, `vars.key`, `old_doc.field`). API `get_action_context_schema` provides available vars from predecessors.
- **Mappings**: JSON like `{"input_param": "doc.source_field"}` or expressions.
- **Error Handling**: Per action, set `on_error`, `retry_count`.
- **Async**: Toggle `is_async` for parallel (Engine handles via enqueue).
- **Debug**: Enable Rule `debug_mode` – logs detailed path/context.
- **Validation**: On save, graph_validator checks cycles, orphans (except Loop allows controlled cycles).
- **Import/Export**: Use APIs to version rules, restore for complex edits.
- **Testing**: From builder or form, "Test Rule" with sample doc (select doctype/docname).

### Example Complex Rule JSON (Exported)
```json
{
  "rule_name": "Complex Sales Order Rule",
  "document_type": "Sales Order",
  "trigger_event": "Before Submit",
  "actions": [
    {"action_id": "entry", "action_type": "Process", "process_method": "validate_required_fields", "method_config": {"fields": ["customer", "items"]}, "is_entry_action": 1, "next_step_if_true": "cond1"},
    {"action_id": "cond1", "action_type": "Condition", "condition_json": {"type": "and", "conditions": [{"left": "grand_total", "operator": ">", "right": "1000"}]}, "next_step_if_true": "dedup", "next_step_if_false": "enrich1"},
    {"action_id": "dedup", "action_type": "Process", "process_method": "find_similar_records", "method_config": {"fields_config": [...], "overall_threshold": 0.8}, "return_variable": "similar_orders", "next_step_if_true": "cond2"},
    {"action_id": "cond2", "action_type": "Condition", "condition_json": {"type": "and", "conditions": [{"left": "len(vars.similar_orders)", "operator": ">", "right": "0"}]}, "next_step_if_true": "review", "next_step_if_false": "merge"},
    {"action_id": "review", "action_type": "Process", "process_method": "create_data_review_task", "input_mapping": {"related_document": "vars.similar_orders[0].name"}, "method_config": {"task_type": "Duplicate Review"}, "next_step_if_true": "merge"},
    {"action_id": "enrich1", "action_type": "Process", "process_method": "set_default_value", "method_config": {"field": "discount_amount", "default_value": 0}, "next_step_if_true": "enrich2"},
    {"action_id": "enrich2", "action_type": "Process", "process_method": "calculate_field_value", "method_config": {"target_field": "discount_amount", "formula": "grand_total * 0.05 if grand_total > 500 else 0"}, "next_step_if_true": "loop"},
    {"action_id": "loop", "action_type": "Loop", "method_config": {"collection": "doc.items", "variable": "item"}, "next_step_if_true": "normalize", "next_step_if_false": "subrule"},  // Loop branches: true for body, false for exit
    {"action_id": "normalize", "action_type": "Process", "process_method": "normalize_field", "method_config": {"source_field": "item.item_name", "transformations": ["trim", "uppercase"], "target_field": "item.normalized_name"}, "next_step_if_true": "loop"},  // Back to loop for next iteration
    {"action_id": "subrule", "action_type": "Sub-Rule", "rule": "Send Approval Email", "next_step_if_true": "stop"},
    {"action_id": "merge", "action_type": "Process", "process_method": "system_log", "method_config": {"message": "Merged flow"}, "next_step_if_true": "enrich1"},  // Merge point
    {"action_id": "stop", "action_type": "Stop"}
  ]
}
```
Import via API for testing.

### Tips for Complexity
- **Performance**: Limit loops (add max_iter in config), use async for non-dependent actions.
- **Debugging**: Check RuleExecutionLog for path, context_snapshot, errors.
- **Security**: Conditions/expressions use safe_eval; methods restricted to allowed_modules.
- **Extensibility**: For custom logic, create Process Method (see Creating Custom Process Methods).
- **Limitations**: No infinite loops (cycle detection), async not for transactional.

This guide demonstrates layering simple actions into workflows. Experiment in a test Rule to avoid production issues.