# Predicting College Tuition in New York
Final Data Bootcamp Project for Richard Lin, Sahana Rodomar, and Celina Zhou

Link for original data: https://nces.ed.gov/ipeds/SummaryTables/price-trend (If you don't see any data, press the "Select Institutions" button)

## 1. Introduction
College keeps getting more expensive, and families have to plan for next year's price before it's announced. We wanted to see how well we could predict that. Our question: given a school’s tuition history, can you predict its in-state tuition next year?

We used 22 years of data (2002 to 2023) for 27 colleges in New York, 13 public and 14 private. We trained three models ourselves (linear regression, a random forest, and a neural network in PyTorch) and also tested a pretrained forecasting model from Hugging Face called Chronos-Bolt. We compared all of them to two baselines as well (% change is the same as the year before; tuition doesn’t change from the year before).

**Findings:** Our best-trained model, the random forest, was about as accurate as the baseline of "tuition will go up by the same percent as last year." It did better on private schools and worse on public schools. Every model kind of struggled with public schools because New York froze CUNY and SUNY tuition starting in 2020, which disrupted trends in the data. The pretrained Hugging Face model did the opposite. While the model’s predictions were close for public schools, it badly underestimated private schools because it predicted almost no increase.

## 2. Data
The data comes from IPEDS (the Integrated Postsecondary Education Data System), run by the National Center for Education Statistics. We downloaded the "Price Trend" summary table for a group of degree-granting 4-year New York schools in cities with more than 5000 students attending (filtered down because it was too big to be a searchable link on github). The data set has tuition and fees, room and board, books, and other costs for every year. The year means the start of the school year, so 2023 is 2023-24. 

**Cleaning:** The file has several rows per school and the years going across as columns. We pulled out the rows we needed (in-state tuition, out-of-state tuition, room and board) and reshaped them into one row per school per year. We dropped the CUNY Graduate Center because it was missing most of its data. Anything that had $0 room and board was changed to “missing”, since it means that the school doesn't have dorms. We also added a column for public vs. private, since the data didn't have one (but was useful for analysis).

**EDA Results:**

Private schools cost a lot more and went up more. From 2002 to 2023, the median private school went from $23,500 to about $60,000 (up about 156%), and the median public school went from $3,500 to about $7,450 (up about 113%).

**Median tuition**

Public and private schools raise prices in different ways. Private schools go up a little every year, usually 2% to 6%. Public schools jump around because the state budget decides how much CUNY and SUNY can charge. There were big jumps in 2003, 2009 and 2011, set increases of $300 a year through 2015 and $200 a year for 2017 to 2019, and then no increases at all after 2019 because of the tuition freeze.

**Yearly growth**

For private schools, last year's increase is a good clue for next year's. The correlation between this year's growth and next year's growth was about 0.42 for private schools, but about -0.11 for public schools, since a big public increase is usually followed by a flat year.

**This Year vs Next Year**

Tuition isn't the whole cost. At public schools with dorms, room and board costs about two to three times as much as tuition, so living on campus kept getting more expensive even during the freeze.

## 3. Models and Methods
Instead of predicting the dollar amount, we predict the percent change from this year to next year, then we use that percent change to predict next year’s price (predicted price = this year's price * (1 + predicted growth)). We did this because schools charge anywhere from $3,000 to $69,000, but their growth rates are on the same scale.

Our features: Everything comes from the dataset: this year's tuition growth, the growth one and two years ago, and whether the school is public.

Train and test split: We split by time, not randomly, so the model never gets to learn from the future. We trained on target years 2006 to 2018 (351 rows) and tested on 2019 to 2023 (135 rows).

**Simple guesses (baselines):**

  -No change: next year's price is the same as this year's.

  -Repeat last year: next year's increase is the same percent as this year's.


**Models:**

  -Linear regression

  -Random forest (300 trees)

  -Neural network in PyTorch (one hidden layer with 16 neurons, trained for 500 epochs)

  -Chronos-Bolt (Small), a pretrained forecasting model from Hugging Face


To measure error, we take how far off each predicted price is in dollars and average it. We also show the error as a percent of the price, since being off by $500 matters more for a $7,000 school than a $60,000 school.

## 4. Results
The random forest had the lowest average error in dollars, about $315 per school, slightly better than repeating last year's increase. It was the best method for private schools (0.98% off on average). But for public schools, every trained model did worse than the simple guesses, and just guessing "no change" was the most accurate (0.76%). Because missing on a cheap public school counts a lot in percent terms, the random forest's average percent error ends up higher than repeating last year. So which method is "best" depends on how you measure it.

Chronos, the pretrained model from Hugging Face, had the second-worst dollar error ($733), but it did well on public schools (1.03%), better than all three of our trained models and about the same as repeating last year. For private schools, it was the worst model (2.51%). The chart below shows why: for private schools, Chronos predicted increases of only about 1% a year, falling to slightly below zero for 2023, while real increases were 2% to 4%. For example, it guessed NYU's 2023 tuition would be $57,580, which is lower than NYU's 2022 price. So Chronos mostly predicts that next year's price will be about the same as this year's. That happens to work for public schools during the freeze, but not for private schools that go up every year. It was never trained on tuition, and with only about 20 yearly prices per school, it doesn't pick up the steady upward trend.

**Predicted vs actual**

In the training years, a flat year at CUNY or SUNY was usually followed by an increase, because the state kept approving raises. So the models expected an increase after public tuition went flat in 2020. But New York froze tuition, so it stayed flat. Nothing in the price data tells a model that the rules changed, which is why "no change" was the best guess for public schools.

## 5. Conclusion and Next Steps
Our main takeaway is that a school's own recent price increases are the best predictor of its next one. Our trained models were about as good as simply repeating last year's increase. They did a bit better for private schools, where prices go up steadily, but they couldn't predict the public school tuition freeze, since tuition is decided by college boards and the state government. The pretrained Hugging Face model didn't fix this. It predicted prices would stay about flat, which worked for public schools during the freeze but missed the steady increases at private schools. A model trained on our own data did better than a general-purpose model that was never trained on tuition.

**Next steps:**

  -We can add data on how prices get set. A column for whether CUNY and SUNY tuition was -frozen that year, plus things like enrollment, endowment, and state funding, would let the model see policy changes.

  -Our data is a little outdated. We could try predicting 2024-25 tuition for every school and check it against the real prices.

  -Our data could also include more schools since 27 schools in one state is a small sample. Using schools from other states would give the models more examples, including states that didn't freeze tuition.

  -We can try to predict net price rather than just the sticker price since most students don't pay the sticker price. IPEDS also has the average price after financial aid, which matters more to families.

  -Total cost can also be predicted. Room and board went up faster than tuition after 2020, so total cost would give a fuller picture.
