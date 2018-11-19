This is a deeper log for the Freactal documentation. I will be moving more of the freactal documentation here and off the readme. 

* Roadmap

* Establish a streaming store based on xStream
  This will create a trackable flow of information from store to store as well as the possibility for stores to 
  provide data outside of the heirarchy. I.e., stores can send data down the DOM heirarchy but they can also be 
  independant providers that are generated outside the DOM and inject their state into components with their own
  contexts. 

* Establish a full exposure of state and effects(=> actions) for each action
  Each action will have access to 