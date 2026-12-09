Gender patterns in migration from India
================

# Introduction

Millions of Indians move abroad with a hope of better opportunities,
financial security and a new life. But when it comes to choosing a
destination, men and women seem to be taking very different routes.

**Read the full story here:** [English](https://www.dw.com/a-xxx) \|
[Hindi](https://www.dw.com/a-xxx)

**Analysis:** [Kira
Schacht](https://www.dw.com/en/kira-schacht/person-46893544)

**Reporting:** [Shivangi
Saxena](https://www.linkedin.com/in/shivangi-saxena-167979173/)

- `analysis.Rmd` is the main file that contains the R code for the
  analysis
- `data/...` contains the raw data files used in the analysis, as well
  as the output data

# Read data

Source Dataset: [UN Population Division: International Migrant Stock
2024](https://www.un.org/development/desa/pd/content/international-migrant-stock)

Definition of international migrants used in this dataset:

*“From a statistical perspective, international migrants are defined by
the intersection of two key dimensions: space and time. To be considered
an international migrant, a person must have moved across an
international border11 and changed his or her country of residence
(United Nations, 1998, 2020a, 2021). In addition, a threshold, usually
of 12 months, is used to specify the amount of time a person must have
lived continuously in another country to be considered a migrant (United
Nations, 2021).12 The statistical definition of an international migrant
makes no reference to the reason for migration or to the legal
immigration status of persons changing their country of residence.”*

Source: [UN DESA: International Migration and Sustainable Development,
2024](https://desapublications.un.org/publications/international-migration-and-sustainable-development)

Further data sources:

- India population figures: [World Population Prospects: The 2024
  Revision: Total population by sex, via UN Data
  Portal](https://population.un.org/dataportal/data/indicators/49/locations/356/start/1990/end/2025/table/pivotbylocation?df=401fcbbc-0a25-41b3-b77f-a60b9f5e6b87)
- Country codes and classifications: [UN Statistics Division: M49
  Classification](https://unstats.un.org/unsd/methodology/m49/)

# Analysis

## 1. Total number of migrants

| year |     male |  female | percent_female |
|-----:|---------:|--------:|---------------:|
| 1990 |  4004549 | 2570867 |             39 |
| 1995 |  4158802 | 2741426 |             40 |
| 2000 |  4712538 | 3066254 |             39 |
| 2005 |  5953539 | 3547134 |             37 |
| 2010 |  7841482 | 4509033 |             37 |
| 2015 |  9978198 | 5299065 |             35 |
| 2020 | 10671617 | 5861144 |             35 |
| 2024 | 11902243 | 6631602 |             36 |

Total number of international migrants from India by sex, 1990-2024

The total number of migrants from India is rising stronger than the
population in India:

- 18533845/6575416 = 2.818657 times as many migrants from India as in
  1990
- 1450935791/864972222 = 1.677436 times as many people in India as in
  1990

### Absolute number of migrants from India

![](analysis_files/figure-gfm/unnamed-chunk-3-1.png)<!-- -->

### Migrants compared to population of India

![](analysis_files/figure-gfm/unnamed-chunk-4-1.png)<!-- -->

## 2. Migration destination shares by country

## 3. All destinations 2024 by gender

Compare relative values of men and women (% of all migrants of each
gender) living in each country. This tells us whether a country is more
popular among female migrants or male migrants.

| destination_name     |  diff |
|:---------------------|------:|
| Chile                | -5.68 |
| Nepal                | -4.61 |
| Bangladesh           | -4.02 |
| Eritrea              | -2.67 |
| Guadeloupe\*         | -2.46 |
| China, Hong Kong SAR | -2.33 |

Top 10 most popular destination countries for female migrants from
India, 2024

Chile, for instance, is more then 5 times more popular among female
migrants than male (i.e., the share of female migrants who live in Chile
is \>5 times higher than the share of male migrants who live in Chile).

## 4. Top destination countries

### 4.1 Top countries 2024 by gender

| label_mobile                                         | male | female |
|:-----------------------------------------------------|-----:|-------:|
| United States of America                             | 0.14 |   0.23 |
| United Arab Emirates                                 | 0.19 |   0.15 |
| Pakistan                                             | 0.08 |   0.10 |
| Canada                                               | 0.04 |   0.08 |
| United Kingdom of Great Britain and Northern Ireland | 0.05 |   0.08 |
| Australia                                            | 0.04 |   0.06 |
| Kuwait                                               | 0.07 |   0.06 |
| Nepal                                                | 0.01 |   0.04 |
| Singapore                                            | 0.02 |   0.03 |
| Saudi Arabia                                         | 0.15 |   0.03 |

Top 10 most popular destination countries for migrants from India, 2024

### 4.2. Top destination countries over time

Get all-time top destinations: which countries have ever been in the top
5?

    ## [1] "Pakistan"                  "Saudi Arabia"             
    ## [3] "United Arab Emirates"      "United States of America*"
    ## [5] "United Kingdom*"           "Nepal"                    
    ## [7] "Kuwait"

How have the shares of these countries developed?

![](analysis_files/figure-gfm/unnamed-chunk-9-1.png)<!-- -->
