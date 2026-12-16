---
layout: page
title: "Digital Behavior and Human Well-Being"
permalink: /digitalbehaviorproject/
---
By Fiona Dean
deanf@oregonstate.edu

## Table of Contents

1. [Introduction](#1-introduction)
2. [Analysis](#2-analysis)
   - [About the Data](#about-the-data)
   - [Variables and Types](#variables-and-types)

---

# 1. Introduction

This project will investigate the relationships between social media engagement, screent time, stress and self-reported happiness using data science methodologies. The analysis will evaluate the dataset and move through the various lifecycle stages in data science:
- Dataset Evaluation
- Data cleaning and preparation
- Exploration
- Statistical Investigation
- Visualizations

Social media has become an integral part of everyday life, influencing how we communicate, access information, and interact with others. While these platforms provide opportunities for social connection, questions remain about how digital engagement relates to mental health and overall well-being. Understanding these relationships is important not only for individual users but also for researchers, healthcare professionals, and organizations interested in promoting healthier digital habits. Factors such as sleep quality, physical activity, and time spent away from social media may also contribute to differences in reported happiness. By examining these variables together, this project will explore whether identifiable patterns exist across different demographic groups and social media platforms. It is important to recognize that statistical associations do not necessarily establish causation, as multiple factors may influence an individual's well-being. This analysis will therefore focus on identifying meaningful relationships while acknowledging the limitations of the available data.

This report will help to identify and document whether measureable differences in social media usage are associated with higher levels of stress and variations in reported happiness levels. Additional analysis will include such things as stress levels, demographic characteristics and other available variables. Rather than assuming that social media has either a positive or negative effect on well-being, this investigation will take an eveidence-based, exploratory approach. Findings will be evaluated within the context of the dataset, biases will be discussed, as well as a distinction between correlation and causation. Ultimately we hope the project will translate the data into meaningful insights about digital behavior and mental health. The analysis will also explore how lifestyle factors, including sleep quality and physical activity, relate to reported happiness. Examining these variables together may reveal patterns that would otherwise be overlooked when evaluating social media usage independently.

![Social Media]({{ '/photos/Module1/social_media_mental_health.png' | relative_url }})

*Figure 1. Social media and digital art: Exploring social issues.*

**Source:** Easy-Peasy.AI. (2024, March 21).
*Social media and digital art: Exploring social issues*
[AI-generated image].
[View original image](https://easy-peasy.ai/ai-image-generator/images/exploring-social-issues-digital-art-social-media).
Licensed under CC BY 4.0.

## Research Questions

1. What relationship, if any, exists between daily social media usage and self-reported happiness?
2. Is increased screen time associated with higher reported stress levels?
3. What is the relationship between self-reported stress and happiness?
4. How do social media usage patterns differ across age groups and genders?
5. Are certain social media platforms associated with higher levels of reported happiness?
6. Does the relationship between screen time and happiness vary across age groups and genders?
7. Which variables exhibit the strongest statistical associations with self-reported happiness?
8. Is the number of days spent without social media associated with differences in stress levels or happiness?
9. Can combinations of behavioral and demographic variables help distinguish between the dataset's three happiness categories?
10. What relationships exist between exercise duration, sleep quality, and self-reported happiness?

---

# 2. Analysis

## About the Data

[Original Dataset](https://drive.google.com/file/d/1qwXLtewPRsBayPYZ2Zq8IBdzsNdbkJS4/view?usp=sharing)

[Original Dataset Description](https://drive.google.com/file/d/1T5zyTzOwAh31l7_YvW6_LOVS7Ap-26sM/view)

### Variables and Types

The dataset contains nine descriptive variables and one label. Each variable is classified as quantitative or qualitative based on the type of information it represents.

| Variable | Type | Description |
|---|---|---|
| `User_ID` | Qualitative | A unique identifier assigned to each individual in the dataset. Each identifier begins with the letter "U" followed by three digits. It does not represent a numerical measurement. |
| `Age` | Quantitative | Represents an individual's age in years as a numerical value. This variable may help identify differences across age groups. |
| `Gender` | Qualitative | Represents an individual's self-identified gender. Values are categorical and have no inherent numerical order. This variable may help identify demographic differences. |
| `Daily_Screen_Time_hrs` | Quantitative | Measures the average number of hours an individual spends using social media on days when they are active. Individuals may not use social media every day. This variable provides a measure of daily engagement on screens. |
| `Sleep_Quality_1_10` | Qualitative | Represents an individual's self-reported sleep quality on a scale from 1 to 10. A rating of 1 indicates the worst sleep quality. This variable may help identify relationships between sleep quality and digital behavior. |
| `Stress_Level_1_10` | Qualitative | Represents an individual's self-reported stress level on a scale from 1 to 10. A rating of 1 indicates the least stress. This variable may help identify relationships between perceived stress and social media engagement. |
| `Days_Without_Social_Media` | Quantitative | Represents the average number of days per week an individual intentionally avoids social media. Values range from 0 to 7. This variable measures how frequently individuals take breaks from social media. |
| `Exercise_Frequency_week` | Quantitative | Measures the number of hours an individual spends exercising during an average week. Although the variable name suggests frequency, the measurement represents exercise duration rather than the number of exercise sessions. This variable may help identify relationships between physical activity and reported well-being. |
| `Social_Media_Platform` | Qualitative | Identifies the specific social media platform associated with an individual. Platform names represent distinct categories without order. This variable allows comparisons of digital behavior and well-being across different platforms. |
| `Happiness_Index_3highest` | Qualitative | **Dataset label (target variable).** Classifies individuals into three happiness categories: 1 (least happy), 2 (intermediate), and 3 (most happy). These ordered categories represent relative happiness levels rather than continuous numerical measurements. |

