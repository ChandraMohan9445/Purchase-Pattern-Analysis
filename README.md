# Retail Market Basket Analysis

A data analytics project that explores retail transaction data to
understand product purchasing patterns and identify products that are
frequently bought together. The project uses Python and the Apriori
algorithm for market basket analysis, with Power BI dashboards to
communicate the findings.

## 1. Problem Statement

Retail businesses collect large volumes of transaction data, but
individual sales records do not always make it easy to understand how
products are purchased together. Without identifying these
relationships, businesses may miss opportunities to improve product
recommendations, create relevant product bundles, and make better
product-placement decisions.

The objective of this project is to analyze retail transaction data,
discover frequently purchased product combinations, and generate
association rules that can support data-driven retail decisions.

## 2. User Pain Points

From a retailer or business analyst's perspective, the key challenges
include:

-   **Limited visibility into product relationships:** Knowing which
    products sell well individually does not reveal which products are
    commonly purchased in the same transaction.
-   **Missed cross-selling opportunities:** Without product association
    insights, it can be difficult to recommend relevant complementary
    products.
-   **Uninformed product bundling:** Businesses may find it challenging
    to identify combinations that could be considered for promotions or
    bundled offers.
-   **Manual analysis of transaction records:** Reviewing large numbers
    of invoices manually is time-consuming and makes recurring patterns
    difficult to spot.
-   **Difficulty communicating insights:** Raw transaction records and
    algorithm outputs are not always easy for business teams to
    interpret.

## 3. How the Solution Was Made

The project follows an end-to-end analytics workflow.

### Step 1: Data Loading and Exploration

-   Loaded the retail transaction dataset from a CSV file using
    **Pandas**.
-   Reviewed the dataset structure, column names, data types,
    descriptive statistics, missing values, and duplicate records.
-   Explored transaction, product, quantity, price, date, customer, and
    country information.

### Step 2: Data Cleaning and Preparation

-   Reviewed missing and duplicate records.
-   Standardized product names and prepared relevant fields for
    analysis.
-   Checked quantity, price, and date values for data-quality issues.
-   Prepared a cleaned dataset for transaction-level analysis. Records
    such as returns or non-positive quantities should be handled
    according to the project's chosen cleaning rules.

### Step 3: Transaction Basket Creation

-   Grouped product names by invoice number (`BillNo`).
-   Created a transaction basket in which each invoice represents a
    shopping transaction and contains the products included in that
    invoice.
-   Converted the transaction baskets into a machine-readable format
    using **MLxtend's TransactionEncoder**.

### Step 4: Frequent Itemset Mining with Apriori

-   Applied the **Apriori algorithm** to identify product combinations
    that occur frequently across transactions.
-   Used a minimum support threshold to control which itemsets are
    retained.
-   Generated frequent itemsets for further analysis.

### Step 5: Association Rule Generation

Generated association rules from the frequent itemsets and evaluated
them using:

-   **Support:** The proportion of all transactions containing the
    itemset.
-   **Confidence:** How frequently the consequent appears in
    transactions that contain the antecedent.
-   **Lift:** How much more often the antecedent and consequent occur
    together compared with what would be expected if they were
    independent.

Rules were filtered using the project's selected thresholds to focus on
useful associations. A lift greater than 1 indicates a positive
association in the analyzed data; it does not establish causation.

### Step 6: Power BI Dashboards

Created two dashboard views to make the analysis easier to explore and
communicate.

**Dashboard 1 -- Retail Shopping Analysis**

![Retail Shopping Analysis](Screenshots/Retail Shopping Analysis.png)

Designed to explore overall retail activity, including:

-   Total transactions
-   Unique products and customers
-   Revenue overview
-   Monthly revenue trend
-   Top products
-   Country-wise revenue comparison

**Dashboard 2 -- Market Basket Analysis**

![Market Basket Analysis](Screenshots/Market Basket Analysis.png)

Designed to explore product relationships, including:

-   Number of frequent itemsets and association rules
-   Average confidence and lift
-   Top association rules
-   Support versus confidence analysis
-   Frequently purchased product combinations
-   Association-rule details with support, confidence, and lift

## 4. Business Outcome

The analysis provides a structured view of product purchasing patterns
and creates opportunities for retailers to:

-   **Improve cross-selling:** Consider recommending products that are
    frequently associated with a customer's selected product.
-   **Plan product bundles:** Evaluate frequently co-purchased
    combinations for suitable promotional offers.
-   **Support product placement:** Consider displaying associated
    products near each other in a physical store or together in an
    online shopping experience.
-   **Make informed decisions:** Use transaction trends and association
    metrics to support merchandising and marketing discussions.
-   **Communicate insights clearly:** Use Power BI dashboards to present
    retail performance and product relationships in an accessible
    format.

These are potential business applications of the discovered patterns.
Their actual impact on sales, revenue, or customer behavior would need
to be validated through business testing.

## 5. Tools and Technologies

  Tool / Technology   Purpose
  ------------------- ------------------------------------------------------
  Python              Data analysis and project workflow
  Pandas              Data loading, cleaning, and manipulation
  NumPy               Numerical operations
  Matplotlib          Exploratory data visualization
  MLxtend             Transaction encoding, Apriori, and association rules
  Power BI            Interactive dashboards and business reporting
  CSV                 Input dataset and exported analysis results

## 6. Project Output Files

The analysis workflow produces the following result files:

-   `frequent_items.csv` -- frequent product itemsets and their support
    values.
-   `association_rules.csv` -- generated association rules and their
    evaluation metrics.
-   `Top_10_Association_Rules.csv` -- selected top association rules for
    focused review.
-   `Top_10_Frequent_Product_Combinations.csv` -- selected frequent
    product combinations.

If cleaned versions of these files are used in the Power BI report, the
filenames may include the `_clean` suffix.

## 7. Important Notes and Limitations

-   The quality of the results depends on the cleaning decisions made
    for missing values, duplicates, returns, and invalid quantities or
    prices.
-   Association rules describe patterns in historical transactions; they
    do not prove that purchasing one product causes the purchase of
    another.
-   Results depend on the minimum support and association-rule filtering
    thresholds.
-   Customer-level analysis may be limited where customer identifiers
    are missing.
-   Business recommendations should be checked against product
    availability, margins, seasonality, and operational constraints.

## 8. Conclusion

This project transforms retail transaction records into interpretable
product purchasing patterns. By combining data cleaning, transaction
basket preparation, Apriori-based frequent itemset mining,
association-rule evaluation, and Power BI visualization, it demonstrates
how data analytics can help identify potential cross-selling, bundling,
and product-placement opportunities.

------------------------------------------------------------------------

**Project:** Retail Market Basket Analysis\
**Core technique:** Apriori Association Rule Mining\
**Visualization:** Power BI\
**Prepared by:** \[CHANDRA MOHAN G\]
