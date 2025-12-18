# Creating a Custom Process Method in FlexiRule (From Your Custom App)

FlexiRule allows developers to create **Process Methods in their own custom apps**, not just within the FlexiRule app itself. This promotes modularity and keeps your business logic organized in the relevant app.

Process Methods are reusable Python functions decorated with `@flexirule.processmethod()`. FlexiRule automatically discovers and registers them across all installed apps during migration or sync.

## Prerequisites

- FlexiRule installed on your Frappe bench.
- A custom app (e.g., `my_custom_app`) created and installed.
- Basic Python and Frappe knowledge.
*Typical Frappe bench directory structure showing multiple apps (core + custom).*

## Step 1: Create a Python Module in Your Custom App

Create a file for your methods, e.g.:

```
my_custom_app/
├── my_custom_app/
│   ├── __init__.py
│   └── process_methods.py   ← Create this file
```


*Example of a Python file in a custom Frappe app.*

## Step 2: Import and Use the Decorator

In `my_custom_app/my_custom_app/process_methods.py`:

```python
from flexirule.ruleflow.decorators import process_method as flexirule_processmethod
import frappe

@flexirule_processmethod(
    category="Validation",
    description="Checks if a field value is unique (excluding current doc)",
    side_effects=False,  # Set True if the method modifies data
    version="1.0"
)
def validate_unique_field(doc: dict, fieldname: str, message: str = None) -> dict:
    value = doc.get(fieldname)
    if not value:
        return {"valid": True}

    filters = {fieldname: value}
    if doc.get("name"):
        filters["name"] = ["!=", doc.name]

    exists = frappe.db.exists(doc.doctype, filters)
    if exists:
        error_msg = message or f"{fieldname.title()} '{value}' already exists."
        return {"valid": False, "error": error_msg}

    return {"valid": True}
```


*Python decorator examples – the `@flexirule.processmethod()` works similarly.*

## Step 3: Add JSON Schemas for Dynamic Configuration Forms

Extend the decorator with schemas to generate UI forms automatically in the Rule Builder:

```python
@flexirule_processmethod(
    # ... previous args ...
    input_schema={
        "type": "object",
        "properties": {
            "fieldname": {"type": "string", "title": "Field Name", "required": True},
            "message": {"type": "string", "title": "Custom Error Message"}
        },
        "required": ["fieldname"]
    },
    output_schema={
        "type": "object",
        "properties": {
            "valid": {"type": "boolean"},
            "error": {"type": "string"}
        }
    }
)
def validate_unique_field(...):
    # Your implementation
```


*Dynamic forms in Frappe/ERPNext (similar to how your method's config will appear in Rule Actions).*

## Step 4: Register the New Method

After saving the file:

1. Run migration to trigger automatic sync:
   ```bash
   bench migrate
   ```

<grok:render card_id="0372f7" card_type="image_card" type="render_searched_image">
<argument name="image_id">6</argument>
<argument name="size">"LARGE"</argument>
</grok:render><grok:render card_id="bb9818" card_type="image_card" type="render_searched_image">
<argument name="image_id">7</argument>
<argument name="size">"LARGE"</argument>
</grok:render>

*Executing `bench migrate` in a Frappe environment.*

2. Alternatively, manually sync in bench console:
   ```bash
   bench console
   ```
   Then:
   ```python
   from flexirule.ruleflow.core.registry import sync_process_methods
   sync_process_methods()
   ```

Your method will now appear in the **Process Method** list and be available for selection in Rule Actions across the system.

## Best Practices & Security

- Keep methods **atomic, testable, and reusable**.
- Use `side_effects=True` only when mutations are needed (pure methods are safer with read-only proxies).
- Always define schemas for better UX and input validation.
- Methods from any installed app are discovered automatically—no need to modify FlexiRule's `allowed_modules`.
- FlexiRule enforces safety: schema validation, timeouts, and sandboxing during execution.

You can now use your custom Process Method in any FlexiRule graph!

For built-in examples, see `flexirule/ruleflow/methods/validation.py`.