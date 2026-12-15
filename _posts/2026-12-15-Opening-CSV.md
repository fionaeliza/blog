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

{% include python/FionaDean_Module1.md %}

Once you have saved it with the appropriate name in Spyder it should look something like this. You can hit the green arrow Run button to run the program.

![Spyder_run]({{ '/photos/Module1/Spyder_run.png' | relative_url }})

After hitting run, in the bottom right corner you should see a Console window. If you do not, navigate to Window > Panes > IPython Console should be check boxed. You can see in the photo below our code ran. First it printed a list of the original columns. Then it printed the dataframe that we got after deleting the longer column names (> 6 characters).

![Spyder_console]({{ '/photos/Module1/Spyder_console.png' | relative_url }})

