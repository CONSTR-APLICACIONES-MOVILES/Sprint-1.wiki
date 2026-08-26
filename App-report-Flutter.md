# Business Questions

Based on the functionality and objectives of the Open Food Facts Smooth App, we identified three Business Questions that could support product and UX decisions. As the application is designed around product scanning, personalized food evaluation, product comparison, and collaborative product information, the following questions are inferred from these capabilities and from the types of decisions that the product team is likely to support through analytics.

---

## BQ1 — Type 2: User Experience Improvement

### Business Question

> **Which product information sections are consulted most frequently after a user scans a product?**

### Why this is a Type 2 BQ

This question focuses on how users interact with the product-detail experience and can directly support UX improvements. Open Food Facts provides a product page containing a large amount of information intended to help users make better food decisions, what's why that understanding which sections users consult most frequently could help the development team decide which information should appear earlier, which sections deserve greater visual emphasis, and which parts of the page may be less relevant or difficult to discover.

### Plausible Data Source

A plausible data source would be mobile analytics event logs, for example:

- Product scanned
- Product page opened
- Nutrition section opened
- Ingredients section opened
- Allergens section opened
- Nutri-Score viewed
- Eco-Score viewed
- Environmental information viewed
- Edit / contribute action selected


### How It Is Displayed in the Mobile App

After scanning or searching for a product, users can open a detailed product page that presents food information gathered collaboratively by Open Food Facts. Relevant content includes health and environmental criteria such as Nutri-Score, Eco-Score, additives, ultra-processed food indicators

![BQ Type 1](https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/app-report/flutter/images/BQType1.png)

---

## BQ2 — Type 2: User Experience Improvement

### Business Question

> **Which search method enables users to find products more efficiently: barcode scanning, text search, or browsing categories?**

### Why this is a Type 2 BQ

This question analyzes how users interact with the different product discovery mechanisms available in the application. By understanding which search method results in faster product discovery and lower abandonment rates, the development team can improve navigation, optimize the home screen, and prioritize the most effective entry point for users.

### Plausible Data Source

- Barcode scan events
- Search queries
- Category browsing events
- Product page openings
- Search duration
- Search abandonment events

### How it is displayed in the app

The application allows users to discover products through multiple entry points, including barcode scanning, manual search, and browsing. Measuring how users interact with each option would provide valuable insights into which discovery flow offers the best user experience.

![BQ Type 1](https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/app-report/flutter/images/BQType2.png)
---

## BQ3 — Type 4: Benefits from Data

### Business Question

> **Which food product categories show the strongest consumer interest in healthier or more environmentally sustainable alternatives, and how could these insights be valuable to food manufacturers or retailers?**

### Why this is a Type 4 BQ

This is a Type 4 Business Question because it explores how Open Food Facts can leverage data generated internally through user interactions to create value beyond the direct user experience. By aggregating patterns such as scanned product categories, comparisons, and interest in nutritional or environmental indicators, the organization can generate insights that may be valuable to third parties, such as food manufacturers, retailers, research institutions, or public-health organizations.

### Plausible Data Source

Internal anonymous interaction data from the Smooth App, such as products scanned, product categories explored, product comparisons performed, Nutri-Score and Eco-Score information consulted, and alternative products explored after scanning. This could be combined with the existing Open Food Facts product database containing product categories, nutritional characteristics, Nutri-Score, and environmental indicators.

### Business Benefit

The aggregated results could provide third-party organizations, such as food manufacturers, retailers, researchers, or public-health organizations, with insights into the product categories where consumers demonstrate greater interest in nutritional quality or environmental impact. For example, if users frequently scan and compare breakfast cereals based on Nutri-Score, this aggregated pattern could indicate increased consumer attention to nutritional quality within that category. Open Food Facts could use these insights to establish data partnerships, support research, increase its visibility and impact, or develop aggregated market-insight services while protecting individual user privacy.