# Bitcoin fraud analysis | Following a reported address

A Bitcoin address appeared in public reports of alleged sextortion. The investigation compared the reported activity with address history and followed selected high-value outputs. Reports establish allegations. The available records do not identify a perpetrator or establish which payments were fraudulent.

## What the exhibits support

| Stage | Amount or count | Evidence and interpretation |
|---|---:|---|
| Initial address | 0.30524907 BTC | Three receipts of 0.10576991, 0.09920625 and 0.10027291 BTC, followed by one spending transaction. Historical balance of zero. Annexes 1 and 2, pp. 12–13. |
| First aggregation | 140 inputs, one output of about 6.9 BTC | Reported by the original map and described approximately in Annex 7, pp. 18–19. The full input list is absent, so the count has not been independently reproduced. |
| Later transaction | 13 BTC | One output shown in Annex 4, p. 15. Other inputs contribute value. |
| High-activity address | Over 16,000 transactions | Historical activity reported in the exhibits. This is the end of the manual review, not proof of final ownership or cash-out. |

The last receipt on 12 February 2020 and the spend on 26 February are **13 days, 19 hours, 18 minutes and 23 seconds apart** in the same explorer view. The earlier description of immediate forwarding overstates the evidence.

## How to read the eight-stage map

The map follows selected outputs across a branching graph. Choosing a large output is a tracing heuristic. It does not show which portion comes from any particular input. **Do not add the three amounts or claim 6.9 or 13 BTC in fraud proceeds.** A cluster label is an analytical lead. Change, multisignature arrangements and fee management do not establish concealment, laundering or common control.

Fraud, concealment and layering remain hypotheses. The revised diagram below presents the order of review and separates reported figures from amounts visible in the exhibits. Annex 4 shows the later 13 BTC output.

![Eight stages of the manual review, with evidence limits in Spanish](visuals/Flow-of-funds.svg)

## Local evidence and reproducibility

- [Investigation report in Spanish](report/Blockchain-analysis.pdf) · 20 pages, including eight annexes. The public edition omits third-party contact details and replaces the affected screenshots with summaries.
- [Indicator inventory](data/IOCS.xlsx) · 13 entries matching the public Annex 6. Three Bitcoin addresses, one cluster label, three IPs, one mail host, one withheld contact and four technical features.

The original investigation used Blockchair, Blockchain.com, WalletExplorer, Chainabuse and IPinfo. The local review compared the exhibits, summed the receipts and checked the inventory. No live blockchain or identity queries were performed. Off-chain indicators may relate to third parties or shared services.

**Focus** · Fraud analysis, financial crime investigation and blockchain intelligence.
