# Lost-Money Recovery and Expense-Reduction Audit Services for US Businesses (2025-2026)

Research note on method: research date 2026-11-28. Many primary sites returned 403 or 503 errors when fetched directly, including paymentcardsettlement.com, the B2 equitable relief settlement site, the ABA summary and Cherry Bekaert. Where that happened, figures come from search-result extracts of the cited pages, and the cited URL is the page the figure was attributed to. Nearly all fee and error-rate figures in this industry come from vendors that sell the service. They are marked **[vendor claim]**. Independent or association data is marked **[independent]** or **[association]**.

---

## 1. Accounts payable (AP) recovery audits and contract compliance / revenue leakage: what is lost, how it is found, how much is recovered, and how firms are paid

### Takeaway
AP recovery audits usually recover about 0.05% to 0.3% of audited spend. A common rule of thumb is about $1M per $1B of spend. Firms are paid a contingency share, usually 20% to 30% and up to 10% to 40%. Recovery dollars are much smaller than "error rate" headlines suggest. The work is highly data-driven and easy to template: duplicate matching, statement reconciliation and vendor credit collection.

### Cited Findings
- **What is lost (AP).** Duplicate payments, invoice pricing errors (wrong items, quantities, outdated unit prices), missed credits, discounts and rebates, contract pricing errors, tax overpayments, markup and labor-rate errors, unapplied vendor credits, under-deducted returns, missed early-payment discounts, and fraud (padded invoices, shell vendors, payment redirection). — [PRGX AP Recovery Audit Guide](https://www.prgx.com/guides/ap-recovery-audit-services-guide/)
- **Recovery yield.** PRGX says it recovers "typically between .1% and .3% of your total spend" and about $1M per $1B of supplier spend (0.1%) **[vendor claim]**. — [PRGX Guide](https://www.prgx.com/guides/ap-recovery-audit-services-guide/); [PRGX Recovery Audit](https://www.prgx.com/solutions/recovery-audit/)
- Other vendor blogs put typical recoveries at 0.05% to 0.1% of audited spend. "Affected" spend (duplicates or erroneous payments) is often quoted at 0.1% to 0.5%. One consultancy claims 2% to 4% of audited spend **[vendor claims; wide spread]**. — [Peakflo](https://peakflo.co/blog/accounts-payable-recovery-audit-automation); [Transparent Global benchmarks](https://transparentglobal.com/blog/what-percentage-of-ap-spend-is-lost-to-duplicate-payments-industry-benchmarks/); [Transparent Global first-time audit](https://transparentglobal.com/blog/what-recovery-rates-should-you-expect-from-a-first-time-duplicate-payment-audit/)
- Higher leakage is associated with ERP migrations, acquisitions and weak controls. Lower leakage is associated with mature controls. — [Transparent Global](https://transparentglobal.com/blog/what-percentage-of-ap-spend-is-lost-to-duplicate-payments-industry-benchmarks/)
- **Fee model.** PRGX's guide lists contingency fees of 10% to 40% of recovered amounts, "no win, no fee," fixed-fee-plus-commission options, and vendor holdbacks of about 5% to 10%. It says audits finish in about 5 months, with first findings in 60 to 90 days, and that the client commits about 2 hours per week. It also claims an average 10x ROI **[vendor claim]**. — [PRGX Guide](https://www.prgx.com/guides/ap-recovery-audit-services-guide/)
- PRGX's SEC 10-K filings say it earns most of its revenue from contingent fees, receiving "a contractual percentage of overpayments and other savings it identifies and its clients recover." — [PRGX 10-K FY2009](https://www.sec.gov/Archives/edgar/data/0001007330/000095012310029515/g22652e10vk.htm); [PRGX 10-K FY2019](https://www.sec.gov/Archives/edgar/data/1007330/000100733020000003/a201910kprgx.htm)
- Traditional third-party recovery firms keep about 20% to 30% of what they recover. — [Peakflo](https://peakflo.co/blog/accounts-payable-recovery-audit-automation); [apexanalytix cost blog](https://www.apexanalytix.com/resources/blog/recovery-audit-cost/) (the full page could not be fetched; the figure comes from a search extract)
- **Government reference price.** A recovery audit contractor's GSA schedule listing priced its work at 20.15% of overpayments identified and actually recovered. — [GSA Advantage schedule doc](https://gsaadvantage.gov/ref_text/GS23F8140H/0H52A2.22HNPJ_GS-23F-8140H_BROCHUREONLINEIDENTIFYINGANDRECOVERINGOVERPAYMENTS.DOC)
- **Market size.** The AP recovery audit market was $1.05B in 2024, projected to reach $1.50B by 2030 (Research and Markets, as cited by PRGX). — [PRGX Guide](https://www.prgx.com/guides/ap-recovery-audit-services-guide/)
- **Contract compliance and revenue leakage.** World Commerce & Contracting (WorldCC) with Deloitte (2023 study, 1,236 organizations) found an average loss of 8.6% of contract value. Best performers lose about 3% and the worst more than 20%. Secondary sources often misstate this as "about 9% of revenue," so verify against the original WorldCC report before quoting it. — [Ironclad summary of WorldCC](https://ironcladapp.com/resources/articles/contract-value-leakage-1-healthcare-manufacturing-tech); [Sirion](https://www.sirion.ai/library/contract-obligations/revenue-leakage/); [fynk](https://fynk.com/en/blog/contract-value-leakage/)
- Organizations that treat contracts as financial instruments outperform peers by 5.4% of contract value (WorldCC). — [Sirion FS benchmarks](https://www.sirion.ai/library/contract-insights/financial-services-contract-value-leakage-ai/)
- Supplier contract-compliance audits (rebates owed, contract price versus invoiced price, markup and labor rates) are part of the same work. A contract-compliance practice lists pricing and markup non-compliance as top causes of overpayment. — [SC&H Group](https://www.schgroup.com/insights/blog/risk/contract-compliance-audit/5-reasons-for-accounts-payable-overpayments-and-how-to-prevent-them/)

### Inferences
- For a business with $20M of AP spend, a 0.1% to 0.3% recovery is $20k to $60k gross. At a 25% contingency, that is $5k to $15k in fees. AP recovery only pays well for clients with roughly $50M+ in spend, or as a bundled add-on.
- The steps are well suited to proprietary tooling: fuzzy duplicate matching on vendor, amount, date and invoice number; supplier statement requests to find open credits; and price-versus-contract checks.
- Revenue-side leakage (unbilled work, under-billing, price escalators that were never applied) is less crowded than AP recovery and may suit mid-market service firms better. Benchmark data for it is weak (see Gaps).

### Gaps
- I found no APQC or IOFM figure for recovery *dollars* as a percent of spend. APQC measures the *count* of duplicate or erroneous disbursements (see section 8).
- I found no reliable source for a "revenue leakage = 1% to 5% of EBITDA" figure. That claim is unsupported.
- PRGX's actual negotiated contingency percentage is not published.

---

## 2. Tax recoveries: sales and use tax reverse audits, utility and manufacturing exemptions, property tax appeals, payroll and SUTA, unclaimed property

### Takeaway
Tax recovery work pays the highest contingency rates. Reverse sales tax audits typically charge 25% to 40%. Property tax appeals typically charge 25% to 40% of first-year savings. Lookback windows are usually 3 to 4 years for sales tax refunds. Property tax and insurance-adjacent work brings licensing hurdles in some states, such as Texas TDLR registration. Unclaimed property is free for owners to claim, and finder fees are often capped at about 10%.

### Cited Findings
**Sales and use tax reverse audits**
- Typical contingency fees run 25% to 35% of refunds or credits. — [ROI Wire glossary](https://roiwire.com/glossary/legal-claims/contingency-fee/)
- Fees run 30% to 40% for first-time clients and are lower for repeat clients **[vendor claim]**. — [Align Tax Consulting](https://aligntaxconsulting.com/reverse-sales-tax-audit-how-to-recover-overpaid-sales-and-use-tax/); [TaxMatrix](https://www.taxmatrix.com/services/tax-recovery/)
- One published price sheet lists a reverse audit contingency fee of 30%. — [Lettuce Law pricing](https://lettucelaw.com/sales-use-tax-pricing/)
- Some SALT firms take "up to 75%" of recovered refunds, per a competitor's marketing **[vendor claim]**. — [RK Miller Associates](https://rkmillerassociates.com/sales-and-use-tax-compliance-consultants/salt-sales-and-use-tax-reverse-refunds-tax-recovery-services/)
- Fee drivers include company size, the number of facilities reviewed and the condition of AP records. — [Cherry Bekaert (via search extract)](https://www.cherrybekaertsalestax.com/news/reverse-audits-what-to-know-before-setting-the-contingent-fee)
- **Lookback.** Most states allow 3 to 4 years. Missouri is cited as an outlier at up to 10 years (secondary source; verify). — [ROI Wire / Align (search extract)](https://aligntaxconsulting.com/reverse-sales-tax-audit-how-to-recover-overpaid-sales-and-use-tax/)
- State examples: Tennessee allows 3 years (T.C.A. § 67-1-1802). — [UT MTAS](https://www.mtas.tennessee.edu/reference/sales-tax-rate-utility-sales). Maryland allows 4 years (Tax-Gen. § 13-1104(g)). — [Comptroller v. Potomac Edison](https://www.courtlistener.com/opinion/10932342/comptroller-v-potomac-edison/). Ohio's Form ST AR must be filed within 4 years of payment. — [REA Advisory](https://reaadvisory.com/insight/the-ohio-manufacturing-sales-tax-exemption/). Georgia generally allows 3 years from payment. — [Trove Consultants](https://troveconsultants.com/insights/georgia-utility-sales-tax-exemption-manufacturing-energy-exemption/). Missouri's refund rule is at [12 CSR 10-102.016](https://dor.mo.gov/resources/official-final-rules/documents/12_CSR_10-102_016.pdf).
- **Utility "predominant use" studies (a sales tax exemption on utilities).** Texas exempts 100% of a utility when 51% or more is used in manufacturing, with refunds back up to 48 months. Oklahoma uses a 51% test. Ohio fully exempts utilities when more than 50% is used in production. Georgia's exemption may cover only the state portion of the tax **[vendor summaries; verify per state]**. — [National Utility Solutions](https://nationalutilitysolutions.com/); [REA Advisory](https://reaadvisory.com/insight/the-ohio-manufacturing-sales-tax-exemption/); [Trove](https://troveconsultants.com/insights/georgia-utility-sales-tax-exemption-manufacturing-energy-exemption/); [CLA utility studies webinar](https://www.claconnect.com/-/media/files/presentations/utility-studies-for-sales-and-use-tax-exemptions--external-webinar-1232019.pdf)
- A state-by-state guide finds that manufacturing exemptions are commonly "left on the table." — [The Sales Tax People](https://sales.tax/expert-articles/are-manufacturing-exemptions-being-left-on-the-table-a-state-by-state-guide/)

**Property tax appeals (commercial real estate and business personal property)**
- Typical contingency fees run 25% to 40% of first-year savings. Commercial appeals often charge 25% to 33%, and some sources cite 25% to 50%. — [Paramount Property Tax Appeal](https://www.paramountpropertytaxappeal.com/blog/contingency-fee-property-tax-appeal); [Polter Law](https://epta.polterlaw.com/resources/hiring-property-tax-consultant); [LocalAttorneyFees](https://localattorneyfees.com/property-tax-appeal)
- A California vendor charges 25% to 35% of first-year savings for standard commercial appeals and 20% to 30% for large or complex ones **[vendor claim]**. — [Paramount CA ROI guide](https://www.paramountpropertytaxappeal.com/blog/how-much-can-you-save-property-tax-appeal-california)
- Another firm prices at 35% of first-year savings for commercial properties over $500k. Reserve Tax advertises 18% against a claimed "25% to 35% industry standard" **[vendor claims]**. — [GA Tax Appeals](https://gataxappeals.com/); [Reserve Tax](https://reservetax.com/)
- Contract terms to check: whether the fee covers all appeal levels, including court; whether it applies to savings beyond year one; and whether there are added filing or admin fees. — [NeedHelpPayingBills](https://www.needhelppayingbills.com/html/how_to_hire_property_tax_consu.html); [Polter Law](https://epta.polterlaw.com/resources/hiring-property-tax-consultant)
- **Licensing example (Texas).** Property tax consultants must register with TDLR. Requirements are a state exam, 40 classroom hours (8 hours of property tax law, 16 of appraisal, 8 of consulting practice, 8 of ethics), sponsorship by a Senior Property Tax Consultant, and 24 hours of continuing education at renewal. Active Texas attorneys are exempt. — [TDLR pre-license education list](https://www.tdlr.texas.gov/ptc/ptcprelicedulist.htm); [TDLR Senior PTC instructions](https://www.tdlr.texas.gov/ptc/forms/PTC002%20Senior%20Property%20Tax%20Consultant%20Registration%20Application.pdf); [TDLR CE notice](https://www.tdlr.texas.gov/news/2021/04/27/satisfying-continuing-education-requirements-for-property-tax-consultants/); [PropertyTaxes.law](https://www.propertytaxes.law/property-tax-attorney-vs-consultant/)

**Unemployment insurance (SUTA) charge protests and rate reviews**
- Experience-rated SUTA rates rise with benefit charges. Employers receive quarterly or annual statements of benefit charges with short protest windows. — [SC DEW: how to protest benefit charges](https://dew.sc.gov/index.php/employers/how-protest-benefit-charges); [Mass.gov](https://www.mass.gov/how-to/view-and-protest-benefit-charges); [CT DOL](https://portal.ct.gov/dol/knowledge-base/articles/unemployment-taxes/the-statement-of-benefit-charges-in-reemployct)
- Protest windows are about 30 to 40 days depending on the state. — [beancount SUTA guide](https://beancount.io/blog/2026/09/07/suta-rate-notice-experience-rating-voluntary-contribution-futa-credit-reduction-guide); [Experian Employer Services](https://www.experian.com/blogs/employer-services/benefit-charge-statements-overlooked-driver-of-unemployment-tax-rates/)
- Unemployment Services Corporation's ChargeShield product claims "55% to 88% of exposed liability avoided" and a "71%+ reduction in avoidable benefit charges" **[vendor claim]**. — [SHRM Vendor Directory: USC](https://vendordirectory.shrm.org/company/939086/products/250208/usc-chargeshield)
- Other strategies include voluntary contributions to buy down the rate (in states that allow it) and checking FUTA credit-reduction exposure. — [Thomas & Company](https://thomas-and-company.com/?p=8514); [beancount](https://beancount.io/blog/2026/09/07/suta-rate-notice-experience-rating-voluntary-contribution-futa-credit-reduction-guide)

**Unclaimed property (South Carolina example)**
- SC Palmetto Payback matches qualified unclaimed property to owners and mails checks automatically, with no claim filed. Not all property qualifies. — [SC Treasurer: Palmetto Payback](https://treasurer.sc.gov/what-we-do/for-citizens/unclaimed-property-program/palmetto-payback/); [SC Treasurer announcement](https://treasurer.sc.gov/about-us/newsroom/surprise-checks-coming-state-treasurer-curtis-loftis-announces-palmetto-payback-initiative/)
- SC returned more than $38M in FY2023-24. It received about $129.9M in new unclaimed property from business entities and reported a refund liability of $281.6M as of June 30, 2025 (Accountability Report). The Treasurer also announced a record of more than $52M returned; the year was unclear in the extract. — [SC House Oversight AAR 2025](https://www.scstatehouse.gov/CommitteeInfo/HouseLegislativeOversightCommittee/aar2025/E160.pdf); [SC Treasurer record release](https://treasurer.sc.gov/about-us/newsroom/treasurer-loftis-shatters-record-with-more-than-52-million-in-unclaimed-property-returned/)
- SC holds "almost $1 billion" in unclaimed property (press). — [AOL / The State](https://www.aol.com/sc-almost-1-billion-unclaimed-100000984.html)
- **Finder fee caps.** At least 14 states cap finder fees at 10% (RI Treasury testimony). Connecticut caps at 10%. Washington caps at 5% with a 24-month wait. North Carolina is listed at 20% (secondary table). Texas is listed at a 10% cap with Comptroller registration (secondary; verify). Searching and claiming through the state is free. — [RI Treasurer testimony 2024](https://www.rilegislature.gov/Special/comdoc/House%20Judiciary%202024/03-05-2024--H7569--The%20Honorable%20James%20A.%20Diossa,%20RI%20General%20Treasurer.pdf); [CT Big List finder info](https://ctbiglist.gov/app/finder-info#!); [Missing Mint fee-cap table](https://themissingmint.com/guides/unclaimed-money-finder-fee-cap-by-state)

### Inferences
- Reverse sales and use tax audits and utility predominant-use studies suit a solo practitioner with SALT knowledge. Inputs are AP detail, invoices, exemption certificates and utility meter data. The checklist can be standardized (taxable versus exempt categories, accrued use tax, exemptions on utilities and equipment). A CPA or attorney partner may be needed for representation before state revenue departments.
- Property tax appeals require local valuation expertise, filing deadlines that vary by jurisdiction, and registration in some states (Texas). They are better as a referral partnership unless you are targeting one state.
- Unclaimed property has low fee caps, and the state lets businesses claim for free. It works as a free value-add and lead magnet, not a fee business. A simple search across states plus a claim packet is easy to template.

### Gaps
- I found no independent average refund size for reverse sales tax audits.
- I found no 50-state sales tax refund statute table from a primary source. Verify each state's statute individually.
- SUTA consultant fee models (contingency versus subscription) and independent savings data were not found.
- Payroll tax overpayments (for example duplicate FICA, multi-state withholding errors) were not covered by any reliable benchmark source found.

---

## 3. Vendor spend categories: utility, telecom/SaaS, freight/parcel, merchant processing, bank fees and lease/CAM reconciliation

### Takeaway
These categories share one model: compare bills against tariffs or contracts, recover refunds for past errors, and renegotiate for future savings. Fees are usually a contingency share of refunds plus a share of future savings for 12 to 60 months (often 25% to 50%). Error-rate headlines ("80% of bills have errors") are mostly unverified vendor marketing. Parcel late-delivery refunds and SaaS license reclamation are the most automatable.

### Cited Findings
**Utility bill audits**
- Discovery Energy's fee is 15% to 50% of refunds, credits and verified savings, with nothing upfront **[vendor claim]**. A 2002 City of Overland Park consultant agreement set the fee at 35% of refunds. — [Discovery Energy pricing](https://deaudits.com/pricing/); [Discovery Energy audits](https://deaudits.com/utility-bill-audits/)
- Typical contingency shares run 35% to 50% of refunds, often plus a share of future savings for 12 to 36 months. One guide says contingency audits rarely pay off below about $50k of annual utility spend. — [Tactical Energy Group guide](https://tac-nrg.com/guides/utility-bill-audits-error-recovery)
- Recoveries have "most often equaled 3% to 15% of annual utility spend" **[vendor claim]**. Headlines such as "60% of utility bills contain errors" or "nearly 90% of organizations have errors" are unsourced. — [Inertia Resources](https://www.inertiaresourcesinc.com/blog/utility-bill-audit); [Diversegy](https://diversegy.com/what-we-do/audits/); [SmartSave](https://gosmartsave.com/utility-bill-audit-how-to-save-money-on-your-energy-costs/)
- Common findings are rate or tariff misclassification, demand charges, meter errors and sales tax charged on utilities that qualify for an exemption (see section 2). — [Wikipedia: utility bill audit](https://en.wikipedia.org/wiki/Utility_bill_audit); [SmartSave utility tax studies](https://gosmartsave.com/)

**Telecom and SaaS**
- Zylo's 2025 SaaS Management Index is reported as finding about 52.7% of purchased licenses unused (secondary reporting). Zylo's 2026 index is cited at 36% unused against recommended utilization. Flexera survey respondents estimate SaaS waste at about 20%. The figures differ by method and year. — [mi-3 (Zylo 2025)](https://www.mi-3.com.au/17-01-2025/licence-spill-multimillion-dollars-saas-wasteland-cmos-can-not-afford-ignore); [Virima](https://virima.com/blog/where-it-wasting-spend-unused-software-unmanaged-hardware); [Digital Chiefs](https://www.digital-chiefs.de/en/275-apps-one-third-invisible-how-saas-sprawl-is-devouring-it-budgets/)
- Telecom: 7% to 12% of enterprise telecom invoices contain errors (attributed to Gartner, secondhand). Claims that "80% to 85% of invoices have errors" are unverified. First structured audits find errors worth 8% to 15% of audited spend **[vendor claim]**. — [Pure IP audit playbook](https://www.pure-ip.com/blog/telecom-expense-audit-playbook-finding-billing-errors); [Socium IT](https://www.sociumit.com/resources/blog/carrier-billing-errors-2026); [Cortexa](https://cortexaio.com/blog/how-do-you-audit-telecom-and-network-spend-across-invoices-contracts-and-usage-data)

**Freight and parcel**
- UPS and FedEx guaranteed-service refunds must be claimed within 15 days. UPS counts from the scheduled delivery date. FedEx counts from the invoice date, or from the ship date for credit card or prepaid accounts. UPS Ground carries no money-back guarantee. FedEx 2Day guarantees were reported suspended from Dec 1, 2025, during MD-11 safety reviews (verify current status). — [ShipKeep](https://www.shipkeep.com/); [beancount FedEx/UPS guide](https://beancount.io/blog/2026/09/15/fedex-ups-invoice-audit-late-delivery-refunds-duplicate-charges-guide); [Ebb Logistics](https://ebblogistics.com/ups-fedex-invoice-audit-guide/)
- Late-delivery refunds are about 0.3% to 0.8% of parcel spend. Total recoverable errors are about 1.5% to 3%, and one vendor says 3% to 5% **[vendor claims; conflicting]**. Error types include dimensional weight, duplicate charges, residential and delivery-area surcharges, fuel surcharge, accessorials and contract non-compliance. — [D'Arrigo Consulting](https://www.darrigoconsulting.com/blog/parcel-audit-services-guide); [Freehand](https://www.freehand.ai/articles/parcel-audit); [Eller Audit](https://www.elleraudit.com/parcel-audit); [LateShipment](https://www.lateshipment.com/blog/parcel-audit-and-refund-recovery/)
- Off-the-shelf automated tools already exist, for example an Apify "Refund Hunter" actor for GSR (guaranteed service refund) claims. — [Apify](https://apify.com/the100/refund-hunter)
- LTL: incorrect freight bills appear on about 5% to 6% of invoices (Redwood). LTL invoices have the highest error rate, 5% to 8% (AFS). Pre-audit error rates are cited at 8% to 12% of LTL spend **[vendor claims]**. — [Redwood Logistics](https://www.redwoodlogistics.com/insights/handling-ltl-freight-audits-like-a-pro); [AFS Logistics](https://afs.net/service/ltl-freight-audit/); [Eller LTL](https://www.elleraudit.com/ltl-freight-audit)

**Merchant card processing fee audits**
- Independent audit firms commonly charge 25% to 50% of savings for 12 to 60 months. Some take 50%, and some apply the percentage to refunds and credits too. Critics say long-tail percentages can exceed the value delivered. — [weAudit cost guide](https://www.weaudit.com/credit-card-processing-audit-cost/); [weAudit consultant](https://www.weaudit.com/credit-card-processing-consultant/); [PaymentPop critique](https://paymentpop.com/payments-guidance/merchant-account-cost-consultants-are-a-ripoff/); [Swipesum](https://www.swipesum.com/insights/payment-processing-consultants)

**Bank fees (account analysis)**
- Audits reconcile monthly account analysis statements against negotiated pricing. Common findings are stale per-item prices, unused services still billed (for example positive pay on accounts that no longer issue checks) and a below-market earnings credit rate (ECR). Worked example: $500k in balances with an ECR 150 bps below market equals $7,500 a year. Guidance is to collect 12 months of statements. — [Kognitos](https://www.kognitos.com/blog/bank-fee-analysis/); [hiaime bank fee audit guide](https://hiaime.com/blog/bank-fee-audit-guide/); [Invoice Data Extraction](https://invoicedataextraction.com/blog/account-analysis-statement); [UtilAuditors](https://utilauditors.com/financial-services/bank-fees/)

**Commercial lease and CAM reconciliation audits**
- Contingency fees are quoted at 20% to 30%, 25% to 33% or 30% to 50% of recovered overcharges (conflicting). Worked example: a $50k recovery at 33% leaves the tenant $33.5k. — [CAM Audit.io](https://www.camaudit.io/resources/cam-audits/cost-effective-cam-audit); [Risk Compliance Bureau](https://riskcompliancebureau.com/services/cam-overcharge-recovery); [LeaseParse](https://leaseparse.com/blog/cam-reconciliation-guide)
- An "11.4% average overcharge" figure is attributed to a sample of 212 NYC office lease audits in 2025 (Stratafolio, unverified). "40% of reconciliations have material errors" has no named study. Recoveries are quoted at 3% to 5% of occupancy costs, and up to 15% to 20% of CAM where errors are significant. — [LeaseLens](https://leaselens.org/blog/how-to-audit-cam-charges); [CommercialLeaseCost](https://commercialleasecost.com/cam-reconciliation-commercial-lease/)
- Typical errors are a wrong pro-rata denominator (occupied versus total area), management or admin fees above the lease cap (flag above 15% of CAM), capital costs billed as CAM, and misapplied gross-ups. Lease audit windows are often 60 to 90 days or 12 months after reconciliation. State statutes of limitations (2 to 6 years) may extend recovery. — [LeaseLens](https://leaselens.org/blog/how-to-audit-cam-charges); [LBAT Law (CA)](https://lbatlaw.com/california-commercial-lease-cam-audit-overcharge/); [Wikipedia: lease audit](https://en.wikipedia.org/wiki/Lease_audit)

### Inferences
- Several categories suit a solo or small firm. Telecom, utility, merchant processing, bank fee and parcel audits need only bills, contracts and tariffs, and checklists repeat across clients. Merchant processing and parcel work can be largely automated by parsing statements and tracking data. Effective-rate calculation for processing statements is a simple, sellable tool.
- CAM audits depend on short lease audit windows (often 60 to 90 days). A tool that tracks deadlines and abstracts leases could be a key differentiator.
- Reputation risk: long-tail 50% fees for 36 to 60 months draw criticism. A transparent model (for example a lower percentage, refunds only, or a capped term) could set a firm apart.

### Gaps
- I found no independent (non-vendor) error-rate data for utilities, telecom, CAM or parcel.
- The primary Zylo and Flexera reports were not fetched, so figures come from secondary reporting.
- Current UPS and FedEx tariff and guarantee terms should be checked in the official service guides.

---

## 4. Class action and antitrust settlements businesses can claim: Visa/Mastercard interchange (status as of Nov 2026) and others

### Takeaway
The $5.54B Visa/Mastercard damages-class fund (Rule 23(b)(3)) closed to new claims on Feb 4, 2025. It is now in distribution: a second partial distribution of about $182M to $213M was approved June 2026 and paid around Sept 2026. The separate 2025-26 equitable relief settlement (Rule 23(b)(2), about $38B in value) pays merchants **no cash** and has **no claim form**. It cuts interchange by 10 bps for 5 years and caps standard consumer card rates at 1.25% for 8 years. Final approval was argued Nov 16, 2026 and the decision was reserved. The Discover misclassification settlement (up to $1.225B) closed to claims May 18, 2026. Business-facing claim work now centers on monitoring new settlements and helping existing claimants, not filing old claims.

### Cited Findings
- **Damages class ($5.54B fund, transactions 2004 to Jan 25, 2019).** The claim deadline was Feb 4, 2025. Late filers have no path back in, per secondary sources. The official site is PaymentCardSettlement.com, and the Merchant Portal shows payment status. — [ClassActionExperts](https://classactionexperts.us/visa-mastercard-class-action.html); [Payment Card Settlement FAQ](https://www.paymentcardsettlement.com/en/Home/FAQ); [ScanMyPhotos blog](https://www.scanmyphotos.com/blog/2026/02/payment-card-interchange-fee-settlement.html)
- **Second distribution.** A May 26, 2026 motion estimated more than $125M for about 75,000 merchants whose name issues were resolved, plus more than $56M for about 8,400 merchants whose data review was complete. The court approved it around June 15, 2026, with payments slated for Sept 2026. An Oct 9, 2026 quarterly report lists 90,441 claims totaling about $212.8M for this round. Earlier claimants are owed the balance later. — [Settlement Insight payout date](https://settlementinsight.com/visa-mastercard-settlement-payout-date); [Verisave](https://verisave.com/blog/second-distribution-interchange-settlement-funds-september); [TortsAndActions](https://tortsandactions.com/visa-mastercard-settlement-payments-how-merchants-check-the-second-distribution/)
- **Equitable relief settlement.** Proposed Nov 2025 and revised from the deal rejected in March 2024. Terms: a 10 bp cut in average credit interchange for 5 years; a 1.25% cap on standard consumer cards for 8 years; the right to decline some higher-cost premium or commercial cards; and expanded surcharging. Judge Brian Cogan granted preliminary approval June 9, 2026. Objections deadline was Sept 14, 2026, and the final approval hearing was Nov 16, 2026. — [ABA Antitrust summary](https://www.americanbar.org/groups/antitrust_law/resources/newsletters/in-re-payment-card-interchange-fee-merchant-discount-antitrust-litigation/); [Interchange B2 settlement site](https://www.interchangeequitablereliefsettlement.com/en); [Payments Dive](https://www.paymentsdive.com/news/how-the-visa-mastercard-card-fee-case-may-end/817852/); [NC Lawyers Weekly](https://nclawyersweekly.com/2026/06/10/visa-mastercard-38-billion-swipe-fee-settlement-wins-us-judges-approval/)
- **Nov 16, 2026 hearing.** Cogan reserved decision. About 1,000 objectors, including Walmart, NRF, RILA and NACS, argued the cut is too small: rates rose about 9 bps from 2024 to 2025, and there is no structural reform. NACS has said it will appeal to the Second Circuit if the deal is approved. — [Spokesman-Review / AP](https://www.spokesman.com/stories/2026/nov/16/visa-mastercard-urge-approval-of-38-billion-swipe-/); [Quartz](https://qz.com/visa-mastercard-final-approval-swipe-fee-settlement-111726); [Kohen Avocats](https://kohenavocats.com/en/visa-mastercard-settlement-who-can-still-claim-money-reserved-swipe-fee-ruling); [Merchant Cost Consulting June 2026](https://merchantcostconsulting.com/lower-credit-card-processing-fees/visa-mastercard-settlement-update-june-2026/)
- **Discover settlement.** Discover allegedly misclassified consumer cards as commercial cards from 2007 to 2023, inflating merchant fees. The settlement is $540M to $1.225B plus interest. The class is end merchants, acquirers and payment intermediaries. Exclusion and objection deadline was Mar 25, 2026, the claim deadline was **May 18, 2026 (passed)**, and the final hearing was May 20, 2026. Allocation notices are expected in late 2026. Some third-party pages still advertise it as open. — [Discover Merchant Settlement (official)](https://discovermerchantsettlement.com); [ACA International](https://www.acainternational.org/news/new-deadline-for-1-2b-discover-card-settlement/); [Top Class Actions](https://topclassactions.com/lawsuit-settlements/open-lawsuit-settlements/1-2b-discover-credit-card-merchant-interchange-fee-class-action-settlement/); [Bradyware](https://bradyware.com/new-recovery-opportunity-1-22-billion-discover-class-action-settlement/)
- **Other antitrust settlements.** In the beef case, a direct-purchaser claim for companies that bought boxed beef directly from packers is reportedly due **Nov 30, 2026** (aggregator; verify with the administrator). The pork consumer indirect-purchaser claim deadline was Oct 29, 2026 (passed; consumer class). Chicken claim rounds vary. — [Settlement Insight beef](https://settlementinsight.com/beef-lawsuit); [Overcharged for Pork (official)](https://www.overchargedforpork.com/Home/Home); [Tyson 10-Q FY2026](https://www.sec.gov/Archives/edgar/data/0000100493/000010049326000058/tsn-20260627.htm)
- Claims-filing firms took percentages of settlement payouts. Third-party claim solicitations drew warnings, and the official administrator processes claims for free (general caution in the sources). — [Settlement Insight](https://settlementinsight.com/visa-mastercard-settlement); [TortsAndActions](https://tortsandactions.com/visa-mastercard-settlement-payments-how-merchants-check-the-second-distribution/)

### Inferences
- Settlement recovery is low-skill and highly templatable: track settlements, match them to a client's purchase or transaction history, and file. But it is episodic, and administrators file for free. It fits best as a monitoring add-on bundled with merchant processing audits, not as a standalone business.
- If the equitable relief deal gets final approval, merchants get surcharging and card-acceptance options but no cash. Advisory work moves to "how to use the new surcharging and decline rights," which fits merchant processing audit consultants.

### Gaps
- No final ruling on the equitable relief settlement had been reported as of the research date. Check the E.D.N.Y. docket (MDL 1720).
- The court-approved outcome of the Discover final hearing and its per-claim payout values were not confirmed.
- I did not find an official, current list of open business-claimable antitrust settlements.

---

## 5. Insurance: workers' comp premium audits, experience mod (EMR) reviews, class code misclassification, commercial claim underpayment

### Takeaway
Workers' comp recovery firms say most experience mod worksheets and premium audits contain errors, such as wrong class codes, inflated reserves and payroll misallocation. This comes from vendor marketing with no independent error rate. Corrections can often be applied retroactively. Commercial property claim underpayment work requires a public adjuster license in most states, with fee caps typically 10% to 20%.

### Cited Findings
- Common premium audit and EMR errors: class code misclassification (employee duties versus assigned code), payroll misallocation, missing overtime premium exclusion, incorrect unit stat data, and open claims with inflated reserves that raise the mod. — [Comp Recover: audit errors](https://comprecover.com/workers-comp-audit-errors/); [Comp Recover: mod wrong](https://comprecover.com/experience-mod-wrong/); [ModAdvisor](https://www.modadvisor.com/experience-mod-audit); [COMPEO](https://compeo.io/2026/05/25/workers-compensation-codes-explained-how-do-they-work/)
- Recovery firms "consistently find discrepancies in a majority of the mod worksheets they review" **[vendor claim; no independent rate found]**. Class code corrections can typically be applied retroactively for refunds. A mod can be corrected for the current year and "up to two prior years in most states" (vendor; rules vary by state). Fixes go through corrected unit stat filings by the carrier, with disputes to NCCI or the state rating bureau. — [Comp Recover refund](https://comprecover.com/workers-comp-refund-overpaid-premiums/); [Pro Insurance Group](https://www.proinsgrp.com/business/workers-comp-premium-audit); [WCC](https://www.workcompconsultant.com/); [Conquer Comp Costs FAQ](https://conquercompcosts.com/faq-2/)
- **Public adjuster licensing and fee caps.** The NAIC model act requires licensing, and draft revisions proposed a 10% catastrophe cap and a 15% non-catastrophe cap. Iowa caps at 15% for non-catastrophe claims. New York caps at 12.5%, with up to 20% on supplemental claims. Florida has a 20% cap. Pennsylvania's late-2026 law caps fees at 10% for catastrophe claims and 20% for others (previously no cap). Illinois requires public adjusters to be licensed with its Department of Insurance. — [NAIC Model Law 228](https://content.naic.org/sites/default/files/model-law-228.pdf); [NAIC PAWG materials](https://content.naic.org/sites/default/files/call_materials/PAWG%20Materials%204.29.24.pdf); [Iowa Code 522C.10](https://www.legis.iowa.gov/docs/code/2026/522C.10.pdf); [NY 11 NYCRR 25.7](https://regulations.justia.com/states/new-york/title-11/chapter-ii/part-25/section-25-7); [Insurance Business (PA)](https://www.insurancebusinessmag.com/us/news/risk-compliance-legal/pennsylvania-bill-caps-public-adjuster-fees-doubles-bonds-595463.aspx); [Illinois DOI](https://idoi.illinois.gov/consumers/consumerinsurance/commercial/commercial-property-public-adjusters.html)
- Industry commenters argued that 92% of property claims are $25k or less and that a 15% cap would make small claims uneconomic for public adjusters. — [NAIC PAWG materials](https://content.naic.org/sites/default/files/call_materials/PAWG%20Materials%204.29.24.pdf)

### Inferences
- Workers' comp mod and class code reviews suit a solo consultant with NCCI and state bureau rule knowledge. They are document-driven (mod worksheet, loss runs, payroll by code, audit reports) and fit a checklist and data-tool approach. Check state rules on whether advising or negotiating on premiums requires an insurance producer or consultant license.
- Commercial claim underpayment negotiation is a licensed activity (public adjuster) in most states. A non-licensed consultant should refer this work or partner with a licensed adjuster.

### Gaps
- I found no independent (NCCI or state bureau) statistic on how often mods or premium audits are wrong.
- Fee models for workers' comp recovery firms (contingency percentage) were not found in reliable form.
- State-by-state rules on whether workers' comp premium consulting requires a license were not compiled.

---

## 6. Healthcare practices: denial recovery, payer underpayments, revenue cycle leakage

### Takeaway
Denials are high and rising. Experian Health's 2025 survey found 41% of providers report denial rates of 10% or more, up from 38%. Vendors widely cite that 50% to 65% of denials are never reworked, attributing it to MGMA or HFMA (not verified at the primary source). Underpayment recovery is usually contingency-based. One case study found underpayments equal to 4.1% of net revenue. AI is already used heavily in this category.

### Cited Findings
- **Experian Health State of Claims 2025** (250 respondents): 41% report denial rates of 10% or more (38% in 2024); 50% cite missing or inaccurate claim data as the top cause; 54% say claim errors are increasing; 82% say reducing denials is a priority **[independent survey by a vendor; primary]**. The 2026 edition reportedly shows about 40% (not verified). — [Experian press release 2025](https://www.experianplc.com/newsroom/press-releases/2025/experian-health-s-3rd-annual-state-of-claims-survey-finds-denial); [Experian blog](https://experian.com/blogs/healthcare/state-of-claims-2025); [AJMC](https://www.ajmc.com/view/ai-seen-as-key-to-reducing-health-care-claim-denials-survey-finds); [State of Claims 2026 PDF](https://www.experian.com/content/dam/noindex/na/us/healthcare/state-of-claims-2026.pdf)
- Denial rate was 11.8% industry-wide in 2024, attributed variously to MGMA or to Kodiak/HFMA (secondary). The share of denials never reworked is cited at 35% to 65%. Rework cost per claim is cited at about $25 (MGMA) to $118 or $181 (HFMA range) **[secondary vendor citations; conflicting; primary not verified]**. — [CureAR](https://curear.com/blogs/claims-management/true-cost-of-denied-claim/); [iSolve RCM](https://isolvercm.com/how-much-do-claim-denials-cost-medical-practice/); [RecoupOps benchmarks](https://recoupops.com/resources/denial-benchmarks); [DataRovers](https://datarovers.com/denial-management-complete-guide-2026-blog/)
- **Underpayments.** A multi-specialty group case study found underpayments equal to 4.1% of net revenue **[vendor case study]**. A hospital-focused vendor claims recoveries of 10% to 20% of gross payer receipts **[vendor claim; not comparable]**. Vendors are mostly paid on contingency, and one advertises a flat 10% (out-of-network). — [MD Clarity underpayment recovery](https://www.mdclarity.com/underpayment-recovery-services); [AS PRCM case studies](https://asprcmsolutions.com/case-studies/physician-group-underpayment-recovery/); [CollectionPro release](https://www.24-7pressrelease.com/press-release/523883/collectionpro-stands-out-in-out-of-network-recovery-with-legal-expertise-and-a-no-risk-model); [HelpSquad](https://helpsquad.com/blog/beyond-denials-how-outsourced-payer-underpayment-recovery-finds-revenue-your-denial-reports-miss/)
- HFMA chapter materials from 2026 cover recovery of "revenue already earned" and recovery trends, showing the topic is active in HFMA programming. — [HFMA July 2026 Aspirion deck](https://www.hfma.org/wp-content/uploads/2026/07/therevenuealreadyearned-july2026-aspirion-centralpa.pdf); [HFMA 2026 recovery trends](https://www.hfma.org/wp-content/uploads/2026/08/2026recoverytrendsandbestpractices-2026masi-region8.pdf)
- Method: load payer contract fee schedules, compare expected to paid per CPT and payer line by line (payment variance analysis), then appeal or recover. — [AAPC: audit your carriers](https://aapc.com/codes/scc_articles/article_pdf/36/turn-the-tables-on-third-party-payers-audit-your-carriers-to-detect-lost-reimbursement); [MD Clarity payment variance](https://www.mdclarity.com/blog/payment-variance-healthcare)

### Inferences
- Underpayment analysis for small practices (contract fee schedule versus 835 remittance data) is very templatable and a strong fit for AI-assisted tools. Barriers are HIPAA (a Business Associate Agreement and security controls are required) and dependence on clean 835 and 837 data exports.
- Denial rework is crowded (RCM outsourcers, billing companies) and labor-intensive. Underpayment audits and lookbacks on contingency are a cleaner niche for a small firm.

### Gaps
- I could not access MGMA or HFMA primary benchmark reports. The 11.8% denial rate, the 50% to 65% never-reworked share and the rework cost should be verified before publication.
- There is no reliable industry benchmark for underpayments as a percent of practice revenue (the "2% to 3%" figure is unsourced).
- Typical contingency percentages for physician-practice underpayment recovery were not found.

---

## 7. E-commerce: Amazon FBA reimbursement audits and marketplace fee errors

### Takeaway
Managed FBA reimbursement services charge about 25% of recovered funds (Carbon6/Seller Investigators, Getida, Refunds Manager). Amazon's 2024-2025 changes reduced the opportunity. Lost or damaged claim windows were shortened from 18 months to 60 days (Oct 2024), more losses are reimbursed automatically (from Nov 2024), and losses before a customer order are valued at manufacturing cost (Mar 2025). The category is software-heavy and crowded.

### Cited Findings
- Seller Investigators (Carbon6) offers a free audit in 48 hours and charges a 25% commission when money is recovered. Seller Investigators joined Carbon6 in 2022. The rate may be negotiable for large accounts. — [Carbon6 Seller Investigators](https://www.carbon6.io/seller-investigators); [RevenueGeeks](https://revenuegeeks.com/software/seller-investigators); [Jarvio comparison](https://jarvio.io/alternatives/seller-investigators)
- Getida reportedly charges 25%, with the first $400 waived for new accounts. One source says "starting at 25%" (third-party; verify). Major managed services charge a flat 25% with no upfront fee. — [RevenueGeeks Getida](https://revenuegeeks.com/software/getida); [Amplisell](https://amplisell.com/blog-posts/best-amazon-reimbursement-services-for-fba-brands)
- Policy changes: the fulfillment-center lost or damaged claim window went from 18 months to 60 days (effective Oct 23, 2024). Some windows run up to 135 days for removal orders and 60 to 120 days for customer returns. Amazon began proactively reimbursing many lost or damaged warehouse events from Nov 1, 2024. Valuation shifted to manufacturing cost for losses before a customer order (Mar 10 or Mar 31, 2025; sources conflict). There was a further update around Oct 15, 2025. — [eComEngine](https://www.ecomengine.com/blog/fba-reimbursement-policy); [Clawback](https://clawbackfba.com/blog/amazon-reimbursement-policy-change-2025); [Refunzo](https://www.refunzo.com/blog/amazon-reimbursement-policy-changes-2025/); [DAM Law Firm 2026](https://damlawfirm.com/blog/amazon-fba-inventory-reimbursement-2026/)

### Inferences
- FBA reimbursement is already dominated by software-plus-service firms at 25%. Shorter windows require continuous automated monitoring rather than periodic audits. That is a poor fit for a solo consultant unless they resell or partner with these firms or specialize in fee-overcharge disputes (dimensions or weight, FBA fee tier misassignment).

### Gaps
- There is no independent data on average reimbursement recovered as a percent of FBA revenue.
- Marketplace fee errors on Walmart, Shopify payments and others were not researched in depth.

---

## 8. Named benchmark statistics for leakage rates (APQC, IOFM, Ardent Partners and others)

### Takeaway
The best-cited association benchmark is APQC's measure of the share of disbursements (by count) that are duplicate or erroneous. The median is 1.5% across 1,686 organizations. Reported top and bottom performers are about 0.8% and 2%. IOFM's "up to 1.5% of outgoing cash" figure is only available secondhand. Leakage benchmarks for other categories are mostly vendor-generated.

### Cited Findings
- **APQC** (Open Standards Benchmarking): percentage of total annual disbursements processed that are duplicate or erroneous. Median 1.5% across n = 1,686 **[association]**. Note this measures the count of transactions, not dollars recovered. — [APQC measure page](https://www.apqc.org/resources/benchmarking/open-standards-benchmarking/measures/percentage-total-annual-number); [APQC resource](https://www.apqc.org/resource-library/resource-listing/percentage-duplicate-disbursements-processed)
- CFO.com's APQC Metric of the Month: top performers about 0.8% of annual disbursements, bottom performers 2% (older; sample may differ from the measure page). — [CFO.com Metric of the Month](https://www.cfo.com/news/metric-of-the-month-detect-and-prevent-duplicate-or-erroneous-payments/)
- **IOFM:** "companies may lose up to 1.5% of outgoing cash flow to duplicate payments" (via Corpay; IOFM original not accessible). IOFM also publishes duplicate-payment prevention guidance. — [Corpay](https://www.corpay.com/resources/blog/duplicate-payment-detection); [IOFM duplicate payments article](https://www.iofm.com/ap/process-improvement/payment/duplicate-payment-prevent)
- **Ardent Partners** (via Tradeshift, cited in PRGX): almost $10 and more than 10 days to process an invoice; 53% of AP teams prioritized reporting and analytics in 2024. — [PRGX Guide](https://www.prgx.com/guides/ap-recovery-audit-services-guide/)
- **AFP:** 79% of organizations faced payment fraud attacks or attempts in 2024 (via PRGX). — [PRGX Guide](https://www.prgx.com/guides/ap-recovery-audit-services-guide/)
- **WorldCC/Deloitte:** 8.6% average contract value leakage (section 1). **Zylo:** about 36% to 53% of SaaS licenses unused, by year and method (section 3). **Experian Health:** 41% of providers see denials of 10% or more (section 6). **Gartner (secondhand):** 7% to 12% of telecom invoices contain errors (section 3).

### Inferences
- When writing benchmark copy, separate three things: (a) error incidence (count of transactions with errors), (b) leakage (dollar value of errors), and (c) recoverable dollars after statutes, contracts and vendor pushback. Vendors often blur them. APQC's 1.5% is incidence. PRGX's 0.1% to 0.3% is recovered dollars.

### Gaps
- APQC's full quartile data is behind a member login. IOFM's primary duplicate-payment statistics are paywalled.
- I found no association benchmark for utility, telecom, freight or CAM error rates.

---

## 9. Main competitor firms and franchises and their fee models

### Takeaway
The market splits into four groups: (a) enterprise recovery auditors (PRGX, apexanalytix) on 10% to 40% contingency; (b) franchise and network cost-reduction firms (Expense Reduction Analysts, Schooley Mitchell) splitting savings 50/50 for 12 to 60 months; (c) category specialists (SALT reverse-audit boutiques, property tax firms, utility, telecom, parcel and merchant auditors) at 15% to 50%; and (d) SaaS-plus-service players (Carbon6 and Getida at 25%; AI-native AP tools on subscription).

### Cited Findings
- **PRGX:** the largest AP recovery auditor. It claims to recover more than $1B a year for clients and to serve about one-third of the Fortune 500 **[vendor claims]**, mostly on contingency (10-K). — [PRGX Recovery Audit](https://www.prgx.com/solutions/recovery-audit/); [PRGX 10-K FY2014](https://www.sec.gov/Archives/edgar/data/0001007330/000100733015000002/a201410kprgx.htm)
- **apexanalytix:** combines a contingency recovery audit with FirstStrike prevention software. A customer story reports an AI-enabled audit that identified and corrected $50M in duplicates **[vendor claim]**. — [apexanalytix audit recovery](https://www.apexanalytix.com/solutions/audit-recovery/)
- **Expense Reduction Analysts (ERA):** works on contingency only. It "shares savings 50/50 for a finite period (from 12 to 60 months, depending on the level of service)." An older deck describes a monthly fee over 24 months. An affiliate site claims average savings of 28% across more than 20,000 North American clients **[vendor/affiliate claim]**. — [Cost Analysts / ERA FAQ](https://www.costanalysts.com/faqs/); [ERA SlideShare deck](https://www.slideshare.net/slideshow/working-together-frequently-asked-era-questions/16571475); [jelderi ERA page](https://jelderi.com/save.html)
- **Schooley Mitchell:** franchise model. "Fees are self-funded from the savings generated. If savings aren't found, our clients don't pay." Franchisees charge a percentage of savings. The franchise fee and royalty were not found (they would be in the FDD). — [Schooley Mitchell What We Do](https://www.schooleymitchell.com/what-we-do/); [Schooley Mitchell franchise](https://schooleymitchellfranchise.com/testimonials/)
- **Profit Recovery Partners:** profiled by Thomson Reuters as "disrupting the way expense reduction is done." — [Thomson Reuters PDF](https://www.thomsonreuters.com/en-us/posts/wp-content/uploads/sites/20/2023/11/Disrupting-the-Way-Expense-Reduction-is-Done-Profit-Recovery-Partners.pdf)
- **Corcentric** offers cost reduction advisory within a source-to-pay platform. — [Corcentric](https://www.corcentric.com/source-to-pay/strategic-advisory-services/cost-reduction/)
- **Category specialists and fees (from sections 2 and 3):**

| Category | Typical fee |
|---|---|
| SALT reverse audits | 25% to 40% |
| Property tax | 25% to 40% of year-one savings (Reserve Tax 18%) |
| Utility | 15% to 50% (Discovery Energy) |
| Merchant processing | 25% to 50% for 12 to 60 months (weAudit, Merchant Cost Consulting) |
| CAM | 20% to 50% |
| FBA | 25% (Carbon6, Getida) |
| Public adjusters | Capped at 10% to 20% by state |

  — sources as cited in sections 2 to 7.
- **Gartner** maintains a Peer Insights market for "Accounts Payable (AP) Recovery Audit Services." — [Gartner](https://www.gartner.com/reviews/market/accounts-payable-ap-recovery-audit-services)

### Inferences
- A solo firm can compete on transparency (refunds-only or capped-term fees), speed (AI-assisted first findings in days rather than PRGX's 60 to 90 days) and focus on the SMB and mid-market below PRGX's enterprise floor.
- The ERA and Schooley Mitchell franchise models show the "bundle of categories under one contingency agreement" approach works. A proprietary multi-category checklist plus data tools is the same model without franchise royalties.

### Gaps
- Franchise fees and royalty rates for Schooley Mitchell and ERA (in their FDDs) were not retrieved.
- Recent revenue and scale data for PRGX (private since its 2021 acquisition by Ardian) was not retrieved.

---

## 10. Which categories best suit a solo or small consulting firm, and which require licenses or heavy data infrastructure

### Takeaway
The best fits for a solo or small firm are bill-against-contract audits: telecom, utility, merchant processing, bank fees, parcel and LTL, SaaS licenses and CAM. Reverse sales and use tax audits fit if the consultant has SALT expertise or a CPA partner. Workers' comp mod and class code reviews fit if the consultant has NCCI knowledge. Settlement and unclaimed-property monitoring works as a value-add. Licensing barriers apply to property tax in some states (Texas TDLR), insurance claim negotiation (public adjuster license), healthcare (HIPAA BAA) and possibly tax representation (CPA or attorney, Enrolled Agent for federal). Enterprise AP recovery needs large data volumes and clients with $50M+ in spend.

### Cited Findings
- Texas requires property tax consultant registration: exam, 40 hours of education, a senior consultant sponsor and 24 hours of CE. — [TDLR](https://www.tdlr.texas.gov/ptc/ptcprelicedulist.htm)
- Public adjusters must be licensed under the NAIC model and in most states, including Illinois, with fee caps of 10% to 20%. — [NAIC Model 228](https://content.naic.org/sites/default/files/model-law-228.pdf); [Illinois DOI](https://idoi.illinois.gov/consumers/consumerinsurance/commercial/commercial-property-public-adjusters.html)
- Unclaimed property finder fees are capped at about 10% in at least 15 states, some require finder registration, and owners can claim for free. — [RI Treasurer testimony](https://www.rilegislature.gov/Special/comdoc/House%20Judiciary%202024/03-05-2024--H7569--The%20Honorable%20James%20A.%20Diossa,%20RI%20General%20Treasurer.pdf); [CT Big List](https://ctbiglist.gov/app/finder-info#!)
- Utility contingency audits rarely pay off below about $50k of annual utility spend **[vendor opinion]**. — [Tactical Energy Group](https://tac-nrg.com/guides/utility-bill-audits-error-recovery)
- AP recovery yields about 0.1% of spend, so the economics depend on scale. — [PRGX Guide](https://www.prgx.com/guides/ap-recovery-audit-services-guide/)
- The parcel GSR claim window is 15 days, which requires automated, continuous monitoring rather than a one-off audit. — [ShipKeep](https://www.shipkeep.com/)
- Amazon's 60-day window similarly needs software-driven monitoring. — [eComEngine](https://www.ecomengine.com/blog/fba-reimbursement-policy)

### Inferences
Fit matrix (inference from the findings above):

| Category | Solo fit | Barrier | Templatability |
|---|---|---|---|
| Telecom, internet, SaaS | High | Low | High (invoice-to-contract rules, license utilization exports) |
| Utility bills and utility sales tax | High | Low to medium (tariff knowledge; state exemption rules) | High |
| Merchant processing | High | Low | Very high (effective-rate calculator, statement parser) |
| Bank fees | High | Low | High |
| Parcel and LTL | Medium | Software needed for 15-day GSR windows | Very high |
| CAM and lease | Medium-high | Lease expertise; short audit windows | Medium-high |
| Sales and use tax reverse audits | Medium | SALT expertise; CPA or attorney for representation | High |
| Workers' comp EMR and class codes | Medium | NCCI expertise; check licensing | High |
| SUTA charges | Medium | Low | High, but recurring small dollars |
| Property tax | Low-medium | Registration in some states; valuation skill | Medium |
| Healthcare underpayments | Medium | HIPAA BAA; data access | High |
| AP recovery (enterprise) | Low | Client scale; competition from PRGX and apex | High |
| FBA reimbursement | Low | Crowded SaaS at 25% | Very high |
| Commercial insurance claims | Low unless licensed | Public adjuster license | Low-medium |
| Settlements and unclaimed property | Add-on | Free state claiming; fee caps | Very high |

### Gaps
- State-by-state licensing rules for utility, telecom or merchant auditors appear unlikely to exist, but this was not exhaustively verified.
- Whether reverse sales tax audit representation requires a CPA or attorney varies by state and was not compiled.

---

## 11. Where AI tools are already being used to automate these audits

### Takeaway
AI is now used across AP recovery and prevention (PRGX, apexanalytix, AppZen, Xelix, Tellius). The trend is from post-payment recovery to pre-payment detection, with "agentic" supplier statement collection and claim preparation. Parcel refund bots, FBA reimbursement software, SaaS management platforms and healthcare denial and underpayment AI are also mature. Most capability claims are vendor marketing, with no independent evaluations found.

### Cited Findings
- PRGX describes AI pattern recognition for duplicates, predictive scoring of overpayment risk and continuous monitoring. It says AI "requires continual training by experts," with human auditors handling edge cases. In its agentic workflow, AI agents request supplier statements by email, triage replies, prepare claims and follow up **[vendor claims]**. — [PRGX Guide](https://www.prgx.com/guides/ap-recovery-audit-services-guide/); [PRGX: Expertise powered by AI](https://www.prgx.com/expertise-powered-by-ai/); [PRGX: Predict, prevent, profit](https://www.prgx.com/blog/predict-prevent-profit-the-future-of-recovery-audits-with-ai-and-ml/); [PRGX: data and AI](https://www.prgx.com/blog/data-and-the-transformation-of-recovery-audits/)
- apexanalytix claims an AI-enabled recovery audit found $50M in duplicates and markets FirstStrike for pre-payment prevention. — [apexanalytix](https://www.apexanalytix.com/solutions/audit-recovery/)
- AppZen markets AI agents that audit 100% of expense reports in real time, including duplicates across periods, with auto-reject and routing actions. It also offers "Autonomous AP." — [AppZen guide](https://www.appzen.com/resources/ai-expense-audit-tool-guide); [AppZen Autonomous AP](https://appzen.com/use-cases/discover-dont-recover)
- Xelix markets agentic AI that catches errors before the next pay run, as an alternative to recovery audits. — [Xelix](https://xelix.com/solutions/ap-recovery-audit-software-solution/)
- Tellius checks transactions against contracts before payment. Its 2026 comparison covers 16 AP recovery and spend recovery tools. — [Tellius 2026 comparison](https://www.tellius.com/resources/blog/best-ap-recovery-audit-p2p-audit-software-2026); [Tellius AI procurement](https://www.tellius.com/resources/blog/best-ai-procurement-software-in-2026-spend-intelligence-value-recovery-compared)
- CPA Practice Advisor (Mar 2026): "In the Age of AI, Recovery Audits Become 'Secret Weapon' for Tech-Savvy CFOs." — [CPA Practice Advisor](https://www.cpapracticeadvisor.com/2026/03/30/in-the-age-of-ai-recovery-audits-become-secret-weapon-for-tech-savvy-cfos/180248/)
- Other categories:
  - Parcel: an Apify GSR refund actor; Freehand (an AI parcel audit firm).
  - LTL: Lighthouz AI (dispute automation).
  - Bank fees: Botminds, Kognitos and FeeLens.
  - CAM: CAMAudit.io and LeaseParse.
  - Healthcare: AJMC and Experian report providers see AI as key to reducing denials.
  - Sources: [Apify](https://apify.com/the100/refund-hunter); [Freehand](https://www.freehand.ai/articles/parcel-audit); [Lighthouz](https://lighthouz.ai/shipment-types/ltl); [Botminds](https://www.botminds.ai/solutions/account-analysis-fee-leakage-review/bank-fee-analysis-software); [Kognitos](https://www.kognitos.com/blog/bank-fee-analysis/); [FeeLens](https://www.feelens.us/); [CAMAudit.io partners](https://www.camaudit.io/partners/resources/lease-administration/facilities-management-cam-audit); [LeaseParse](https://leaseparse.com/blog/cam-reconciliation-guide); [AJMC](https://www.ajmc.com/view/ai-seen-as-key-to-reducing-health-care-claim-denials-survey-finds)
- AI contract-lifecycle tools (Sirion, Ironclad) market obligation tracking to reduce contract value leakage. — [Sirion](https://www.sirion.ai/library/contract-obligations/revenue-leakage/); [Ironclad](https://ironcladapp.com/resources/articles/contract-value-leakage-1-healthcare-manufacturing-tech)

### Inferences
- Large-enterprise AP prevention is being commoditized by software. Strong openings for AI-assisted audit software remain in multi-category SMB and mid-market "bill versus contract" audits: telecom, utility, merchant, bank, CAM and SaaS. These rely on unstructured PDFs of bills, contracts and tariffs, where LLM document extraction plus rule checklists works well and incumbents are fragmented.
- LLM-generated findings must be backed by evidence for each line item (invoice, contract clause, tariff page) to survive vendor or payer dispute. Design the tooling for auditable claim packets, not just flags.

### Gaps
- I found no independent accuracy or ROI benchmarks for AI audit tools.
- Pricing for AI-native AP tools (Xelix, AppZen, Tellius) was not found.
