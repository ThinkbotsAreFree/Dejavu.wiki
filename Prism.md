Here is the skeleton of a minimal prism, which does nothing.

```javascript
function(states, effect) {

    return {
        state:  states[0],
        effect: effect,
    };
}
```

`states` is an array of the state object's history. `states[0]` is the current state, `states[1]` is the previous one, ...etc.

`effect` is a temporary object that's received from the previous prism in the behavior chain, and that's sent to the following prism, to convey information about the current behavior. That's how a prism can influence the ones that come after it.