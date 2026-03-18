# Technical Audit: Amazon vs. Mercado Libre
**E-commerce Infraestructure & Performance Comparison**

## 1. Project Overview

Amazon and Mercado Libre are the two undisputed giants of e-commerce engineering in Mexico and Latin America. While they might look similar to the average user, this project uses **Chrome DevTools** to look under the hood and prove that their architectural philosophies are worlds apart.

## 2. The Objective

The goal was to perform a deep-dive technical audit on both platforms using the same product (Playsatation 5) as a benchmark. I analyzed how their networks, servers, and document structures respond in terms of speed, security, data legibility, storage persistence, and overall performance.

## 3. Core Skills & Methodology
To ensure clean and professional data, the audit was conducted following these steps:
• **Environment:** macOS & VS Code for documentation
• **Network Analysis:** Inspecting XHR/Fetch payloads and identifying **SSR (Server-Side Rendering)** vs. **CSR (Client-Side Rendering)**.
•**Storage Inspection:** Auditing Cookies and Local Storage persistence.
• **Performance Benchmarking:** Running Lighthouse audits in Incognito Mode to eliminate extension interference.

## 4. Key Findings

• **Amazon (The Fortress):** Prioritizes security and data centralization. Its SSR architecture acts as a "black box", making it highly resilient but slightly heavier in terms of inital loading and scripting execution.
• **Mercado Libre (The Open API):** Optimized for speed and transparecy. Its CSR approach makes it extremely "test-friendly" and allows for a fluid, high-performance user experience with top-tier Lighthouse scores.

## 5. The "QA Eye": Exploratory Testing:
Beyond the planned audit, I performed exploratory testing ti find edge cases:

• **Session Resilience:** I discovered that Amazon utilizes a "shelf-healing" guest ID. Even if you manually delete your tracking tokens, the site instantly regenerates them to maintain user identification.
• **Architectural Logic:** I identified that Amazon likely uses SSR to ensure data consistency between the server and the UI. while Mercado Libre is willing to expose more data through its API to gain a performance edge.

## 6. Project Structure

• `test-plan/`: Detailed objectives and testing scope.
• `report/`: The master technical audit document with detailed results.
• `evidence`: Categorized screenshots of all three testing levels and a network speed check of the internet used in this performance.

## Personal Message
I am an Engineering student and Communicatios professional transitioning into a QA. This is my first technical project, born from a passion for understanding how global-scale systems work and ensuring digital quality.

- Jorge Luis Garcia Zapata