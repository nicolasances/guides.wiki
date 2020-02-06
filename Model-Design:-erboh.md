This is a page to define the design of the `erboh` Model. 

## Important assumptions
* The model is only going to consider a month useful for training when **all the expenses of that month have been labeled**

## Training behaviour
The model is going to **react** to a `new-data-labeled` event. <br/>
*The event will have to specify which data has changed as part of its body*.<br/>
The model will **ignore the event** if all the data of the month hasn't been labeled. <br/>
To understand if the month is all labeled, it's going to **query the /expenses API**.

If all the data of the month has been labeled, the model will consider that month valid and will **start the retraining**. 
