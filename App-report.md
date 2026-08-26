# Business Questions

Based on the functionality and objectives of the Open Food Facts Smooth App, we identified three Business Questions that could support product and UX decisions. The application is designed around product scanning, personalized food evaluation, product comparison, and collaborative product information. Its README specifically highlights personalized scan results, detailed product pages, tailored comparisons, and preference-based evaluation using criteria such as Nutri-Score, Eco-Score, allergens, salt, additives, and ultra-processed food indicators. :contentReference[oaicite:0]{index=0}

The following questions are inferred from these capabilities and from the types of decisions that the product team is likely to support through analytics.

---

## BQ1 — Type 2: User Experience Improvement

### Business Question

> **Which product information sections are consulted most frequently after a user scans a product?**

### Why this is a Type 2 BQ

This question focuses on how users interact with the product-detail experience and can directly support UX improvements. Open Food Facts provides a product page containing a large amount of information intended to help users make better food decisions. The broader Open Food Facts design system organizes product information into areas such as product identity, scores, ingredients and allergens, nutrition facts, environmental impact, and contribution/editing actions. :contentReference[oaicite:1]{index=1}

Understanding which sections users consult most frequently could help the development team decide which information should appear earlier, which sections deserve greater visual emphasis, and which parts of the page may be less relevant or difficult to discover.

### Plausible Data Source

A plausible data source would be **mobile analytics event logs**, for example:

- Product scanned
- Product page opened
- Nutrition section opened
- Ingredients section opened
- Allergens section opened
- Nutri-Score viewed
- Eco-Score viewed
- Environmental information viewed
- Edit / contribute action selected

The repository provides evidence that the app already uses event analytics in at least some areas: recent release notes mention a **Matomo event** added for producer sign-ups. Therefore, Matomo or a similar event-tracking mechanism would be a plausible source for this BQ, although the public repository does not confirm that every interaction listed above is currently instrumented. :contentReference[oaicite:2]{index=2}

### How It Is Displayed in the Mobile App

After scanning or searching for a product, users can open a detailed **product page** that presents food information gathered collaboratively by Open Food Facts. The app is explicitly designed to help users make better food decisions through this product-level information. Relevant content includes health and environmental criteria such as **Nutri-Score, Eco-Score, additives, ultra-processed food indicators, salt, and allergens**. :contentReference[oaicite:3]{index=3}

Therefore, the answer to this BQ could support decisions about the ordering, prominence, and presentation of these product-information sections.

---

## BQ2 — Type 2: User Experience Improvement

### Business Question

> **Which scan-result state leads users most often to continue exploring the product, compare alternatives, or contribute missing information?**

### Why this is a Type 2 BQ

The Smooth App uses a personalized scan-result experience. According to the project documentation, scan results can communicate different states:

- **Green** when the product matches the user's selected criteria.
- **Red** when there is a problem according to those criteria.
- **Gray** when information is missing and the user is encouraged to help complete the product data. :contentReference[oaicite:4]{index=4}

This question would allow the product team to understand whether these visual states effectively guide users toward the intended next action.

For example, if users frequently abandon the flow after seeing a gray result, the contribution call-to-action may need to be redesigned. If red results frequently lead to comparisons with other products, that could indicate that the warning system is effectively supporting decision-making.

### Plausible Data Source

A plausible source would again be **event-level mobile analytics**, linking scan outcomes with the user's next interaction.

Possible events could include:

- Barcode scanned
- Scan result classified as green / red / gray
- Product detail opened
- Compare products selected
- Product photo uploaded
- Product information edited
- User exits the scan flow

A session identifier or anonymous analytics identifier could connect the scan result with the next action while preserving user privacy.

### How It Is Displayed in the Mobile App

The scan experience itself displays the result through a clear personalized status. The project documentation describes the use of **green, red, and gray states** to communicate whether a product matches the user's preferences, conflicts with them, or lacks sufficient information. :contentReference[oaicite:5]{index=5}

Because the app also allows users to compare products and contribute product information, this BQ directly evaluates whether the scan interface successfully moves users toward those actions. The app's stated capabilities include rapidly comparing multiple products and tailoring comparisons according to user-selected criteria. :contentReference[oaicite:6]{index=6}

---

## BQ3 — Type 4: Benefits from Data

### Business Question

> **Which food categories and product attributes most frequently influence users to choose one product over another during personalized comparisons?**

### Why this is a Type 4 BQ

This question goes beyond improving a single interface. It extracts additional value from behavioral and product data by identifying patterns in how people evaluate food.

The Smooth App allows users to compare food products based on personalized criteria and explicitly supports preferences related to:

- Nutri-Score
- Eco-Score
- Allergens
- Additives
- Ultra-processed foods
- Salt :contentReference[oaicite:7]{index=7}

By combining comparison behavior with product characteristics, Open Food Facts could identify which attributes are most influential across categories or user segments.

### Plausible Data Source

The analysis could combine several data sources:

**1. App interaction data**
- Product comparisons initiated
- Products included in a comparison
- Product selected or opened after comparison
- Selected preference criteria

**2. Open Food Facts product database**
- Product category
- Nutri-Score
- Eco-Score
- NOVA / ultra-processing information
- Allergen information
- Additives
- Nutritional values

**3. Anonymous preference data**
- Criteria enabled by the user, where privacy and consent requirements allow this to be analyzed in aggregate.

The app accesses Open Food Facts data through the `openfoodfacts-dart` plugin and API layer, making product-level data a realistic source for this type of analysis. :contentReference[oaicite:8]{index=8}

### How It Benefits the App / Organization

This BQ could provide significant value to Open Food Facts because it would reveal **which product attributes actually matter most when users make decisions**.

The results could support several decisions:

- Improve personalized comparison algorithms.
- Prioritize the most decision-relevant information on product pages.
- Identify categories where environmental or health indicators are particularly influential.
- Improve educational content around attributes that users frequently consult.
- Guide future features or recommendations.
- Help Open Food Facts understand how its collaborative food database is used in real decision-making.

For example, if users comparing breakfast cereals consistently favor products with better Nutri-Scores, the app could prioritize that information more prominently in that category. If Eco-Score has greater influence in certain categories, environmental information could receive stronger emphasis there.

The benefit is therefore not only better UX, but also a deeper understanding of how Open Food Facts data creates value for users.

---

# Summary

| BQ | Type | Main Decision Supported | Plausible Data Source |
|---|---|---|---|
| Which product information sections are consulted most frequently after scanning? | Type 2 | Improve product-page information hierarchy and UX | Mobile analytics events + product-page navigation |
| Which scan-result state most often leads to exploration, comparison, or contribution? | Type 2 | Improve scan feedback and calls-to-action | Scan-state events + subsequent user actions |
| Which food categories and attributes most frequently influence product choice during comparisons? | Type 4 | Improve personalization, recommendations, and product-data value | Comparison events + Open Food Facts product database + aggregated preferences |

---

## Important Note

The Business Questions above are **inferred from the application's documented functionality and objectives**. The public repository confirms that the app supports personalized scanning, product comparison, food preferences, detailed product information, and at least some Matomo event tracking. However, it does not publicly confirm that every analytics event proposed in this section is currently implemented. For this reason, the listed analytics sources should be understood as **plausible data sources that could be instrumented or used to answer the proposed Business Questions**.