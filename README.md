# Reading the Fed: FOMC Minutes as Data

## Objective

I used natural language processing to analyze how the Federal Reserve's language, sentiment, and uncertainty changed over time.

## Methodology

- Loaded 243 FOMC meeting minutes from February 2, 2000, to July 29, 2026.
- Cleaned the text by converting it to lowercase, removing non-letter characters and stop words, and lemmatizing words.
- Built a TF-IDF matrix with 243 documents and 5,000 terms.
- Calculated net sentiment and uncertainty using short word lists inspired by Loughran-McDonald.
- Plotted sentiment and uncertainty over time alongside four major economic events.
- Wrote a `tfidf_score()` function and verified its results.
- Applied TruncatedSVD and K-Means clustering.
- Compared sentiment before and after March 2020 using box plots.

## Key Findings

- The highest average TF-IDF terms included messrs, july, loan, january, and october.
- Mean net sentiment was 0.007020, and mean uncertainty was 0.021718.
- The most negative meeting was December 16, 2008.
- Across the four marked events, average sentiment was negative in 2008 and 2020 but positive in 2013 and 2022.
- The TF-IDF score for coronavirus in the March 15, 2020 meeting was 0.01852.
- K-Means produced three clusters with a silhouette score of 0.167. One cluster contained 27 meetings, mostly held at the beginning of each year.
- After March 2020, mean net sentiment decreased from 0.008107 to 0.003127, while mean uncertainty decreased slightly from 0.021894 to 0.021087.
