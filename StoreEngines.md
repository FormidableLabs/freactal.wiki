Store Engines have the following signature:

* **state**: a property of the current store's state. Ideally an object. 
* **actions**: a collection of mutator functions that take in the engine and arguments and return a mutated state.
               Actions can also return a promise, as they are wrapped in a promise structure. 
* **subscribe**: a method to subscribe (RxJS) to the changes of the state data. 

*Everything else about the store engine is optional.* 

Want to point the store to a Component state? go to town. 
Want to point the store to a REST interface? why not. 
Want to store state in localStorage/sessionStorage? Sounds good. 

Stores can be bound in the React Tree and inherit down the DOM, overriding parent styles -- this is the default model of Freactal. However they can also be kept separate from the DOM tree and broadcast across the tree as their states change. 

States can be combined using the StoreReducer class; this is the mechanic that allows context inheritance to work. 
But you can also create discrete stores that manage specific spheres and blend them into a shared state, a la Redux reducers. 