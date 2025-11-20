
# **What skills matter most in the data world? **

This project analyzes real job-market data to determine which skills offer the strongest career value for analytics and data roles. Built as part of a learning project, it uses live job listings to evaluate which technologies and tools consistently provide the highest payoff in demand and salary.

**Dataset:** Extracted from [datanerd.tech](https://www.datanerd.tech)

---

## **Results Overview**

A custom metric called the **"Skill Influence Score"** combines normalized job demand and median salary to quantify how valuable each skill is for specific titles.

### 🥇 Python & SQL Lead Across Roles

Across top job titles in data, these two skills consistently score highest—whether the role is analysis-focused, engineering-driven, or research-oriented.

![](images/optimal_skills_3.png)

**🔢 Data Analysts:**
SQL dominates due to constant demand and strong salary benchmarks. Python adds versatility for automation and advanced reporting.

**💻 Data Engineers:**
Python ranks highest due to its role in pipelines, automation, and system design. SQL remains essential for database interaction.

**🧪 Data Scientists:**
Python leads due to ML and modeling workflows, while SQL remains key for data retrieval and preprocessing.

### **How Scoring Works**

#### Normalized Metric

This scales each skill relative to others in the same role:

$$
\text{Normalized Score} = \frac{\text{Value} - \text{Min Within Role}}{\text{Max Within Role} - \text{Min Within Role}}
$$

#### Skill Influence Score

A combined metric:

$$
\text{Skill Influence Score} = \text{Normalized Demand} \times \text{Normalized Salary}
$$

---

## **👀 Exploratory Insights**

### 🌍 Regional Distribution

* Majority of postings originate from the **US**
* Europe and India show strong growth
* South America & Africa are emerging markets

![](images/country.png)

### 🌐 Platforms Used for Hiring

* **LinkedIn** dominates listings globally
* **BeBee**, **Trabajo.org**, and others show strong regional traction
* **Indeed** and **Recruit.net** maintain wide reach

![](images/platform.png)

### 🧾 Job Title Breakdown

* Data Analyst roles appear most frequently
* Engineering & Science roles follow closely
* Senior roles exist but with smaller volume

![](images/job_titles.png)

---

## **🛠 Skill Landscape**

### Skill Frequency

* Python & SQL remain foundational
* AWS stands out among cloud tools
* Tableau & Power BI lead visualization tools

![](images/skill_count.png)

### Skills by Role

* SQL spans nearly every data role
* Python peaks in data science and ML-focused roles
* R remains relevant especially for research‐heavy positions
* BI tools matter for business-aligned jobs

![](images/skills_job_titles.png)

---

## **💸 Salary Insights**

### Salary Distribution

* Two major salary clusters exist: entry-mid and senior roles
* Higher-end salaries stretch past $200k, though uncommon

![](images/salary_year.png)

### Salary Transparency

* Most countries list salaries in less than 10% of postings
* Exceptions include Brunei and Bahamas, where transparency is higher
* US still exposes salary in only a small fraction of listings

![](images/salary_null.png)

### Salary by Job Title

* Senior engineering and science roles have the highest medians
* Analyst roles have lower average compensation
* Cloud engineering roles trail slightly behind core data science

![](images/salary_jobs.png)

### Salary by Skill

* Technologies like Spark, Java, and Snowflake command the highest pay
* High-demand skills like SQL don't always translate to top-tier salary
* Excel predictably ranks lowest

![](images/salary_skill.png)

---

## **🔝📊 Final Takeaways**

### Programming Skills

* **Python**: Most versatile and high-impact across domains
* **SQL**: Non-negotiable for nearly every data workflow
* **Java / Scala**: Strong for distributed systems & big data

### Cloud Skills

* **AWS** heavily aligned with engineering roles
* **Azure** favored by enterprises & software roles
* **Snowflake** rising rapidly for cloud analytics

### Visualization Skills

* **Tableau** widely used for storytelling & dashboards
* **Power BI** more common in business & consulting work

### Data Tools

* **Excel** still valuable for business analysis
* **Pandas** central to Python workflows

![](images/skill_mult.png)

---

📌 *Overall trend:* The strongest career advantage comes from pairing core programming skills (Python + SQL) with cloud expertise and visualization tools, while niche big-data technologies provide higher salary ceilings.

**Source:** [datanerd.tech](https://www.datanerd.tech)

---

