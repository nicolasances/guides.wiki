This is a page to define the design of the `erboh` Model. <br/>
The `erboh` model classifies expenses as *monthly* expenses based on the historical data (looking at the time series and finding expenses that have some repetitive pattern)
<br/><br/>

<img src="https://github.com/nicolasances/guides/blob/master/img/toto-erboh/erboh.png" width="50%" align='left' />


Basic lifecycle of the model:
* The model needs a **first version v1 to be pre-trained on historical manually-labeled data**


* The model is going to **infer on all the historical data** and label it


* The user will have to **review** the labeling 


* The model is going to retrain only when a **significant amount of data has been changed by the user** - Significant amount to be defined

