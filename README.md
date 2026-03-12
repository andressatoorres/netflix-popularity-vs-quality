# Netflix: Popularity vs Quality

## 📝 Introduction

This project was developed as the final project for the **Ironhack Data Analytics Bootcamp**.

The objective of this study is to analyze whether the most popular titles on Netflix are also the highest-quality ones. Using data from multiple sources, the project investigates the relationship between popularity, audience ratings, and industry prestige indicators such as major awards.

Through this analysis, the project explores how a global streaming platform balances large-scale content production, audience engagement, and critical recognition.

---

## 🎯 Scope of the Task

This project includes the following analytical steps:

- **Dataset Integration:** Combined six datasets including Netflix catalog data, IMDb ratings and votes, TMDb metrics, and major award datasets (Oscars, Emmys, and Golden Globes).
- **Data Cleaning:** Removed duplicates, handled missing values, standardized title formats (lowercase and punctuation removal), and applied fuzzy matching to connect titles across datasets.
- **Feature Engineering:** Created award indicators (Oscar, Emmy, and Golden Globe winners) and defined popularity tiers based on vote distribution.
- **Exploratory Data Analysis (EDA):** Investigated the relationship between popularity metrics and quality indicators.
- **Statistical Testing:** Applied hypothesis testing to evaluate whether award-winning titles show significantly higher ratings.
- **Cross-Platform Validation:** Compared IMDb and TMDb metrics to confirm consistency in audience perception of quality.

**Data Coverage:** Most datasets include titles and awards information up to **2020**.

---

## 📊 Methodology

The analysis focuses on two main dimensions:

### Popularity Metrics
- **IMDb Votes:** Long-term audience engagement measured through the number of votes accumulated over time.
- **TMDb Popularity:** A dynamic metric that reflects current audience interest and platform traction.

### Quality Metrics
- **IMDb Score:** Audience rating representing perceived quality.
- **TMDb Score:** Additional rating metric used for cross-platform validation.

The project also evaluates the impact of **industry awards**, using Oscar, Emmy, and Golden Globe datasets as indicators of prestige and critical recognition.

---

## 🔍 Key Insights

### 1. Popularity vs Quality

The analysis shows a **weak positive correlation (0.19)** between IMDb votes and IMDb score.  
This indicates that highly popular titles are not necessarily the highest-rated ones. Popularity and quality represent different dimensions of success within the streaming catalog.

### 2. The Prestige Effect

A statistical comparison between **Oscar-winning and non-winning titles** reveals a significant difference in ratings (**P-value: 7.37e-14**).  
Award-winning titles consistently show higher ratings, suggesting that industry awards act as strong indicators of critical quality.

### 3. Cross-Platform Consistency

The correlation between **IMDb scores and TMDb scores (0.57)** shows moderate agreement between platforms. This indicates that audience perception of quality is relatively consistent across different rating systems.

### 4. Production Dynamics

Countries with large film industries tend to produce the highest-rated masterpieces, but their large production volume also introduces greater variability in ratings. In contrast, smaller markets often release fewer titles while maintaining higher average score consistency.

---

## 📈 Visualization

The results of this analysis are presented in an interactive Tableau dashboard.

The dashboard includes:
- Popularity vs Quality correlation analysis
- Award impact on ratings
- Cross-platform rating validation
- International production comparisons

🔗 **Tableau Dashboard:**  
[https://public.tableau.com/app/profile/andressa.andrade/viz/Livro1_17733133995490/Painel1?publish=yes]

---

## 🛠 Tools & Technologies

- **Python**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Seaborn**
- **Tableau**

---

## 📂 Data Sources

All datasets were obtained from **Kaggle** and include:

- Netflix Movies and TV Shows dataset
- IMDb ratings and votes dataset
- TMDb popularity and rating dataset
- Oscar Awards dataset
- Emmy Awards dataset
- Golden Globe Awards dataset

These datasets were integrated and cleaned to build a unified analytical dataset.

---

## 📌 Conclusion

The results show that **popularity and quality represent different dimensions of success within the Netflix catalog**.

While highly visible titles attract significant audience engagement, award-winning content and highly rated international productions contribute strongly to the perceived quality of the platform.

These findings suggest that a strong streaming catalog benefits from balancing **popular titles, prestigious award-winning films, and diverse international productions**.

---

## 👩‍💻 Andressa Andrade

Data Analytics Final Project – Ironhack Bootcamp
