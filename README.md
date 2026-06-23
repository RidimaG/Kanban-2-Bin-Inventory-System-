# Kanban-2-Bin-Inventory-System-
Kanban 2-bin pull system designed for 670 moulded parts across 30 machines  and 13 groups. Inventory days: 3→0.5. Floor space saved: 33+ sq.m.
******************************************************************************
This project documents the design and implementation of a Kanban 2-bin pull 
system across a 30-machine injection moulding shop floor managing 670 unique 
moulded part numbers.

The system replaced planner-dependent, push-based inventory management with 
a self-regulating pull system where operators manage Runner and Repeater 
parts autonomously. Parts were classified using a Runner/Repeater/Stranger 
framework, machines were grouped into 13 tonnage-based clusters, trigger 
quantities were calculated per part, and physical bin racks were designed and 
placed on the shop floor. The result was a reduction in inventory holding 
from 3 days to 0.5 days and recovery of 33+ square metres of floor space 
used to install two additional machines.
******************************************************************************
Note: All data shown uses synthetic values recreated for portfolio purposes. 
No confidential company data is included.
******************************************************************************
# 📦 Kanban 2-Bin Inventory System — Moulding Shop
### UNO MINDA Ltd | Shop Floor Inventory Transformation

> **Role:** Officer – Manufacturing & Automation  
> **Domain:** Lean Manufacturing | Inventory Management | Shop Floor Layout  
> **Impact:** 33.88 sq.m floor space saved | Inventory days: 3 → 0.5 | Space freed for 2 new machines

---

## 🎯 Objective

Design and implement a **Kanban 2-Bin pull system** across the moulding shop floor to:
- Eliminate over-production and excessive WIP inventory
- Enable operators to self-plan production without planner dependency
- Free floor space for capacity expansion
- Reduce inventory holding from 3 days to 0.5 days

---

## 🧩 System Design Methodology

### Step 1 — Part Classification (Runner / Repeater / Stranger)

All 670 moulded part numbers were classified using consumption frequency:

| Type | Qty | % of Total |
|---|---|---|
| **Runner** | 41 | 6% |
| **Repeater** | 121 | 18% |
| **Stranger** | 508 | 76% |
| **Total** | 670 | 100% |

> **Insight:** 76% of parts are "Stranger" (low frequency) — these need centralized storage, not shop floor bins. Only Runner + Repeater + selected Stranger (A,B type) kept on floor.

### Step 2 — Machine Grouping (13 Groups by Tonnage & SMED Size)

Machines were grouped to co-locate tools and FG racks near the machines that use them:

| Group | Machines | No. of Machines | Available Hrs | Loading Hrs | Gap Hrs |
|---|---|---|---|---|---|
| A | ROBO-20, JSW-20, LT-25 | 3 | 1,485 | 1,470 | +15 |
| B | BOY-22, BOY-25, FANUC-30 | 3 | 1,620 | 2,668 | -1,048 |
| C | LT-40, SM-50/1 | 2 | 990 | 1,002 | -12 |
| D | SM-50/2, SM-50/3 | 2 | 990 | 1,664 | -674 |
| E | SIGMA, FANUC-50/1 | 2 | 990 | 925 | +65 |
| F | FANUC-50/4,3,2 | 3 | 1,485 | 1,991 | -506 |
| G | M-55/1,2 | 2 | 990 | 778 | +212 |
| H | M-55/3,4 | 2 | 990 | 576 | +414 |
| I | TOYO-80, 100, 100/2 | 3 | 1,485 | 939 | +546 |
| J | MS-80 | 1 | 495 | 540 | -45 |
| K | LT-85, NIGATA-100/1,2 | 3 | 1,485 | 1,214 | +271 |
| L | FANUC-100 | 1 | 495 | 360 | +135 |
| M | SM-120/1,2, SM-150 | 3 | 1,485 | 1,259 | +226 |
| **Total** | | **30** | **14,985** | **15,386** | **-401** |

> Overloaded groups (B, D, F) identified for tool shifting or capacity rebalancing.

### Step 3 — BOM Explosion & Trigger Quantity Calculation

For each Switch assembly, the BOM was broken down to identify all moulded sub-components. Trigger quantities and buffer quantities were calculated based on:

```
Trigger Qty = (Daily consumption × Lead time days) + Safety stock
Buffer Qty  = Standard packing quantity (1 bin)
Bin Count   = 2 (one active, one replenishment signal)
```

### Step 4 — Physical Bin & Rack Design

| Bin Type | Used For |
|---|---|
| **Pigeon hole (PEGION)** | High-volume parts (5,000–25,000/bin) |
| **Standard BIN** | Medium-volume parts |
| **TRAY** | Small/flat parts |
| **BIG BIN** | Large parts (e.g., 750 pcs/bin) |

**10 tool racks** were designed and placed across the shop floor:
- Rack 1: Near SM-50/1 (Groups A, C)
- Rack 2 & 3: Behind SIGMA (Groups B, D, F)
- Rack 4 & 5: Behind SM-120/2 (Groups I, J, M / K, L)
- Racks 6–10: Side of DOJO (mixed groups, Stranger type storage)

---

## 🗺️ Layout Evolution

### Layout Journey: 5 Stages

```
Layout 1 → Layout 2 → Layout 3 → Layout 4 → Layout 5 (Future)
25 M/C      28 M/C      30 M/C      30 M/C      30 M/C
47.88 sqm   26.60 sqm   26.60 sqm   20.00 sqm   14.60 sqm
3 days inv  2 days inv  2 days inv  1 day inv   0.5 day inv
```

| Layout | Machines | Inventory Area | Inventory Days | Space Saved |
|---|---|---|---|---|
| Layout 1 (Baseline) | 25 | 47.88 sq.m | 3 days | — |
| Layout 2 | 28 | 26.60 sq.m | 2 days | 21.28 sq.m |
| Layout 3 | 30 | 26.60 sq.m | 2 days | — |
| Layout 4 | 30 | 20.00 sq.m | 1 day | +6.0 sq.m |
| **Layout 5 (Target)** | **30** | **14.60 sq.m** | **0.5 days** | **+5.4 sq.m** |

> **Total space reclaimed: 33.28 sq.m** → Used for 2 new machines + DOJO/DWM area

### Additional Layout Features (Layout 4 → 5)
- Technology-based machine zone segregation: Hydraulic / Electrical / Vertical machines in dedicated areas
- DOJO area created for operator training
- DWM (Daily Work Management) board area integrated with real-time IoT data

---

## 📋 Implementation Steps

1. **Part classification** — Runner/Repeater/Stranger analysis using PPC demand data
2. **Switch trigger quantity** received from PPC for each finished part
3. **BOM breakdown** — every switch exploded to moulding sub-components
4. **Bin sizing** — calculated per trigger qty and standard packing qty
5. **Group-wise rack design** — 10 racks placed near respective machine groups
6. **FG rack placement** — 2-bin FG racks (blue) placed at each group zone
7. **Tool rack placement** — Runner/Repeater tools on shop floor; Stranger tools in central store
8. **Operator training** — machine-wise part lists shared; operators plan independently
9. **Planner role shift** — planners only handle Stranger parts; Runners/Repeaters self-managed by operators

---

## ✅ Results

| Metric | Before | After |
|---|---|---|
| Inventory holding | 3 days | 0.5 days (target) |
| Inventory floor area | 47.88 sq.m | 14.60 sq.m |
| Space saved | — | 33+ sq.m |
| Planner dependency | High (all 670 parts) | Low (Stranger only — 508 parts) |
| Operator autonomy | Zero | High (Runner + Repeater self-planned) |
| New machines accommodated | 0 | 2 additional machines |
| DOJO/DWM space created | None | Dedicated area |

---

## 💡 Key Design Decisions

- **76% Strangers stored centrally** — prevents clutter, enables visual management for high-movers
- **Tool racks mirror FG racks** — changeover prep time reduced as tools are co-located with FG storage
- **2-bin visual trigger** — no IT system needed for replenishment signal at point of use
- **Group capacity analysis** — exposed overloaded groups (B, D, F) for proactive tool shifting

---

*Documentation compiled from internal Kanban implementation records, UNO MINDA Moulding Shop.*
