---
artifact: F2
title: Soraphop — Page Inventory
version: 1.0
date: 2026-04-27
source_html: quill-brain-oracle:ψ/projects/soraphop/meetings/Soraphob_Global_Presentation.html (R1, 5684 lines)
source_meeting: quill-brain-oracle:ψ/projects/soraphop/meetings/2026-04-24_kickoff-summary.md
author: CANVAS Oracle 🖌️
for: NunKung (Junior FE, implementation)
plugin_arch: addendum-2026-04-27 applied — each page = composition root assembling self-contained component plugins
---

# F2 — Page Inventory

> **Scope note**: ~22 pages across 4 portals. Pages marked `[HTML R1]` are visually confirmed in source HTML. Pages marked `[NAV]` are inferred from sidebar navigation but not explicitly shown as screens. Profile pages (SP-06, AF-08) are `[NAV]` — treat as standard user-settings page; no separate brief needed until content requested.
>
> **Route convention**: Next.js 15 App Router with route groups. `(customer)` = public/buyer portal. `(supplier)` = supplier back office. `(admin)` = admin & finance back office. `(qc)` = QC portal. `(auth)` = login/signup shared. All back-office under `backoffice.soraphop.global` subdomain (single Next.js app, subdomain via middleware or Docker).
>
> **Meeting #1 delta key**: `🔄` marks pages affected by 10 client changes from 2026-04-24 meeting.
>
> **ADR-002**: shadcn/ui = default baseline. Tier 1 = copy Espresso pattern, Tier 2 = adapt, Tier 3 = skip.
>
> **Plugin arch**: Each page's component list references F3 component names. Each page assembles components via props/context — no page extends another page's internals.

---

## Portal 1 — Customer Website (8 pages)

### CW-01 · หน้าแรก · Homepage

| Field | Value |
|-------|-------|
| Title TH | หน้าแรก |
| Title EN | Homepage |
| HTML ref | lines 2398–2419 (Buyer · Screen 01) |
| Route | `(customer)/page.tsx` → `soraphop.global/` |
| Auth required | No (public landing) |
| Actor | Guest, B2C, B2B |

**Components used**  
`TopNav`, `HeroBanner`, `CertificationBadges`, `ProductCardGrid`, `CompanyHighlights`, `OrderStepsFlow`, `FooterPublic`

**State shape**  
```ts
// No server state — static/SSG page
featuredProducts: Product[]    // 4 recommended items
certifications: string[]       // GAP, GMP, HACCP, etc.
```

**User actions**  
- Navigate to catalog / promotions
- Language switch (TH / EN / ZH)
- Login / Register CTA

**Responsive notes**  
- Desktop 1024+: full hero + 4-col product grid
- Tablet 768+: 2-col grid, hero stacked
- Mobile 375+: 1-col, hero minimal

**Meeting #1 delta**: None

---

### CW-02 · แคตตาล็อกสินค้า · Product Catalog

| Field | Value |
|-------|-------|
| Title TH | แคตตาล็อกสินค้า |
| Title EN | Product Catalog |
| HTML ref | lines 2419–2440 (Buyer · Screen 02) |
| Route | `(customer)/catalog/page.tsx` → `/catalog` |
| Auth required | No (public) |
| Actor | Guest, B2C, B2B |

**Components used**  
`TopNav`, `ProductFilterSidebar`, `ProductCardGrid`, `ProductCard`, `DualCurrencyAmount`, `PaginationBar`, `SortDropdown`, `CategoryChips`, `FooterPublic`

**State shape**  
```ts
filters: {
  category: 'durian' | 'coconut' | 'gift' | 'new-arrival'
  grade: ('A' | 'B' | 'C')[]
  size: ('S' | 'M' | 'L' | 'XL')[]
  origin: string[]
  certification: string[]
}
products: Product[]       // 128 SKUs total (96 durian, 24 coconut, 8 other)
pagination: { page, perPage, total }
currency: 'THB' | 'CNY'  // dual display
```

**User actions**  
- Filter by category, grade, size, origin, certification
- Toggle THB/CNY price display
- Add to cart
- Request sample (B2B)

**Responsive notes**  
- Desktop: filter sidebar (fixed left) + 4-col grid
- Tablet: collapsible filter drawer + 3-col grid
- Mobile: bottom-sheet filter + 1-col grid

**Meeting #1 delta**: `🔄` Promotion linked to product — catalog card may receive promo badge from admin's manual product-promotion link (§3.1)

---

### CW-03 · โปรโมชัน · Promotions

| Field | Value |
|-------|-------|
| Title TH | โปรโมชัน |
| Title EN | Promotions |
| HTML ref | lines 2440–2461 (Buyer · Screen 03) |
| Route | `(customer)/promotion/page.tsx` → `/promotion` |
| Auth required | No (public) |
| Actor | Guest, B2C, B2B |

**Components used**  
`TopNav`, `PromoBannerGrid`, `PromoCard`, `PromoDetailPanel` (with linked product list), `CountdownTimer`, `FooterPublic`

**State shape**  
```ts
promotions: Promotion[]
// Promotion entity:
{
  id, title, description
  discount: { type: 'volume' | 'free-shipping' | 'percent', value }
  linkedProducts: Product[]   // NEW: admin manually picks (Meeting #1)
  validUntil: Date
  promoCode?: string
}
```

**User actions**  
- View promotion detail
- Click linked product → navigate to catalog item
- Apply promo code in cart

**Responsive notes**  
- Desktop: masonry card grid, 3-col
- Tablet: 2-col
- Mobile: 1-col with scroll

**Meeting #1 delta**: `🔄 §3.1` Admin manually links product to promotion. `PromoCard` must render `linkedProducts` chip list. New admin flow (separate F2 entry: AF-09) to edit this link.

---

### CW-04 · ตะกร้าสินค้า · Shopping Cart

| Field | Value |
|-------|-------|
| Title TH | ตะกร้าสินค้า |
| Title EN | Shopping Cart |
| HTML ref | lines 2461–2482 (Buyer · Screen 04) |
| Route | `(customer)/cart/page.tsx` → `/cart` |
| Auth required | Yes (login required to checkout) |
| Actor | B2C, B2B |

**Components used**  
`TopNav`, `CartItemList`, `CartItemRow`, `QuantityControl`, `ShippingAddressForm`, `TransportModeSelector` (B2B/B2C branched), `DualCurrencyAmount`, `PaymentMethodSelector`, `OrderSummaryPanel`, `QuotationRequestButton`, `FooterPublic`

**State shape**  
```ts
cart: CartItem[]
shippingAddress: Address     // destination port
transportMode: 'sea' | 'rail' | 'air'  // B2C: rail+air default; B2B: user picks
actorType: 'B2B' | 'B2C'
couponCode?: string
walletBalance: number
paymentMethod: 'bank-transfer' | 'card' | 'promptpay' | 'ewallet'
fxRate?: FxRate              // for dual-currency display
```

**User actions**  
- Adjust quantity (+ / −)
- Remove item
- Enter shipping address / destination port
- Select transport mode (B2B picks freely; B2C: road + air only per Meeting #1 §3.2)
- Apply coupon
- Select payment method
- Request quotation (both B2B AND B2C — Meeting #1 §3.3)
- Proceed to checkout

**Responsive notes**  
- Desktop: 2-col (items left, summary right)
- Tablet: stacked, summary below items
- Mobile: single column, sticky checkout bar

**Meeting #1 delta**:  
`🔄 §3.2` `TransportModeSelector` branches by `actorType`: B2B shows full mode picker + destination port + additional fields; B2C shows road/air only (system default, OI-01 detail TBD).  
`🔄 §3.2` `DualCurrencyAmount` NEW: show estimated CNY alongside THB when UI lang = ZH.  
`🔄 §3.3` `QuotationRequestButton` renders for BOTH B2B and B2C (remove `if (actorType === 'B2B')` guard).

---

### CW-05 · ใบเสนอราคา · Quotation Detail

| Field | Value |
|-------|-------|
| Title TH | ใบเสนอราคา |
| Title EN | Quotation Detail |
| HTML ref | lines 2482–2503 (Buyer · Screen 05) |
| Route | `(customer)/quotation/[id]/page.tsx` → `/quotation/QT-2024-00028` |
| Auth required | Yes |
| Actor | B2C, B2B |

**Components used**  
`TopNav`, `QuotationHeader`, `CountdownTimerBanner`, `QuotationLineItems`, `PaymentSchedule` (3-phase: 50/20/30), `ShippingDetails` (INCOTERMS + destination port), `QuotationConditions`, `DualCurrencyAmount`, `ConfirmRejectActions`, `FooterPublic`

**State shape**  
```ts
quotation: {
  id, status: 'draft' | 'pending' | 'confirmed' | 'expired' | 'rejected'
  items: QuotationLineItem[]
  paymentSchedule: { phase1: 0.5, phase2: 0.2, phase3: 0.3 }
  destinationPort: string
  incoterms: string
  expiresAt: Date             // countdown timer target
  conditions: QuotationCondition[]   // NEW: configurable (Meeting #1 §4.3)
  fxRate?: FxRate
}
```

**User actions**  
- Confirm quotation (→ triggers payment phase 1 flow)
- Reject quotation
- View attached conditions
- Download PDF

**Responsive notes**  
- Desktop: full document layout, 2-col (details + actions)
- Mobile: stacked, sticky action bar bottom

**Meeting #1 delta**:  
`🔄 §3.3` B2C actors can now access this page (was B2B-only implicit).  
`🔄 §4.3` `QuotationConditions` component displays configurable conditions defined by admin. Supplier-derived conditions shown if applicable (OI-03 detail TBD).

---

### CW-06 · รายการใบเสนอราคา · Quotation List

| Field | Value |
|-------|-------|
| Title TH | รายการใบเสนอราคา |
| Title EN | Quotation List |
| HTML ref | lines 2503–2524 (Buyer · Screen 06) |
| Route | `(customer)/quotations/page.tsx` → `/quotations` |
| Auth required | Yes |
| Actor | B2C, B2B |

**Components used**  
`TopNav`, `StatusTabBar`, `DataTable`, `QuotationRow`, `FilterBar`, `SearchInput`, `PaginationBar`, `EmptyState`

**State shape**  
```ts
quotations: Quotation[]      // 28 total in mockup
statusFilter: 'all' | 'draft' | 'pending-payment' | 'shipped' | 'completed' | 'cancelled'
searchQuery: string
pagination: { page, perPage, total }
```

**User actions**  
- Filter by status tab
- Search by ID / product
- Open quotation detail
- Paginate

**Responsive notes**  
- Desktop: full table
- Mobile: card-list layout per row, status as badge

**Meeting #1 delta**: `🔄 §3.3` B2C users now see quotation list (was B2B-only implicit route).

---

### CW-07 · Dashboard ผู้ซื้อ · Buyer Dashboard

| Field | Value |
|-------|-------|
| Title TH | Dashboard ผู้ซื้อ |
| Title EN | Buyer Dashboard |
| HTML ref | lines 2524–2545 (Buyer · Screen 07) |
| Route | `(customer)/dashboard/page.tsx` → `/dashboard` |
| Auth required | Yes |
| Actor | B2C, B2B |

**Components used**  
`TopNav`, `WalletBalanceCard` (THB + CNY), `OrderSummaryKPIs`, `PendingQuotationAlert`, `PaymentPhaseTracker`, `OrderStatusList`, `FooterPublic`

**State shape**  
```ts
wallet: { thb: number, cny: number }  // fxRate applied
orderSummary: { active, pending, shipped, completed }
pendingQuotations: Quotation[]        // with timer
recentOrders: Order[]
paymentPhases: PaymentPhase[]
```

**User actions**  
- Navigate to pending quotation (timer visible)
- Navigate to order detail
- Top up wallet

**Responsive notes**  
- Desktop: KPI grid 2×2 + side panel
- Mobile: vertical stack, wallet card pinned top

**Meeting #1 delta**:  
`🔄 §3.2` `WalletBalanceCard` shows CNY estimate when actorType = B2B and UI lang = ZH.

---

### CW-08 · ออเดอร์ของฉัน · My Orders

| Field | Value |
|-------|-------|
| Title TH | ออเดอร์ของฉัน |
| Title EN | My Orders |
| HTML ref | lines 2545–2568 (Buyer · Screen 08) |
| Route | `(customer)/my-orders/page.tsx` → `/my-orders` |
| Auth required | Yes |
| Actor | B2C, B2B |

**Components used**  
`TopNav`, `StatusTabBar`, `OrderTable` (or `OrderCardList` mobile), `OrderRow`, `PaymentStatusBadge`, `FilterBar`, `SearchInput`, `PaginationBar`, `EmptyState`

**State shape**  
```ts
orders: Order[]
statusFilter: 'all' | 'pending-payment' | 'paid' | 'preparing' | 'shipped' | 'completed' | 'cancelled'
searchQuery: string
pagination: { page, perPage, total }
```

**User actions**  
- Filter by status
- Search by order ID
- Navigate to order detail / quotation
- Pay next phase (inline CTA)

**Responsive notes**  
- Desktop: table with inline status
- Mobile: card per order, swipe actions

**Meeting #1 delta**: None

---

## Portal 2 — Supplier Portal (6 pages)

### SP-01 · Dashboard (Supplier)

| Field | Value |
|-------|-------|
| Title TH | แดชบอร์ด |
| Title EN | Dashboard |
| HTML ref | lines 2677–2908 (Supplier · Menu 01) |
| Route | `(supplier)/dashboard/page.tsx` → `/supplier/dashboard` |
| Auth required | Yes (Supplier role) |
| Actor | Supplier |

**Components used**  
`Sidebar` (supplier nav), `TopBar`, `KPIGrid`, `KPICard`, `CapacityVisualizer`, `ActiveOrdersTable`, `RevenueDonutChart`, `QuickActions`

**State shape**  
```ts
kpis: {
  activeOrders: number
  capacityUsed: number; capacityMax: number   // e.g. 3/5 containers
  boxesAvailable: number
  pendingBillAmount: number; pendingBillCount: number
}
activeOrders: SupplierOrder[]
revenue30d: { durian: number, coconut: number }
```

**User actions**  
- Export dashboard data
- Create new shipment (quick action)
- Navigate to order detail from table
- Language toggle (TH / EN / ZH)

**Responsive notes**  
- Desktop: sidebar fixed, KPI 4-col, 2-col content grid
- Tablet: sidebar collapsible

**Meeting #1 delta**: None (capacity/box display unchanged)

---

### SP-02 · Order Case (Supplier)

| Field | Value |
|-------|-------|
| Title TH | ออเดอร์ที่ได้รับ |
| Title EN | Order Case |
| HTML ref | lines 2908–3145 (Supplier · Menu 02) |
| Route | `(supplier)/order-case/[id]/page.tsx` → `/supplier/order-case/SPB-24881` |
| Auth required | Yes (Supplier role) |
| Actor | Supplier |

**Components used**  
`Sidebar`, `TopBar`, `OrderStatusTracker` (5 stages), `OrderDetailPanel`, `SubmitDetailForm`, `PaymentPhaseVisibility`, `RequestBillButton`, `FilterBar`, `DataTable`

**State shape**  
```ts
order: SupplierOrder
status: 'received' | 'packing' | 'container-closed' | 'shipped' | 'delivered'
submitDetail: {
  packingDate, containerNo, boxCount, actualWeight
  shipmentPhotos: File[]
}
paymentPhases: { phase: 1|2|3, amount, status }[]   // read-only
```

**User actions**  
- View order details (assigned by admin)
- Move through 5 status stages
- Submit packing detail (→ admin verify for phase 2)
- Request invoice bill (phase 2 / phase 3)
- Filter orders by status / product / date

**Responsive notes**  
- Desktop: detail panel right, list left
- Mobile: full-screen detail, back navigation

**Meeting #1 delta**: None directly. Note: `submitDetail` data feeds Admin `OrderDetail` dual timeline.

---

### SP-03 · Generate Barcode

| Field | Value |
|-------|-------|
| Title TH | ออกบาร์โค้ด |
| Title EN | Generate Barcode |
| HTML ref | lines 3145–3338 (Supplier · Menu 03) |
| Route | `(supplier)/barcode/page.tsx` → `/supplier/barcode` |
| Auth required | Yes (Supplier role) |
| Actor | Supplier |

**Components used**  
`Sidebar`, `TopBar`, `OrderSelector` (NEW — Meeting #1), `BarcodeTypeSelector` (item / box / container), `BatchConfigForm`, `BarcodePreviewGrid`, `PrintConfigPanel`, `BatchHistoryTable`

**State shape**  
```ts
selectedOrder: SupplierOrder | null   // MUST select order first (Meeting #1 §4.1)
barcodeType: 'item' | 'box' | 'container'
batch: {
  orderId: string        // FK to order (Meeting #1)
  supplierId: string
  lotNo: string
  date: Date
  containerRef?: string
  count: number
}
printFormat: 'a4' | 'label-roll'
batchHistory: BarcodeBatch[]
```

**User actions**  
- Select order (required step — cannot generate without linking to order)
- Choose barcode type (item / box / container)
- Configure batch (lot, date, count)
- Preview barcode layout
- Print (A4 or label roll)
- View batch history

**Responsive notes**  
- Desktop: form + live preview side by side
- Mobile: stacked, print flow simplified

**Meeting #1 delta**: `🔄 §4.1` `OrderSelector` is a new required first step. Barcode generation MUST be linked to an `orderId` FK. No standalone barcode pool. `BatchConfigForm` gains `orderId` field (hidden after selection, shown in confirmation).

---

### SP-04 · Invoice List

| Field | Value |
|-------|-------|
| Title TH | รายการบิล |
| Title EN | Invoice List |
| HTML ref | lines 3338–3460 (Supplier · Hidden Pages — Invoice portion) |
| Route | `(supplier)/invoices/page.tsx` → `/supplier/invoices` |
| Auth required | Yes (Supplier role) |
| Actor | Supplier |

**Components used**  
`Sidebar`, `TopBar`, `InvoiceTable`, `InvoiceRow`, `BillStatusBadge`, `PaymentPhaseTag`, `FilterBar`, `ExportButton`

**State shape**  
```ts
invoices: Invoice[]
// Invoice: { id, orderId, phase: 1|2|3, grossAmount, deductions, netAmount, status: 'draft'|'verifying'|'paid' }
```

**User actions**  
- View bill details (gross / deductions / net)
- Filter by status / order
- Export / print for accounting

**Responsive notes**  
- Desktop: full table, deduction column visible
- Mobile: card per invoice

**Meeting #1 delta**: `🔄 §4.2` Net amount reflects claim deductions (admin-calculated). `BillStatusBadge` includes `low-stock-alert` flag if packaging below threshold.

---

### SP-05 · Packaging Inventory

| Field | Value |
|-------|-------|
| Title TH | คลังบรรจุภัณฑ์ |
| Title EN | Packaging Inventory |
| HTML ref | lines 3460–3529 (Supplier · Hidden Pages — Packaging portion) |
| Route | `(supplier)/packaging/page.tsx` → `/supplier/packaging` |
| Auth required | Yes (Supplier role) |
| Actor | Supplier |

**Components used**  
`Sidebar`, `TopBar`, `PackagingStockTable`, `LowStockAlert`, `WithdrawPackagingForm`, `StockLevelIndicator`

**State shape**  
```ts
packaging: {
  itemType: string
  allocated: number    // from admin
  used: number
  remaining: number
  minThreshold: number  // NEW: Meeting #1 §4.2
  alertTriggered: boolean
}[]
withdrawRequest: { itemType, quantity }
```

**User actions**  
- View allocated / used / remaining packaging
- Submit withdrawal request
- Acknowledge low-stock alert

**Responsive notes**  
- Desktop: table + alert banner
- Mobile: card list, alert pinned top

**Meeting #1 delta**: `🔄 §4.2` `LowStockAlert` is new — supplier sees alert when remaining < `minThreshold` (set by admin). `StockLevelIndicator` shows progress bar vs threshold.

---

### SP-06 · Profile (Supplier) `[NAV]`

| Field | Value |
|-------|-------|
| Title TH | โปรไฟล์ |
| Title EN | Profile |
| HTML ref | Listed in sidebar nav (line 2727); no dedicated screen in HTML |
| Route | `(supplier)/profile/page.tsx` → `/supplier/profile` |
| Auth required | Yes (Supplier role) |
| Actor | Supplier |

**Components used**  
`Sidebar`, `TopBar`, `ProfileForm`, `AvatarUpload`, `PasswordChangeForm`, `NotificationPreferences`

**State shape**  
```ts
profile: { name, email, phone, bankAccountNo, farmLocation }
notificationPrefs: { email: boolean, inApp: boolean, lowStockAlerts: boolean }
```

**User actions**  
- Edit profile
- Change password
- Manage notification settings

**Responsive notes**: Standard form layout

**Meeting #1 delta**: None

---

## Portal 3 — Admin & Finance Portal (8 pages)

> Note: "Admin & Finance" = 1 actor per Meeting #1 clarification. Internal spec's "Admin + Super Admin" distinction applies to RBAC only (WARD scope). All pages here accessible to Admin/Finance role; Super Admin adds user management capability.

### AF-01 · Order Case (Admin List)

| Field | Value |
|-------|-------|
| Title TH | ออเดอร์ทั้งหมด |
| Title EN | Order Case |
| HTML ref | lines 3529–3769 (Admin & Finance · Menu 01) |
| Route | `(admin)/order-case/page.tsx` → `/admin/order-case` |
| Auth required | Yes (Admin/Finance role) |
| Actor | Admin, Finance |

**Components used**  
`Sidebar` (admin nav), `TopBar`, `DataTable`, `OrderRow`, `DualViewToggle` (by customer / by supplier), `OrderStatusBadge`, `FilterBar`, `SearchInput`, `ShortcutLink` (→ Claim, → Bill), `VerifyPaymentButton`

**State shape**  
```ts
orders: AdminOrder[]
viewMode: 'by-customer' | 'by-supplier'
statusFilter: string
assignmentFilter: string   // specific supplier
```

**User actions**  
- Toggle dual view (customer-centric / supplier-centric)
- Filter / search orders
- Change order status
- Assign supplier to order (after phase 1 payment)
- Navigate to order detail
- Quick link to Claim / Bill from row
- Verify payment stage button

**Responsive notes**  
- Desktop: wide table, shortcut columns visible
- Tablet: scrollable horizontal table

**Meeting #1 delta**: None directly. See AF-02 for order detail changes.

---

### AF-02 · Order Detail (Admin)

| Field | Value |
|-------|-------|
| Title TH | รายละเอียดออเดอร์ |
| Title EN | Order Detail |
| HTML ref | lines 3769–4160 (Admin · Order Detail) |
| Route | `(admin)/order-case/[id]/page.tsx` → `/admin/order/ORD-9421` |
| Auth required | Yes (Admin/Finance role) |
| Actor | Admin, Finance |

**Components used**  
`Sidebar`, `TopBar`, `OrderTimeline` (dual-track: Customer View + Supplier Operations), `SubmitDetailPanel`, `SupplierAssignmentPanel`, `SplitOrderControl`, `CustomerInfoCard`, `ShortcutLinks` (→ Claim, → Bill), `StatusDropdown`, `VerifyPaymentActions`

**State shape**  
```ts
order: AdminOrderDetail
timelineCustomer: TimelineEvent[]    // customer-facing status
timelineSupplier: TimelineEvent[]    // supplier operations (admin-only)
submitDetail: SupplierSubmitDetail   // from SP-02
supplierAssignment: { supplierId, containerAllocation }
splitOrders?: SplitOrder[]
```

**User actions**  
- View dual-track timeline
- Assign supplier (from this detail page — not from list)
- Split order across multiple suppliers
- Review submit detail (verify for phase 2)
- Change status
- Verify payment (phase 1, 2, 3 buttons)
- Navigate to Claim / Bill

**Responsive notes**  
- Desktop: dual timeline side by side, action panel right
- Mobile: tabbed (Customer / Supplier / Actions)

**Meeting #1 delta**:  
`🔄 §4.3` QuotationConditions panel visible for admin — can suspend supplier-derived conditions.

---

### AF-03 · Claim Management (Admin)

| Field | Value |
|-------|-------|
| Title TH | จัดการเคลม |
| Title EN | Claim Management |
| HTML ref | lines 4160–4322 (Admin · Hidden Page — Claim) |
| Route | `(admin)/claims/[id]/page.tsx` → `/admin/claims/CLM-0041` |
| Auth required | Yes (Admin/Finance role) |
| Actor | Admin, Finance |

**Components used**  
`Sidebar`, `TopBar`, `ClaimDetailPanel`, `DamageCalculator`, `ThresholdIndicator`, `EvidenceGallery`, `DeductionSummary`, `AutoDeductionBadge`

**State shape**  
```ts
claim: {
  id, orderId, packagingId
  damagePercent: number
  threshold: number        // default 5%, configurable per UC-A22
  deductions: { boxes: number, damage: number, total: number }
  autoDeducted: boolean    // from phase 3 bill
  evidence: { photos: File[], tempLog?: File }
}
```

**User actions**  
- Review claim details
- Accept / reject claim
- Adjust deduction calculation
- Link to supplier bill (auto-deduct from phase 3)
- View evidence photos

**Responsive notes**  
- Desktop: 2-col (claim info + calculator)
- Mobile: stacked

**Meeting #1 delta**: None (claim flow unchanged per meeting §4.6)

---

### AF-04 · Supplier Bill Management

| Field | Value |
|-------|-------|
| Title TH | จัดการบิลซัพพลายเออร์ |
| Title EN | Supplier Bill Management |
| HTML ref | lines 4322–4485 (Admin · Hidden Page — Supplier Bill) |
| Route | `(admin)/supplier-bills/page.tsx` → `/admin/supplier-bills` |
| Auth required | Yes (Admin/Finance role) |
| Actor | Admin, Finance |

**Components used**  
`Sidebar`, `TopBar`, `BillTable`, `BillRow`, `GrossNetDeductionView`, `ApproveWorkflow` (2-step), `ReleasePaymentButton`, `AutoReconcileBadge`

**State shape**  
```ts
bills: SupplierBill[]
// SupplierBill: { id, supplierId, orderId, phase, gross, deductions, net, approvalStatus: 'pending'|'approved'|'released' }
```

**User actions**  
- Review gross / deduction / net breakdown
- 2-step approve workflow
- Release payment (→ bank API trigger)
- Auto-reconcile with bank

**Responsive notes**  
- Desktop: table with expand-row for deduction detail
- Mobile: card per bill

**Meeting #1 delta**: None

---

### AF-05 · Manage Supplier

| Field | Value |
|-------|-------|
| Title TH | จัดการซัพพลายเออร์ |
| Title EN | Manage Supplier |
| HTML ref | lines 4485–4713 (Admin · Manage Master · Menu 01) |
| Route | `(admin)/master/suppliers/page.tsx` → `/admin/master/suppliers` |
| Auth required | Yes (Admin/Finance role) |
| Actor | Admin, Finance |

**Components used**  
`Sidebar`, `TopBar`, `SupplierTable`, `SupplierSettingsPanel`, `CapacityEditor`, `BoxAllocationEditor`, `PackagingThresholdEditor` (NEW), `LossTierEditor`, `CutoffTimeEditor`, `StatusToggle` (active/paused)

**State shape**  
```ts
suppliers: Supplier[]
// Supplier config per row:
{
  id, name, isInternalSoraphop: boolean   // Meeting #1 §4.5
  dailyCapacity: number                   // 3-5 containers
  boxAllocation: number
  minPackagingThreshold: number           // NEW: Meeting #1 §4.2
  alertSubscribers: string[]              // admin + supplier
  lossTolerance: number                   // % per supplier
  cutoffTime: string                      // HH:mm
  status: 'active' | 'paused'
}
```

**User actions**  
- Edit supplier capacity / allocation
- Set packaging minimum threshold + alert subscribers
- Set loss tolerance %
- Set cut-off time
- Pause/resume supplier
- View/edit supplier profile

**Responsive notes**  
- Desktop: table + side panel (settings preview)
- Mobile: card list + full-screen settings form

**Meeting #1 delta**:  
`🔄 §4.2` `PackagingThresholdEditor` and `alertSubscribers` are new fields — admin sets threshold here, both admin + supplier receive alert.  
`🔄 §4.5` `isInternalSoraphop` flag — Admin can manage Soraphop's own products as an internal supplier via same UI.

---

### AF-06 · Manage Product

| Field | Value |
|-------|-------|
| Title TH | จัดการสินค้า |
| Title EN | Manage Product |
| HTML ref | lines 4713–4869 (Admin · Manage Master · Menu 02) |
| Route | `(admin)/master/products/page.tsx` → `/admin/master/products` |
| Auth required | Yes (Admin/Finance role) |
| Actor | Admin, Finance (also: Supplier with `isInternalSoraphop` flag) |

**Components used**  
`Sidebar`, `TopBar`, `ProductTable`, `ProductForm`, `CategorySelector`, `DualPricingEditor` (B2B + B2C prices), `ProductStatusToggle`, `SampleRequestToggle`, `SpecialRequestToggle`, `PromotionProductLinker` (NEW)

**State shape**  
```ts
products: Product[]
// Product:
{
  id, name, category: 'durian'|'coconut'|'gift'|'new-arrival'
  subcategory?: string   // ทุเรียน: เจียร์/ไม่เจียร์
  grade: 'A'|'B'|'C'
  priceB2B: number; priceB2C: number
  sampleRequestEnabled: boolean
  specialRequestEnabled: boolean
  linkedPromotions: Promotion[]   // Meeting #1 §3.1
  supplierOwner?: SupplierId       // if Soraphop internal supplier
}
```

**User actions**  
- Create / edit / delete product
- Set dual B2B + B2C pricing
- Enable/disable sample/special request
- Link product to promotions (manual — admin picks, no auto-match)
- Manage products on behalf of internal Soraphop supplier

**Responsive notes**  
- Desktop: table + slide-in form panel
- Mobile: full-screen form

**Meeting #1 delta**:  
`🔄 §3.1` `PromotionProductLinker` — admin manually selects which product matches each promotion (cannot be automated). New UI flow in this page.  
`🔄 §4.5` Soraphop admin uses this same page to manage internal products (supplier flag = `isInternalSoraphop`). No separate UC needed.

---

### AF-07 · Manage Payment

| Field | Value |
|-------|-------|
| Title TH | จัดการการชำระเงิน |
| Title EN | Manage Payment |
| HTML ref | lines 4869–5098 (Admin · Manage Master · Menu 03) |
| Route | `(admin)/master/payment/page.tsx` → `/admin/master/payment` |
| Auth required | Yes (Admin/Finance role) |
| Actor | Admin, Finance |

**Components used**  
`Sidebar`, `TopBar`, `PaymentPhaseConfigPanel`, `PhasePercentEditor` (must sum to 100%), `ClaimThresholdEditor`, `BoxLossRuleEditor`, `QuotationTimerEditor`, `WalletRuleEditor` (B2B/B2C), `QuotationConditionsManager` (NEW)

**State shape**  
```ts
paymentConfig: {
  phases: { phase1: number, phase2: number, phase3: number }   // must sum = 1.0
  claimThreshold: number   // default 0.05
  boxLossRule: 'actual' | 'flat-rate'
  quotationTimer: { min: 5, max: 7, default: number }   // days
  walletRule: { b2b: WalletRule, b2c: WalletRule }
}
quotationConditions: QuotationCondition[]    // NEW: Meeting #1 §4.3
```

**User actions**  
- Adjust payment phase percentages (validation: sum = 100%)
- Set claim damage threshold
- Configure box loss rule
- Set quotation countdown default
- Configure B2B/B2C wallet rules
- Create / edit quotation condition templates (OI-03)

**Responsive notes**  
- Desktop: multi-section form with save per section
- Mobile: accordion sections

**Meeting #1 delta**:  
`🔄 §4.3` `QuotationConditionsManager` — admin creates/edits quotation condition headers (OI-03 still open). Supplier can override own data within these.

---

### AF-08 · Profile (Admin) `[NAV]`

| Field | Value |
|-------|-------|
| Title TH | โปรไฟล์ |
| Title EN | Profile |
| HTML ref | Listed in sidebar summary (line 5550); no dedicated screen |
| Route | `(admin)/profile/page.tsx` → `/admin/profile` |
| Auth required | Yes (Admin/Finance role) |
| Actor | Admin, Finance |

**Components used**  
`Sidebar`, `TopBar`, `ProfileForm`, `PasswordChangeForm`, `NotificationPreferences`, `TwoFactorSetup`

**State shape**: Standard profile fields + 2FA config

**User actions**: Edit profile, change password, enable 2FA

**Meeting #1 delta**: None

---

## Portal 4 — QC Portal (2 pages)

> QC pages are shared with customer portal per menu summary ("Shared with customer (user)"). Accessible from both `backoffice.soraphop.global/qc/...` and customer portal `soraphop.global/claim/...` — single component set, context-aware rendering.

### QC-01 · Create Claim

| Field | Value |
|-------|-------|
| Title TH | สร้างเคลม |
| Title EN | Create Claim |
| HTML ref | lines 5098–5279 (QC · Claim Order) |
| Route | `(qc)/claim/create/page.tsx` → `/qc/claim/create` (also accessible from customer) |
| Auth required | Yes (QC role or Buyer) |
| Actor | QC Team, Buyer (B2B/B2C) |

**Components used**  
`Sidebar` (QC nav) or `TopNav` (customer), `ClaimWizard` (3-step), `OrderSearchTable`, `OrderSelectRow`, `ClaimPreviewPanel`, `LanguageToggle` (supports ZH for China-based QC team)

**State shape**  
```ts
wizard: { step: 1 | 2 | 3 }
selectedOrder: Order | null   // Step 1: must select first
claimDetail: {
  causeType: string
  description: string
  photos: File[]
  tempLog?: File
}
preview: ClaimPreview         // Step 3: summary before submit
```

**User actions**  
- Step 1: Filter + select order (most recent arrivals first)
- Step 2: Fill claim details (cause, photos, temp log)
- Step 3: Preview and submit

**Responsive notes**  
- Desktop: wizard with step indicator, preview panel right
- Mobile: full-screen per step, bottom navigation

**Meeting #1 delta**: None (claim flow confirmed unchanged at meeting §4.6)

---

### QC-02 · Claim Detail

| Field | Value |
|-------|-------|
| Title TH | รายละเอียดเคลม |
| Title EN | Claim Detail |
| HTML ref | lines 5279–5495 (QC · Claim Detail) |
| Route | `(qc)/claim/[id]/detail/page.tsx` → `/qc/claim/CLM-0041/detail` |
| Auth required | Yes (QC role) |
| Actor | QC Team |

**Components used**  
`Sidebar` (QC nav), `TopBar`, `ClaimWorkflowStatus` (Pass / Partial / Fail), `DamageRateCalculator`, `CauseDropdown`, `EvidenceUploader` (photos + CSV temp log), `QRScannerInput`, `SeverityRating`, `CertificateIssuer`, `InspectionStepPanel`

**State shape**  
```ts
claim: {
  id, orderId
  workflow: 'pass' | 'partial-fail' | 'fail'
  damageRate: number   // auto-calculated vs threshold
  cause: string        // from dropdown
  evidence: { photos: File[], tempLog: File }
  scannedBoxQRs: string[]    // damaged boxes
  severityRating: 1|2|3|4|5
  certificate?: Certificate
}
```

**User actions**  
- Set workflow outcome (Pass / Partial / Fail)
- Review auto-damage calculation vs threshold
- Select cause from dropdown
- Upload photos + CSV temperature log
- Scan QR codes of damaged boxes
- Rate severity
- Issue certificate (→ auto-notifies admin)

**Responsive notes**  
- Desktop: step panels stacked, evidence sidebar
- Mobile: camera-first layout for photo uploads

**Meeting #1 delta**: None

---

## Open Questions (flag — do not block NunKung)

| ID | Page | Question | Owner |
|----|------|----------|-------|
| OQ-F2-01 | CW-04 | B2C transport mode detail (OI-01): what exactly are the road+air options? | คุณกฤษณะ |
| OQ-F2-02 | AF-07 | Quotation condition structure (OI-03): what are the condition header templates? | คุณกฤษณะ + dev |
| OQ-F2-03 | AF-06 | Supplier publish own products (OI-05): anti-dump UI flow not yet defined | BA → client |
| OQ-F2-04 | CW-04 | Payment methods catalog (OI-02): which payment plugins to show in cart? | dev → next meeting |
| OQ-F2-05 | All admin | RBAC: "Admin & Finance" = 1 actor in HTML. Internal spec has Admin + Super Admin. WARD to reconcile RBAC matrix; treat as Admin role in F2 for now. | WARD |

---

*— CANVAS Oracle 🖌️ · 2026-04-27 · Soraphop Project · Workshop family*  
*Source: HTML R1 (Soraphob_Global_Presentation.html) + Meeting #1 summary + kickoff-brief.md + ADR-002 + Plugin Architecture Addendum*
