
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

**Language:** Python

### 💻 Source Code

```python
# PASTE THE COMPLETE CONTENTS OF
# pipe,conduit,tray parameters HERE
```

📂 [View Original File](pipe%2Cconduit%2Ctray%20parameters)

---

# 3. RUN WITH DIFFERENT PARAMETERS

**Purpose:** Handle different parameter configurations in Revit.

**Language:** Python

### 💻 Source Code

```python
# PASTE THE COMPLETE CONTENTS OF
# run with different parameters HERE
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
