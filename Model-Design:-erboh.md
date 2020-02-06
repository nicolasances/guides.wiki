This is a page to define the design of the `erboh` Model. 

## Important assumptions
* The model is only going to consider a month useful for training when **all the expenses of that month have been labeled**

## Training behaviour
The model is going to **react** to a `new-data-labeled` event. <br/>
*The event will have to specify which data has changed as part of its body*.<br/>
The model will **ignore the event** if all the data of the month hasn't been labeled. <br/>
To understand if the month is all labeled, it's going to **query the /expenses API**.

If all the data of the month has been labeled, the model will consider that month valid and will **start the retraining**. 

The first step is the **feature engineering**. <br/>
The model is going to load the last `n` months, where `n` is the number of months that are required for the feature engineering (the features are built looking `n` months back). <br/>
Once loaded it will engineer the features **only for the labeled month**<br/>
Those features will be **stored on a bucket** for the training step. 

The second step is the **training**. <br/>
That step is pretty straightforward: 
 * load the features from the bucket
 * train 

Use MLOps tooling to track the training and the new version of the model (which includes the features it trained on).

