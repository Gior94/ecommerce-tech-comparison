# Test Plan: Amazon vs. Mercado Libre Technical Duel

## 1. Objective
The objective of this plan is to perform a comparative technical audit between Amazon and Mercado Libre to evaluate their data architecture strategies, user persistence, and performance optimization whithin the product search and display flow.

## 2. Scope
The following technical dimensions will be evaluated on both platforms:
• Data Architecture (Network): Analysis of the structure and cleanliness of Payloads (JSON) in search result.
• State Management (Application): Comparison of persistence strategies (Cookies vs. LocalStorage) for shopping carts and user sessions.
• Web Performance (Lighthouse): Audit of loading times, accesibility, and compliance with Core Web Vitals.

## 3. Test Environment
• Browser: Google Chrome
• Tools: Chrome DevTools, Lighthouse, VS Code
• Device: MacOS Tahoe

## 4. Methodology (Strategy)
A "3-Round Duel" will be executed:
1. Round 1 - The Payload Duel: Searching for the same product on both stores and inspecting the XHR/Fetch request to compare the size and readability of the receives JSON.
2. Round 2 - The Storage Duel: Analyzing what data each site stores in the browser when adding products to the cart whitout being logged in.
3. Round 3 - The Speed & Accesibility Duel: Running Lghthouse reports on the homepages to compare real-world performance metrics.

## 5. Entry & Exit Criteria
• Entry: The ecommerce-tech-comparison repository is configured and both platforms are accessible.
• Exit: Comparative reports and technical evidence (screenshots) for each dimension have been generated.

## 6. Deliverables
• Comparative Test Plan (this file)
• Technical Audit Reports (one for each dimension)
• Evidence folder with synchronized DevTools screenshots