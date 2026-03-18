# Technical Audit Report: Amazon vs. Mercado Libre
**Project:** Comparative Analysis of Web Architecture and Performance

**Tester:** Jorge Luis García Zapata

**Date:** March 2026

## Introduction
This document presents a technical audit comparing the two leading e-commerce platforms in Mexico: **Amazon** and **Mercado Libre**. The objective of this study is to evaluate how each giant handles data delivery, user session persistence, and overall web performance from a Qauality Assurance (QA) perspective.

Using **Chrome DevTools** as the primary diagnostic tool, this audit explores the architectural trade-offs between Server-Side Rendering (SSR) and Client-Side Rendering (CSR), as well as the defensive business logics applied to unauthenticated users.

## Payload Duel

| **Feature** | **Amazon** | **Mercado Libre** |
| :--- | :--- | :--- |
| **Architecture** | **SSR** (Server-Side-Rendering). Sends full HTML. | **CSR** (Client-Side-Rendering) Sends pure JSON.|
| **Data Accessibility** | High complexity. Data is "buried" whithin visual code. | Low complexity. Structured data in readable objects. |
| **Network Security** | Blocks `HEAD` requests with **405** errors. | Allows direct `GET` queries to search endpoints. |
| **QA Veredict** | Harder to automate (requieres HTML parsing). | Ideal for automation (direct API validation). |

### Payload Duel Conclusion
The architectural difference between both giants is significant. **Amazon** prioritizes a "Server-Side" approach, likely to centralize business logic and SEO, making it a "black box" for a simple data interception. On the other hand, **Mercado Libre** operates with a modern "Client-Side" API-first strategy, providing high transparency and ease of access for automated testing and data validation.

**Winner of Round 1: Mercado Libre** (for its superior dev-friendly and testable architectue).

## The Storage Duel

| **Feature** | **Amazon** | **Mercado Libre** |
| :--- | :--- | :--- |
| **Guest ID Persistence** | **High.** Automatically regenerates a new ID if deleted to maintain tracking. | **Moderate.** Minimal initial footprint until specific actions are taken. |
| **Storage Volume** | **Heavy.** Multiple cookies and Local Storage keys created upon first visit. | **Light.** Uses very few storage resourses for unauthenticated users. |
| **Cart Accessibility** | High friction. Requires login even for basic "Add to Cart" actions. | High friction. Requires both product page entry and login. |
| **Cookie Lifespan** | Long-term. Many cookies set ti expire in 2027. | Standard. Focuses on session and security tokens (`_csrf`). |

### Storage Duel Conclusion
During this round, we observed two different approaches to user data. **Amazon** acts as an "Aggressive Tracker", ensuring no user remains anonymous by instantly self-healing session IDs and setting long-term cookies. **Mercado Libre** follows a "Lean Strategy", keeping the browser storage clean until the user moves deeper into the conversion funnel. However, both platforms share a defensive business logic: **blocking the shopping cart for guest users** to force account creation and lead capture.

**Winner of Round 2: Draw** (Amazon for persistence, Mercado Libre for privacy/storage efficiency).

## The Performance Duel

| **Metric** | **Amazon (Desktop)** | **Mercado Libre (Desktop)** |
| :--- | :--- | :--- |
| **Performance Score** | 84/100 | 87/100 |
| **LCP (Loading Speed)** | 1.8s (Good) | 1.4s (Excellent) |
| **Accessibility** | 74/100 | 93/100 |
| **Best Practices** | 77/100 | 96/100 |
| **SEO** | 92/100 | 100/100 |

### Performance Duel Conclusion
The results of the automated audit reveal a clear technical superiority by **Mercado Libre** in terms of web standards. While both platforms offer a high-performance expierence (above 80 points), **Mercado Libre** excels in Accessibility and Best Practices, indicating a cleaner code structure and stronger commitment to inclusive design. **Amazon**, despite its global scale, shows significant opportunities for improvement in its technical health and accessibility scores to matich the agility of its Latin America competitor.

**Final winner of the Audit: Mercado Libre** 🎊🏆

## Summary
While **Amazon** demostrates a robust and highly persistent tracking architecture (it might be for security and performance reasons), **Mercado Libre** outperforms its competitor in modern web standards. ML provides a more "test-friendly" environment for QA automation and achieves superior scores in accessibility and loading speed (LCP), stablishing itself as the more technically optimized platform in this audit.