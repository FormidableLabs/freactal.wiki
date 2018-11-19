State Engines will be exposed as a formal element of the Freactal system. 

They will have the following API:

* **state** the exposed value of the engine

* **actions** (formerly effects) methods that call into the state and change it

* **stateStream** an xStream that updates when the state changes

* **initialize** a promise hook that must be passed before actions can start or state can be expressed.

The state and actions will be exposed to consuming DOM trees. 

What this means is that it will be possible to inject classes that define exactly how the actions and states interact. Want to write a synchronous system? go ahead. Want to base state on a React component state and make all actions produce updates? why not. Want to create actions by calling curried chains on the state engine? sure. 

The idea is to allow for a more open architecture of states with a set of working defaults. As long as the stateStream updates after actions execute, all is good. 

Currently the state engine system is being generated at https://github.com/bingomanatee/freactal. Take a look. 