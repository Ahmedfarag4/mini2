# Superstore enterprise analytics

Open **Superstore.pbip** in a current Windows build of Power BI Desktop. Keep the report and semantic-model folders next to it. Enable the Power BI Project and enhanced report format preview features if your Desktop build calls for them. Run **Home → Refresh** on first open to populate the model from the embedded workbook snapshots. Then use **File → Save as → Power BI Desktop file (.pbix)** when a PBIX is needed.

## Report guide

| Page | Decisions and interactions |
| --- | --- |
| Executive overview | Compare monthly sales and profit against prior-year periods. The **Sales trend** and **Profit trend** bookmarks switch the chart while preserving slicers. Hover a region in the sales chart for its regional scorecard. |
| Profitability | Compare subcategory profit, category margins, discounts, and annual growth. Select a bar to filter the other visuals. |
| Customers | Compare segments, repeat purchasing, and customer value. Right-click a customer in the performance table and choose **Drill through → Customer Detail**. The detail page inherits the source filters and provides a Back button. |
| Operations | Compare order return rates and shipping speed by mode and region. Hover a region for the report tooltip. The 3-day share is a benchmark rather than a service-level promise. |

Power BI Desktop edit mode uses **Ctrl+click** for report buttons. The tooltip and drill-through tabs are hidden from report readers and open through their associated interactions.

## Executive findings from the workbook

- **Growth outpaced profit growth in 2019.** Sales reached **$733,215, up 20.4%** from 2018, while profit grew **14.2%**. Margin moved from **13.4% to 12.7%**. Review category margin and discount exposure before extending promotions.
- **Tables was the biggest subcategory loss**, at **-$17,725**. Bookcases and Supplies also lost money. Copiers delivered the most profit (**$55,618**). Use the profitability page to identify the regions and product mixes contributing to the losses.
- **West had the highest sales and return rate.** It generated **$725,458** in sales and had **189 returned orders out of 1,611 (11.7%)**, compared with **5.9%** overall. Investigate the flagged orders by shipping mode and product category. The workbook provides no return reasons or returned line items.
- **Standard Class averaged 5.0 calendar days** from order date to shipment. Across all modes, **32.3%** of orders shipped within three calendar days. Compare the modes separately when following up on shipping speed.

These are all-workbook findings for the assignment. Report measures respond to filter context and security roles.

## Power Query, model and refresh

- **Two independently configured inputs.** The sales workbook supplies **Orders**, **Returns**, and **People**. A separate regional access CSV supplies **UPN** and **Region** entitlements. The original workbook and a sample CSV are included. Defaults use embedded snapshots of both sources, so first refresh needs no credentials, internet access, or machine-specific paths. The CSV uses fictional accounts.
- **External files.** In **Transform data → Manage parameters**, set `WorkbookPath` to the absolute path of the XLS workbook and `AccessCsvPath` to the absolute path of the UTF-8 CSV. Either parameter can remain blank to use its bundled default. The XLS connector may require a compatible Microsoft ACE provider on Windows. Keep the same worksheets and headers for recurring refreshes. Copy the sample policy to `data/region-access.csv` or use a secured location for production assignments.
- **Transformations.** M normalizes text and IDs, assigns explicit data types and a fixed-decimal currency type, preserves meaningful null postal codes and leading zeros, checks required fields and unique row IDs, deduplicates returns by order ID, and merges manager and return attributes without multiplying fact rows. The product key preserves name variants for 32 reused product IDs. The customer key includes region for safe entitlement filtering. Enterprise customer counts still use distinct customer IDs.
- **Star schema.** `Sales` has one row per order line and five active, single-direction many-to-one relationships to `Date`, `Product`, `Customer`, `Region`, and `Shipping`. The date dimension spans complete order years and has a unique key for classic time intelligence. Ship dates can extend beyond the last order year. The access table stays disconnected.
- **DAX.** There are 25 explicit measures covering financial performance, customers, shipping, returns, prior year, YoY change, and year to date. The daily calendar drives time intelligence by order date. Returns count distinct flagged orders within the selection. Shipping duration uses the latest visible shipment per order. Amounts are booked sales and profit as supplied.
- **Refresh strategy.** The small, nonfolding workbook is suited to a full Import refresh. Import only modeled tables, use dimensions for slicers, hide technical keys and raw metric columns, disable auto date/time for the model, and store currency as fixed decimal. Keep the baseline snapshot for the submission. For a recurring deployment, use the two external paths, configure privacy and credentials, map both file sources through an on-premises data gateway, and schedule a daily full refresh after file delivery. Verify that the gateway host can read both paths and has the required legacy Excel provider. Consider incremental refresh if inputs move to a larger, foldable source.
- **Security.** The `Regional Viewer` role filters the access list by normalized `USERPRINCIPALNAME()`, applies entitlement checks to the region and customer dimensions, and filters fact rows through the star. A missing entitlement yields no visible facts. In Power BI Service, assign authorized consumers to this role and use Viewer access to enforce RLS. Workspace administrators, members and contributors have elevated access. The project and workbook contain the full assignment data, so distribute the published report to restricted consumers.

## Assignment checklist

| Requirement | Implementation | Verification |
| --- | --- | --- |
| Connect to multiple sources | Workbook and separate access CSV with independent paths and embedded defaults | Source rows and snapshots reconciled in Cloud. File overrides and gateway require Windows or Service verification. |
| Advanced Power Query M | Typed staging, cleaning, validation, distinct keys, joins, and dynamic calendar | Microsoft M parser and workbook reconciliation passed. Execute Refresh in Desktop. |
| Star schema | Order-line fact, five dimensions, five active relationships | Microsoft Tabular Object Model deserialization and relationship checks passed. |
| At least 12 DAX measures and time intelligence | 25 measures including prior year, YoY, and YTD | Metadata parsed and independent baseline calculated. Execute the DAX checks in Desktop. |
| Row-level security | Dynamic regional and customer filtering with separate user-to-region policy | Role metadata parsed. Verify mapped, multi-region, and unmapped identities in Desktop before publishing. |
| At least four dashboard pages | Four executive pages plus two hidden utility pages | PBIR schema and bindings checked. Verify rendering in Desktop. |
| Drill-through, bookmarks, tooltips | Customer Detail, two chart visibility bookmarks, regional report-page tooltip | PBIR targets checked. Exercise all interactions in Desktop. |
| Refresh and performance | Import model, explicit full refresh, thin star, deduplicated keys and returns, gateway deployment steps | Source and model design checked. Verify actual refresh duration and any scheduled refresh in the target environment. |
| Executive business insights | Growth, profitability, customer behavior, returns, and shipping views | Workbook totals and findings independently reconciled. |
| PBIP, PBIR and TMDL | `Superstore.pbip`, `Superstore.Report/`, `Superstore.SemanticModel/` | Microsoft JSON schemas and TMDL parser passed. Open and save a PBIX in Desktop. |

## Desktop acceptance checks

1. Open the PBIP and refresh with both parameters blank. Confirm **9,994** lines, **5,009** orders, **793** customers, **37,873** units, **781** repeat customers, and **296** returned orders.
2. Run [Workbook-Baselines.dax](validation/Workbook-Baselines.dax) in DAX Query View. Expect **$2,297,200.8603** in sales, **$286,397.0217** in profit, **12.4672%** margin, **5.9094%** return rate, **3.9571** average ship days, and **32.3218%** shipped within three days. In the annual results 2019 sales should be **$733,215.2552**, prior-year sales **$609,205.5980**, and YoY growth **20.3560%**. Display formatting may round the values.
3. Select **2019** and **West** on Overview. Switch both trend bookmarks and confirm both slicers stay selected. Hover a region in either regional chart and confirm the scorecard follows it. Right-click a customer on the Customers page, confirm the order list is scoped to that customer and current filters, then use Back.
4. In **Modeling → View as**, select **Regional Viewer** and **Other user**. Test `west@example.com` for West only (**1,611** orders, **$725,457.8245** sales), `multi-region@example.com` for East and West (**$1,404,239.0645** sales), and `unmapped@example.com` for an empty fact view. Check the customer list too. If enabling external refresh, set both paths and confirm matching baselines before installing a private production access list.
5. Save as PBIX and reopen the saved file. For a Service rollout, configure gateway mappings and test the role with a Viewer identity after publishing.
