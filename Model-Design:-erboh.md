This is a page to define the design of the `erboh` Model. 

## Important assumptions
* The model is only going to consider a month useful for training when **all the expenses of that month have been labeled**

### General architecture
The model will have:
 * a **features store** where its going to store computed features 

### Overall functioning
The model is going to **init** itself when it finds out that the **features store is empty**. To init itself it's going to: 
 * get all the data from the `/expenses` API
 * store it in the features store without any labeling
