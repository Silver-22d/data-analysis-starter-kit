# Guide 2: Setting Up Python and R

You do not need a powerful computer, or even a computer at all, to start. Free online tools let you run Python and R in your browser.

## Option A: Online (easiest, works on a phone or laptop)

**Python with Google Colab**

1. Go to colab.research.google.com and sign in with a Google account.
2. Create a new notebook.
3. In the first cell, type `print("Hello, data!")` and run it.

**R with Posit Cloud**

1. Go to posit.cloud and create a free account.
2. Create a new RStudio project.
3. In the console, type `print("Hello, data!")` and press Enter.

Free plans have usage limits, so check each site for current details.

## Option B: Install on your own computer

- **Python:** download from python.org
- **R:** download from r-project.org
- **RStudio Desktop** (a friendly editor for R): download from posit.co

## Your first test

Python:

```python
numbers = [50000, 60000, 55000, 58000, 900000]
print(sum(numbers) / len(numbers))
```

R:

```r
numbers <- c(50000, 60000, 55000, 58000, 900000)
print(mean(numbers))
```

Both should print 224600, the mean from Guide 1.

## Common problems

- **"Unexpected indent" in Python:** the code was pasted with extra spaces at the start of a line. Delete those spaces so every line starts at the left edge.
- **Nothing happens when you run a cell:** wait a few seconds, as the online tools can be slow to start.
- **Any other error message:** copy it and search for it, or ask for help in an Issue on this repository.

## Next guide

Guide 3: Loading and inspecting a dataset.
