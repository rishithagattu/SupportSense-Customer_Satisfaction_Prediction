# SupportSense | Customer Satisfaction Prediction Using Machine Learning

Does response time help identify dissatisfied customers after support replies? [Explore the notebook](SupportSense.ipynb) to follow the analysis from raw tickets to predictions.

## Results

Adding timing features raised mean validation accuracy from 61.1% to 74.1%. The model identified 57.7% of dissatisfied customers during validation, up from 16.2%. The selected model correctly classified 179 of 240 reserved tickets (74.6%).

![Five-fold validation metrics and permutation importance](results/comparison.png)

## How the comparison works

The [training data](data/train.csv) contains 1,200 synthetic support tickets. The target is `outcome`, where 0 means dissatisfied and 1 means satisfied.

The notebook reserves 240 tickets for testing. It compares two random forests on the same five folds of the remaining 960 tickets, fitting preprocessing separately within each fold.

- **Before** uses ticket, product and agent details.
- **After** adds response time, time from order to complaint, complaint hour and weekend status.

Mean validation accuracy selects the winner. Recall for class 0 measures the share of dissatisfied customers the model flags. The notebook refits the winner on all 960 training tickets and evaluates it on the reserved tickets.

## Run locally

From the repository root, use Python 3.12 and run the following commands.

```sh
python -m pip install -r requirements.txt
python -m jupyterlab SupportSense.ipynb
```

Choose **Run All** to regenerate the [results](results/), including the data audit, fold scores, model comparison, permutation importance, fitted pipeline and test predictions. No credentials or environment variables are required.

## Limitations

The synthetic ratings depend partly on waiting time by design. The comparison cannot establish that faster responses improve real customer satisfaction. Response time becomes available only after a reply. Validate on later, real tickets before using the model for follow-up decisions.

