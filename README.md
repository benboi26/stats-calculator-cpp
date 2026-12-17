# CMD Stat: A Command-Line Statistics Calculator (C++)

A menu-driven statistics tool that reads data from text files and does both **univariate** and **bivariate** (regression) analysis. It was our final project for **Engineering Data Analysis (ENGG 21)** at Ateneo de Manila University (July 2019).

## Features

**Univariate data** (sample or population):
- Mean, median, mode (finds multiple modes too)
- Variance and standard deviation
- Minimum and maximum

**Bivariate data** (from one file with X/Y pairs, or two separate files):
- Least-squares regression line: `y = mx + b`
- Correlation coefficient (r) and coefficient of determination (r²)
- Residual table with SSE and SST for every point
- Checks the input, e.g. uneven X/Y counts or files that can't be opened

## Run it

```bash
g++ -o stats stats_calculator.cpp
cp sample-data/*.txt .
./stats
```

Type file names without `.txt`, and enter `.` at any file prompt to exit.

### Example: bivariate regression on `bivariate_example.txt`

```
The line equation of the regression is y = 0.903643 x + 3.82963
The Correlation Coefficient (r) = 0.955479
Coefficient of Determination (r^2) = 0.912941
```

I checked these against NumPy's `polyfit` / `corrcoef`, and they match.

### Example: univariate (sample) on `univariate_x.txt`

```
Mean: 33.4545
The median is 36
The modes are: 36 39
Variance of the Data is: 129.756
Standard Deviation is: 11.391
```

## Notes

- Originally written for Windows (it uses `system("CLS")`). On macOS/Linux it still works, but you'll see a harmless "CLS: not found" message.
- Code is kept as written in 2019. The one change is that a few functions that only print results now return `void`, so the program runs on modern compilers.

## Team

John Benedict Azarcon, with teammates AJ and Alex.
