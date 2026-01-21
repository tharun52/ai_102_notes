#  types of classification projects

- **Single label classification** - you can assign only one class to each file. 
- **Multiple label classification** - you can assign multiple classes to each file. 

![image](https://learn.microsoft.com/en-gb/training/wwl-data-ai/custom-text-classification/media/single-multiple-graphic-small.png)


### different kinds of errors:
- False positive - model predicts _x_, but the file isn't labeled _x_.
- False negative - model doesn't predict label _x_, but the file in fact is labeled _x_.

### metrics:
- **Recall** - Of all the actual labels, how many were identified; the ratio of true positives to all that was labeled.
- **Precision** - How many of the predicted labels are correct; the ratio of true positives to all identified positives.
- **F1 Score** - A function of _recall_ and _precision_, intended to provide a single score to maximize for a balance of each component

## Azure Language project life cycle

![image](https://learn.microsoft.com/en-gb/training/wwl-data-ai/custom-text-classification/media/classify-development-lifecycle-small.png)

