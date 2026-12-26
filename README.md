# Can you tell the star rating from the review?

Using **74,621 Calgary reviews**, I tested how often a model could tell whether the writer gave a business four or five stars. A random forest got it right 83.5% of the time from the words alone.

![Test accuracy with and without reader votes. The random forest rose from 83.5% to 84.2%, the decision tree from 75.4% to 75.5%, and both Naive Bayes scores rounded to 82.2%.](docs/figure.png)

[Scores (CSV)](docs/figure.csv) · [Text analysis notebook](text%20mining%20code.ipynb)

## What would we know on publication day?

Readers can mark a review as “useful”, “funny” or “cool”. Those votes accumulate after publication. A model that uses them has information it would lack the moment a review goes live.

The best score with reader votes was 84.2%. The two random forest runs also tested different numbers of trees, so the 0.7 percentage point gap cannot be attributed to the votes alone.

## How I measured it

I grouped one to three stars together and four to five together. The filtered sample covers 2010–19. The notebook uses a 2,500-word vocabulary and reserves 20% of reviews for testing. It builds the vocabulary before the split, and reviews of the same business can appear on both sides. The scores describe this particular split.
