This is a page to define the design of the `erboh` Model. <br/>
The `erboh` model classifies expenses as *monthly* expenses based on the historical data (looking at the time series and finding expenses that have some repetitive pattern)
<br/><br/>

# How does it work? 
<img src='https://github.com/nicolasances/guides/blob/master/img/toto-erboh/erboh-flow-1.png' align='left' /> <br/>
When the `expenses` microservice starts up, it will **post a message** on a topic that `erboh` listens to, to **request a first batch inference on all the data**. 

`erboh` will infer the `monthly` attribute on all the expenses that **have no monthly attribute set**. 