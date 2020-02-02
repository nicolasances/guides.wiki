This is a description of the design used for MLOps in Toto.

![Image](https://github.com/nicolasances/guides/blob/master/img/toto-design-mlops/flow.png)

# The process
## Model Design
In the Model Design phase, I'm analyzing the data (mostly in notebooks), doing basic experimentation with ML algorithms and figuring out how to frame the solution to my problem. 

The output of this phase is usually: 
* Some **feature engineering code**
* The choice of the **best algorithm** for my problem, along with its hyperparameters
* *Sometimes* labeled data: in some cases I might start my problem with unlabeled data that I'll have to manually label. This means that I will have, at the end of the Model Design phase, a set of labeled data (not necessarily all my data, maybe just a subset of the full dataset)

## Model Engineering
![Image](https://github.com/nicolasances/guides/blob/master/img/toto-design-mlops/model-engineering.png)
I'm then re-engineering the feature engineering and the training into one or more Docker containers.

Note that the feature engineering is **performed on labeled data**, not on unlabeled. <br/>
This means that if I start with data that is not labeled, I'll have, at the end of my Model Design process, some manually labeled data: that will have to be the starting point of my first automated training. 

Out of the model engineering step I'm going to have: 
* **Labeled data**, that has to be saved to a Google Cloud bucket and **versioned*
* 