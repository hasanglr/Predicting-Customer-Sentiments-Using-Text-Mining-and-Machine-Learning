# Can you tell the star rating from the review?

Using **74,621 Calgary reviews**, I tested how often a model could tell whether the writer gave a business four or five stars. A random forest got it right 83.5% of the time from the words alone.

![Test accuracy with and without reader votes. The random forest rose from 83.5% to 84.2%, the decision tree from 75.4% to 75.5%, and both Naive Bayes scores rounded to 82.2%.](docs/figure.png)

[Scores (CSV)](docs/figure.csv) · [Text analysis notebook](text%20mining%20code.ipynb)

## What would we know on publication day?

Readers can mark a review as “useful”, “funny” or “cool”. Those votes arrive after publication. I wanted to know how much accuracy I’d give up if I had to make a prediction the moment a review went live.

The best score with votes was 84.2%. The two random forest runs also tested different numbers of trees, so the 0.7 percentage point gap can’t be attributed to reader reactions alone.

## From words to stars

I grouped reviews of four or five stars together and put the rest in a second group. A three-star review can be lukewarm, so calling everything in that second group “negative” would be a stretch.

I used **scikit-learn** in Python to count words in each review. I ran a decision tree, **multinomial Naive Bayes** and a random forest with and without the vote counts. I set aside 20% of the 2010–19 sample for testing, keeping the balance of the two rating groups.

The notebook builds its 2,500-word vocabulary before splitting the data. Reviews of the same business can also end up on both sides. A tougher test would keep entire businesses out of training and build the vocabulary on the training reviews alone.
