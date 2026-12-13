
# 1. PARAMETERS FILL CODE

**Purpose:** Automate parameter filling in Revit elements.


###  Source Code

```python
import clr
clr.AddReference("RevitServices")
from RevitServices.Persistence import DocumentManager
from RevitServices.Transactions import TransactionManager
clr.AddReference("RevitAPI")
from Autodesk.Revit.DB import FilteredElementCollector, BuiltInCategory, StorageType

doc = DocumentManager.Instance.CurrentDBDocument
view = doc.ActiveView

conduits = list(FilteredElementCollector(doc, view.Id).OfCategory(BuiltInCategory.OST_Conduit).WhereElementIsNotElementType().ToElements())
fittings = list(FilteredElementCollector(doc, view.Id).OfCategory(BuiltInCategory.OST_ConduitFitting).WhereElementIsNotElementType().ToElements())

all_elems = {e.Id.Value: e for e in conduits + fittings}

def get_neighbors(el):
    cm = getattr(el, "ConnectorManager", None)
    if cm is None and getattr(el, "MEPModel", None):
        cm = el.MEPModel.ConnectorManager
    if cm is None:
        return []
    neighbors = []
    for conn in cm.Connectors:
        for ref in conn.AllRefs:
            if ref.Owner:
                nid = ref.Owner.Id.Value
                if nid in all_elems and nid != el.Id.Value:
                    neighbors.append(nid)
    return neighbors

visited = set()
runs = []

for c in conduits:
    cid = c.Id.Value
    if cid in visited:
        continue
    run = []
    queue = [cid]
    visited.add(cid)
    while queue:
        curr_id = queue.pop(0)
        curr_el = all_elems[curr_id]
        run.append(curr_el)
        for nid in get_neighbors(curr_el):
            if nid not in visited:
                visited.add(nid)
                queue.append(nid)
    runs.append(run)

def get_val(p):
    if not p.HasValue:
        return None
    if p.StorageType == StorageType.String:
        v = p.AsString()
        return (v, v) if v else None
    if p.StorageType == StorageType.Double:
        v = p.AsDouble()
        return (p.AsValueString() or str(v), v)
    if p.StorageType == StorageType.Integer:
        v = p.AsInteger()
        return (p.AsValueString() or str(v), v)
    if p.StorageType == StorageType.ElementId:
        eid = p.AsElementId()
        return (p.AsValueString() or str(eid.Value), eid) if eid.Value != -1 else None
    return None

report = []
TransactionManager.Instance.EnsureInTransaction(doc)
try:
    for i, run in enumerate(runs):
        param_data = {}
        for el in run:
            for p in el.Parameters:
                if p.IsReadOnly:
                    continue
                name = p.Definition.Name
                entry = param_data.setdefault(name, {"filled": [], "empties": []})
                val = get_val(p)
                if val is not None:
                    entry["filled"].append(val)
                else:
                    entry["empties"].append(p)

        run_msgs = []
        for name, data in sorted(param_data.items()):
            filled = data["filled"]
            empties = data["empties"]
            if filled and empties:
                unique_keys = {k for k, _ in filled}
                if len(unique_keys) == 1:
                    display_val, raw_val = filled[0]
                    for p in empties:
                        p.Set(raw_val)
                    run_msgs.append(f"  Copied '{name}' = {display_val} -> {len(empties)} element(s)")
                else:
                    run_msgs.append(f"  Skipped '{name}' (conflict: {sorted(unique_keys)})")

        report.append(f"Run {i+1} ({len(run)} elements):")
        report.extend(run_msgs if run_msgs else ["  Nothing to update"])
finally:
    TransactionManager.Instance.TransactionTaskDone()

OUT = report
```

📂 [View Original File](parameters%20%20fill%20code)

---

# 2. PIPE, CONDUIT & TRAY PARAMETERS

**Purpose:** Manage parameters for pipes, conduits and cable trays.

###  Source Code

```python
import clr
from collections import Counter
clr.AddReference("RevitServices")
from RevitServices.Persistence import DocumentManager
from RevitServices.Transactions import TransactionManager
clr.AddReference("RevitAPI")
from Autodesk.Revit.DB import ElementId, BuiltInCategory, StorageType

# Optional: put exact parameter names here, e.g. ["My Length", "Comments"]
# Leave [] to safely auto-handle custom/shared parameters only
target_params = []

systems = [
    ("Conduit", BuiltInCategory.OST_Conduit, BuiltInCategory.OST_ConduitFitting),
    ("Pipe", BuiltInCategory.OST_PipeCurves, BuiltInCategory.OST_PipeFitting),
    ("Duct", BuiltInCategory.OST_DuctCurves, BuiltInCategory.OST_DuctFitting),
    ("Cable Tray", BuiltInCategory.OST_CableTray, BuiltInCategory.OST_CableTrayFitting),
]

doc = DocumentManager.Instance.CurrentDBDocument

raw_sel = IN[0] if IN and IN[0] is not None else []
if not hasattr(raw_sel, "__iter__"):
    raw_sel = [raw_sel]
selected = [UnwrapElement(e) for e in raw_sel if e is not None]

def get_neighbors(el, all_elems):
    cm = getattr(el, "ConnectorManager", None)
    if cm is None and getattr(el, "MEPModel", None):
        cm = el.MEPModel.ConnectorManager
    if cm is None:
        return []
    neighbors = []
    for conn in cm.Connectors:
        for ref in conn.AllRefs:
            if ref.Owner:
                nid = ref.Owner.Id.Value
                if nid in all_elems and nid != el.Id.Value:
                    neighbors.append(nid)
    return neighbors

def find_runs(curves, fittings):
    all_elems = {e.Id.Value: e for e in curves + fittings}
    visited = set()
    runs = []
    for c in curves:
        cid = c.Id.Value
        if cid in visited:
            continue
        run = []
        queue = [cid]
        visited.add(cid)
        while queue:
            curr_id = queue.pop(0)
            curr_el = all_elems[curr_id]
            run.append(curr_el)
            for nid in get_neighbors(curr_el, all_elems):
                if nid not in visited:
                    visited.add(nid)
                    queue.append(nid)
        runs.append(run)
    return runs

def get_val(p):
    if not p.HasValue:
        return None
    if p.StorageType == StorageType.String:
        v = p.AsString()
        return (v, v) if v else None
    if p.StorageType == StorageType.Double:
        v = p.AsDouble()
        return (p.AsValueString() or str(v), v)
    if p.StorageType == StorageType.Integer:
        v = p.AsInteger()
        return (p.AsValueString() or str(v), v)
    if p.StorageType == StorageType.ElementId:
        eid = p.AsElementId()
        return (p.AsValueString() or str(eid.Value), eid) if eid.Value != -1 else None
    return None

if not selected:
    OUT = ["Please select elements using 'Select Model Elements' connected to IN[0]."]
else:
    report = []
    TransactionManager.Instance.EnsureInTransaction(doc)
    try:
        for label, curve_cat, fitting_cat in systems:
            curve_id = ElementId(curve_cat).Value
            fitting_id = ElementId(fitting_cat).Value

            curves = [e for e in selected if e.Category and e.Category.Id.Value == curve_id]
            fittings = [e for e in selected if e.Category and e.Category.Id.Value == fitting_id]
            if not curves:
                continue

            runs = find_runs(curves, fittings)
            sys_msgs = []

            for i, run in enumerate(runs):
                param_data = {}
                for el in run:
                    for p in el.Parameters:
                        if p.IsReadOnly:
                            continue
                        name = p.Definition.Name
                        if target_params:
                            if name not in target_params:
                                continue
                        elif p.Id.Value < 0:
                            continue

                        entry = param_data.setdefault(name, {"items": [], "filled": {}})
                        res = get_val(p)
                        if res is not None:
                            key, raw = res
                            entry["items"].append((p, key))
                            entry["filled"][key] = raw
                        else:
                            entry["items"].append((p, None))

                run_msgs = []
                for name, data in sorted(param_data.items()):
                    items = data["items"]
                    counts = Counter(k for _, k in items if k is not None)
                    if not counts:
                        continue

                    top = counts.most_common(2)
                    if len(top) == 1 or top[0][1] > top[1][1]:
                        winner_key = top[0][0]
                        winner_raw = data["filled"][winner_key]
                        to_update = [p for p, k in items if k != winner_key]
                        if to_update:
                            for p in to_update:
                                p.Set(winner_raw)
                            run_msgs.append(f"  Updated '{name}' = {winner_key} -> {len(to_update)} element(s)")

                if run_msgs:
                    sys_msgs.append(f"Run {i+1} ({len(run)} elements):")
                    sys_msgs.extend(run_msgs)

            if sys_msgs:
                report.append(f"=== {label} ===")
                report.extend(sys_msgs)
    finally:
        TransactionManager.Instance.TransactionTaskDone()

    OUT = report if report else ["No parameters needed updating."]
```

📂 [View Original File](pipe%2Cconduit%2Ctray%20parameters)

---

# 3. RUN WITH DIFFERENT PARAMETERS

**Purpose:** Handle different parameter configurations in Revit.

###  Source Code

```python
import clr
from collections import Counter
clr.AddReference("RevitServices")
from RevitServices.Persistence import DocumentManager
from RevitServices.Transactions import TransactionManager
clr.AddReference("RevitAPI")
from Autodesk.Revit.DB import FilteredElementCollector, BuiltInCategory, StorageType

# Optional: put exact parameter names here, e.g. ["Conduit Length", "Comments"]
# Leave [] to safely auto-handle custom/shared parameters only
target_params = []

doc = DocumentManager.Instance.CurrentDBDocument
view = doc.ActiveView

conduits = list(FilteredElementCollector(doc, view.Id).OfCategory(BuiltInCategory.OST_Conduit).WhereElementIsNotElementType().ToElements())
fittings = list(FilteredElementCollector(doc, view.Id).OfCategory(BuiltInCategory.OST_ConduitFitting).WhereElementIsNotElementType().ToElements())

all_elems = {e.Id.Value: e for e in conduits + fittings}

def get_neighbors(el):
    cm = getattr(el, "ConnectorManager", None)
    if cm is None and getattr(el, "MEPModel", None):
        cm = el.MEPModel.ConnectorManager
    if cm is None:
        return []
    neighbors = []
    for conn in cm.Connectors:
        for ref in conn.AllRefs:
            if ref.Owner:
                nid = ref.Owner.Id.Value
                if nid in all_elems and nid != el.Id.Value:
                    neighbors.append(nid)
    return neighbors

visited = set()
runs = []

for c in conduits:
    cid = c.Id.Value
    if cid in visited:
        continue
    run = []
    queue = [cid]
    visited.add(cid)
    while queue:
        curr_id = queue.pop(0)
        curr_el = all_elems[curr_id]
        run.append(curr_el)
        for nid in get_neighbors(curr_el):
            if nid not in visited:
                visited.add(nid)
                queue.append(nid)
    runs.append(run)

def get_val(p):
    if not p.HasValue:
        return None
    if p.StorageType == StorageType.String:
        v = p.AsString()
        return (v, v) if v else None
    if p.StorageType == StorageType.Double:
        v = p.AsDouble()
        return (p.AsValueString() or str(v), v)
    if p.StorageType == StorageType.Integer:
        v = p.AsInteger()
        return (p.AsValueString() or str(v), v)
    if p.StorageType == StorageType.ElementId:
        eid = p.AsElementId()
        return (p.AsValueString() or str(eid.Value), eid) if eid.Value != -1 else None
    return None

report = []
TransactionManager.Instance.EnsureInTransaction(doc)
try:
    for i, run in enumerate(runs):
        param_data = {}
        for el in run:
            for p in el.Parameters:
                if p.IsReadOnly:
                    continue
                name = p.Definition.Name
                if target_params:
                    if name not in target_params:
                        continue
                elif p.Id.Value < 0:
                    continue

                entry = param_data.setdefault(name, {"items": [], "filled": {}})
                res = get_val(p)
                if res is not None:
                    key, raw = res
                    entry["items"].append((p, key))
                    entry["filled"][key] = raw
                else:
                    entry["items"].append((p, None))

        run_msgs = []
        for name, data in sorted(param_data.items()):
            items = data["items"]
            counts = Counter(k for _, k in items if k is not None)
            if not counts:
                continue

            top = counts.most_common(2)
            if len(top) == 1 or top[0][1] > top[1][1]:
                winner_key = top[0][0]
                winner_raw = data["filled"][winner_key]
                to_update = [p for p, k in items if k != winner_key]
                if to_update:
                    for p in to_update:
                        p.Set(winner_raw)
                    run_msgs.append(f"  Updated '{name}' = {winner_key} -> {len(to_update)} element(s)")
            else:
                run_msgs.append(f"  Tie conflict '{name}': {dict(counts)} -> skipped")

        report.append(f"Run {i+1} ({len(run)} elements):")
        report.extend(run_msgs if run_msgs else ["  Nothing to update"])
finally:
    TransactionManager.Instance.TransactionTaskDone()

OUT = report
```

📂 [View Original File](run%20with%20different%20parameters)

---

## 🛠️ TECHNOLOGIES

- Autodesk Revit
- Dynamo
- Python
- Revit API
- BIM / MEP Automation

---

<p align="center">
  **Learn • Automate • Optimize**
</p>
