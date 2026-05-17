# CodeAlpha
The system builds dozens of unique Decision Trees at random checkpoints across subsets of the training data. Each tree establishes paths based on data thresholds (e.g., If Power > 150 BHP and Age &lt; 3 years, follow path A).  Aggregation: When a test record is submitted, every single decision tree in the forest calculates its own prediction. 
