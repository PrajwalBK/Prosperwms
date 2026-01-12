# GreaterWMS Detailed Workflow and Process

## 1. Overview
GreaterWMS follows a standard warehousing logic divided into two main flows: **Inbound (ASN)** and **Outbound (DN)**. The system relies on a status-based workflow where distinct actions (API calls) transition orders from one state to the next, updating inventory levels in real-time.

---

## 2. Inbound Workflow (ASN - Advanced Shipping Notice)

The Inbound process manages the receipt of goods from suppliers.

### Process Steps:

1.  **ASN Creation (Status 1)**:
    - User creates an ASN record.
    - **Action**: `AsnListViewSet.create`
    - **Status**: `1` (Created)
    - **Inventory Effect**: None physically, but system anticipates arrival.

2.  **Pre-Load / Arrival (Status 2)**:
    - Goods arrive at the warehouse. Staff confirms the arrival.
    - **Action**: `AsnPreLoadViewSet.create`
    - **Status**: `1` -> `2`
    - **Inventory Effect**: Stock moves to `asn_stock` (expected) and `pre_load_stock`.

3.  **Pre-Sort / Unloading (Status 3)**:
    - Goods are unloaded and prepared for sorting into detailed bins.
    - **Action**: `AsnPreSortViewSet.create`
    - **Status**: `2` -> `3`
    - **Inventory Effect**: Stock moves from `pre_load_stock` to `pre_sort_stock`.

4.  **Sorting & Confirmation (Status 4)**:
    - Staff sorts goods, counts them, and assigns them to bins.
    - **Action**: `AsnSortedViewSet.create`
    - **Status**: `3` -> `4` (Received/Sorted)
    - **Inventory Effect**:
        - If Counts Match: Stock moves to `sorted_stock` / `onhand_stock`.
        - If Shortage: Difference recorded, status may flag shortage.
        - If Surplus: Extra stock recorded.

5.  **Completion (Status 5)**:
    - Final verification.
    - **Status**: `5` (Complete/Closed)

### Mermaid Diagram (ASN)

```mermaid
graph TD
    A[Start: Create ASN] -->|AS Status 1| B(Pre-Load: Arrival)
    B -->|AS Status 2| C(Pre-Sort: Unload)
    C -->|AS Status 3| D{Sorting & Counting}
    D -->|Match/Surplus| E[Sorted: Status 4]
    D -->|Shortage| F[Sorted with Shortage: Status 4]
    E --> G[Completed: Status 5]
    F --> G
```

---

## 3. Outbound Workflow (DN - Delivery Notice)

The Outbound process manages customer orders, picking, and shipping.

### Process Steps:

1.  **Order Creation (Status 1)**:
    - A customer places an order.
    - **Action**: `DnListViewSet.create`
    - **Status**: `1` (Order Created)

2.  **Order Confirmation (Status 2)**:
    - Order is confirmed, and stock is allocated.
    - **Action**: `DnNewOrderViewSet.create`
    - **Status**: `1` -> `2`
    - **Inventory Effect**: Stock is reserved (`ordered_stock` increases, `can_order_stock` decreases).

3.  **Order Release / Wave Picking (Status 3)**:
    - Warehouse generates a "Picking List" to guide staff to specific bins.
    - **Action**: `DnOrderReleaseViewSet.create` / `update`
    - **Status**: `2` -> `3`
    - **Inventory Effect**:
        - Stock moves from `ordered_stock` to `pick_stock`.
        - If insufficient stock: **Back Order** is created (a new Status 2 order for the missing items).

4.  **Picking (Status 4)**:
    - Staff physically picks items from bins and confirms via scanner/API.
    - **Action**: `DnPickedViewSet.create`
    - **Status**: `3` -> `4`
    - **Inventory Effect**: Stock moves from `pick_stock` to `picked_stock` (ready for shipping).

5.  **Dispatch / Shipping (Status 5)**:
    - Items are loaded onto a truck; driver details are assigned.
    - **Action**: `DnDispatchViewSet.create`
    - **Status**: `4` -> `5`
    - **Inventory Effect**: Stock becomes `intransit_qty`. Physical stock at warehouse is removed.

6.  **Proof of Delivery (Status 6)**:
    - Goods are delivered to the customer.
    - **Action**: `DnPODViewSet.create`
    - **Status**: `5` -> `6`
    - **Inventory Effect**: `intransit_qty` clears. Transaction complete.

### Mermaid Diagram (DN)

```mermaid
graph TD
    A[Start: Order Created] -->|DN Status 1| B(Order Confirmed)
    B -->|DN Status 2| C{Check Stock}
    C -->|Stock Available| D[Order Release / Wave Picking]
    C -->|Insufficient Stock| E[Create Back Order]
    E --> B
    D -->|DN Status 3| F(Picking Process)
    F -->|DN Status 4| G(Dispatch / Shipping)
    G -->|DN Status 5| H(Proof of Delivery POD)
    H -->|DN Status 6| I[End: Transaction Complete]
```

---

## 4. Inventory State Logic

The system maintains data integrity by moving quantities through specific "buckets" in the `StockListModel`:

- **onhand_stock**: Physical stock in the warehouse.
- **can_order_stock**: Available for new orders (`onhand` - `reserved`).
- **ordered_stock**: Reserved for confirmed orders but not yet released.
- **pick_stock**: Reserved for orders currently being picked.
- **picked_stock**: Picked and waiting for shipping.
- **asn_stock**: Inbound stock expected but not yet arrived.
