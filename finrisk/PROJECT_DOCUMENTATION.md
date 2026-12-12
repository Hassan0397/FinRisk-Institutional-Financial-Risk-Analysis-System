# FinRisk — Institutional Financial Risk Analysis System

## 1. Project Name
**FinRisk** (Financial Risk Analysis System)

## 2. Description
FinRisk is a professional, self-hosted financial risk analytics platform designed for quantitative analysts, portfolio managers, and serious individual investors. It is a full-stack web application that calculates Value at Risk (VaR), Conditional Value at Risk (CVaR), and runs Monte Carlo simulations based on historical market data. 

Unlike standard SaaS platforms that charge recurring monthly fees and hold your data hostage, FinRisk is delivered as a downloadable source code package. It empowers users to maintain 100% ownership of their data by installing it on their own servers. The application translates complex statistical matrices into beautiful, interactive visualizations and generates client-ready PDF/HTML reports.

## 3. Problem Statement
Retail investors and boutique financial firms face a major problem: **Institutional-grade risk management tools are locked behind expensive enterprise paywalls (like Bloomberg Terminals or FactSet), while free consumer tools lack real mathematical rigor.**

Furthermore, modern SaaS risk platforms present three major risks to users:
1.  **Data Privacy:** You are forced to upload your proprietary portfolio data to third-party servers.
2.  **Recurring Fees:** Monthly subscriptions add up to thousands of dollars a year.
3.  **Vendor Lock-in:** If the SaaS company goes out of business, you lose access to your data and tools.

## 4. Solution
**FinRisk** solves this by providing a complete, self-hosted, source-code-included platform that costs a one-time fee. 
*   **Institutional Math:** It uses advanced statistics (Cornish-Fisher Expansion, Cholesky Decomposition) to accurately model market risk, fat tails, and asset correlations.
*   **Self-Hosted Security:** You install it on your own PostgreSQL database and server. Your data never leaves your infrastructure.
*   **Beautiful UX:** A stunning React-based interface makes complex quantitative finance accessible and visually understandable.
*   **Professional Output:** It generates compliance-ready PDF reports that can be shared with clients or stakeholders.

---

## 5. Features & Detailed Explanations

### A. Institutional-Grade Mathematics
*   **Historical VaR:** Calculates risk by sorting actual past market returns and finding the empirical percentile. This captures real-world market behavior.
*   **Parametric VaR (Cornish-Fisher):** Most tools assume a normal bell curve. FinRisk uses the Cornish-Fisher Expansion to adjust the standard Z-score for skewness and kurtosis, accurately capturing market "fat tails" and crash risks.
*   **Conditional VaR (CVaR):** Also known as Expected Shortfall. It calculates the average loss in the absolute worst-case scenarios (beyond the VaR threshold), giving a clearer picture of tail risk.
*   **Marginal Risk Contribution:** Identifies exactly how much risk each individual asset adds to the portfolio. This reveals "hidden risks" (e.g., a highly volatile stock like Tesla might make up only 10% of your portfolio, but 30% of your risk).
*   **Monte Carlo Simulation:** Runs up to 100,000 simulated future price paths. It uses **Cholesky Decomposition** to ensure assets move in correlation with one another based on historical data, rather than moving completely randomly.

### B. Robust Data Management
*   **Portfolio Management:** Users can create multiple portfolios with custom base currencies (USD, EUR, GBP, etc.).
*   **CSV Holdings Upload:** Drag-and-drop assets, quantities, and purchase prices. The engine validates data, rejects negative quantities, catches duplicates, and calculates total cost, market value, and unrealized P/L.
*   **Advanced CSV Price Parsing:** Users upload historical daily prices. The system is incredibly robust—it automatically detects and parses various date formats (e.g., `YYYY-MM-DD`, `DD/MM/YYYY`, `02 Jan 2025`), strips UTF-8 BOM characters (common in Excel exports), and checks for duplicate dates.

### C. Bank-Grade Security
*   **Argon2id Hashing:** Passwords are hashed using Argon2id, the winner of the Password Hashing Competition, protecting against brute-force attacks.
*   **Opaque Server-Side Sessions:** Instead of insecure JSON Web Tokens (JWTs) in local storage, FinRisk issues random, opaque session tokens stored in PostgreSQL and delivered via `HttpOnly`, `SameSite=Lax` cookies.
*   **Instant Session Revocation:** Changing a password instantly destroys all active sessions across all devices in the database.
*   **Rate Limiting:** The API is protected by `slowapi`, preventing brute-force login attempts and registration spam.
*   **Secure Downloads:** PDF and HTML reports are generated and downloaded using cryptographically signed HMAC tokens, preventing unauthorized access and browser CORS issues.

### D. Professional Reporting
*   **Live HTML Preview:** Users can preview their generated report directly in the browser before downloading.
*   **PDF Export:** Generates a beautifully formatted PDF using **ReportLab**, featuring navy headers, alternating row tables, KPI cards, and mandatory methodology disclosures.
*   **Compliance Ready:** Every report includes calculation assumptions, observation counts, date ranges, and a disclaimer that risk metrics are not guaranteed forecasts.

---

## 6. Application Pages (Detailed Breakdown)

### 1. Landing Page (`/`)

**![Landing Page preview](https://github.com/Hassan0397/FinRisk-Institutional-Financial-Risk-Analysis-System/blob/main/finrisk/Pages%20ScreenShot/FinRisk_fullpage.png)**

The marketing front door. It features a high-conversion hero section with a product mockup, a "Bento Box" style feature grid, a pricing section, an FAQ accordion, and call-to-action banners. It is fully responsive and uses subtle animations (fade-ups, floating badges).

### 2. Login & Registration (`/login`, `/register`)

![SignIn](https://github.com/Hassan0397/FinRisk-Institutional-Financial-Risk-Analysis-System/blob/main/finrisk/Pages%20ScreenShot/SignIn_fullpage.png)

![Signup](https://github.com/Hassan0397/FinRisk-Institutional-Financial-Risk-Analysis-System/blob/main/finrisk/Pages%20ScreenShot/SignUp_fullpage.png)

Secure authentication pages with real-time password strength validation. If an unauthenticated user tries to access the dashboard, they are redirected here.

### 3. Forgot/Reset Password (`/forgot-password`, `/reset-password`)

![Reset Password](https://github.com/Hassan0397/FinRisk-Institutional-Financial-Risk-Analysis-System/blob/main/finrisk/Pages%20ScreenShot/ResetPassword_fullpage.png)

A secure account recovery flow. Since FinRisk is self-hosted without an SMTP email server by default, it prints the secure reset URL directly to the server terminal for local development.

### 4. Dashboard Home (`/dashboard`)

![Dashboard](https://github.com/Hassan0397/FinRisk-Institutional-Financial-Risk-Analysis-System/blob/main/finrisk/Pages%20ScreenShot/Dashboard_fullpage.png "Dashboard Page")

The central hub after login. It displays total portfolio value, total unrealized P/L, and a quick view of the user's portfolios. It also features empty states that guide new users to create their first portfolio.

### 5. Portfolios Page (`/portfolios`)

![Portfolio](https://github.com/Hassan0397/FinRisk-Institutional-Financial-Risk-Analysis-System/blob/main/finrisk/Pages%20ScreenShot/Portfolio_fullpage.png "PortFolio Page")

![Portfolio page 2](https://github.com/Hassan0397/FinRisk-Institutional-Financial-Risk-Analysis-System/blob/main/finrisk/Pages%20ScreenShot/CreatePortfolio_fullpage.png)

![Alt text](https://github.com/Hassan0397/FinRisk-Institutional-Financial-Risk-Analysis-System/blob/main/finrisk/Pages%20ScreenShot/PortfolioIsCreated.png)

A grid view of all user portfolios. Includes a modal to create new portfolios (with base currency selection) and quick-delete actions via a confirmation dialog.

### 6. Portfolio Detail Page (`/portfolios/:id`)

![InPortFolio](https://github.com/Hassan0397/FinRisk-Institutional-Financial-Risk-Analysis-System/blob/main/finrisk/Pages%20ScreenShot/InPortfolio.png)

![UploadSection](https://github.com/Hassan0397/FinRisk-Institutional-Financial-Risk-Analysis-System/blob/main/finrisk/Pages%20ScreenShot/PortfolioUploadSection_fullpage.png)

![AdddataPortFolio](https://github.com/Hassan0397/FinRisk-Institutional-Financial-Risk-Analysis-System/blob/main/finrisk/Pages%20ScreenShot/DataAddOnPortfolio_fullpage.png)

![PortfolioOverview](https://github.com/Hassan0397/FinRisk-Institutional-Financial-Risk-Analysis-System/blob/main/finrisk/Pages%20ScreenShot/PortfolioOverview_fullpage.png)

The command center for a specific portfolio. It includes:
*   **Header:** Displays total cost, market value, and P/L.
*   **Overview Tab:** Quick-action cards (Risk, Simulation, Reports) and a detailed Holdings Table showing quantities, purchase prices, current prices, and weights.
*   **Import Data Tab:** Two drag-and-drop CSV upload panels (Holdings and Price History) with inline error validation.

### 7. Risk Analysis Page (`/risk` & `/portfolios/:id/risk`)

![Risk Analysis](https://github.com/Hassan0397/FinRisk-Institutional-Financial-Risk-Analysis-System/blob/main/finrisk/Pages%20ScreenShot/RiskAnalysis_fullpage.png)

The visual analytics page. Users adjust parameters (Confidence: 95%/99%, Horizon: 1/5/10 days, Method: Historical/Parametric) and instantly see:
*   KPI cards for VaR and CVaR (in dollars and percentages).
*   A Risk Contribution bar chart showing which asset drives volatility.
*   A Portfolio Allocation donut chart (built with custom SVG for perfect rendering).
*   A detailed data table with Risk/Weight ratio badges.

### 8. Monte Carlo Simulation (`/simulation` & `/portfolios/:id/simulation`)

![Simulation](https://github.com/Hassan0397/FinRisk-Institutional-Financial-Risk-Analysis-System/blob/main/finrisk/Pages%20ScreenShot/Simulation_fullpage.png)

Users configure simulation parameters (Days, Number of Paths, Starting Value, Random Seed) and run the engine. The page displays:
*   A **Fan Chart** (Area chart) showing the 50th percentile median path and the 5th/95th percentile outer bands.
*   A Percentile Summary table showing exact ending values and returns.
*   Footer stats for Expected Value, Probability of Loss, and Simulated VaR.

### 9. Reports Page (`/reports` & `/portfolios/:id/reports`)

![Report](https://github.com/Hassan0397/FinRisk-Institutional-Financial-Risk-Analysis-System/blob/main/finrisk/Pages%20ScreenShot/Reports.png)

Features a split layout. On the left is a Live Document Preview (using an iframe to isolate the report's CSS). On the right is an Export panel with buttons to download the PDF (via a native browser download) or download the HTML file.

### 10. Settings Page (`/settings`)

![Settings](https://github.com/Hassan0397/FinRisk-Institutional-Financial-Risk-Analysis-System/blob/main/finrisk/Pages%20ScreenShot/Setting%20Page.png)

Allows users to update their profile name (which instantly updates the topbar via React Context) and change their password. Changing the password automatically logs the user out of all devices for security.

---

## 7. Technology Stack

### Frontend
*   **React (Vite):** UI framework and build tool.
*   **Tailwind CSS:** Utility-first CSS framework for styling.
*   **Recharts:** Interactive data visualization (Bar, Area, Line charts).
*   **Custom SVG:** Used for the Donut chart to bypass Recharts rendering bugs in CSS grids.
*   **Lucide React:** Professional iconography (no emojis).
*   **Sonner:** Global toast notifications for success/error states.
*   **React Router DOM:** Client-side routing and protected routes.

### Backend
*   **Python 3.11+:** Core programming language.
*   **FastAPI:** High-performance, asynchronous web framework.
*   **SQLAlchemy (Async):** Object-Relational Mapper (ORM) for database interactions.
*   **Alembic:** Database migration tool.
*   **Pydantic:** Data validation and settings management.
*   **PostgreSQL:** Relational database.

### Mathematics & Reporting
*   **NumPy, Pandas, SciPy:** Quantitative calculations (VaR, CVaR, Cholesky).
*   **ReportLab:** PDF document generation.
*   **Jinja2:** HTML report templating.

### Security & DevOps
*   **Argon2id:** Password hashing.
*   **SlowAPI:** Rate limiting.
*   **Pytest:** Automated testing suite (48 tests).
*   **Docker:** 1-click deployment.

---

## 8. Summary
**FinRisk** is a 10/10, enterprise-grade financial application. It bridges the gap between complex quantitative finance and user-friendly design. 

By combining rigorous mathematics (Cornish-Fisher VaR, correlated Monte Carlo simulations) with modern software architecture (React, FastAPI, PostgreSQL), FinRisk delivers a tool that is not only visually stunning but mathematically accurate and deeply secure. 

It is packaged as a fully self-hosted, source-code product, meaning buyers get a lifetime license, complete data privacy, and zero recurring SaaS fees. It is the perfect solution for developers, boutique financial firms, or individuals looking to own a piece of institutional-grade financial technology.

**Developer**

hassan Subhani

**Contact me**

hassansubhani822@gmail.com
