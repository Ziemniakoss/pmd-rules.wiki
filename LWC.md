# DontUseCustomEvent

Avoid using default CustomEvent class. 
By using custom subclasses, like one showed bellow, you:
- define what events can be dispatched by component and what they can contain
- spend less time searching for event names
- enable autocompletion for event handlers

```js
// Example of event that holds list of accounts

/**
 * @augments {CustomEvent<schema.Account[]>}
 */
export class TestEvent extends CustomEvent {
	constructor(accounts) {
		super("name", {detail:accounts});
	}
}
```
## Using auto completion provided by custom subclasses

First, you need to generate proper jsconfig.json files.
You can do this manually or by using [plugin I wrote](https://github.com/Ziemniakoss/lwc-typings-generator).

After you generate (or create) jsonfig.json, in component that handles custom event use:

```js

class MyEventConsumer extends LightningElement {
    /**
     * @param {import("c/componentThatDispatchesEvent).EventClass} evt 
     */
    handleEvent(evt) {
        
    }
}
```
