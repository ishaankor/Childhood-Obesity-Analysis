# Childhood Obesity Analysis: Understanding Key Factors Influencing BMI in American Youth (2019-2023)

## 🎯 Project Overview

This exploratory data analysis (EDA) project investigates the key factors influencing childhood obesity among American children aged 10-15 years between 2019 and 2023. Using comprehensive national health survey data, we examine how household characteristics, socioeconomic factors, and family dynamics correlate with BMI classifications in this critical developmental age group.

## 📊 Research Question

**What are the key factors influencing childhood obesity for ages 10-15 between 2019 and 2023, based on BMI classifications and household characteristics such as family poverty ratio, food situation, and family size?**

## 🔬 Hypothesis

Child obesity for children aged 10-15 is strongly related to family attributes, including family poverty ratio, food security, and family size. Children living in poor families or food-insecure families have a greater probability of having a high BMI status (overweight/obese) due to less availability of healthy food and more consumption of processed or high-energy food.

## 📈 Dataset

**NSCH Topical Dataset (2019-2023)**
- **Source**: National Survey of Children's Health (NSCH) via U.S. Census Bureau
- **Total Observations**: 232,367 across all years
- **Final Sample**: 66,634 observations (after filtering for age 10-15 and removing NAs)
- **Variables**: 530+ variables including:
  - `BMICLASS`: BMI percentile classifications (underweight, normal, overweight, obese)
  - `fpl_i1`: Family Poverty Level ratio
  - `foodsit`: Food security situation (1-4 scale)
  - `famcount`: Family size
  - `physactiv`: Physical activity levels
  - Demographics: age, height, weight, birth year

## 🔍 Key Findings

### 1. **BMI Trends Over Time**
- Average BMI showed a parabolic pattern, peaking in 2021 (likely COVID-19 impact)
- Gradual decrease towards 2023 across all demographic groups

### 2. **Food Security Impact**
- **Counterintuitive finding**: Households with better food security (foodsit = 1.0) showed higher average BMI
- Children from food-insecure households (foodsit = 4.0) had lower average BMI
- Weak positive correlation (0.16) between BMI and food situation

### 3. **Socioeconomic Factors**
- **Family Poverty Ratio**: Weak negative correlation (-0.16) with BMI
- Higher income families paradoxically showed slightly higher BMI values
- Strong negative correlation (-0.38) between poverty ratio and food security

### 4. **Age and Development**
- **Moderate positive correlation (0.23)** between age and BMI
- Older children (14-15) consistently showed higher BMI values
- Reflects normal developmental changes during puberty

### 5. **Physical Activity**
- **Weak negative correlation (-0.16)** between physical activity and BMI
- More active children tend to have lower BMI values

## 📋 Project Structure

```
├── ProjectProposal_Group166_WI25.ipynb     # Initial project proposal
├── DataCheckpoint_Group166_WI25.ipynb     # Data cleaning and preparation
├── EDACheckpoint_Group166_WI25.ipynb      # Exploratory data analysis
├── FinalProject_Group166_WI25.ipynb       # Complete analysis and conclusions
├── nsch_2019e_topical.dta                 # NSCH 2019 dataset
├── nsch_2020e_topical.dta                 # NSCH 2020 dataset
├── nsch_2021e_topical.dta                 # NSCH 2021 dataset
├── nsch_2022e_topical.dta                 # NSCH 2022 dataset
├── nsch_2023e_topical.dta                 # NSCH 2023 dataset
└── README.md                               # Project documentation
```

## 🛠️ Methodology

1. **Data Integration**: Combined 5 years of NSCH data (2019-2023)
2. **Age Filtering**: Focused on children aged 10-15 years
3. **Data Cleaning**: Removed observations with missing values in key variables
4. **Correlation Analysis**: Examined relationships between BMI and household factors
5. **Trend Analysis**: Tracked changes over time and across demographic groups
6. **Visualization**: Created comprehensive plots showing BMI trends by various factors

## 📊 Key Visualizations

- **Trend Analysis**: Average BMI changes over 2019-2023
- **Food Security Impact**: BMI stratification by food situation categories
- **Age Development**: BMI variations across ages 10-15
- **Correlation Heatmap**: Relationships between all key variables

## 🔮 Implications & Future Work

### Key Takeaways:
- Correlation does not establish causality in childhood obesity factors
- Socioeconomic relationships with BMI are more complex than initially hypothesized
- COVID-19 pandemic significantly impacted childhood BMI trends in 2021
- Age and developmental stage are significant factors in BMI variation

### Future Research Directions:
- Investigate causal mechanisms behind counterintuitive food security findings
- Examine regional and demographic disparities in more detail
- Analyze post-pandemic recovery patterns in childhood BMI
- Study intervention effectiveness across different socioeconomic groups

## 📚 References

1. Centers for Disease Control and Prevention. (2022). *Childhood Obesity Facts*
2. Ogden CL, et al. Trends in Obesity Prevalence Among Children and Adolescents in the United States, 1988-1994 Through 2013-2014. JAMA. 2016
3. Whitt-Glover, Melicia C., et al. "Disparities in Physical Activity and Sedentary Behaviors among US Children and Adolescents." *Journal of Public Health Policy*, 2009

---

*This project was completed as part of COGS 108 at UC San Diego, Winter 2025. The analysis provides valuable insights into the complex factors influencing childhood obesity in the United States.*
