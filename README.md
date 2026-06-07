# Decoding Customer Value: A SQL-Driven Retention Strategy

A comprehensive, end-to-end data analytics and business strategy project designed to optimize customer retention and protect gross margins for a Direct-to-Consumer (D2C) fashion brand.

This project transitions the business from intuition-driven marketing to data-backed decision-making by analyzing behavioral and transactional data from more than **3,900 customers**.

---

## 📌 Project Overview

The target D2C fashion brand manages customer relationships entirely online, without any physical retail footprint. While the business has scaled steadily, it historically lacked a structured framework for interpreting customer behavior beyond top-line sales metrics.

This project addresses several critical business questions:

- Who are the brand's highest-value and longest-tenured customers?
- How dependent is revenue on discounts and promotional campaigns?
- Which customers generate organic growth versus temporary promotional spikes?
- Which geographic markets are underleveraged?
- Which product categories drive long-term retention?
- How can the company reduce discount reliance without sacrificing sales volume?

The result is a data-driven retention strategy supported by customer segmentation, cohort analysis, executive dashboards, and a promotional optimization framework.

---

## 🎯 Business Objectives

### Customer Segmentation

Identify and distinguish:

- High-value loyal customers
- Organic repeat buyers
- Discount-dependent customers
- At-risk customer segments

### Promotional Analysis

Measure:

- Revenue contribution from discounted transactions
- Margin impact of promotional programs
- Long-term retention behavior of discount-driven customers

### Geographic Opportunity Assessment

Discover regions with:

- Strong organic demand
- Low discount dependency
- High growth potential

### Product Category Analysis

Evaluate:

- Entry-point categories that attract customers
- Categories associated with repeat purchases
- Long-term retention drivers

### Retention Strategy Development

Design a **Promotional Sunset Playbook** that gradually reduces discount dependence while preserving revenue performance.

---

## 🗂 Repository Structure

```text
├── dashboards/          # Interactive Power BI dashboards (.pbix files)
├── data/                # Raw and processed transactional datasets
├── notebooks/           # Python notebooks for data cleaning, EDA, and feature engineering
├── presentation/        # Executive reports, retention playbooks, and stakeholder presentations
└── .DS_Store            # macOS system configuration file
```

---

## 🛠 Tech Stack

| Layer | Technology |
|---------|------------|
| Data Preparation | Python |
| Data Analysis | SQL |
| Exploratory Analysis | Jupyter Notebook |
| Visualization | Power BI |
| Database | PostgreSQL / MySQL / BigQuery |
| Reporting | PowerPoint / PDF Presentations |

---

## 🔄 Project Workflow

### 1. Data Preparation & Feature Engineering (Python)

**Location:** `notebooks/`

#### Tasks

- Clean raw transactional datasets
- Handle missing values and inconsistencies
- Create customer-level features
- Aggregate purchase history metrics

#### Engineered Features

- Purchase frequency
- Average order value (AOV)
- Purchase velocity
- Customer tenure
- Promotional usage rate
- Satisfaction proxy indicators
- Retention metrics

#### Business Impact

Transforms raw transactions into actionable customer behavioral signals used throughout the analysis.

---

### 2. Customer Segmentation & Cohort Analysis (SQL)

**Location:** SQL scripts / notebooks

#### Tasks

- Customer segmentation
- Cohort construction
- Retention analysis
- Behavioral classification

#### Analysis Outputs

- Customer value tiers
- Retention cohorts
- Discount dependency groups
- Repeat purchase patterns
- Seasonal purchasing trends

#### Business Impact

Separates sustainable organic customer growth from artificially stimulated promotional demand.

---

### 3. Executive Dashboarding (Power BI)

**Location:** `dashboards/`

A four-panel interactive dashboard designed for founders and non-technical stakeholders.

#### Customer Pyramid

Visualizes customer value distribution across the entire customer base.

**Key Questions Answered**

- Who generates the majority of revenue?
- How concentrated is customer value?

#### Promo Dependency vs. Retention

Analyzes the relationship between discount usage and long-term customer retention.

**Key Questions Answered**

- Do promotions create loyal customers?
- Are discounts driving dependency?

#### Geographic Opportunity Map

Highlights regions with strong organic purchasing behavior.

**Key Questions Answered**

- Which markets require additional investment?
- Where is discount usage naturally low?

#### Category Funnel

Tracks customer entry products and subsequent purchasing behavior.

**Key Questions Answered**

- Which products attract new customers?
- Which categories drive repeat purchases?

---

### 4. Strategic Playbook & Recommendations

**Location:** `presentation/`

#### Promotional Sunset Playbook

A structured framework for gradually reducing discount dependence.

##### Components

- Rollout timeline
- Customer trigger definitions
- Monitoring metrics
- Revenue safeguards
- Margin impact projections

##### Expected Outcome

Increase profitability while minimizing customer churn risk.

#### Ideal Customer Profile (ICP)

A data-backed definition of the highest-value customer segment.

##### Includes

- Demographic indicators
- Purchasing behavior
- Promotional sensitivity
- Retention characteristics
- Category preferences

##### Business Use Cases

- Paid advertising targeting
- CRM segmentation
- Email marketing personalization
- Customer acquisition optimization

---

## 📊 Key Deliverables

### Analytical Deliverables

- Customer Segmentation Model
- Cohort Retention Analysis
- Promotional Dependency Assessment
- Geographic Opportunity Analysis
- Product Category Funnel Analysis

### Business Deliverables

- Executive Power BI Dashboard
- Promotional Sunset Strategy
- Ideal Customer Profile (ICP)
- Margin Protection Recommendations
- Retention Growth Framework

---

## 🚀 Getting Started

### Prerequisites

- Python 3.13+
- Jupyter Notebook
- Power BI Desktop
- PostgreSQL, MySQL, or BigQuery

### Installation

#### 1. Clone the Repository

```bash
git clone https://github.com/Aedityaa/SQL-Project.git
cd customer-retention-project
```

#### 2. Launch the Data Engineering Notebook

```bash
jupyter notebook notebooks/customer_retention_analysis.ipynb
```

Use the notebook to:

- Explore customer metrics
- Review feature engineering logic
- Perform exploratory data analysis

#### 3. Explore Dashboard Visualizations

Open the `.pbix` file located inside the `dashboards/` directory using Power BI Desktop.

Dashboard functionality includes:

- Interactive filtering
- Customer segmentation exploration
- Retention analysis
- Geographic drilldowns
- Product category insights

#### 4. Review Strategic Recommendations

Navigate to the `presentation/` directory to access:

- Executive slide deck
- Promotional Sunset Playbook
- Retention strategy recommendations
- Ideal Customer Profile documentation

---

## 📈 Expected Business Impact

By implementing the recommendations generated from this project, the brand can:

- Reduce promotional dependency
- Improve gross margins
- Increase customer lifetime value (CLV)
- Strengthen customer retention
- Improve marketing efficiency
- Scale acquisition using data-backed customer profiles

---

## 🏆 Project Outcome

This project demonstrates how SQL-driven analytics, customer segmentation, and business intelligence tools can transform customer data into measurable strategic advantages.

Rather than relying on intuition, the organization gains a repeatable framework for:

- Retention optimization
- Promotional management
- Customer value identification
- Geographic expansion planning
- Margin protection

The result is a more sustainable and profitable growth strategy built on customer behavior data.
