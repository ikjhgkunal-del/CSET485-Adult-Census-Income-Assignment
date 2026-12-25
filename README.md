# Adult Census Income Analysis

For this CSET485 assignment, I used the [UCI Adult dataset](https://archive.ics.uci.edu/dataset/2/adult) to predict whether a person earned more than $50,000 a year. I compared linear and logistic regression, then looked at where the models made mistakes.

The logistic regression model made 681 high-confidence errors across 14,653 test cases. In 539 of those cases, the model put someone who earned over $50,000 in the lower income group. I also explored how leaving age out of the model affected the results and how changing the decision threshold affected error rates for men and women.

## Run the notebook

With Python 3.13 in a virtual environment, run these commands from the project folder.

```sh
python -m pip install -r requirements.txt
python -m jupyter notebook adult_income_analysis.ipynb
```

Run the [notebook](adult_income_analysis.ipynb) from top to bottom. It downloads the data from UCI, so you'll need an internet connection. The analysis uses a stratified 70/30 train-test split with a random seed of 836.
