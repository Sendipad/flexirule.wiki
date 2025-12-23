## Creating Custom Process Methods

Process Methods are Python functions decorated with `@flexirule.processmethod` (from flexirule package). They are scanned from allowed modules and synced to Process Method doctype on install/migrate.

### Steps to Create
1. Create a Python file in a module (e.g., `myapp/myapp/methods/custom.py`).
2. Define the function:
   - Signature: `def my_method(context, param1=None, **kwargs):`
     - `context`: Dict with 'doc' (frappe Document), 'old_doc', 'vars' (for storage).
     - Params: Unpacked from `method_config` JSON.
   - Body: Access `doc.get('field')`, modify `doc.set('field', value)` if side_effects="Modifies Doc".
   - Return: Value matching return_type (e.g., Boolean, Object).
   - Throw `frappe.throw` for errors.
3. Decorate with `@flexirule.processmethod`:
   - `category`: String (e.g., "Custom").
   - `side_effects`: "Pure" (no mods), "Modifies Doc", "External Call".
   - `return_type`: "None", "Boolean", "String", etc.
   - `description`: String/docstring.
   - `config_schema`: Dict for form fields in builder.
   - `input_schema`: JSON Schema for validation (optional).
   - `output_schema`: JSON Schema for output (optional).
4. Add module to `flexirule_allowed_modules` in app's hooks.py (list of paths like "myapp.methods.custom").
5. Run `bench migrate` to sync (upserts to Process Method doctype).
6. Use in Rules: Select as `process_method` in Action.

### Standard config_schema
Config schema defines the form for method_config in Rule Action. Structure:
- `{"fields": [list of field dicts]}` 
- Each field:
  - `fieldname`: Param name (matches function arg).
  - `fieldtype`: Frappe type (Data, Select, Check, DocField, MultiDocField, Small Text, etc.).
  - `label`: Display label.
  - `reqd`: 1 if required.
  - `options`: For Select (newline-separated), or "parent.document_type" for DocField (dynamic from Rule's doctype).
  - `default`: Default value.
  - `depends_on`: Eval expr (e.g., "eval:doc.pattern_type=='Custom Regex'").
  - `description`: Help text.

Example from code:
```python
@flexirule.processmethod(
    category="Validation",
    side_effects="Pure",
    return_type="Boolean",
    config_schema={
        "fields": [
            {
                "fieldname": "fields",
                "fieldtype": "MultiDocField",
                "label": "Required Fields",
                "reqd": 1,
                "options": "parent.document_type"
            }
        ]
    },
    description="Validate that specified fields have values"
)
def validate_required_fields(context, fields=None, **kwargs):
    doc = context.get('doc')
    field_list = parse_field_list(fields)  # Utility to handle list/str
    missing_fields = [f for f in field_list if not doc.get(f) and doc.get(f) != 0]
    if missing_fields:
        frappe.throw(_("Required fields are missing: {0}").format(", ".join(missing_fields)))
    return True
```

### Best Practices
- Use docstrings for detailed args/returns.
- Handle empty/None params gracefully.
- For Pure: Don't modify doc.
- Validate inputs if no schema.
- Test: Call directly with mock context.
- Sync prunes unused managed methods.