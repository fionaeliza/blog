---
layout: post
title: "Opening a CSV in Python Pandas"
date: 2026-12-15
tags:
  - Module1
---

## Opening a CSV in Python Pandas

In this post, I'll walk through how to open a CSV file using Python and pandas.

<!--more-->

## Getting Started

First, we need a directory to contain both our CSV file as well as our Python file. For this exercise, I have created a folder called Module1 containing two files:
- FionaDean_Module1.py
  - Our Python script, which will contain the code for this exercise.
- MyData.csv
  - The CSV file containing the data we'll be working with.

Keeping both files in the same directory makes things easier because we can reference the CSV file by its name rather than its full file path.

![Directory]({{ '/photos/Module1/Directory.png' | relative_url }})

We can make use of any IDE we would like, but I have downloaded Anaconda and I am using Spyder. I recommend it only because we are doing some data analytics. Opening Spyder we can see on the top left a blank .py file. As needed, you can also navigate to File > New File. Save the new file with the appropriate title and ensure the Save as type is Python Files, or the extension is .py

![Spyder_newfile]({{ '/photos/Module1/Spyder_newfile.png' | relative_url }})

The below code should be in the .py file. Notice, I have included the full path to the CSV file. If your .py file is not in the same directory, you should use the full path. Otherwise you can simply put “MyData.csv” instead of the full path.


```
"""
Created on Tue Dec 15 13:50:07 2026

@author: deanf
"""

#######################
## Module 1 Exercise Using Python
## Fiona Dean
## deanf@oregonstate.edu
#######################

import pandas as pd

## Ensure either .py file is in same directory as MyData.csv
## or alternatively, use full path like below
df = pd.read_csv(r"C:\Module1\MyData.csv")

# df is now a dataframe containing the contents of MyData.csv
# print the list of column names from the df
print(df.columns.to_list())

# get the list of columns with a longer than 6 char name
to_delete = []
for col in df.columns.to_list():
    if len(col) > 6:
        to_delete.append(col)

# delete the columns that have a longer than 6 char name
df = df.drop(columns=to_delete)

# print the df so you can see the changes. Longer column names do not exist.
print(df)
```
