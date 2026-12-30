# Genie execution log

Asked on 30 December 2026 in the BioVanguard Commercial Rx Genie space. SQL and answers are as Genie returned them.

## 1. Which territory generated the highest net sales, and what was its top-prescribing tier?

```sql
WITH territory_sales AS (
  SELECT 
    territory_code, 
    SUM(net_sales_amt) AS total_net_sales,
    RANK() OVER (ORDER BY SUM(net_sales_amt) DESC) AS territory_rank
  FROM `biovanguard_pharma`.`gold`.`vw_commercial_rx_analytics`
  WHERE territory_code IS NOT NULL AND tier IS NOT NULL
  GROUP BY territory_code
),
territory_top_tier AS (
  SELECT 
    territory_code, 
    tier, 
    SUM(trx_qty) AS total_trx_qty,
    SUM(net_sales_amt) AS tier_net_sales,
    RANK() OVER (PARTITION BY territory_code ORDER BY SUM(trx_qty) DESC) AS tier_rank
  FROM `biovanguard_pharma`.`gold`.`vw_commercial_rx_analytics`
  WHERE territory_code IS NOT NULL AND tier IS NOT NULL
  GROUP BY territory_code, tier
)
SELECT 
  ts.territory_code, 
  ts.total_net_sales, 
  ttt.tier AS top_prescribing_tier, 
  ttt.total_trx_qty, 
  ttt.tier_net_sales
FROM territory_sales ts
JOIN territory_top_tier ttt ON ts.territory_code = ttt.territory_code
WHERE ts.territory_rank = 1 AND ttt.tier_rank = 1
```

The territory with the highest net sales is **WEST-T2**, with a net sales amount of **142,375.50**. Its top-prescribing tier is **Gold**, which generated **31,407.00** in net sales and accounted for **69** prescriptions. This result is based on data from 1 to 9 December 2026.

## 2. Show the top 3 doctors ranked by NRx share percentage with minimum 2 prescriptions.

```sql
WITH doctor_nrx_share AS (
  SELECT 
    hcp_id,
    full_name,
    COUNT(DISTINCT rx_id) AS num_prescriptions,
    try_divide(SUM(nrx_qty) * 100.0,SUM(trx_qty)) AS nrx_share_pct
  FROM biovanguard_pharma.gold.vw_commercial_rx_analytics
  WHERE is_orphan_hcp = FALSE AND full_name IS NOT NULL
    AND rx_id IS NOT NULL AND nrx_qty IS NOT NULL AND trx_qty IS NOT NULL
  GROUP BY hcp_id, full_name
  HAVING COUNT(DISTINCT rx_id) >= 2 AND SUM(trx_qty) IS NOT NULL
)
SELECT hcp_id, full_name, num_prescriptions, nrx_share_pct
FROM (
  SELECT *, RANK() OVER (ORDER BY nrx_share_pct DESC) AS rnk
  FROM doctor_nrx_share
  WHERE nrx_share_pct IS NOT NULL
)
WHERE rnk <= 3
ORDER BY nrx_share_pct DESC;
```

The top 3 doctors ranked by NRx share percentage, each with at least 2 prescriptions, are:
- **Dr. Siddharth Rao** (NRx share: 39.13%, 2 prescriptions)
- **Dr. Aravind Nair** (NRx share: 31.67%, 3 prescriptions)
- **Dr. Priyanka Menon** (NRx share: 31.52%, 2 prescriptions)

Dr. Siddharth Rao leads with the highest NRx share percentage among the group.

## 3. List all transactions where the prescriber could not be identified along with the net revenue lost.

```sql
SELECT `rx_id`, `rx_date`, `source_hcp_id`, `net_sales_amt` FROM `biovanguard_pharma`.`gold`.`vw_commercial_rx_analytics` WHERE `is_orphan_hcp` = TRUE AND `rx_id` IS NOT NULL AND `net_sales_amt` IS NOT NULL ORDER BY `rx_date` DESC
```

There were **3 transactions** where the prescriber could not be identified, resulting in lost net revenue. The total net revenue lost across these transactions was **$49,680.00**. The highest single net revenue loss was **$20,913.75** on December 8, 2026.
