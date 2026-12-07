# Report Spec

## Report identity
- Report name: AER Supplier Spend & Performance Dashboard
- Semantic model: `AER_Supplier_Dashboard.SemanticModel`
- Audience: Executive leadership and Procurement / FP&A analysts
- Primary purpose: Monitor supplier spend, concentration, activity and purchasing patterns; investigate a selected supplier and its recent invoices / purchase orders.
- Delivery target: Local PBIP project; publishing is not requested.

## User decisions and constraints
- Scope: Compact three-page report, based on the user's selection:
  1. Executive Summary
  2. Spend & Supplier Risk
  3. Supplier Profile & Transactions
- Page count: Three primary pages. Merge the current Spend Analysis and Performance & Risk work into page 2; merge Invoice & Purchase Analysis, Supplier Detail, and Transaction Listing work into page 3.
- Interactivity: Eight global slicers synchronized across all three pages; the selected filter context carries into supplier drill-through. Page 2 also has a Top N selector for 5, 10, 20, or 50.
- KPI prioritization: Executive Summary shows six headline cards: Total Suppliers, Active Suppliers, Total Supplier Spend, YTD Spend, YoY Spend Growth %, and Total Invoice Count. The other eight requested KPIs remain available on supporting pages.
- Ranking consolidation: Keep a fixed Top 10 horizontal bar on the Executive Summary. On page 2, use one dynamic Top N ranking visual (default 20; selectable 5 / 10 / 20 / 50) instead of duplicate static Top 10 and Top 20 charts.
- Donut constraint: The model has seven supplier groups. Show the largest four groups plus Other (five slices) in the donut; preserve the full group breakdown in tooltips or a detail view.
- Financial year: January–December, as confirmed by the user; this matches the current model assumption.
- Outstanding / overdue invoices: Do not invent these measures. No explicit due-date or payment-status fields were found in the inspected model.
- Data caveat: `Total PO Value` is currently the invoice-line value for lines raised against a PO, not the original PO commitment value. Label it accordingly.
- Accessibility: WCAG AA text contrast, redundant status cues (text / symbols as well as color), keyboard-readable order, descriptive alt text, searchable dropdown slicers for high-cardinality fields.
- Publishing: Local only.
- Existing-work constraint: Preserve and integrate all current uncommitted PBIP/TMDL edits. The project already has six pages (including a transaction listing) and many visuals; the approved compact page plan intentionally consolidates these rather than discarding their data definitions.

## Narrative
- Core story: What is supplier spend and exposure, which suppliers or segments explain the movement, and what is happening with an individual supplier's invoices and POs?
- Audience promise: Leadership can scan the six most important measures quickly; analysts can move from spend drivers and risk to supplier-level evidence without leaving the report.
- Key questions answered:
  - How much are we spending, and how is spend changing?
  - Which suppliers, regions, cost centres and groups drive spend?
  - Is spend concentrated, and which suppliers are increasing, declining or dormant?
  - What are the selected supplier's historical/current-period metrics and recent invoice / PO details?

## Design identity (from `powerbi-report-design`)
- Tone: Corporate Cool — cool-grey surfaces, slate type, restrained dark-cyan accent, enterprise-friendly density, and Segoe UI typography.
- Signature: Tabular-looking numerals for KPI values and numeric columns, with current-period spend highlighted in dark cyan and prior-period context in slate.
- Brownfield delta: Existing Fluent2-CY26SU10 theme (white background, DIN typography, broad saturated palette, no distinct signature) -> Corporate Cool. Preserve the existing FHD canvas and per-visual safeguards while simplifying the palette and type hierarchy.

## Page plan
1. **Supplier spend, exposure and health at a glance**
   - Archetype: Executive Summary; layout variant B (KPI-Strip).
   - Purpose: Let leadership scan six headline KPIs, then see the Top 10 supplier ranking and monthly spend trend.
   - Visuals: Six context-bearing KPI cards; Top 10 suppliers by spend (horizontal bar); monthly supplier spend trend (line).
   - Fields/measures: `_Supplier Measures[Total Suppliers]`, `[Active Suppliers]`, `[Total Spend]`, `[YTD Spend]`, `[YoY Spend Growth %]`, `[Invoice Count]`, `Supplier[Supplier Label]`, `'gold date_dim_table'[Year Month]`.
   - Slicers/interactions: All eight global slicers available through the synchronized filter panel; Top 10 bar drills through to Supplier Profile & Transactions.
2. **Spend drivers, concentration and supplier risk**
   - Archetype: Analytical Canvas; layout variant A (Filter-Rail).
   - Purpose: Compare ranked suppliers, time periods and segments; identify concentration and supplier-health exceptions.
   - Visuals: Dynamic Top N supplier ranking; year-over-year spend comparison; Region and Cost Centre spend bars; Supplier Group contribution donut (Top 4 + Other); supplier-spend treemap; Pareto spend bars plus a separate cumulative-share line (no dual axis); spend-vs-invoice-count scatter; supplier trend / status table; no-transaction indicators for 3 / 6 / 12 months. Four mutually exclusive bookmark views keep each analytical cut readable.
   - Fields/measures: `_Supplier Measures[Total Spend]`, `[Previous Year Spend]`, `[Top 10 Supplier Spend Contribution %]`, `[Cumulative Spend %]`, `[Spend Trend]`, `[New Suppliers]`, `[Existing Suppliers]`, `[Active Suppliers]`, `[Inactive Suppliers]`, `[Dormant Suppliers]`, `[Suppliers No Txn 3M]`, `[Suppliers No Txn 6M]`, `[Suppliers No Txn 12M]`, `[Supplier Group Spend (Top 4 + Other)]`; `Top N[Top N]`; `Supplier[Supplier Label]`, `[Supplier Group]`, `[Supplier Status]`; `'Supplier Group Mix Axis'[Group Label]`; `'gold gold_vendor_fact_table'[Region]`, `[Cost Centre]`; `'gold date_dim_table'[Financial Year]`.
   - Slicers/interactions: All eight global slicers synced; Top N is a page-specific selector with 5 / 10 / 20 / 50. Bookmark views: Rank & Compare, Geography & Mix, Concentration, Supplier Health. Visual selections cross-filter by default; the supplier detail table supports drill-through.
3. **Supplier profile and recent purchasing activity**
   - Archetype: Analytical Canvas; layout variant B (Focused Drill-Through with collapsible filter rail).
   - Purpose: Show an individual supplier's identity, lifecycle, historical/current/prior-year spend, and recent invoice / PO evidence.
   - Visuals: Supplier profile table (name, account, group, company, region, status); seven supplier-specific KPI cards (historical spend, current-year spend, previous-year spend, invoice count, average invoice value, PO-backed invoice-line value, PO count); monthly spend trend; cost-centre distribution bar; recent invoice and PO detail table.
   - Fields/measures: `Supplier[Supplier Name]`, `[Account Number]`, `[Supplier Group]`, `[Company]`, `[Supplier Status]`; `_Supplier Measures[Total Historical Spend]`, `[Current Year Spend]`, `[Previous Year Spend]`, `[Invoice Count]`, `[Average Invoice Value]`, `[Total PO Value]`, `[PO Count]`, `[Supplier Regions]`; `'gold date_dim_table'[Year Month]`; `'gold gold_vendor_fact_table'[vijour_invoiceid]`, `[vijour_invoicedate]`, `[PO Number]`, `[PO Value]`, `[Region]`, `[Cost Centre]`.
   - Slicers/interactions: Supplier drill-through uses `Supplier[Account Number]`; all eight global slicers remain synchronized and available in the filter panel. Include a clear Back action and retain source-page filter context.

## Design system summary
- Theme name + base palette: Adapt the existing Fluent2 theme to Corporate Cool. Page surface `#F1F5F9`, visual surface `#FFFFFF`, primary text `#1E293B`, secondary text `#475569`, dark-cyan accent `#0E7490`, prior-period slate `#64748B`; use a restrained CVD-safe categorical palette for segment charts.
- Color semantics: Current spend / selected series uses dark cyan; prior year uses slate; positive / negative growth uses green / red with an arrow or explicit label; supplier status always has text labels and does not rely on color alone.
- Typography pairing: Segoe UI Semibold for titles and Segoe UI for body; Consolas or another built-in tabular-looking face for dense numeric comparisons where needed.
- Layout pattern: Preserve the existing 1920 × 1080 canvas; 12-column grid, 32 px margins, 24 px gutters, 8 px snap. Use a collapsible synchronized filter rail so eight slicers do not permanently crowd the report body.
- Accessibility commitments: Maintain at least 4.5:1 body-text contrast and 3:1 non-text contrast; provide descriptive alt text for every analytical visual; set tab order to reading order; pair semantic color with labels / direction cues.

## Model requirements
- Existing measures: Total Spend, YTD Spend, MTD Spend, Previous Year Spend, Current Year Spend, PYTD Spend, Prior Month MTD Spend, YoY / MoM growth, supplier totals/status counts, average spend per supplier, invoice count / average invoice value, PO value / count / coverage, Top N ranking / contribution, spend trend, and supplier detail measures.
- Existing dimensions and relationships: Supplier attributes relate to the vendor fact by account number; the date dimension relates to vendor invoices by invoice date. Region and Cost Centre for supplier spend are columns on the vendor fact and must be used for those slicers/charts. The live model contains 45 tables, 52 measures, and 35 relationships.
- New measures / tables: Add `_Supplier Measures[Supplier Group Spend (Top 4 + Other)]` and a disconnected `Supplier Group Mix Axis[Group Label]` table containing the current supplier groups plus `Other`; hide the helper table from report view. The measure must rank groups in the current filter context, roll all groups below the top four into `Other`, and honor the Supplier Group slicer. Revise the three existing no-transaction measures because live DAX checks confirmed they ignore Region and Cost Centre slicers; validate corrected segment-aware results before report authoring is finalized.
- Calculated columns / relationship / sort requirements: Keep the current January-based Financial Year. `Month Short` is sorted by calendar month; use `Year Month` (`yyyy-MM`) on monthly trend axes. Preserve the current supplier-status definitions: Active (invoice within 6 months of latest data date), Dormant (6–12 months), Inactive (>12 months); New Suppliers is based on first invoice year matching the reference year.
- Model measure changes: Fix `Suppliers No Txn 3M`, `Suppliers No Txn 6M`, and `Suppliers No Txn 12M` so Region and Cost Centre filters constrain the supplier population and each supplier's latest invoice within that selected segment. Keep the 3 / 6 / 12-month windows anchored to the latest data date; exclude suppliers with no transaction history in the selected Region / Cost Centre from that segment's population. Supplier, Supplier Group, Company, and Supplier Status filters must also apply.
- Filter caveat: `Total Historical Spend` intentionally ignores Financial Year / Month selections to remain a lifetime total. Supplier lifecycle / no-transaction windows are current-as-of-latest-data metrics and do not move when Financial Year / Month changes; they do respond to Supplier, Supplier Group, Company, Supplier Status, Region, and Cost Centre selections. Period-specific spend measures and visuals respond to date filters.
- Data limits: The current source does not expose a verified due date or payment-status field, so outstanding / overdue reporting is deferred until the source model supplies one. PO value is PO-backed invoice-line spend only.

## Canonical design contract

```yaml
Design Brief:
  generated_by: powerbi-report-design
  contract_version: 1
  mode: brownfield
  design_identity:
    tone: "Corporate Cool: cool-grey surfaces, slate type, dark-cyan accents, Segoe UI, and compact enterprise-friendly density."
    signature: "Tabular-looking KPI and table numerals, with current-period spend in dark cyan and prior-period context in slate."
    current_tone: "Fluent2 white surface, DIN typography, and a broad saturated palette."
    current_signature: "None distinct."
  archetype: "Executive landing with analytical exploration and supplier drill-through"
  color_map:
    - measure: "'_Supplier Measures'[Total Spend]"
      color: "#0E7490"
      tint: "#CCFBF1"
    - measure: "'_Supplier Measures'[YTD Spend]"
      color: "#0E7490"
      tint: "#CCFBF1"
    - measure: "'_Supplier Measures'[Previous Year Spend]"
      color: "#64748B"
      tint: "#E2E8F0"
    - measure: "'_Supplier Measures'[Invoice Count]"
      color: "#334155"
      tint: "#E2E8F0"
    - measure: "'_Supplier Measures'[Total Suppliers]"
      color: "#334155"
      tint: "#E2E8F0"
    - measure: "'_Supplier Measures'[Active Suppliers]"
      color: "#0E7490"
      tint: "#CCFBF1"
    - measure: "'_Supplier Measures'[YoY Spend Growth %]"
      color: "#334155"
      tint: "#E2E8F0"
    - measure: "'_Supplier Measures'[MTD Spend]"
      color: "#0E7490"
      tint: "#CCFBF1"
    - measure: "'_Supplier Measures'[MoM Spend Growth %]"
      color: "#334155"
      tint: "#E2E8F0"
    - measure: "'_Supplier Measures'[Avg Spend per Supplier]"
      color: "#334155"
      tint: "#E2E8F0"
    - measure: "'_Supplier Measures'[Top 10 Supplier Spend Contribution %]"
      color: "#0E7490"
      tint: "#CCFBF1"
    - measure: "'_Supplier Measures'[Dormant Suppliers]"
      color: "#64748B"
      tint: "#E2E8F0"
    - measure: "'_Supplier Measures'[Inactive Suppliers]"
      color: "#64748B"
      tint: "#E2E8F0"
    - measure: "'_Supplier Measures'[Existing Suppliers]"
      color: "#334155"
      tint: "#E2E8F0"
    - measure: "'_Supplier Measures'[New Suppliers]"
      color: "#0E7490"
      tint: "#CCFBF1"
    - measure: "'_Supplier Measures'[Suppliers No Txn 3M]"
      color: "#64748B"
      tint: "#E2E8F0"
    - measure: "'_Supplier Measures'[Suppliers No Txn 6M]"
      color: "#64748B"
      tint: "#E2E8F0"
    - measure: "'_Supplier Measures'[Suppliers No Txn 12M]"
      color: "#64748B"
      tint: "#E2E8F0"
    - measure: "'_Supplier Measures'[Current Year Spend]"
      color: "#0E7490"
      tint: "#CCFBF1"
    - measure: "'_Supplier Measures'[Total Historical Spend]"
      color: "#64748B"
      tint: "#E2E8F0"
    - measure: "'_Supplier Measures'[Average Invoice Value]"
      color: "#334155"
      tint: "#E2E8F0"
    - measure: "'_Supplier Measures'[Total PO Value]"
      color: "#0072B2"
      tint: "#DBEAFE"
    - measure: "'_Supplier Measures'[PO Count]"
      color: "#334155"
      tint: "#E2E8F0"
    - measure: "'_Supplier Measures'[Cumulative Spend %]"
      color: "#64748B"
      tint: "#E2E8F0"
    - measure: "'_Supplier Measures'[PYTD Spend]"
      color: "#64748B"
      tint: "#E2E8F0"
  pages:
    - name: "Supplier spend, exposure and health at a glance"
      role: landing
      archetype: Executive
      layout_variant: B
      variant_rationale: "The audience requested six headline measures of comparable importance, and the existing model already has those six measures."
      page_background: "#F1F5F9"
      page_background_transparency: "0D"
      layout_summary: "A six-card headline strip above a Top 10 supplier ranking and monthly trend; global slicers are available in a collapsible rail."
      layout_contract:
        canvas:
          width: 1920
          height: 1080
          margin: 32
          gutter: 24
          snap: 8
        grid:
          columns: 12
          rows: 12
          regions:
            header: [1, 1, 13, 2]
            slicer_rail: [1, 2, 3, 13]
            kpis: [3, 2, 13, 4]
            top_suppliers: [3, 4, 8, 13]
            monthly_trend: [8, 4, 13, 13]
        placements:
          - id: page_title
            region: header
            kind: textbox
            text: "Supplier spend, exposure and health at a glance"
            purpose: "Orient leadership to supplier exposure and the current reporting context."
          - id: global_filter_toggle
            region: header
            kind: actionButton
            text: "Filters"
            purpose: "Open or close the synchronized global filter rail."
          - id: region_slicer
            region: slicer_rail
            kind: slicer
            field_bindings: "'gold gold_vendor_fact_table'[Region]"
            slicer_type: dropdown
            slot: 1
            of: 8
          - id: cost_centre_slicer
            region: slicer_rail
            kind: slicer
            field_bindings: "'gold gold_vendor_fact_table'[Cost Centre]"
            slicer_type: dropdown
            slot: 2
            of: 8
          - id: financial_year_slicer
            region: slicer_rail
            kind: slicer
            field_bindings: "'gold date_dim_table'[Financial Year]"
            slicer_type: dropdown
            slot: 3
            of: 8
          - id: month_slicer
            region: slicer_rail
            kind: slicer
            field_bindings: "'gold date_dim_table'[Month Short]"
            slicer_type: dropdown
            slot: 4
            of: 8
          - id: supplier_slicer
            region: slicer_rail
            kind: slicer
            field_bindings: "Supplier[Supplier Label]"
            display_name: "Supplier Name"
            slicer_type: dropdown
            search_enabled: true
            slot: 5
            of: 8
          - id: supplier_group_slicer
            region: slicer_rail
            kind: slicer
            field_bindings: "Supplier[Supplier Group]"
            slicer_type: dropdown
            slot: 6
            of: 8
          - id: company_slicer
            region: slicer_rail
            kind: slicer
            field_bindings: "Supplier[Company]"
            slicer_type: dropdown
            slot: 7
            of: 8
          - id: supplier_status_slicer
            region: slicer_rail
            kind: slicer
            field_bindings: "Supplier[Supplier Status]"
            slicer_type: dropdown
            slot: 8
            of: 8
          - id: total_suppliers_card
            region: kpis
            kind: cardVisual
            purpose: "How many suppliers are in the selected context?"
            field_bindings: "'_Supplier Measures'[Total Suppliers]"
            reference_label: "Distinct suppliers in the current filter context"
            color_strategy: measure_match
            insight_basis: "Current supplier count in the selected filter context."
            slot: 1
            of: 6
          - id: active_suppliers_card
            region: kpis
            kind: cardVisual
            purpose: "How many suppliers are active?"
            field_bindings: "'_Supplier Measures'[Active Suppliers]"
            reference_label: "Supplier invoiced within six months of the latest data date"
            color_strategy: measure_match
            insight_basis: "Active means invoiced within six months of the latest data date."
            slot: 2
            of: 6
          - id: total_spend_card
            region: kpis
            kind: cardVisual
            purpose: "What is total supplier spend?"
            field_bindings: "'_Supplier Measures'[Total Spend]"
            reference_label: "Invoice spend in the selected context"
            color_strategy: measure_match
            insight_basis: "Invoice spend in the selected context."
            slot: 3
            of: 6
          - id: ytd_spend_card
            region: kpis
            kind: cardVisual
            purpose: "What is supplier spend year to date?"
            field_bindings: "'_Supplier Measures'[YTD Spend]"
            reference_label: "January 1 through the reference date"
            color_strategy: measure_match
            insight_basis: "Calendar-year-to-date spend through the reference date."
            slot: 4
            of: 6
          - id: yoy_growth_card
            region: kpis
            kind: cardVisual
            purpose: "How has YTD supplier spend changed versus the same period last year?"
            field_bindings: "'_Supplier Measures'[YoY Spend Growth %]"
            reference_label: "YTD versus the same period in the prior year"
            color_strategy: semantic
            semantic_color_basis: "Use green / red with direction text for positive / negative growth; use slate for zero or unavailable comparison."
            comparison_basis: "YTD versus PYTD; show percentage, direction, and a text cue."
            slot: 5
            of: 6
          - id: invoice_count_card
            region: kpis
            kind: cardVisual
            purpose: "How many distinct invoices are in the selected context?"
            field_bindings: "'_Supplier Measures'[Invoice Count]"
            reference_label: "Distinct invoice-header count"
            color_strategy: measure_match
            insight_basis: "Distinct invoice-header count."
            slot: 6
            of: 6
          - id: top_10_suppliers
            region: top_suppliers
            kind: barChart
            title: "Top 10 suppliers by spend"
            purpose: "Which ten suppliers have the highest spend?"
            field_bindings:
              Category: "Supplier[Supplier Label]"
              Y: "'_Supplier Measures'[Total Spend]"
            display_labels:
              Category: "Supplier"
              Y: "Supplier Spend"
            sort_policy: value_desc
            color_strategy: measure_match
            top_n: 10
          - id: monthly_supplier_spend
            region: monthly_trend
            kind: lineChart
            title: "Monthly supplier spend trend"
            subtitle: "Invoice spend by calendar month (yyyy-MM)"
            purpose: "How does supplier spend move month by month?"
            field_bindings:
              Category: "'gold date_dim_table'[Year Month]"
              Y: "'_Supplier Measures'[Total Spend]"
            display_labels:
              Category: "Month"
              Y: "Supplier Spend"
            sort_policy: natural_order
            color_strategy: measure_match
        space_audit:
          content_cell_count: 110
          placed_cell_count: 110
          empty_cell_pct: 0
          unplaced_regions: []
          largest_region:
            name: top_suppliers
            pct_of_content: 41
          balance_rationale: "The six-card strip uses a compact two-row region; the two explanatory charts receive balanced 45-cell regions. The eight-slicer rail is collapsed by default and excluded from content-cell accounting."
    - name: "Spend drivers, concentration and supplier risk"
      role: detail
      archetype: Analytical
      layout_variant: A
      variant_rationale: "Eight global slicers plus a separate Top N selector justify a filter rail; four bookmark views keep each dense analytical cut to a few visible visuals."
      page_background: "#F1F5F9"
      page_background_transparency: "0D"
      layout_summary: "Eight synchronized filters, four contextual metric blocks, and mutually exclusive bookmark views for ranking, allocation, concentration, and supplier health."
      layout_contract:
        canvas:
          width: 1920
          height: 1080
          margin: 32
          gutter: 24
          snap: 8
        grid:
          columns: 12
          rows: 12
          regions:
            header: [1, 1, 13, 2]
            slicer_rail: [1, 2, 3, 13]
            supporting_kpis: [3, 2, 13, 4]
            hero: [3, 4, 13, 8]
            supporting_left: [3, 8, 8, 13]
            supporting_right: [8, 8, 13, 13]
        placements:
          - id: page_title
            region: header
            kind: textbox
            text: "Spend drivers, concentration and supplier risk"
            purpose: "Frame the analytical page around the drivers and risk behind supplier spend."
          - id: global_filter_toggle
            region: header
            kind: actionButton
            text: "Filters"
            purpose: "Open or close the synchronized global filter rail."
          - id: top_n_slicer
            region: header
            kind: slicer
            field_bindings: "'Top N'[Top N]"
            slicer_type: dropdown
            default_selection: 20
            purpose: "Choose 5, 10, 20, or 50 suppliers for the ranking visual; default to 20."
          - id: region_slicer
            region: slicer_rail
            kind: slicer
            field_bindings: "'gold gold_vendor_fact_table'[Region]"
            slicer_type: dropdown
            slot: 1
            of: 8
          - id: cost_centre_slicer
            region: slicer_rail
            kind: slicer
            field_bindings: "'gold gold_vendor_fact_table'[Cost Centre]"
            slicer_type: dropdown
            slot: 2
            of: 8
          - id: financial_year_slicer
            region: slicer_rail
            kind: slicer
            field_bindings: "'gold date_dim_table'[Financial Year]"
            slicer_type: dropdown
            slot: 3
            of: 8
          - id: month_slicer
            region: slicer_rail
            kind: slicer
            field_bindings: "'gold date_dim_table'[Month Short]"
            slicer_type: dropdown
            slot: 4
            of: 8
          - id: supplier_slicer
            region: slicer_rail
            kind: slicer
            field_bindings: "Supplier[Supplier Label]"
            display_name: "Supplier Name"
            slicer_type: dropdown
            search_enabled: true
            slot: 5
            of: 8
          - id: supplier_group_slicer
            region: slicer_rail
            kind: slicer
            field_bindings: "Supplier[Supplier Group]"
            slicer_type: dropdown
            slot: 6
            of: 8
          - id: company_slicer
            region: slicer_rail
            kind: slicer
            field_bindings: "Supplier[Company]"
            slicer_type: dropdown
            slot: 7
            of: 8
          - id: supplier_status_slicer
            region: slicer_rail
            kind: slicer
            field_bindings: "Supplier[Supplier Status]"
            slicer_type: dropdown
            slot: 8
            of: 8
          - id: rank_compare_tab
            region: header
            kind: actionButton
            text: "Rank & Compare"
            purpose: "Activate the mutually exclusive Rank & Compare bookmark view."
          - id: geography_mix_tab
            region: header
            kind: actionButton
            text: "Geography & Mix"
            purpose: "Activate the mutually exclusive Geography & Mix bookmark view."
          - id: concentration_tab
            region: header
            kind: actionButton
            text: "Concentration"
            purpose: "Activate the mutually exclusive Concentration bookmark view."
          - id: supplier_health_tab
            region: header
            kind: actionButton
            text: "Supplier Health"
            purpose: "Activate the mutually exclusive Supplier Health bookmark view."
          - id: period_metrics_block
            region: supporting_kpis
            kind: cardVisual
            purpose: "What are month-to-date and prior-year spend totals?"
            field_bindings:
              Primary: "'_Supplier Measures'[MTD Spend]"
              Comparison: "'_Supplier Measures'[Previous Year Spend]"
            display_labels:
              Primary: "MTD Spend"
              Comparison: "Previous Year Spend"
            reference_label: "MTD runs through the reference date; previous-year spend covers the reference calendar year minus one."
            color_strategy: measure_match
            insight_basis: "Present the two distinct period totals as labeled values; do not imply they share the same date window."
            slot: 1
            of: 4
          - id: supplier_economics_block
            region: supporting_kpis
            kind: cardVisual
            purpose: "What is average spend per supplier and month-over-month change?"
            field_bindings:
              Primary: "'_Supplier Measures'[Avg Spend per Supplier]"
              Comparison: "'_Supplier Measures'[MoM Spend Growth %]"
            display_labels:
              Primary: "Average Spend per Supplier"
              Comparison: "MoM Spend Growth"
            reference_label: "Average uses selected-context spend; MoM compares MTD with prior-month MTD."
            color_strategy: measure_match
            insight_basis: "The percentage change is shown with a direction label and month comparison."
            slot: 2
            of: 4
          - id: supplier_base_block
            region: supporting_kpis
            kind: cardVisual
            purpose: "How many suppliers are new, existing, or inactive?"
            field_bindings:
              Primary: "'_Supplier Measures'[New Suppliers]"
              Comparison: "'_Supplier Measures'[Inactive Suppliers]"
              Tertiary: "'_Supplier Measures'[Existing Suppliers]"
            display_labels:
              Primary: "New Suppliers"
              Comparison: "Inactive Suppliers"
              Tertiary: "Existing Suppliers"
            reference_label: "New is first invoice in the reference year; existing is total suppliers less new; inactive means no invoice for more than 12 months."
              Tertiary: "'_Supplier Measures'[Existing Suppliers]"
            color_strategy: measure_match
            insight_basis: "New means first invoice in the reference year; existing is total suppliers less new; inactive means no invoice for more than 12 months."
            slot: 3
            of: 4
          - id: concentration_risk_block
            region: supporting_kpis
            kind: cardVisual
            purpose: "How concentrated is spend, and how many suppliers are dormant?"
            field_bindings:
              Primary: "'_Supplier Measures'[Top 10 Supplier Spend Contribution %]"
              Comparison: "'_Supplier Measures'[Dormant Suppliers]"
            display_labels:
              Primary: "Top 10 Spend Contribution"
              Comparison: "Dormant Suppliers"
            reference_label: "Top 10 share of selected spend; dormant means no invoice for 6–12 months."
            color_strategy: measure_match
            insight_basis: "Show Top 10 spend share alongside the 6–12 month dormant supplier count."
            slot: 4
            of: 4
          - id: dynamic_top_n_ranking
            region: hero
            kind: barChart
            title: "Top suppliers by spend"
            subtitle: "Ranking follows the Top N selector (default 20)"
            purpose: "Which suppliers lead spend at the selected Top N?"
            field_bindings:
              Category: "Supplier[Supplier Label]"
              Y: "'_Supplier Measures'[Total Spend]"
            display_labels:
              Category: "Supplier"
              Y: "Supplier Spend"
            sort_policy: value_desc
            color_strategy: measure_match
            visual_filters:
              - field: "'_Supplier Measures'[In Top N]"
                operator: equals
                value: 1
            bookmark_state: "Rank & Compare"
          - id: yoy_spend_comparison
            region: supporting_left
            kind: clusteredColumnChart
            title: "Annual supplier spend by financial year"
            subtitle: "Each column is total invoice spend for that financial year"
            purpose: "How does spend compare year over year?"
            field_bindings:
              Category: "'gold date_dim_table'[Financial Year]"
              Y: "'_Supplier Measures'[Total Spend]"
            display_labels:
              Category: "Financial Year"
              Y: "Supplier Spend"
            sort_policy: natural_order
            color_strategy: measure_match
            comparison_basis: "Show annual Total Spend by Financial Year; do not use Previous Year Spend here because that measure intentionally pins to the reference year and would repeat across axis categories."
            bookmark_state: "Rank & Compare"
          - id: region_spend
            region: hero
            kind: barChart
            title: "Supplier spend by region"
            purpose: "Which regions account for the most supplier spend?"
            field_bindings:
              Category: "'gold gold_vendor_fact_table'[Region]"
              Y: "'_Supplier Measures'[Total Spend]"
            display_labels:
              Category: "Region"
              Y: "Supplier Spend"
            sort_policy: value_desc
            color_strategy: gradient
            bookmark_state: "Geography & Mix"
          - id: cost_centre_spend
            region: supporting_left
            kind: barChart
            title: "Top 10 cost centres by supplier spend"
            purpose: "Which cost centres account for the most supplier spend?"
            field_bindings:
              Category: "'gold gold_vendor_fact_table'[Cost Centre]"
              Y: "'_Supplier Measures'[Total Spend]"
            display_labels:
              Category: "Cost Centre"
              Y: "Supplier Spend"
            sort_policy: value_desc
            color_strategy: gradient
            top_n: 10
            bookmark_state: "Geography & Mix"
          - id: supplier_group_contribution
            region: supporting_right
            kind: donutChart
            title: "Supplier spend by group"
            purpose: "How is supplier spend distributed across supplier groups?"
            field_bindings:
              Category: "'Supplier Group Mix Axis'[Group Label]"
              Y: "'_Supplier Measures'[Supplier Group Spend (Top 4 + Other)]"
            display_labels:
              Category: "Supplier Group"
              Y: "Supplier Spend"
            color_strategy: unique
            category_policy: "Top four groups plus Other (five slices); expose all seven groups in tooltip or detail."
            bookmark_state: "Geography & Mix"
          - id: pareto_spend_bars
            region: hero
            kind: barChart
            title: "Top 20 suppliers by spend"
            purpose: "Which ranked suppliers contribute most to total spend?"
            field_bindings:
              Category: "Supplier[Supplier Label]"
              Y: "'_Supplier Measures'[Total Spend]"
            display_labels:
              Category: "Supplier"
              Y: "Supplier Spend"
            sort_policy: value_desc
            color_strategy: measure_match
            top_n: 20
            bookmark_state: "Concentration"
          - id: pareto_cumulative_share
            region: supporting_left
            kind: lineChart
            title: "Cumulative share of spend"
            subtitle: "Top 20 suppliers; share is measured against all selected suppliers"
            purpose: "How quickly does cumulative supplier spend approach total spend?"
            field_bindings:
              Category: "Supplier[Supplier Label]"
              Y: "'_Supplier Measures'[Cumulative Spend %]"
            display_labels:
              Category: "Supplier"
              Y: "Cumulative Share of Spend"
            sort_policy: value_asc
            color_strategy: measure_match
            top_n: 20
            bookmark_state: "Concentration"
          - id: supplier_spend_invoice_scatter
            region: supporting_right
            kind: scatterChart
            title: "Supplier spend versus invoice count"
            purpose: "Which suppliers are spend or invoice-count outliers?"
            field_bindings:
              X: "'_Supplier Measures'[Total Spend]"
              Y: "'_Supplier Measures'[Invoice Count]"
              Details: "Supplier[Supplier Label]"
            display_labels:
              X: "Supplier Spend"
              Y: "Invoice Count"
              Details: "Supplier"
            color_strategy: measure_match
            bookmark_state: "Concentration"
          - id: supplier_spend_treemap
            region: hero
            kind: treemap
            title: "Supplier spend distribution"
            purpose: "How is supplier spend distributed across groups and suppliers?"
            field_bindings:
              Group: "Supplier[Supplier Group]"
              Details: "Supplier[Supplier Label]"
              Values: "'_Supplier Measures'[Total Spend]"
            display_labels:
              Group: "Supplier Group"
              Details: "Supplier"
              Values: "Supplier Spend"
            color_strategy: gradient
            top_n: 20
            bookmark_state: "Supplier Health"
          - id: supplier_trend_status_table
            region: supporting_left
            kind: tableEx
            title: "Supplier spend trend and status"
            purpose: "Which suppliers have increasing, declining, stable, or new spend?"
            field_bindings:
              Supplier: "Supplier[Supplier Label]"
              Status: "Supplier[Supplier Status]"
              Trend: "'_Supplier Measures'[Spend Trend]"
              Current: "'_Supplier Measures'[YTD Spend]"
              Prior: "'_Supplier Measures'[PYTD Spend]"
            sort_policy: value_desc
            color_strategy: semantic
            semantic_color_basis: "Increasing / new uses the positive accent, declining uses the negative cue, and stable uses slate; always retain text labels."
            bookmark_state: "Supplier Health"
          - id: supplier_no_transaction_metrics
            region: supporting_right
            kind: cardVisual
            title: "Suppliers with no recent transactions"
            purpose: "How many suppliers have had no transactions for 3, 6, or 12 months?"
            field_bindings:
              ThreeMonths: "'_Supplier Measures'[Suppliers No Txn 3M]"
              SixMonths: "'_Supplier Measures'[Suppliers No Txn 6M]"
              TwelveMonths: "'_Supplier Measures'[Suppliers No Txn 12M]"
            display_labels:
              ThreeMonths: "No transactions in 3 months"
              SixMonths: "No transactions in 6 months"
              TwelveMonths: "No transactions in 12 months"
            color_strategy: measure_match
            insight_basis: "Three trailing windows as of the latest data date; respect Supplier, Supplier Group, Company, Supplier Status, Region, and Cost Centre filters, but do not move with Financial Year / Month selections."
            reference_label: "Trailing 3 / 6 / 12 months as of the latest invoice date"
            bookmark_state: "Supplier Health"
        space_audit:
          content_cell_count: 110
          placed_cell_count: 110
          empty_cell_pct: 0
          unplaced_regions: []
          largest_region:
            name: hero
            pct_of_content: 36
          balance_rationale: "Four compact KPI blocks remain visible; only one bookmark view is visible at a time, so the three chart regions can be reused without simultaneous overlap. The active view contains at most four analytical visuals."
    - name: "Supplier profile and recent purchasing activity"
      role: drillthrough
      archetype: Analytical
      layout_variant: B
      variant_rationale: "This page centers on one drilled supplier and a few focused details; the supplier context and search control take priority over a full always-open filter rail."
      page_background: "#F1F5F9"
      page_background_transparency: "0D"
      layout_summary: "Supplier identity and seven metric cards above a monthly trend, cost-centre distribution, and recent invoice / PO detail; global filters remain available in the collapsible rail."
      layout_contract:
        canvas:
          width: 1920
          height: 1080
          margin: 32
          gutter: 24
          snap: 8
        grid:
          columns: 12
          rows: 12
          regions:
            header: [1, 1, 13, 2]
            slicer_rail: [1, 2, 3, 13]
            supplier_profile: [3, 2, 13, 4]
            supplier_metrics: [3, 4, 13, 6]
            spend_trend: [3, 6, 8, 9]
            cost_centre_mix: [8, 6, 13, 9]
            transactions: [3, 9, 13, 13]
        placements:
          - id: page_title
            region: header
            kind: textbox
            text: "Supplier profile and recent purchasing activity"
            purpose: "Identify the selected supplier and orient the viewer to its transaction history."
          - id: back_to_summary
            region: header
            kind: actionButton
            text: "Back"
            purpose: "Return to the source report page while preserving filter context."
          - id: global_filter_toggle
            region: header
            kind: actionButton
            text: "Filters"
            purpose: "Open or close the synchronized global filter rail."
          - id: region_slicer
            region: slicer_rail
            kind: slicer
            field_bindings: "'gold gold_vendor_fact_table'[Region]"
            slicer_type: dropdown
            slot: 1
            of: 8
          - id: cost_centre_slicer
            region: slicer_rail
            kind: slicer
            field_bindings: "'gold gold_vendor_fact_table'[Cost Centre]"
            slicer_type: dropdown
            slot: 2
            of: 8
          - id: financial_year_slicer
            region: slicer_rail
            kind: slicer
            field_bindings: "'gold date_dim_table'[Financial Year]"
            slicer_type: dropdown
            slot: 3
            of: 8
          - id: month_slicer
            region: slicer_rail
            kind: slicer
            field_bindings: "'gold date_dim_table'[Month Short]"
            slicer_type: dropdown
            slot: 4
            of: 8
          - id: supplier_slicer
            region: slicer_rail
            kind: slicer
            field_bindings: "Supplier[Supplier Label]"
            display_name: "Supplier Name"
            slicer_type: dropdown
            search_enabled: true
            slot: 5
            of: 8
          - id: supplier_group_slicer
            region: slicer_rail
            kind: slicer
            field_bindings: "Supplier[Supplier Group]"
            slicer_type: dropdown
            slot: 6
            of: 8
          - id: company_slicer
            region: slicer_rail
            kind: slicer
            field_bindings: "Supplier[Company]"
            slicer_type: dropdown
            slot: 7
            of: 8
          - id: supplier_status_slicer
            region: slicer_rail
            kind: slicer
            field_bindings: "Supplier[Supplier Status]"
            slicer_type: dropdown
            slot: 8
            of: 8
          - id: supplier_profile
            region: supplier_profile
            kind: tableEx
            title: "Supplier details"
            purpose: "What are the selected supplier's account, group, company, region, and status?"
            field_bindings:
              Supplier: "Supplier[Supplier Name]"
              Account: "Supplier[Account Number]"
              Group: "Supplier[Supplier Group]"
              Company: "Supplier[Company]"
              Region: "'_Supplier Measures'[Supplier Regions]"
              Status: "Supplier[Supplier Status]"
            display_labels:
              Supplier: "Supplier Name"
              Account: "Account Number"
              Group: "Supplier Group"
              Company: "Company / Legal Entity"
              Region: "Region"
              Status: "Supplier Status"
          - id: historical_spend_card
            region: supplier_metrics
            kind: cardVisual
            purpose: "What is total historical supplier spend?"
            field_bindings: "'_Supplier Measures'[Total Historical Spend]"
            reference_label: "Lifetime spend; ignores Financial Year and Month filters by definition"
            color_strategy: measure_match
            slot: 1
            of: 7
          - id: current_year_spend_card
            region: supplier_metrics
            kind: cardVisual
            purpose: "What is current-year supplier spend?"
            field_bindings: "'_Supplier Measures'[Current Year Spend]"
            reference_label: "Reference calendar year"
            color_strategy: measure_match
            slot: 2
            of: 7
          - id: previous_year_spend_card
            region: supplier_metrics
            kind: cardVisual
            purpose: "What was previous-year supplier spend?"
            field_bindings: "'_Supplier Measures'[Previous Year Spend]"
            reference_label: "Calendar year before the reference year"
            color_strategy: measure_match
            slot: 3
            of: 7
          - id: supplier_invoice_count_card
            region: supplier_metrics
            kind: cardVisual
            purpose: "How many distinct invoices belong to this supplier?"
            field_bindings: "'_Supplier Measures'[Invoice Count]"
            reference_label: "Distinct invoice-header count"
            color_strategy: measure_match
            slot: 4
            of: 7
          - id: average_invoice_value_card
            region: supplier_metrics
            kind: cardVisual
            purpose: "What is average invoice value?"
            field_bindings: "'_Supplier Measures'[Average Invoice Value]"
            reference_label: "Selected invoice spend divided by distinct invoice count"
            color_strategy: measure_match
            slot: 5
            of: 7
          - id: po_backed_value_card
            region: supplier_metrics
            kind: cardVisual
            purpose: "What is the invoice-line value raised against a purchase order?"
            field_bindings: "'_Supplier Measures'[Total PO Value]"
            reference_label: "PO-backed invoice-line spend; not original PO commitment"
            color_strategy: measure_match
            insight_basis: "This is PO-backed invoice-line spend, not the original PO commitment amount."
            slot: 6
            of: 7
          - id: po_count_card
            region: supplier_metrics
            kind: cardVisual
            purpose: "How many distinct purchase orders are represented?"
            field_bindings: "'_Supplier Measures'[PO Count]"
            reference_label: "Distinct purchase order count"
            color_strategy: measure_match
            slot: 7
            of: 7
          - id: supplier_monthly_spend
            region: spend_trend
            kind: lineChart
            title: "Monthly spend trend"
            subtitle: "Selected supplier invoice spend by calendar month (yyyy-MM)"
            purpose: "How has the selected supplier's spend changed by month?"
            field_bindings:
              Category: "'gold date_dim_table'[Year Month]"
              Y: "'_Supplier Measures'[Total Spend]"
            display_labels:
              Category: "Month"
              Y: "Supplier Spend"
            sort_policy: natural_order
            color_strategy: measure_match
          - id: supplier_cost_centre_mix
            region: cost_centre_mix
            kind: barChart
            title: "Supplier spend by cost centre"
            purpose: "Which cost centres account for the selected supplier's spend?"
            field_bindings:
              Category: "'gold gold_vendor_fact_table'[Cost Centre]"
              Y: "'_Supplier Measures'[Total Spend]"
            display_labels:
              Category: "Cost Centre"
              Y: "Supplier Spend"
            sort_policy: value_desc
            color_strategy: gradient
          - id: recent_invoice_po_details
            region: transactions
            kind: tableEx
            title: "Recent invoices and purchase orders"
            purpose: "What are the supplier's most recent invoice and PO details?"
            field_bindings:
              InvoiceDate: "'gold gold_vendor_fact_table'[vijour_invoicedate]"
              InvoiceId: "'gold gold_vendor_fact_table'[vijour_invoiceid]"
              InvoiceSpend: "'gold gold_vendor_fact_table'[Invoice Spend]"
              PONumber: "'gold gold_vendor_fact_table'[PO Number]"
              POBackedValue: "'gold gold_vendor_fact_table'[PO Value]"
              Region: "'gold gold_vendor_fact_table'[Region]"
              CostCentre: "'gold gold_vendor_fact_table'[Cost Centre]"
            display_labels:
              InvoiceDate: "Invoice Date"
              InvoiceId: "Invoice ID"
              InvoiceSpend: "Invoice Spend"
              PONumber: "PO Number"
              POBackedValue: "PO-Backed Invoice-Line Value"
              Region: "Region"
              CostCentre: "Cost Centre"
            sort_policy: value_desc
        space_audit:
          content_cell_count: 110
          placed_cell_count: 110
          empty_cell_pct: 0
          unplaced_regions: []
          largest_region:
            name: transactions
            pct_of_content: 36
          balance_rationale: "The supplier profile and metrics stay compact; two focused analysis panels support them, while the full-width transaction table receives enough vertical space for usable detail."
  interaction_pattern:
    global_slicers:
      - "'gold gold_vendor_fact_table'[Region]"
      - "'gold gold_vendor_fact_table'[Cost Centre]"
      - "'gold date_dim_table'[Financial Year]"
      - "'gold date_dim_table'[Month Short]"
      - "Supplier[Supplier Label]"
      - "Supplier[Supplier Group]"
      - "Supplier[Company]"
      - "Supplier[Supplier Status]"
    sync_policy: "Synchronize all eight slicers across the three pages. The filter rail opens from a visible Filters button and preserves state across page navigation and drill-through."
    bookmark_views:
      - "Rank & Compare: Top N ranking and year-over-year comparison."
      - "Geography & Mix: Region spend, Cost Centre spend, and supplier-group contribution."
      - "Concentration: Pareto spend bars, cumulative share line, and supplier spend-versus-invoice scatter."
      - "Supplier Health: Spend trend / status table, spend distribution treemap, and no-transaction indicators."
    cross_filter_rules: "Default to cross-filter for linked analytical visuals; use the supplier selection to drill through. Keep global slicers synced, preserve filter state, and provide Back navigation from the supplier detail page."
    drill_targets:
      - "Supplier Profile & Transactions, keyed by Supplier[Account Number]"
  accessibility:
    alt_text_strategy: "State the measure, dimension, direction or leading segment, and period context; use concise dynamic text where supported."
    contrast_notes: "Use #1E293B / #475569 on #F1F5F9 or white for text; keep chart marks at least 3:1 contrast; pair positive/negative color with direction text or symbols."
    keyboard_and_tab_order: "Set tab order from title and filters through KPIs, charts, detail table, and navigation; verify keyboard operation in Desktop."
  theme:
    base: "Existing Fluent2-CY26SU10 adapted to Corporate Cool; preserve type-specific safeguards and shared theme resources."
    user_overrides: "Use the cool-grey surface, slate text, dark-cyan accent, CVD-safe segment colors, and Segoe UI hierarchy. Do not remove card/table/textbox spacing safeguards or use wildcard styling that overrides per-type behavior."
```

## Implementation notes
- Dependency status:
  - PBIP/PBIR and TMDL project: present in the Supplier folder.
  - Power BI Desktop: available; a live `AER_Supplier_Dashboard` instance is open.
  - Modeling MCP: connected to the live Desktop model; core measures were checked for nonblank results and Top N values were confirmed as 5 / 10 / 20 / 50.
  - Power BI Desktop / report authoring CLI commands: not found on PATH during planning; re-check the available report-authoring workflow before validation.
  - Fabric publishing: not requested.
- Model changes: Create the Top 4 + Other group axis / measure and correct the three no-transaction measures to honor fact-side Region and Cost Centre filters while keeping their trailing windows anchored to the latest data date. Do not add a guessed outstanding / overdue calculation.
- PBIR/report authoring: Consolidate existing pages into the selected three-page structure while retaining the current supplier model and transaction details; apply only the explicitly scoped model filter fixes above. Preserve the user's uncommitted edits.
- Validation: Validate JSON/PBIR, page/visual bindings, filter synchronization, Top N behavior, Top 10 / Top 20 behavior, Top 4 + Other group totals, segment-aware no-transaction measures, filter-driven measure changes, sort order, and no-overlap / accessibility requirements.
- Desktop preview: Reload the target PBIP in Power BI Desktop and capture all three page states, including the filter rail and all four page-2 bookmark views.
- Publishing boundary: Keep all work local. Do not publish to Fabric or another remote destination.
- Risks: Eight synced slicers and a comprehensive analytical scope are dense; the collapsible rail and mutually exclusive analysis views are required for readability. Group donut is capped at five slices. Outstanding / overdue reporting remains unavailable until source data includes verified due/payment status fields.

## Approval Gate
Approve this report spec so I can start building?
