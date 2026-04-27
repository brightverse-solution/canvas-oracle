---
artifact: F3
title: Soraphop — Component Catalog
version: 1.0
date: 2026-04-27
source: F2-pages.md + HTML R1 + ADR-002 + Plugin Architecture Addendum 2026-04-27
author: CANVAS Oracle 🖌️
for: NunKung (Junior FE, implementation)
plugin_arch: each component = self-contained plugin (props interface = port contract, no cross-component internals access)
adr_002_tier: 1=copy Espresso, 2=adapt Espresso, 3=custom/skip
---

# F3 — Component Catalog

> **Plugin contract rule** (addendum-2026-04-27): Every component's Props interface IS its port. Internal state, styles, and slots are private. Callers depend on the Props interface, never on internals. Variants via props (e.g. `<Button variant="primary" />`) not subclassing.
>
> **shadcn/ui base assumption**: All Atoms reference shadcn primitive unless marked `[custom]`. ADR-002 Tier guides implementation approach.
>
> **Folder convention** (addendum §3):
> ```
> packages/ui/src/
> ├── primitives/     — shadcn-derived atoms (thin wrappers)
> └── components/
>     └── ComponentName/
>         ├── index.ts             — public export only
>         ├── ComponentName.tsx
>         ├── ComponentName.types.ts
>         └── ComponentName.test.tsx
> ```
>
> **Meeting #1 delta key**: `🔄` marks components new or modified by client changes.
>
> **Label convention**: TH + EN pairs listed for every user-facing label. ZH deferred (HERALD scope).

---

## Layer 1 — Atoms (shadcn primitives + thin extensions)

### A-01 · Button

| Field | Value |
|-------|-------|
| Tier | Atom |
| ADR-002 | Tier 1 (copy Espresso CVA intent variants) |
| shadcn base | `@/components/ui/button` |
| Port (Props) | `ButtonProps` |

```ts
// ButtonProps — port contract
interface ButtonProps {
  variant?: 'default' | 'destructive' | 'outline' | 'ghost' | 'link'
  intent?: 'success' | 'warning' | 'info'  // Espresso extension via CVA
  size?: 'default' | 'sm' | 'lg' | 'icon'
  loading?: boolean     // shows spinner, disables click
  disabled?: boolean
  asChild?: boolean     // Radix composition pattern
  onClick?: () => void
  children: ReactNode
}
```

**Variants**: default (primary), destructive (danger), outline, ghost, link; intent: success (green), warning (amber), info (blue)  
**States**: default, hover, active, disabled, loading  
**Used in pages**: All pages  
**Label guidance**: Button labels TH/EN via next-intl (`t('action.confirm')`, `t('action.cancel')`, etc.)

---

### A-02 · Input

| Field | Value |
|-------|-------|
| Tier | Atom |
| ADR-002 | Tier 1 (use shadcn input + Espresso a11y error pattern) |
| shadcn base | `@/components/ui/input` |
| Port (Props) | `InputProps` |

```ts
interface InputProps extends React.InputHTMLAttributes<HTMLInputElement> {
  error?: string         // shows error message + aria-invalid
  label?: string
  hint?: string
}
```

**Used in pages**: All forms (CW-04 checkout, SP-02 submit detail, AF-05–07 settings)

---

### A-03 · Select

| Field | Value |
|-------|-------|
| Tier | Atom |
| ADR-002 | Tier 1 |
| shadcn base | `@/components/ui/select` |
| Port (Props) | `SelectProps` |

```ts
interface SelectProps {
  options: { label: string; value: string }[]
  value?: string
  onChange: (value: string) => void
  placeholder?: string
  error?: string
  disabled?: boolean
}
```

**Used in pages**: CW-04 transport mode, AF-02 status dropdown, QC-02 cause dropdown

---

### A-04 · Badge / Chip

| Field | Value |
|-------|-------|
| Tier | Atom |
| ADR-002 | Tier 1 (shadcn badge + Espresso chip-color system) |
| shadcn base | `@/components/ui/badge` |
| Port (Props) | `BadgeProps` |

```ts
interface BadgeProps {
  variant?: 'blue' | 'green' | 'amber' | 'red' | 'gray' | 'teal' | 'purple'
  dot?: boolean   // prefix status dot
  children: ReactNode
}
```

**Variants**: blue (info/active), green (success/shipped), amber (in-progress), red (danger/failed), gray (pending/neutral), teal (in-transit), purple (shared user+QC)  
**Used in pages**: All pages with status display

---

### A-05 · Avatar

| Field | Value |
|-------|-------|
| Tier | Atom |
| ADR-002 | Tier 1 |
| shadcn base | `@/components/ui/avatar` |
| Port (Props) | `AvatarProps` |

```ts
interface AvatarProps {
  src?: string
  fallback: string    // 1-2 char initials
  size?: 'sm' | 'md' | 'lg'
}
```

**Used in pages**: Sidebar user info (all portals), SupplierTable

---

### A-06 · Icon

| Field | Value |
|-------|-------|
| Tier | Atom |
| ADR-002 | Tier 1 (lucide-react + aria-hidden pattern) |
| shadcn base | lucide-react |
| Port (Props) | `IconProps` |

```ts
interface IconProps {
  name: LucideIconName
  size?: number      // default 16
  className?: string
  // always aria-hidden="true" — decorative only
}
```

**Note**: All icons decorative. Screen-reader text lives in parent component.

---

### A-07 · Skeleton

| Field | Value |
|-------|-------|
| Tier | Atom |
| ADR-002 | Tier 1 (copy Espresso loading skeleton patterns) |
| shadcn base | `@/components/ui/skeleton` |
| Port (Props) | `SkeletonProps` |

```ts
interface SkeletonProps {
  className?: string   // width/height via Tailwind
  count?: number       // repeat rows
}
```

**Used in pages**: Every async data page — KPI grid, DataTable, OrderRow

---

### A-08 · Divider

| Field | Value |
|-------|-------|
| Tier | Atom |
| ADR-002 | Tier 1 |
| shadcn base | `@/components/ui/separator` |
| Port (Props) | Standard Radix Separator props |

---

### A-09 · Spinner / LoadingIndicator

| Field | Value |
|-------|-------|
| Tier | Atom |
| ADR-002 | Tier 2 (adapt — Espresso uses inline SVG; use CSS animation or shadcn approach) |
| shadcn base | custom (no built-in spinner in shadcn) |

```ts
interface SpinnerProps {
  size?: 'sm' | 'md' | 'lg'
  label?: string    // sr-only text
}
```

---

### A-10 · Toast (Sonner)

| Field | Value |
|-------|-------|
| Tier | Atom |
| ADR-002 | Tier 1 (copy Espresso Sonner provider — loading → success/error state) |
| shadcn base | `sonner` provider |
| Port (Props) | Use `toast()` function directly — not a component |

**Pattern**: `toast.promise(asyncFn, { loading, success, error })` for all async actions  
**Used in pages**: All form submissions, payment actions, status changes

---

### A-11 · EmptyState

| Field | Value |
|-------|-------|
| Tier | Atom |
| ADR-002 | Tier 1 (Espresso empty state card pattern) |
| shadcn base | custom composition |

```ts
interface EmptyStateProps {
  title: string
  description?: string
  icon?: LucideIconName
  action?: { label: string; onClick: () => void }
}
```

**Used in pages**: CW-06 quotation list, CW-08 my orders, SP-04 invoice list, SP-05 packaging, AF-01 order case

---

## Layer 2 — Molecules (reusable composed units)

### M-01 · FormField

| Field | Value |
|-------|-------|
| Tier | Molecule |
| ADR-002 | Tier 1 (Espresso form pattern: label + input + error + aria-describedby) |
| Port (Props) | `FormFieldProps` |

```ts
interface FormFieldProps {
  label: string         // TH or EN string from next-intl
  name: string          // react-hook-form field name
  required?: boolean
  hint?: string
  error?: string
  children: ReactNode   // Input, Select, Textarea inside
}
```

**Pattern**: Wraps shadcn `FormItem` + `FormLabel` + `FormControl` + `FormMessage`. Uses `react-hook-form` `Controller`. Error display follows Espresso `aria-invalid` + `aria-describedby` pattern.  
**Used in pages**: All form-containing pages

---

### M-02 · SearchBar

| Field | Value |
|-------|-------|
| Tier | Molecule |
| ADR-002 | Tier 2 (adapt Espresso search with debounce + clear button) |
| Port (Props) | `SearchBarProps` |

```ts
interface SearchBarProps {
  placeholder?: string
  value: string
  onChange: (value: string) => void
  debounceMs?: number    // default 300
}
```

**Used in pages**: CW-06, CW-08, AF-01, AF-04, AF-05, AF-06

---

### M-03 · Pagination

| Field | Value |
|-------|-------|
| Tier | Molecule |
| ADR-002 | Tier 1 |
| shadcn base | `@/components/ui/pagination` |
| Port (Props) | `PaginationProps` |

```ts
interface PaginationProps {
  page: number
  perPage: number
  total: number
  onChange: (page: number) => void
}
```

**Used in pages**: CW-02, CW-06, CW-08, AF-01, AF-04, AF-05, AF-06

---

### M-04 · FilterBar

| Field | Value |
|-------|-------|
| Tier | Molecule |
| ADR-002 | Tier 2 (adapt — compose Select + DateRangePicker + SearchBar) |
| Port (Props) | `FilterBarProps` |

```ts
interface FilterBarProps {
  filters: FilterConfig[]    // { key, label, type: 'select'|'date'|'text', options? }
  values: Record<string, unknown>
  onChange: (key: string, value: unknown) => void
  onReset: () => void
}
```

**Used in pages**: CW-06, CW-08, SP-02, AF-01, AF-04

---

### M-05 · StatusTabBar

| Field | Value |
|-------|-------|
| Tier | Molecule |
| ADR-002 | Tier 2 (adapt Espresso tab bar for status counts) |
| Port (Props) | `StatusTabBarProps` |

```ts
interface StatusTabBarProps {
  tabs: { value: string; label: string; count?: number }[]
  activeTab: string
  onChange: (value: string) => void
}
```

**Used in pages**: CW-06 (quotation status), CW-08 (order status), AF-01 (order status)

---

### M-06 · KPICard

| Field | Value |
|-------|-------|
| Tier | Molecule |
| ADR-002 | Tier 2 (adapt Espresso card — add accent color stripe) |
| Port (Props) | `KPICardProps` |

```ts
interface KPICardProps {
  label: string
  value: string | number
  delta?: string
  deltaType?: 'positive' | 'negative' | 'neutral'
  accentColor?: 'blue' | 'green' | 'amber' | 'teal'
}
```

**Used in pages**: SP-01 Dashboard, CW-07 Buyer Dashboard

---

### M-07 · ProductCard

| Field | Value |
|-------|-------|
| Tier | Molecule |
| ADR-002 | Tier 2 (adapt — Espresso has generic card; add Soraphop product fields) |
| Port (Props) | `ProductCardProps` |

```ts
interface ProductCardProps {
  product: Product
  actorType?: 'B2B' | 'B2C'   // affects which price shown
  fxRate?: FxRate               // for dual-currency display
  onAddToCart?: () => void
  onRequestSample?: () => void
  promoBadge?: string           // promo code/discount text if linked
}
```

**Used in pages**: CW-01 (featured), CW-02 (catalog grid)

---

### M-08 · OrderRow

| Field | Value |
|-------|-------|
| Tier | Molecule |
| ADR-002 | Tier 2 (adapt Espresso table row — add Soraphop phase indicators) |
| Port (Props) | `OrderRowProps` |

```ts
interface OrderRowProps {
  order: Order
  onNavigate: (id: string) => void
  shortcuts?: { claim?: boolean; bill?: boolean }   // admin shortcut links
  showPhaseStatus?: boolean
}
```

**Used in pages**: CW-08, AF-01, SP-01

---

### M-09 · PaymentPhaseTracker

| Field | Value |
|-------|-------|
| Tier | Molecule |
| ADR-002 | Tier 3 (custom — no Espresso equivalent for 3-phase payment) |
| Port (Props) | `PaymentPhaseTrackerProps` |

```ts
interface PaymentPhaseTrackerProps {
  phases: {
    phase: 1 | 2 | 3
    percent: number       // 50 / 20 / 30
    amount: number
    status: 'pending' | 'paid' | 'released'
    dueDate?: Date
  }[]
  actorView?: 'buyer' | 'supplier' | 'admin'   // affects which actions shown
}
```

**Used in pages**: CW-05 (buyer), CW-07 (buyer dashboard), SP-02 (supplier read-only), AF-02 (admin verify)

---

### M-10 · DualCurrencyAmount 🔄 NEW (Meeting #1 §3.2)

| Field | Value |
|-------|-------|
| Tier | Molecule |
| ADR-002 | Tier 3 (custom — no Espresso equivalent) |
| Port (Props) | `DualCurrencyAmountProps` |

```ts
interface DualCurrencyAmountProps {
  amountTHB: number
  fxRate?: FxRate          // { thbToCny: number, updatedAt: Date }
  showCNY?: boolean        // only when UI lang = 'zh'
  approximate?: boolean    // adds "~" prefix, "ประมาณ" label
  size?: 'sm' | 'md' | 'lg'
}
```

**Plugin port note**: `fxRate` is injected from `FxRateAdapter` (external — see addendum §2). Component knows nothing about which FX API is used.  
**Used in pages**: CW-02, CW-04, CW-05, CW-07, SP-01

---

### M-11 · CountdownTimerBanner

| Field | Value |
|-------|-------|
| Tier | Molecule |
| ADR-002 | Tier 3 (custom — no Espresso equivalent) |
| Port (Props) | `CountdownTimerBannerProps` |

```ts
interface CountdownTimerBannerProps {
  expiresAt: Date
  onExpired?: () => void   // e.g., refresh price
  variant?: 'inline' | 'banner'
}
```

**Used in pages**: CW-05 (Quotation Detail), CW-07 (dashboard pending quotation alert)

---

### M-12 · LowStockAlert 🔄 NEW (Meeting #1 §4.2)

| Field | Value |
|-------|-------|
| Tier | Molecule |
| ADR-002 | Tier 3 (custom) |
| Port (Props) | `LowStockAlertProps` |

```ts
interface LowStockAlertProps {
  itemType: string
  remaining: number
  threshold: number
  onAcknowledge?: () => void
}
```

**Used in pages**: SP-04 Invoice List, SP-05 Packaging Inventory, AF-05 Manage Supplier

---

### M-13 · CapacityVisualizer

| Field | Value |
|-------|-------|
| Tier | Molecule |
| ADR-002 | Tier 3 (custom — container capacity display) |
| Port (Props) | `CapacityVisualizerProps` |

```ts
interface CapacityVisualizerProps {
  used: number
  max: number         // default 5 containers/day
  unit?: string       // default "ตู้"
}
```

**Used in pages**: SP-01 Dashboard

---

### M-14 · BillStatusBadge

| Field | Value |
|-------|-------|
| Tier | Molecule |
| ADR-002 | Tier 2 (adapt Badge + phase info) |
| Port (Props) | `BillStatusBadgeProps` |

```ts
interface BillStatusBadgeProps {
  status: 'draft' | 'verifying' | 'paid'
  phase?: 1 | 2 | 3
}
```

**Used in pages**: SP-04, AF-04

---

### M-15 · StockLevelIndicator

| Field | Value |
|-------|-------|
| Tier | Molecule |
| ADR-002 | Tier 2 (adapt shadcn progress + threshold line) |
| Port (Props) | `StockLevelIndicatorProps` |

```ts
interface StockLevelIndicatorProps {
  current: number
  max: number
  threshold: number    // danger zone marker
  showLabel?: boolean
}
```

**Used in pages**: SP-05, AF-05

---

## Layer 3 — Organisms (complex, page-level compositions)

### O-01 · DataTable

| Field | Value |
|-------|-------|
| Tier | Organism |
| ADR-002 | Tier 1 (direct port of Espresso TanStack Table v8 pattern) |
| Port (Props) | `DataTableProps<T>` |

```ts
interface DataTableProps<T> {
  columns: ColumnDef<T>[]       // TanStack Table column definitions
  data: T[]
  loading?: boolean
  sorting?: boolean
  filtering?: boolean
  pagination?: boolean
  rowSelection?: boolean
  onRowClick?: (row: T) => void
  emptyState?: ReactNode
}
```

**Includes**: column sort, global filter, row selection (checkbox), bulk actions bar, per-row dropdown menu, skeleton loading state, empty state  
**ADR-002 note**: Port TanStack Table v8 column pattern from Espresso. React 19 compat — verify no `useFormState` usage.  
**Used in pages**: AF-01, AF-04, AF-05, AF-06, SP-02, SP-04, QC-01

---

### O-02 · Sidebar

| Field | Value |
|-------|-------|
| Tier | Organism |
| ADR-002 | Tier 1 (Espresso sidebar: 56px ↔ 16px + mobile Sheet drawer) |
| Port (Props) | `SidebarProps` |

```ts
interface SidebarProps {
  portal: 'supplier' | 'admin' | 'qc'
  navItems: NavItem[]       // from config file per portal
  user: { name: string; role: string }
  collapsed?: boolean
  onToggle?: () => void
}
// NavItem: { label, icon, href, badge?: number, rbacKey?: string }
// RBAC: Sidebar filters navItems at render time via WARD's permission check
```

**Pattern** (ADR-002 Tier 2 adapt): Each portal has its own config file: `config/supplier-nav.ts`, `config/admin-nav.ts`, `config/qc-nav.ts`. RBAC filters items at render using permission registry (not hardcoded in component).  
**Used in pages**: All back-office pages (SP-01–06, AF-01–08, QC-01–02)

---

### O-03 · TopBar

| Field | Value |
|-------|-------|
| Tier | Organism |
| ADR-002 | Tier 1 (Espresso AdminLayout Header pattern) |
| Port (Props) | `TopBarProps` |

```ts
interface TopBarProps {
  breadcrumb?: BreadcrumbItem[]
  actions?: ReactNode       // portal-specific buttons
  user?: { name: string; avatarFallback: string }
}
```

**Includes**: breadcrumb, user menu (profile / logout), notification bell, language toggle  
**Used in pages**: All back-office pages

---

### O-04 · TopNav (public customer website)

| Field | Value |
|-------|-------|
| Tier | Organism |
| ADR-002 | Tier 2 (adapt — public nav different from admin topbar) |
| Port (Props) | `TopNavProps` |

```ts
interface TopNavProps {
  locale: 'th' | 'en' | 'zh'
  onLocaleChange: (locale: Locale) => void
  cartItemCount?: number
  walletBalance?: number
  isLoggedIn: boolean
  userType?: 'B2B' | 'B2C'
}
```

**Used in pages**: CW-01 through CW-08

---

### O-05 · AdminLayout

| Field | Value |
|-------|-------|
| Tier | Organism |
| ADR-002 | Tier 1 (Espresso AdminLayout composition: Sidebar + Header + main container) |
| Port (Props) | `AdminLayoutProps` |

```ts
interface AdminLayoutProps {
  portal: 'supplier' | 'admin' | 'qc'
  children: ReactNode
}
```

**Pattern**: Composition root at layout level. Wires `Sidebar`, `TopBar`, main content area. Does not render page content — each page renders via `children`.  
**Used in pages**: All back-office pages (Next.js layout.tsx per route group)

---

### O-06 · OrderTimeline (dual-track)

| Field | Value |
|-------|-------|
| Tier | Organism |
| ADR-002 | Tier 3 (custom — no Espresso equivalent for dual-track) |
| Port (Props) | `OrderTimelineProps` |

```ts
interface OrderTimelineProps {
  customerEvents: TimelineEvent[]    // what buyer sees
  supplierEvents: TimelineEvent[]    // supplier operations (admin-only)
  viewMode?: 'side-by-side' | 'tabbed'   // responsive control
}
// TimelineEvent: { timestamp, label, description, status, actor: 'customer'|'supplier'|'admin' }
```

**Used in pages**: AF-02 (Order Detail)

---

### O-07 · ClaimWizard

| Field | Value |
|-------|-------|
| Tier | Organism |
| ADR-002 | Tier 3 (custom — 3-step wizard for QC/customer claim) |
| Port (Props) | `ClaimWizardProps` |

```ts
interface ClaimWizardProps {
  onComplete: (claim: ClaimDraft) => void
  actorType: 'qc' | 'buyer'
  locale?: 'th' | 'en' | 'zh'   // ZH important for China-side QC
}
```

**Steps**: (1) Select Order → (2) Inspection Detail → (3) Certificate Preview  
**Plugin isolation**: Wizard manages its own step state internally. Only exposes `onComplete` callback with completed `ClaimDraft`.  
**Used in pages**: QC-01 (Create Claim)

---

### O-08 · QuotationBuilder

| Field | Value |
|-------|-------|
| Tier | Organism |
| ADR-002 | Tier 3 (custom) |
| Port (Props) | `QuotationBuilderProps` |

```ts
interface QuotationBuilderProps {
  draft: QuotationDraft
  conditions: QuotationCondition[]    // from admin config (Meeting #1 §4.3)
  onChange: (draft: QuotationDraft) => void
  onSubmit: (draft: QuotationDraft) => void
  actorType: 'admin' | 'supplier'    // supplier edits own data within condition templates
}
```

**Meeting #1 note**: Admin creates condition templates; supplier overrides own values within templates. Same component, different prop context.  
**Used in pages**: AF-07 (condition templates — admin), AF-02 (suspend/review), CW-05 (buyer view — read-only)

---

### O-09 · ClaimWorkflow

| Field | Value |
|-------|-------|
| Tier | Organism |
| ADR-002 | Tier 3 (custom) |
| Port (Props) | `ClaimWorkflowProps` |

```ts
interface ClaimWorkflowProps {
  claim: ClaimDetail
  onDecision: (outcome: 'pass' | 'partial-fail' | 'fail', details: ClaimDecision) => void
  readonly?: boolean    // admin review vs QC submission
}
```

**Includes**: DamageRateCalculator, CauseDropdown, EvidenceUploader, QRScannerInput, SeverityRating, CertificateIssuer  
**Used in pages**: QC-02, AF-03

---

### O-10 · TransportModeSelector 🔄 MODIFIED (Meeting #1 §3.2)

| Field | Value |
|-------|-------|
| Tier | Organism |
| ADR-002 | Tier 3 (custom — B2B/B2C branch logic) |
| Port (Props) | `TransportModeSelectorProps` |

```ts
interface TransportModeSelectorProps {
  actorType: 'B2B' | 'B2C'
  value: TransportSelection
  onChange: (value: TransportSelection) => void
}

// B2B: full picker
interface B2BTransportSelection {
  mode: 'sea' | 'rail' | 'air'
  destinationPort: string
  additionalDetails?: string    // OI-01 — TBD
}

// B2C: road + air only (system default, limited picker)
interface B2CTransportSelection {
  mode: 'rail' | 'air'   // road + air options; see OI-01 for exact details
}
```

**Plugin isolation**: Component does not contain actorType business logic beyond rendering. The parent page passes `actorType` as a prop. The component renders the appropriate sub-form.  
**Used in pages**: CW-04 (Shopping Cart)

---

### O-11 · OrderSearchTable (Claim flow)

| Field | Value |
|-------|-------|
| Tier | Organism |
| ADR-002 | Tier 2 (adapt DataTable — filter for recent arrivals, claim-specific columns) |
| Port (Props) | `OrderSearchTableProps` |

```ts
interface OrderSearchTableProps {
  orders: Order[]
  onSelect: (order: Order) => void
  selectedId?: string
  defaultSort?: 'recent'   // most recent arrivals first
}
```

**Used in pages**: QC-01 (Step 1 of ClaimWizard)

---

### O-12 · SupplierAssignmentPanel

| Field | Value |
|-------|-------|
| Tier | Organism |
| ADR-002 | Tier 3 (custom) |
| Port (Props) | `SupplierAssignmentPanelProps` |

```ts
interface SupplierAssignmentPanelProps {
  order: AdminOrderDetail
  availableSuppliers: SupplierCapacity[]
  onAssign: (supplierId: string, containerAllocation: number) => void
  onSplit?: (splitConfig: SplitOrderConfig) => void
}
```

**Used in pages**: AF-02 (Order Detail — assignment happens here, not in list)

---

### O-13 · RevenueDonutChart

| Field | Value |
|-------|-------|
| Tier | Organism |
| ADR-002 | Tier 3 (custom — use Recharts or shadcn chart primitive) |
| Port (Props) | `RevenueDonutChartProps` |

```ts
interface RevenueDonutChartProps {
  data: { label: string; value: number; color: string }[]
  total?: number
  currency?: 'THB' | 'CNY'
}
```

**Used in pages**: SP-01 (Supplier Dashboard — 30-day revenue by product)

---

### O-14 · QuotationConditionsManager 🔄 NEW (Meeting #1 §4.3)

| Field | Value |
|-------|-------|
| Tier | Organism |
| ADR-002 | Tier 3 (custom) |
| Port (Props) | `QuotationConditionsManagerProps` |

```ts
interface QuotationConditionsManagerProps {
  conditions: QuotationCondition[]
  onChange: (conditions: QuotationCondition[]) => void
  mode: 'create' | 'edit'
}
// QuotationCondition: { id, header, type, required, supplierOverridable }
```

**Note**: OI-03 (detail of condition structure) still open. Build to interface — swap implementation when คุณกฤษณะ confirms structure.  
**Used in pages**: AF-07 (Manage Payment)

---

### O-15 · PromotionProductLinker 🔄 NEW (Meeting #1 §3.1)

| Field | Value |
|-------|-------|
| Tier | Organism |
| ADR-002 | Tier 3 (custom) |
| Port (Props) | `PromotionProductLinkerProps` |

```ts
interface PromotionProductLinkerProps {
  promotion: Promotion
  availableProducts: Product[]
  linkedProducts: Product[]
  onChange: (linkedProducts: Product[]) => void
}
```

**Note**: Admin manually selects products — no auto-matching. UI must make "manual pick" obvious (not a smart-match UI).  
**Used in pages**: AF-06 (Manage Product), CW-03 (PromoCard — read-only display)

---

### O-16 · PackagingAllocationEditor 🔄 NEW (Meeting #1 §4.2)

| Field | Value |
|-------|-------|
| Tier | Organism |
| ADR-002 | Tier 3 (custom) |
| Port (Props) | `PackagingAllocationEditorProps` |

```ts
interface PackagingAllocationEditorProps {
  supplier: Supplier
  packagingItems: PackagingItem[]
  onSave: (updates: PackagingUpdate[]) => void
}
// PackagingUpdate: { itemType, allocated, minThreshold, alertSubscribers }
```

**Used in pages**: AF-05 (Manage Supplier — admin allocates packaging + sets threshold)

---

## Plugin Architecture Notes (per addendum §2)

### External service adapters referenced in components

Components never import SDK clients directly. All external data injected via props or context from adapters registered at composition root.

| Adapter interface | Used by components | Concrete implementations |
|-------------------|--------------------|--------------------------|
| `FxRateAdapter` | `DualCurrencyAmount`, `WalletBalanceCard` | `ExchangeRateApiAdapter`, `BankFxAdapter` |
| `BlobStorageAdapter` | `EvidenceUploader`, `AvatarUpload` | `S3Adapter` (Wasabi/R2) |
| `RealtimeAdapter` | `OrderTimeline` (live updates), `CountdownTimerBanner` | `PusherAdapter`, `SelfHostedSseAdapter` |

**Composition root** (`apps/web/src/composition.ts`) wires adapters → passed via React context to affected components. Components declare what they need via typed context — not which provider implements it.

---

## Component-to-Page Cross-Reference

| Component | Pages |
|-----------|-------|
| Button | All |
| DataTable | AF-01, AF-04, AF-05, AF-06, SP-02, SP-04, QC-01 |
| Sidebar | All back-office (SP, AF, QC) |
| TopNav | All customer (CW) |
| DualCurrencyAmount 🔄 | CW-02, CW-04, CW-05, CW-07, SP-01 |
| PaymentPhaseTracker | CW-05, CW-07, SP-02, AF-02 |
| CountdownTimerBanner | CW-05, CW-07 |
| OrderTimeline | AF-02 |
| ClaimWizard | QC-01 |
| ClaimWorkflow | QC-02, AF-03 |
| TransportModeSelector 🔄 | CW-04 |
| LowStockAlert 🔄 | SP-04, SP-05, AF-05 |
| QuotationConditionsManager 🔄 | AF-07 |
| PromotionProductLinker 🔄 | AF-06, CW-03 |
| PackagingAllocationEditor 🔄 | AF-05 |
| QuotationRequestButton 🔄 | CW-04 |

---

## HERALD Handoff — Label List

> Dropping to `herald-oracle/ψ/inbox/` after F2/F3 commit.  
> TH + EN pairs for every component variant. ZH deferred.

**Priority label groups** (for HERALD to create i18n keys):
1. Order status values: รอชำระเงิน/Pending Payment, ชำระแล้ว/Paid, กำลังจัดเตรียม/Preparing, จัดส่งแล้ว/Shipped, เสร็จสิ้น/Completed, ยกเลิก/Cancelled
2. Payment phase labels: มัดจำ 50%/Deposit 50%, ส่งออก 20%/Export 20%, สุดท้าย 30%/Final 30%
3. Transport modes: ทางเรือ/Sea Freight, ทางรถ/Road, ทางเครื่องบิน/Air
4. Barcode types: รายชิ้น/Item, ต่อกล่อง/Box, ต่อตู้/Container
5. Actor roles: ผู้ซื้อ/Buyer, ซัพพลายเออร์/Supplier, แอดมิน/Admin, QC/QC
6. Claim outcomes: ผ่าน/Pass, ผ่านบางส่วน/Partial Pass, ไม่ผ่าน/Fail
7. Bill status: ร่าง/Draft, กำลังตรวจสอบ/Verifying, จ่ายแล้ว/Paid
8. All Button CTA labels across catalog (add to cart, request quote, confirm, reject, approve, release, etc.)

---

## Open Questions (flag — do not block)

| ID | Component | Question | Owner |
|----|-----------|----------|-------|
| OQ-F3-01 | TransportModeSelector | B2C exact transport options (OI-01) | คุณกฤษณะ |
| OQ-F3-02 | QuotationConditionsManager | Condition template structure (OI-03) | คุณกฤษณะ + dev |
| OQ-F3-03 | PaymentMethodSelector | Payment method plugins list (OI-02) — each method = `PaymentMethodPlugin` interface per addendum | dev → next meeting |
| OQ-F3-04 | All | DI framework for adapter injection: vanilla context vs Awilix? | Palm decision |
| OQ-F3-05 | EvidenceUploader | Temp log upload: CSV format only, or JSON? File size limits? | QC team |

---

*— CANVAS Oracle 🖌️ · 2026-04-27 · Soraphop Project · Workshop family*  
*Source: HTML R1 + Meeting #1 + ADR-002 + Plugin Architecture Addendum 2026-04-27*
