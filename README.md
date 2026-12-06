# Consumer Shopping Trends

This project was completed for STA 4200. We used a consumer shopping trends dataset to look at a few questions about how people shop online and in stores.

## Dataset

The data came from Kaggle: [Consumer Shopping Trends 2026](https://www.kaggle.com/datasets/sahilgod/consumers-shopping-trends-2026).

## Questions we looked at

- Is delivery fee sensitivity related to average online spending?
- Is the need to touch or feel a product related to average in-store spending?
- Are consumers equally likely to spend more online or in physical stores?

## What we found

- The analysis found a statistically significant correlation between delivery fee sensitivity and average online spending.
- The permutation test for need-touch-feel score and average in-store spending did not find a statistically significant relationship.
- For the comparison between online and in-store spending, the sign test gave a p-value of 0.0213. We rejected the null hypothesis; the results indicated that consumers were more likely to spend more in physical stores.

These results describe the dataset we analyzed. They do not necessarily represent every consumer or explain why someone chooses one shopping method over another.

## Methods and tools

We used R for the statistical analysis. The presentation discusses correlation testing, a permutation test, and a sign test.

## Limitations

The dataset does not include every factor that could affect shopping decisions. For example, income, individual preferences, and other parts of consumers' digital behavior were not included in the analysis. The methods also answer specific questions: a sign test looks at the direction of differences rather than their size, and Pearson correlation measures linear relationships.

## Team contributions

- **Zuwairiyah Bari:** Found the dataset, worked on the presentation slides, and analyzed Research Question 2 in R.
- **Nhien Phan:** Adjusted the presentation slides, helped with the presentation materials, and analyzed Research Question 1 in R.

## Presentation

The project presentation contains the full research questions, test setup, results, and discussion.
