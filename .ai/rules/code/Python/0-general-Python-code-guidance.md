---
description: Python coding
alwaysApply: false
---

# Python-Specific Code Organization Guidelines

**Note**: This document contains **Python-specific** patterns and guidelines. For **general** coding principles (KISS, YAGNI, method ordering, error handling, client code simplicity, database access patterns, query organization, etc.), see `aiCode/.ai/rules/code/0-general-code-guidance.md`. This document references the general guidance where applicable and adds Python-specific details.

## Module Organization and `__init__.py` Files

### Principle: Module-Level Code Organization (MANDATORY)
- **MANDATORY**: All Python modules must follow this exact ordering:
  1. **Module docstring** (if any)
  2. **Imports** (standard library → third-party → internal)
  3. **`__all__`** (if used - explicit public API declaration)
  4. **Module-level constants** (if any)
  5. **Class/function definitions**
- **Spacing**: Put **two blank lines** between the module docstring and the first import, and **two blank lines** after the last import (see [Import Grouping Rules](#import-grouping-rules))
- **Spacing around `__all__` (MANDATORY)**: Put **two blank lines before AND after every `__all__` block** — the block being the whole `__all__ = (...)` / `__all__: tuple[...] = (...)` assignment, however many lines it spans. `__all__` gets the same blank-line separation as any top-level definition: two blank lines above (after the imports, or after a trailing `if TYPE_CHECKING:` block) and two blank lines below before whatever follows (module-level constants, section banners, class/function definitions). When `__all__` is the last statement in the file, nothing follows and no trailing blank lines are added
- **Rationale**: `__all__` should appear immediately after imports to clearly declare the public API before any implementation code or constants
- **Benefits**: Clear public API declaration, consistent module structure, easier to understand module exports

**Example of good practice**:
```python
"""
Module docstring describing the module's purpose.
"""


# 1. Imports
from dataclasses import dataclass, field
from typing import Any, Optional


# 2. __all__ (immediately after imports)
__all__ = [
    'DEFAULT_SCHEMA_NAMESPACE_LABEL',
    'SchemaNamespace',
    'AssetType',
]


# 3. Module-level constants (after __all__)
DEFAULT_SCHEMA_NAMESPACE_LABEL: str = "c-som-default"

# 4. Class/function definitions
@dataclass
class SchemaNamespace:
    # ...
```

**Example of bad practice** (DO NOT USE):
```python
# WRONG: Constants before __all__
DEFAULT_SCHEMA_NAMESPACE_LABEL: str = "c-som-default"

__all__ = [
    'DEFAULT_SCHEMA_NAMESPACE_LABEL',
    # ...
]
```

### Principle: Keep `__init__.py` Files Light
- **MANDATORY**: `__init__.py` files should be kept lightweight and serve primarily as import aggregation points.
- Their main purpose is to expose the public API of a package by importing from lower-level modules.
- Implementation code (classes, functions, constants) should live in dedicated module files, not in `__init__.py`.

### Principle: No Empty `__init__.py` Files (MANDATORY)
- **MANDATORY**: Do **not** add or keep `__init__.py` files that are empty, whitespace-only, or contain only a module docstring (with or without `from __future__ import annotations`).
- **Delete** such files during cleanup. Callers should import from the **defining module** (e.g. `package.submodule.symbol`).
- **Rationale**: Empty `__init__.py` files add noise, imply a public API where none exists, and encourage mistaken `from package import thing` imports that only work when a barrel is maintained.
- **When `__init__.py` is required**: Only create or keep one when it performs real work—explicit named re-exports and `__all__`, or other package-level setup that belongs at the package boundary.

**Example of bad practice** (DO NOT USE):
```python
# WRONG — delete this file; import from package.submodule instead
"""Helpers for energy period rollup Django models."""
```

### Principle: No Star Exports or `import *` Shims (MANDATORY)
- **MANDATORY**: Do **not** use `from module import *` in any `__init__.py` (or anywhere else).
- **MANDATORY**: Delete `__init__.py` files that exist only as star-export shims (e.g. aggregating many sibling modules via `import *` with no callers importing from the package root).
- **Package barrels** (when genuinely needed, e.g. Django model registration) must re-export with **explicit named imports** only, plus an `__all__` tuple that lists those names.
- **Import rule**: Callers import from the **defining module** (`package.submodule.Symbol`), not from intermediate package roots or star-export shims.

**Example of bad practice** (DO NOT USE):
```python
# WRONG — star-export shim; delete file or replace with explicit imports
from mypackage._engine.energy_helpers import *  # noqa: F403
from mypackage._engine.reducers import *  # noqa: F403
```

**Example of good practice**:
```python
# OK — explicit barrel (only when a package boundary truly needs aggregation)
from .monitoring_report import PlantMonitoringReport


__all__ = ('PlantMonitoringReport',)

# OK — caller imports from defining module
from mypackage._engine.plant.monitoring_report import PlantMonitoringReport
```

### Principle: Delete Thin Passthrough Barrels (MANDATORY)
- **MANDATORY**: Delete `__init__.py` files (or standalone shim modules) that only re-export one or a few symbols from a sibling submodule when **no caller** imports from the package root.
- **Keep** a barrel only when it serves a real boundary need (Django model registration, lazy `__getattr__` app facade, or multiple external package-root callers).
- **Rationale**: Passthrough barrels hide defining modules and duplicate import paths without adding value.

**Example of bad practice** (DO NOT USE):
```python
# WRONG — delete _engine/energy/__init__.py; callers use meter_scope_bridge directly
from forge_odb.analytical._engine.energy.meter_scope_bridge import resolve_meter_scope_bridge
__all__ = ('resolve_meter_scope_bridge',)
```

### Principle: No Default-Parameter Shims Over `agent_neo` (MANDATORY)
- **MANDATORY**: Do not add Forge modules that only wrap `agent_neo` APIs to inject default arguments (e.g. default lineage relationship types). Put defaults in `agent_neo` and import from there or the package barrel.
- **Rationale**: Such shims duplicate API surfaces and block upstream reuse; they are not legitimate Forge facades (unlike `Request` / `AnalyticalProductIdentity` naming over `ComputeRequest`).

**Example of bad practice** (DO NOT USE):
```python
# WRONG — delete explain.py; use agent_neo.analytical_product.explain defaults
from agent_neo.analytical_product.explain import explain_lineage_for_rows as _explain_lineage_for_rows

def explain_lineage_for_rows(rows, *, max_depth=10):
    return _explain_lineage_for_rows(rows, lineage_relationship_types=_LINEAGE_REL_TYPES, max_depth=max_depth)
```

### Guidelines for `__init__.py` Files
1. **Primary Purpose**: Re-export public APIs from submodules
2. **Keep It Minimal**: Typically 10-50 lines, mostly imports and `__all__` definitions
3. **No Heavy Implementation**: Move classes, functions, and complex logic to dedicated module files
4. **What Belongs in `__init__.py`**:
   - Module-level constants (if truly module-scoped, not implementation-specific)
   - Imports from submodules
   - `__all__` list for explicit public API declaration
   - Brief module docstring
5. **What Does NOT Belong in `__init__.py`**:
   - Class definitions (put in dedicated module files)
   - Function implementations (put in dedicated module files)
   - Complex initialization logic
   - Heavy imports that slow down module loading

### Principle: No Re-export Outside `__init__.py` (MANDATORY)
- **MANDATORY**: Only `__init__.py` files may aggregate and re-export symbols imported from other modules. All other modules import for **local use only**.
- If a non-`__init__` module declares `__all__`, every name in `__all__` must be **defined in that same module** (class, function, constant, type alias)—not a passthrough of something imported elsewhere.
- Do **not** create shim modules outside `__init__.py` that exist only to re-export via `import *` or named imports from another module.
- Do **not** use `from module import *` in `__init__.py` barrels—use explicit named imports only.
- **Rationale**: Re-export shims hide the defining module, encourage import cycles, and make public API surfaces hard to discover. Package `__init__.py` is the single aggregation point.
- **Import rule**: Callers import from the **defining module** or the package **`__init__.py` barrel**, not from intermediate implementation modules.

**Example of bad practice** (DO NOT USE):
```python
# WRONG — mixin.py re-exporting DependencySlot in __all__
from .dependency_registry import DependencySlot
__all__ = ('MyMixin', 'DependencySlot')

# WRONG — json_safe.py shim outside __init__.py
from mypackage._engine.json_safe import *  # noqa

# WRONG — star-export package __init__.py
from mypackage._engine.reducers import *  # noqa: F403
```

**Example of good practice**:
```python
# OK — dependency_registry.py defines and exports DependencySlot
class DependencySlot:
    ...

# OK — package/__init__.py aggregates public API
from .dependency_registry import DependencySlot
from .mixin import AnalyticalComputedMixin


__all__ = ('DependencySlot', 'AnalyticalComputedMixin')

# OK — caller imports from defining module or package barrel
from mypackage.dependency_registry import DependencySlot
from mypackage import DependencySlot
```

See also **Keep `__init__.py` Files Light** above: `__init__.py` is the **only** place for public API aggregation via re-exports.

### Principle: Prefer Relative Imports in `__init__.py` Files
- **MANDATORY**: Within a package, `__init__.py` files should use **relative imports** (`.module_name`) to import from sibling modules.
- Relative imports make the code more readable and maintainable by avoiding verbose absolute paths.
- Absolute imports are still appropriate for:
  - Importing from external packages
  - Importing from parent packages or unrelated modules
  - Top-level module imports where relative imports would be unclear

### Guidelines for Import Styles

**Use Relative Imports:**
- In `__init__.py` files when importing from sibling modules in the same package
- In module files when importing from sibling modules in the same package
- Pattern: `from .module_name import ClassName`
- Pattern: `from ..parent_module import SomethingElse` (when importing from parent)

**Use Absolute Imports:**
- When importing from external packages (e.g., `from pathlib import Path`)
- When importing from unrelated modules in the codebase
- When the relative path would be unclear or overly complex
- At the top-level of the package structure (where relative imports don't make sense)

### Example of Good Practice
```python
# my_package/__init__.py
"""
My Package - Brief description of what this package does.
"""


# 1. Imports
from .connection_manager import ConnectionManager, create_connection
from .queries import execute_query, QueryBuilder
from .utils import parse_config, validate_input


# 2. __all__ (immediately after imports)
__all__ = [
    'DEFAULT_TIMEOUT',
    'ConnectionManager',
    'create_connection',
    'execute_query',
    'QueryBuilder',
    'parse_config',
    'validate_input',
]


# 3. Module-level constants (after __all__)
DEFAULT_TIMEOUT: int = 30

# 4. Class/function definitions (if any - typically in dedicated modules)
```

### Example of Bad Practice (DO NOT USE)
```python
# my_package/__init__.py - AVOID THIS
"""My Package"""

# WRONG: Using absolute imports for sibling modules
from my_package.connection_manager import ConnectionManager, create_connection
from my_package.queries import execute_query, QueryBuilder
from my_package.utils import parse_config, validate_input

__all__ = [...]
```

### Real-World Example: Agent Package

**Good (Relative Imports):**
```python
# autonomous_building/costar_agent_system/agents/curation/__init__.py
"""Curation agents for data and knowledge management."""


from .physical_ontology_agent import PhysicalOntologyAgent
from .logical_ontology_agent import LogicalOntologyAgent


__all__ = [
    "PhysicalOntologyAgent",
    "LogicalOntologyAgent",
]
```

**Bad (Absolute Imports - Unnecessarily Verbose):**
```python
# autonomous_building/costar_agent_system/agents/curation/__init__.py
"""Curation agents for data and knowledge management."""

# WRONG: AVOID - Unnecessarily long absolute imports for sibling modules
from autonomous_building.costar_agent_system.agents.curation.physical_ontology_agent import PhysicalOntologyAgent
from autonomous_building.costar_agent_system.agents.curation.logical_ontology_agent import LogicalOntologyAgent

__all__ = [
    "PhysicalOntologyAgent",
    "LogicalOntologyAgent",
]
```

### Example of Bad Practice (DO NOT USE)
```python
# my_package/__init__.py
"""My Package"""


from typing import Optional, Dict, Any
import os
import sys

# WRONG: Class definition in __init__.py (should be in dedicated module)
class ConnectionManager:
    def __init__(self, config: Dict[str, Any]):
        self.config = config
        self._connection = None

    def connect(self) -> None:
        # 100+ lines of implementation
        pass

    # ... more methods ...

# WRONG: Function definitions in __init__.py (should be in dedicated module)
def execute_query(query: str, params: Optional[Dict] = None):
    # 50+ lines of implementation
    pass

# WRONG: Heavy initialization logic
_global_config = load_config_from_file()  # Slows down import
_connection_pool = initialize_pool()      # Side effects on import
```

### Benefits of Lightweight `__init__.py`
- **Fast Imports**: Module loads quickly without executing heavy initialization
- **Clear Organization**: Implementation lives in logical, dedicated modules
- **Maintainability**: Easy to find where code is actually defined
- **Testing**: Can test individual modules without importing the entire package
- **Circular Import Prevention**: Reduces risk of circular import issues
- **Discoverability**: `__init__.py` serves as a clean table of contents for the package API

## Script Entry Points

### Principle: Avoid `def main()` and `if __name__ == '__main__':` Boilerplate
- **MANDATORY**: Prefer **straight-line top-level code** over verbose `def main()` + `if __name__ == "__main__":` boilerplate in most cases.
- This applies to scripts, tools, and operational code that are primarily executed directly rather than imported as modules.
- Scripts should read like a short shell pipeline:
  - Imports
  - A small number of helpers (if needed)
  - A single, top-level "do the thing" flow.
- **Example of good practice**:
  ```python
  #!/usr/bin/env python3
  from pathlib import Path
  from autonomous_building import AutonomousBuilding
  from autonomous_building.util import load_env

  def _get_building_dir() -> Path:
      script_path = Path(__file__).resolve()
      return script_path.parent.parent  # buildings/devtest

  def _delete_label(session, label: str) -> dict:
      # ... helper implementation ...
      return {"before_count": before_count, "deleted_count": deleted_count}

  load_env()
  building_dir = _get_building_dir()
  building = AutonomousBuilding.load(building_dir)
  manager = building.ontology.get_neo4j_connection_manager()

  with manager.session(default_access_mode="WRITE") as session:
      for label in ["Asset", "Point"]:
          stats = _delete_label(session, label)
          print(label, stats)
  ```
- **Example of bad practice** (DO NOT USE):
  ```python
  #!/usr/bin/env python3
  def main() -> None:
      # 100+ lines of operational script logic
      ...

  if __name__ == "__main__":
      main()
  ```
- **When `def main()` + guard patterns are acceptable**:
  - Modules that are **both** imported and executed (e.g., library modules that can also be run as scripts)
  - Cases where testing/entrypoint reuse explicitly requires it
  - When the script is part of a larger framework that expects this pattern
- For most scripts, tools, and operational code, the `def main()` + `if __name__ == "__main__":` pattern only adds visual noise and indirection without providing value.

## Type Hints and Annotations

### Principle: Use `from __future__ import annotations` Only for Python 3.13 or Older (MANDATORY)
- **MANDATORY**: Write forward references (type hints that name a type defined later in the file, or imported only under `if TYPE_CHECKING:`) without quotes. Whether that takes `from __future__ import annotations` depends on the **oldest** Python version the code must run on (the project's `requires-python`):
  - **Python 3.14 or later**: do **not** use the import, and remove it where it is left over. Annotations are evaluated only when something asks for them (PEP 649, PEP 749), so forward references work as they are.
  - **Python 3.13 or older**: use the import in every file that has forward references, as the first import of the file. Without it, an unquoted forward reference raises `NameError` as soon as the module is imported.
- **Rationale**: Unquoted type names are cleaner and easier to read. On Python 3.14 or later the import adds nothing to that, and it has a cost: it still turns every annotation into a string, so code that reads annotations at runtime (e.g. `dataclasses.fields`, `inspect.signature`) gets strings instead of types. Python also plans to deprecate the import and later remove it.
- **Note on Linters**: Set their target version (e.g. ruff's `target-version`, pyright's `pythonVersion`) to that same oldest version. Set to 3.13 or older, they report forward references without the import as undefined names. If a linter still reports one in code that follows this rule, it is a false positive and can be safely ignored.
- **Example of good practice on Python 3.14 or later**:
  ```python
  from dataclasses import dataclass
  from typing import Optional, TYPE_CHECKING

  if TYPE_CHECKING:
      from .schema import AssetType

  @dataclass
  class Asset:
      name: str
      type: Optional[AssetType] = None  # CORRECT: Imported for type checking only
      location: Optional[Location] = None  # CORRECT: Defined later in the file

  @dataclass
  class Location:
      name: str
  ```
- **Example of good practice on Python 3.13 or older** (the same file, with the import added):
  ```python
  from __future__ import annotations  # CORRECT: The first import; the rest of the file is as above

  from dataclasses import dataclass
  from typing import Optional, TYPE_CHECKING
  ```
- **Example of bad practice** (DO NOT USE):
  ```python
  from __future__ import annotations  # WRONG on Python 3.14 or later: Delete it

  from dataclasses import dataclass
  from typing import Optional

  @dataclass
  class Asset:
      name: str
      type: Optional["AssetType"] = None  # WRONG on every version: Quoted
  ```

### Principle: Use Lowercase Built-in Generics for Type Hints
- **MANDATORY**: Use lowercase built-in generic types (`list`, `dict`, `set`, `tuple`) instead of uppercase `typing` module types (`List`, `Dict`, `Set`, `Tuple`)
- **Pattern**: Use `list[str]`, `dict[str, int]`, `set[str]`, `tuple[str, int]` instead of `List[str]`, `Dict[str, int]`, `Set[str]`, `Tuple[str, int]`
- **Rationale**: Python 3.9+ supports lowercase generics directly; they're cleaner and don't require imports from `typing`
- **Benefits**: Cleaner code, fewer imports, better readability, aligns with modern Python style
- **Example of good practice**:
  ```python
  from typing import Any, Optional  # Only import what's needed from typing

  def process_items(items: list[str]) -> dict[str, int]:
      counts: dict[str, int] = {}
      seen: set[str] = set()
      pairs: list[tuple[str, str]] = []
      # ...
  ```
- **Example of bad practice** (DO NOT USE):
  ```python
  from typing import List, Dict, Set, Tuple, Any  # WRONG: Unnecessary uppercase imports

  def process_items(items: List[str]) -> Dict[str, int]:  # WRONG: Use lowercase
      counts: Dict[str, int] = {}  # WRONG: Use lowercase
      seen: Set[str] = set()  # WRONG: Use lowercase
      pairs: List[Tuple[str, str]] = []  # WRONG: Use lowercase
  ```
- **Note**: This applies to Python 3.9+. For older Python versions, uppercase `typing` module types may be required.

### Principle: Type Aliases for Complex Types
- **MANDATORY**: For complex nested types, declare named type aliases near the top of the module
- **Pattern**: `UriToPropertiesDict: type = dict[str, dict[str, Any]]`
- **Rationale**: Self-documenting, DRY, easier to maintain
- **Benefits**: Clarity, consistency, single source of truth for type definitions

### Principle: Transparent Type-Hinting with Named Types (MANDATORY)
- **MANDATORY**: Use named type aliases for all types that represent domain concepts, not just complex nested types
- **Pattern**: Define type aliases at the top of the module (or in a shared `models.py` file) for domain-specific types (e.g., `AssetTypeUri`, `PointRoleUri`, `AssetName`, `PointName`) and use them consistently throughout method signatures
- **Rationale**: Makes type hints self-documenting and transparent - readers immediately understand what each parameter represents without consulting documentation
- **Benefits**:
  - **Clarity**: `def upsert_asset(name: AssetName, asset_type_uri: AssetTypeUri)` is immediately clear
  - **Transparency**: Type hints reveal domain semantics, not just technical types
  - **Consistency**: Single source of truth for type definitions across the codebase
  - **Refactoring safety**: Changing the underlying type (e.g., from `str` to a custom class) only requires updating the alias definition
- **When to use**: Apply to all domain-specific types, even simple ones like `str` when they represent specific domain concepts (URIs, names, identifiers)
- **Example**:
  ```python
  # At top of module or in models.py
  AssetTypeUri = str  # URI for AssetType in dotted-namespace format
  PointRoleUri = str  # URI for PointRole in dotted-namespace format
  AssetName = str  # Primary identifier for Asset instances
  PointName = str  # Primary identifier for Point instances

  # In method signatures
  def upsert_asset(
      self,
      name: AssetName,  # Clear: this is an Asset name
      asset_type_uri: AssetTypeUri  # Clear: this is an AssetType URI
  ) -> Asset:
      ...

  def add_point_roles_to_point(
      self,
      point_name: PointName,  # Clear: this is a Point name
      point_role_uris: list[PointRoleUri]  # Clear: list of PointRole URIs
  ) -> list[PointRole]:
      ...
  ```
- **Anti-pattern** (DO NOT USE):
  ```python
  # WRONG: Ambiguous: what does this str represent?
  def upsert_asset(self, name: str, asset_type_uri: str) -> Asset:
      ...

  # WRONG: Unclear: is this a URI? a name? what format?
  def add_point_roles_to_point(self, point_name: str, point_role_uris: list[str]) -> list[PointRole]:
      ...
  ```

### Principle: Explicit Type Annotations on Significant Local Variables (MANDATORY)
- **MANDATORY**: All significant local variables — variables that hold domain data, intermediate computation results, or values whose type is not immediately obvious — must have explicit type annotations.
- **"Significant" includes**: Variables holding collections of domain objects, counters/totals, timer values, lookup dictionaries, cleaned/validated data, and any variable whose type is not trivially obvious from the right-hand side.
- **Rationale**: In large and complex codebases, explicit type annotations on local variables allow readers to understand the code without hovering, tracing assignments, or consulting IDE tooling. They serve as inline documentation.
- **Benefits**: Self-documenting code, easier code reviews, better IDE support, catches type mismatches earlier
- **Example of good practice**:
  ```python
  # CORRECT: Every significant variable is annotated
  start_time: float = time.time()
  clean_labels: list[SchemaNamespaceLabel] = [label.strip() for label in labels if label and label.strip()]
  total_rows: int = len(clean_rows)
  asset_names: list[AssetName] = [row['name'] for row in result]
  spatial_element_names: list[SpatialElementName] = [row['name'] for row in result]
  points_by_asset: dict[AssetName, ReturnedPoints] = {}
  elapsed_time: float = time.time() - start_time
  ```
- **Example of bad practice** (DO NOT USE):
  ```python
  # WRONG: Unannotated variables force readers to trace types
  start_time = time.time()
  clean_labels = [label.strip() for label in labels if label and label.strip()]
  total_rows = len(clean_rows)
  asset_names = [row['name'] for row in result]
  result = {}
  elapsed_time = time.time() - start_time
  ```
- **When annotation is NOT required**: Simple loop variables (`for i in range(n)`), trivially obvious assignments (`name = "hello"`), and throwaway variables.

### Principle: Non-Mutable Default Arguments (MANDATORY)
- **MANDATORY**: Never use mutable objects (`list`, `dict`, `set`) as default argument values in function/method signatures. Use `None` and create the mutable object inside the function body.
- **Pattern**: `def f(items: Optional[list[str]] = None):` with `items = items or []` inside the body if needed, or simply test `if items:` / `if not items:`.
- **Rationale**: Python evaluates default arguments once at function definition time, not at each call. A mutable default is shared across all calls, leading to unexpected state leakage between invocations — one of Python's most well-known gotchas.
- **Benefits**: Prevents subtle shared-state bugs, follows Python community best practice, satisfies linter rules (e.g., Ruff B006)
- **Example of good practice**:
  ```python
  # CORRECT: None default, create mutable inside body
  def get_assets(
      self,
      djangolike_filters: Optional[dict[str, Any]] = None,
  ) -> list[Asset]:
      if not djangolike_filters:
          assets = Asset.nodes.all()
      else:
          assets = Asset.nodes.filter(**djangolike_filters)
      ...
  ```
- **Example of bad practice** (DO NOT USE):
  ```python
  # WRONG: Mutable default - shared across all calls
  def get_assets(
      self,
      djangolike_filters: dict[str, Any] = {},  # BUG: shared mutable default
  ) -> list[Asset]:
      assets = Asset.nodes.filter(**djangolike_filters)
      ...
  ```

## Function Call Conventions

### Principle: Prefer Keyword Arguments Over Positional Arguments (MANDATORY)
- **MANDATORY**: Generally prefer keyword arguments in function/method calls over positional-only arguments, especially when calling methods with multiple parameters or when the argument list may change over time.
- **Rationale**: Keyword arguments provide better resilience to API changes - if a method's signature changes (e.g., parameters are added, removed, or reordered), keyword-based calls are less likely to break. They also improve code readability and self-documentation.
- **When to use keyword arguments**:
  - When calling methods with multiple parameters (2+ parameters)
  - When calling methods that may have their signatures changed in the future
  - When the parameter order might be ambiguous or non-obvious
  - When calling methods defined in external libraries or frameworks
- **When positional arguments are acceptable**:
  - Single-parameter calls where the parameter name is obvious from context
  - Calls to well-established, stable APIs where the parameter order is conventional (e.g., `print(value)`, `len(sequence)`)
  - When the method signature explicitly documents positional-only parameters (rare)
- **Benefits**:
  - **Resilience**: Less likely to break when method signatures change
  - **Readability**: Code is self-documenting - parameter names clarify intent
  - **Safety**: Reduces risk of passing arguments in the wrong order
  - **Maintainability**: Easier to refactor and update when APIs evolve
- **Example of good practice**:
  ```python
  # CORRECT: Keyword arguments make intent clear and are resilient to signature changes
  schema.upsert_asset_type(uri="hcb-hvac.AirHandlingUnit", label="Air Handling Unit")
  po.upsert_asset(name="AHU-01", asset_type_uri="hcb-hvac.AirHandlingUnit", uuid="abc-123")
  po.add_points_to_asset(asset_name="AHU-01", point_names=["AHU-01-SAT", "AHU-01-RAT"])

  # CORRECT: Lambda calls with keyword arguments
  lambda po: po.upsert_asset(name=name, asset_type_uri=asset_type_uri, uuid=uuid)
  lambda schema: schema.upsert_asset_type(uri=uri, label=label)
  ```
- **Example of bad practice** (DO NOT USE):
  ```python
  # WRONG: Positional arguments are brittle - will break if signature changes
  schema.upsert_asset_type("hcb-hvac.AirHandlingUnit", "Air Handling Unit")
  po.upsert_asset("AHU-01", "hcb-hvac.AirHandlingUnit", "abc-123")
  po.add_points_to_asset("AHU-01", ["AHU-01-SAT", "AHU-01-RAT"])

  # WRONG: Lambda calls with positional arguments - fragile to API changes
  lambda po: po.upsert_asset(name, asset_type_uri, uuid)
  lambda schema: schema.upsert_asset_type(uri, label)
  ```
- **Note**: This principle is especially important when:
  - Calling methods through lambda wrappers or helper functions (where the signature may change)
  - Working with evolving APIs or libraries under active development
  - Writing wrapper code that delegates to underlying methods (as the underlying signatures may change)

## Dataclass Patterns

### Principle: Dataclass Creation Timing
- **MANDATORY**: Create dataclass instances RIGHT BEFORE return statements, AFTER all database/IO operations are complete
- **Rationale**: Separates "business logic" from "result preparation"
- **Benefits**: Clear separation of concerns, easier to see what's being persisted vs returned

**WRONG**:
```python
def create_item(self, data: dict) -> Item:
    item = Item(**data)  # WRONG: Too early
    self._save_to_db(data)
    return item
```

**CORRECT**:
```python
def create_item(self, data: dict) -> Item:
    self._save_to_db(data)  # Business logic first
    return Item(**data)  # CORRECT: Create right before return
```

## Code Cleanup and Maintenance

### Principle: Remove Unused Code (MANDATORY)
- **MANDATORY**: Regularly audit and remove unused code to maintain codebase cleanliness and reduce maintenance burden.
- **Unused code includes**:
  - Unused imports (not referenced anywhere in the module)
  - Unused private methods (methods starting with `_` that are never called)
  - Unused query files (Cypher query files not loaded in `_queries.py` or used in code)
  - Unused constants or type aliases
  - Obsolete helper methods (e.g., `_get_point_role_and_aspect_type_caches` if replaced by better patterns)
- **Rationale**: Unused code:
  - Increases cognitive load for maintainers
  - Can mislead developers into thinking code is used
  - Adds unnecessary maintenance overhead
  - Clutters the codebase
- **When to remove**: During code reviews, refactoring sessions, or when explicitly identified
- **Benefits**: Cleaner codebase, easier navigation, reduced confusion

**Example of good practice**:
```python
# ✅ All imports are used
from dataclasses import dataclass
from typing import Any, Optional
from neomodel.exceptions import DoesNotExist


# ✅ All methods are called somewhere
def _extract_namespace_from_uri(uri: str) -> str:
    # ... used in multiple places
```

**Example of bad practice** (DO NOT USE):
```python
# ❌ Unused import
from typing import Union  # Never used

# ❌ Unused private method
def _generate_uri_from_label(label: str) -> str:
    # ... never called anywhere
    pass

# ❌ Obsolete helper method (replaced by better pattern)
def _get_point_role_and_aspect_type_caches(
    self,
    point_role_uris: Optional[set[PointRoleURI]] = None,
    aspect_type_uris: Optional[set[AspectTypeURI]] = None
) -> tuple[dict[PointRoleURI, PointRole], dict[AspectTypeURI, AspectType]]:
    # ... no longer used - replaced by batch serialization helpers
    pass
```

## Import Organization

### Principle: Standard Import Ordering (MANDATORY)
- **MANDATORY**: Imports must follow a consistent ordering pattern for readability and maintainability.
- **Standard Order**:
  1. **Future imports** (only for Python 3.13 or older): `from __future__ import annotations`
  2. **Standard library imports**: `import argparse`, `import json`, `from pathlib import Path`
  3. **Third-party imports**: `import pandas as pd`, `from tqdm import tqdm`
  4. **Internal/local imports**: absolute imports from the current project/package (e.g. `from autonomous_building import ...`, `from agent_neo.graph import ...`)
  5. **Relative local imports** (when used): same-package relative imports (e.g. `from .enum import GraphEdgeKind`, `from .._django import Agent`)
  6. **`TYPE_CHECKING` imports** (when used): the `if TYPE_CHECKING:` block and its indented imports — always **last** in the import section
  7. **Within each group**: **MANDATORY** - Alphabetical ordering (unless explicitly instructed/overridden otherwise)

**Example of good practice**:
```python
#!/usr/bin/env python3
"""Example script with proper import ordering"""


# 1. Future imports (only for Python 3.13 or older)
from __future__ import annotations

# 2. Standard library imports (alphabetical)
import argparse
import json
from pathlib import Path

# 3. Third-party imports (alphabetical)
import pandas as pd

# 4. Internal/local imports
from autonomous_building import AutonomousBuilding
from autonomous_building.util.paths import BUILDINGS_DIR_PATH
```

**Example of bad practice** (DO NOT USE):
```python
# WRONG: Mixed ordering - hard to read and maintain
from autonomous_building import AutonomousBuilding
import json
import pandas as pd
from pathlib import Path
import argparse
```

### Benefits of Standard Import Ordering
- **Readability**: Easy to scan and find imports
- **Consistency**: All files follow the same pattern
- **Tool compatibility**: Works well with auto-formatters (black, isort)
- **Maintainability**: Clear separation between stdlib, third-party, and internal code

### Import Grouping Rules
- **Group by source**: `__future__` → standard library → third-party → internal/local (absolute) → relative local → `TYPE_CHECKING`
- **Two blank lines after the module docstring**: Put **two blank lines** between the module docstring and the first import block. A module without a docstring starts with its imports (after any shebang line).
- **Separate groups with single blank lines**: Put **exactly one blank line** between each import block listed above. Do not run adjacent groups together (e.g. never place `from typing import ...` immediately above `from django...` without a blank line between them).
- **Two blank lines after imports**: After the final import block (including a trailing `if TYPE_CHECKING:` block when present), put **two blank lines** before the next module content (`__all__`, module-level constants, type aliases, or class/function definitions).
- **Two blank lines around `__all__`**: The rule runs both ways — **two blank lines** precede the `__all__` block (the "two blank lines after imports" case whenever `__all__` immediately follows the imports or a trailing `if TYPE_CHECKING:` block) and **two blank lines** follow the block's closing line before whatever comes next (module-level constants, section banners, class/function definitions). Auto-formatters do not reliably preserve this (`ruff check --fix` normalizes the gap after a `TYPE_CHECKING` block down to one blank line while also accepting two), so re-check the spacing after any formatter pass.
- **Tooling**: With ruff, set `lines-after-imports = 2` under `[tool.ruff.lint.isort]` (or `[tool.ruff.isort]` in older configs). The default (`-1`) wants a single blank line before non-definition statements such as `__all__`, and reports two as `I001`. `ruff format` collapses the docstring gap to one blank line and has no setting for it, so do not run it over modules that follow this layout, or restore the second blank line afterwards.
- **Group comments**: **RECOMMENDED** - Add comments identifying each import group for clarity (e.g., `# Standard library imports (alphabetical)`, `# Third-party imports (alphabetical)`, `# Internal imports (alphabetical)`)
- **Within groups**: **MANDATORY** - Alphabetical ordering (unless explicitly instructed/overridden otherwise)
- **Relative vs absolute**: Use absolute imports for cross-package imports; use relative imports for same-package modules. **Order**: absolute internal/local imports first, then relative local imports (each subgroup alphabetically ordered). Do not mix third-party imports into the local/relative groups.
- **Organize large import lists**: For large import lists (e.g., many query constants), use comments to group related imports for readability
  - **Pattern**: `# Group name` comment before related imports
  - **When to use**: When importing 10+ items from a single module, especially when they can be logically grouped
  - **Benefits**: Makes large import lists scannable and maintainable
  - **Example**:
    ```python
    from ._graph_db_queries import (
        # SchemaNamespace queries
        UPSERT_SCHEMA_NAMESPACE,
        GET_SCHEMA_NAMESPACE,
        # AssetType queries
        UPSERT_ASSET_TYPE,
        GET_ASSET_TYPE,
    )
    ```

**Example with Group Comments:**
```python
# Standard library imports (alphabetical)
from dataclasses import asdict, dataclass
import inspect
import json
import os
from pathlib import Path
from typing import TYPE_CHECKING, Any, Literal, LiteralString
from uuid import UUID

# Third-party imports (alphabetical)
from dana.core.agent.star_agent import STARAgent

# Internal imports (alphabetical)
from ORION.ontology.physical._django.models import AssetName, PointName, SpatialElementName
from ORION.util.llm import DEFAULT_LLM_PROVIDER, DEFAULT_LLM, DEFAULT_MAX_CONTEXT_TOKENS

# Relative local imports (alphabetical)
from .._django import Agent as AgentInDb, ProblemSolvingSession

if TYPE_CHECKING:
    from rest_framework.viewsets import ReadOnlyModelViewSet


__all__ = [
    "DEFAULT_LLM",
    "STARAgent",
]
```

**Example of bad practice** (DO NOT USE):
```python
from typing import Any
from django.db import models
from agent_neo.graph.queries import GraphDbQueryAndReturnHeaderList
if TYPE_CHECKING:
    from rest_framework.viewsets import ReadOnlyModelViewSet
type Row = list[Any]
```

**Benefits of Group Comments:**
- **Clarity**: Comments make import groups immediately obvious
- **Maintainability**: Easy to see which imports belong to which category
- **Code Review**: Reviewers can quickly verify import organization compliance
- **Self-Documentation**: Code explains its own organization

### Principle: Sensible Use of Lazy Imports (MANDATORY)
- **MANDATORY**: Import plainly by default. Use a `lazy` import (PEP 810, Python 3.15+) **only where it solves a real problem**, and **never at the expense of readability**.
- **Real problems it solves**:
  - **Slow start-up**: a command line must start without a heavy dependency that most of its commands do not need. Put the `lazy` import **at the entry point** (the command-line module, the package's `__init__.py`), so that the modules behind it keep plain imports. Measure the gain first.
  - **Circular imports** that a better module structure cannot remove, between modules that use each other's names only after both have loaded.
  - **Optional dependencies** that may not be installed.
- **Not a reason**: a module that is already loaded by then, or that loads in no time.
- **Imports that only annotations need**: import plainly where that works. Where it would be circular or slow, use either an `if TYPE_CHECKING:` block or a `lazy` import (the convention PEP 810 introduces). Prefer `lazy` where something evaluates the annotation at runtime (e.g. `inspect.signature` on Python 3.14+, `typing.get_type_hints`), because a name under `if TYPE_CHECKING:` cannot be resolved there.
- **Fields of dataclasses, `NamedTuple`s, `TypedDict`s and `Protocol`s**: creating the class evaluates its fields' annotations, which loads a lazily imported type immediately. Import such a type plainly, or under `if TYPE_CHECKING:` where a plain import would be circular, and write the field plainly.
- **No workarounds to keep an import lazy**: no type alias, no quoted type name, no wrapper. If laziness needs one, move the laziness to the entry point, or drop it.
- **Placement**: put `lazy` imports at the end of their import group, under a short comment that names the problem they solve.
- **Rationale**: a lazy import moves a module's cost, and its import errors, to a later and less obvious place. That is worth it for a real problem, and clutter otherwise.

**Example of good practice** (the entry point is lazy, the module behind it is plain):
```python
# mypackage/__init__.py: the command line imports it at every start

# Lazy: a project loads the database stack, which the command line starts without.
lazy from .project import Project
```

```python
# mypackage/project.py
from dataclasses import dataclass

from .database import Session


@dataclass
class Project:
    session: Session
```

**Example of bad practice** (DO NOT USE):
```python
# mypackage/project.py
from dataclasses import dataclass

lazy from .database import Session


# WRONG: an alias that exists only to keep the dataclass from loading the lazy import
type _Session = Session


@dataclass
class Project:
    session: _Session
    replicas: "list[Session]"  # WRONG: quoted for the same reason
```

## Progress Tracking

### Principle: Use tqdm for Progress Tracking
- **MANDATORY**: Use `tqdm` for visual progress bars in long-running operations
- **NEVER** use callback functions for progress tracking
- **Pattern**: `for start in tqdm(range(...), desc="Processing", unit="chunk"):`
- **Rationale**: Cleaner API, automatic progress display, no manual callback management
- **Benefits**: Better user experience, less code, consistent progress display
- **Client script usage**: Client scripts should also use `tqdm` when they have their own loops (e.g., iterating over grouped data before calling library methods), even though library methods use `tqdm` internally
- **Example**: When processing grouped data in a client script before calling library methods, wrap the iteration with `tqdm`:
  ```python
  for asset_type_uri, point_role_labels in tqdm(
      asset_type_to_point_role_labels.items(),
      desc="Adding point roles to asset types",
      unit="asset type"
  ):
      # Map labels to URIs and call library method
      schema.add_point_roles_to_asset_type(asset_type_uri, point_role_uris)
  ```

## Class Constants and Initialization Defaults

### Principle: Extract Initialization Defaults as Class Constants
- **DEFAULT PRACTICE**: Default values used in `__init__` method parameters should usually be defined as class constants (not hardcoded in the method signature).
- This improves clarity, maintainability, and makes defaults discoverable and reusable.
- Class constants for initialization defaults should:
  - Be defined at the class level (before `__init__`)
  - Follow explicit naming conventions (e.g., `DEFAULT_RESOURCE_TYPE_STR: str`, `DEFAULT_PDF_FILE_NAME_STR: str`)
  - Include type annotations for clarity
  - Be referenced in `__init__` method signatures and implementations
- **Pragmatic exceptions (allowed)**:
  - Dataclasses or lightweight runtime classes that read framework settings directly and do not benefit from extra `DEFAULT_*` aliases.
  - Cases where adding class constants would only duplicate existing canonical configuration without improving readability.
  - One-off scripts/tools where class-level constants would add ceremony without reuse value.
- **Rule of thumb**: prefer the option that makes the file easier to scan. Do not add indirection purely for stylistic compliance.
- **Examples of good practice**:
  ```python
  class MyResource:
      DEFAULT_RESOURCE_TYPE_STR: str = 'my-resource-type'
      DEFAULT_RESOURCE_ID_STR: str = 'my-resource-id'
      DEFAULT_CONFIG_FILE_NAME_STR: str = 'config.yml'

      def __init__(self,
                   resource_type: str = DEFAULT_RESOURCE_TYPE_STR,
                   resource_id: str = DEFAULT_RESOURCE_ID_STR,
                   **kwargs):
          # Use constants in implementation
          config_path = Path(__file__).parent / self.DEFAULT_CONFIG_FILE_NAME_STR
  ```
- **Examples of bad practice** (DO NOT USE):
  ```python
  class MyResource:
      def __init__(self,
                   resource_type: str = 'my-resource-type',  # WRONG: Hardcoded default
                   resource_id: str = 'my-resource-id',      # WRONG: Hardcoded default
                   **kwargs):
          default_pdf = Path(__file__).parent / "file.pdf"  # WRONG: Hardcoded in method
  ```
- Benefits:
  - **Clarity**: Defaults are visible at class level, not buried in method signatures
  - **Maintainability**: Single source of truth for default values
  - **Reusability**: Constants can be referenced elsewhere in the class
  - **Discoverability**: Easy to find and understand all class defaults

## Code Simplification Patterns

### Principle: Prefer `or` Operator for Simple Fallback Patterns (MANDATORY)
- **MANDATORY**: Use the `or` operator instead of `if ... else` for simple fallback patterns when the falsy value behavior is appropriate.
- **Pattern**: Replace `value if value else default` with `value or default`
- **When to use**: When you want to use a default value when the original value is falsy (None, empty string, empty list, empty dict, 0, False, etc.)
- **When NOT to use**: When you need to distinguish between `None` and other falsy values (e.g., `0` or `False` are valid values that should not be replaced)
- **Rationale**: More concise, Pythonic, and easier to read
- **Benefits**: Cleaner code, reduced verbosity, consistent with Python idioms

**Example of good practice**:
```python
# CORRECT: Use 'or' for simple fallback patterns
filtered_properties = {k: v for k, v in properties.items() if k not in ['uri', 'label']}
properties_param = filtered_properties or None  # Empty dict becomes None

tags = properties.get('tags')
tags_param = tags or []  # None or empty list becomes []

value = properties.get('value')
final_value = value or normalized_uri  # None or empty string becomes normalized_uri
```

**Example of bad practice** (DO NOT USE):
```python
# WRONG: Verbose if-else pattern when 'or' is more appropriate
filtered_properties = {k: v for k, v in properties.items() if k not in ['uri', 'label']}
properties_param = filtered_properties if filtered_properties else None  # WRONG: Too verbose

tags = properties.get('tags')
tags_param = tags if tags else []  # WRONG: Too verbose

value = properties.get('value')
final_value = value if value is not None else normalized_uri  # WRONG: Too verbose (unless you need to preserve empty strings)
```

**When to keep `if ... else`**:
```python
# CORRECT: Keep if-else when you need to distinguish None from other falsy values
count = data.get('count')
# If count could be 0 (which is valid), use explicit None check
final_count = count if count is not None else default_count  # CORRECT: Preserves 0 as valid value

# CORRECT: Keep if-else for complex conditions
result = value if condition and other_condition else default  # CORRECT: Complex condition
```

**Common patterns**:
- `value or None` - Use None when value is falsy
- `value or []` - Use empty list when value is falsy (None, empty list, etc.)
- `value or {}` - Use empty dict when value is falsy
- `value or default_string` - Use default string when value is falsy (None, empty string, etc.)
- `value or normalized_uri` - Use normalized URI when value is falsy (common for URI fallbacks)

## Validation and Error Handling

### Principle: Prefer Explicit `raise` Over `assert` for Validation (MANDATORY)
- **MANDATORY**: Use explicit `raise ValueError` / `raise TypeError` instead of `assert` statements for validating function arguments, pre-conditions, and data integrity checks.
- **Rationale**: Python's `assert` statements are **stripped entirely** when the interpreter runs in optimized mode (`python -O` or `python -OO`). This means any validation relying on `assert` silently disappears in production, allowing invalid data to propagate and cause hard-to-diagnose failures far from the source.
- **When `assert` is acceptable**: Only in test code (`test_*.py` / `*_test.py`) where assertions are the expected mechanism, or in truly unreachable-code guards during development that are not required for correctness.
- **When `raise` is required**: All runtime validation — checking that required data is present, that types are correct, that pre-conditions hold before performing operations.
- **Benefits**: Validation survives optimized mode, clearer intent (the exception type documents *what* went wrong), better traceability in production logs.

**Example of good practice**:
```python
def get_points(self, obj: Asset) -> list[str]:
    names = getattr(obj, '_prefetched_point_names', None)
    if names is None:
        raise ValueError(
            f"Expected '_prefetched_point_names' on {obj.__class__.__name__} instance. "
            "Ensure get_queryset() pre-fetches relationships."
        )
    if not isinstance(names, list):
        raise TypeError(
            f"Expected '_prefetched_point_names' to be a list, got {type(names).__name__}"
        )
    return names
```

**Example of bad practice** (DO NOT USE):
```python
def get_points(self, obj: Asset) -> list[str]:
    names = getattr(obj, '_prefetched_point_names', None)
    # WRONG: assert is stripped in optimized mode (-O) — validation silently disappears
    assert names is not None, "Expected '_prefetched_point_names' on instance"
    assert isinstance(names, list), f"Expected list, got {type(names).__name__}"
    return names
```

---

## Output and User Interface Guidelines

### Principle: Avoid Emoji Characters in Output (MANDATORY)

- **MANDATORY**: Do not use emoji characters (checkmarks, X marks, warning symbols, etc.) in print statements, log messages, or any user-facing output.
- **Rationale**: Emoji characters often cause encoding problems on Windows systems, leading to `UnicodeEncodeError` exceptions when the console encoding (typically `cp1252` on Windows) cannot represent these characters.
- **Impact**: Scripts and applications may crash with errors like:
  ```
  UnicodeEncodeError: 'charmap' codec can't encode character '\u2705' in position 0: character maps to <undefined>
  ```
- **Solution**: Use plain text alternatives:
  - "SUCCESS:" or "OK:" or just remove
  - "ERROR:" or "FAILED:"
  - "WARNING:" or "WARN:"
- **When to apply**: All print statements, log messages, error messages, and any text output that may be displayed in a console or terminal.
- **Benefits**: Cross-platform compatibility, reliable execution on Windows, no encoding errors.

**Example of good practice**:
```python
# CORRECT: Plain text - works on all platforms
print("Assets upserted successfully.")
print("WARNING: Some CSV labels not found in database")
print("ERROR: Found 5 assets with conflicting asset_type values")
print("SUCCESS: All CSV labels verified in database")
```

**Example of bad practice** (DO NOT USE):
```python
# WRONG: Emoji characters - causes encoding errors on Windows
print("Assets upserted successfully.")  # Emoji removed for cross-platform compatibility
print("WARNING: Some CSV labels not found in database")  # Emoji removed
print("ERROR: Found 5 assets with conflicting asset_type values")  # Emoji removed
print("SUCCESS: All CSV labels verified in database")  # Emoji removed
```

---

## Lightweight Instantiation

### Principle: Lightweight Instantiation and Lazy Indexing
- **MANDATORY**: Do not perform expensive operations (indexing, file I/O, network calls) in `__init__`
- **Terminology Clarification**:
  - **Initialization/Instantiation**: Creating the object instance (`__init__`) - should be lightweight
  - **Indexing**: Computing potentially large and complex intermediate structures to aid accurate and fast subsequent retrieval - should happen lazily
- **Separation of Concerns**: Separate indexing time (when intermediate structures are computed) from retrieval/usage time (when they are used)
- Perform expensive operations lazily (on first access) via properties or in retrieval methods
- This ensures fast instantiation and avoids side effects during import
- **Pattern**: For cases involving indexing resources and then using them, use an explicit intermediate helper method like `_get_or_create_<index-or-something-else-specific>()` that handles lazy indexing logic and returns the needed content. This is more disciplined than directly calling `index()` in retrieval methods.
- **Example**: A resource's `index()` method (which computes intermediate structures) should be called lazily via an intermediate helper method (e.g., `_get_or_create_section_index()`), not directly in retrieval methods or in `__init__`

---

## Code Review Checklist

### Principle: Regular Code Quality Audits (MANDATORY)

- **MANDATORY**: During code reviews, refactoring sessions, or maintenance work, regularly audit code for quality issues.
- **Review questions to ask**:
  1. **Unused Code**: Does this module/submodule still have unused imports and unused private methods? Those should be deleted.
  2. **Database Efficiency**: Are there loops of database operations that indicate potentially inefficient database handling? Those should be optimized away if confirmed to be of the N+1 variant, or at least raised for mutual discussion.

### Unused Code Removal

- **MANDATORY**: Remove unused code to maintain codebase cleanliness and reduce maintenance burden.
- **What to check for**:
  - Unused imports (not referenced anywhere in the module)
  - Unused private methods (methods starting with `_` that are never called)
  - Unused query files (database query files not loaded or used in code)
  - Unused constants or type aliases
- **Rationale**: Unused code increases cognitive load, can mislead developers, adds maintenance overhead, and clutters the codebase.
- **When to remove**: During code reviews, refactoring sessions, or when explicitly identified.

**Example of good practice**:
```python
# CORRECT: All imports are used
from dataclasses import dataclass
from typing import Any, Optional


# CORRECT: All methods are called somewhere
def _extract_namespace_from_uri(uri: str) -> str:
    # ... used in multiple places
```

**Example of bad practice** (DO NOT USE):
```python
# WRONG: Unused import
from typing import Union  # Never used

# WRONG: Unused private method
def _generate_uri_from_label(label: str) -> str:
    # ... never called anywhere
    pass
```

### Database Efficiency in Loops

- **MANDATORY**: Check for loops of database operations that indicate potentially inefficient database handling.
- **N+1 Query Problem**: Making 1 query to get a list, then N additional queries (one per item) to get related data = N+1 queries total.
- **What to check for**:
  - Loops that iterate over database results and make additional database queries for each item
  - Loops that access relationship properties without pre-loading
  - Patterns that could be optimized with batch queries or pre-fetching
- **Action**: Optimize away if confirmed to be of the N+1 variant, or at least raise for mutual discussion.
- **Solution Pattern**: Pre-fetch all needed data in batch queries, then use in-memory caches for lookups.

**Example of good practice**:
```python
# CORRECT: Pre-fetching pattern - 2 queries total (not N+1)
aspect_uris = [row['uri'] for row in rows]
aspect_nodes = Aspect.nodes.filter(uri__in=aspect_uris)  # 1 batch query
aspect_cache: dict[str, Aspect] = {a.uri: a for a in aspect_nodes}

# Iterate using cache (no additional queries)
for row in rows:
    aspect_node = aspect_cache.get(row['uri'])  # O(1) lookup
    # ... use aspect_node
```

**Example of bad practice** (DO NOT USE):
```python
# WRONG: N+1 problem - 1 + N queries
for row in rows:
    aspect_node = Aspect.nodes.get(uri=row['uri'])  # N queries in loop!
    # ... use aspect_node
```

### Principle: NodeSets and QuerySets Are Iterable (MANDATORY)

- **MANDATORY**: Do not unnecessarily materialize NodeSets or QuerySets into lists just for iteration.
- **Pattern**: Iterate directly over NodeSets/QuerySets - they are already iterable.
- **When materialization is acceptable**:
  - When you need to attach prefetched data to instances (but still return the original queryset)
  - When you need to cache data on an admin instance (but still return the original queryset)
  - When you need to count items multiple times (but prefer `.count()` method)
- **When materialization is NOT acceptable**:
  - Just for iteration: `for item in list(queryset):` → Use `for item in queryset:` instead
  - Just for collecting identifiers: `uris = [item.uri for item in list(queryset)]` → Use `uris = [item.uri for item in queryset]` instead
- **Rationale**: NodeSets and QuerySets are iterable by design. Materializing to lists adds unnecessary overhead and memory usage.
- **Benefits**: More efficient, less memory usage, cleaner code

**Example of good practice**:
```python
# CORRECT: Iterate directly over NodeSet
asset_types = AssetType.nodes.all()
asset_type_uris = [at.uri for at in asset_types]  # NodeSet is iterable

# CORRECT: Iterate directly in loop
for asset_type in asset_types:
    process(asset_type)
```

**Example of bad practice** (DO NOT USE):
```python
# WRONG: Unnecessary materialization just for iteration
asset_types = AssetType.nodes.all()
asset_types_list = list(asset_types)  # WRONG: Unnecessary
asset_type_uris = [at.uri for at in asset_types_list]

# WRONG: Materializing just for loop
for asset_type in list(asset_types):  # WRONG: Unnecessary
    process(asset_type)
```