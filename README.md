# Sergio Bazan

Full stack software engineer in Lima, Peru. I work at ZyTrust on biometric onboarding and digital signature for financial institutions, mostly in Java and Angular.

Before that I worked on the online store of Claro Colombia, an ERP for Grupo Silvestre, and the Coolbox e-commerce site, where I cut the menu's load time by about 70%.

[Website](https://sergiobazan.netlify.app) · [LinkedIn](https://www.linkedin.com/in/sergiobazan/)

### Goshop

[Goshop](https://github.com/sergiobazan27/goshop) is my side project: software for restaurants to run their tables, orders, products and staff. One of the problems it has to solve is two waiters changing the same order at the same time:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/order-conflict-dark.svg">
  <img src="assets/order-conflict-light.svg" width="100%" alt="Two waiters edit the same order. The second save is based on an old revision, so it is rejected, and succeeds after a reload.">
</picture>

Every order carries a revision number, so a save based on old data is rejected instead of overwriting someone else's work. The logic is in [`OrderService.java`](https://github.com/sergiobazan27/goshop/blob/master/backend/src/main/java/restaurant/orders/application/OrderService.java).

### What I work with

| | |
|---|---|
| **Back end** | Java, Spring Boot, Quarkus, C#, .NET, Node.js |
| **Front end** | TypeScript, Angular, React, Next.js |
| **Data** | Oracle, SQL Server, PostgreSQL, MongoDB |
| **Delivery** | Docker, Kubernetes, Jenkins, Argo CD |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sergiobazan27/sergiobazan27/output/contributions-dark.svg">
  <img src="https://raw.githubusercontent.com/sergiobazan27/sergiobazan27/output/contributions-light.svg" width="100%" alt="Animated snake moving through my GitHub contribution graph">
</picture>
