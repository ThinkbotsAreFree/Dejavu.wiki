Here is the skeleton of a minimal prism, which does nothing.

```javascript
function(state, effect, statesHistory) {

    return {
        state:  state,
        effect: effect,
    };
}
```

`statesHistory` is an array of the successive values of the state object. `statesHistory[0]` is the current state, as it was at the beginning of this mind step (before the prism chain). `statesHistory[1]` is the state as it was on the previous mind step, ...etc.

`state` is the current state, as altered by the prism chain up to now.

`effect` is a temporary object that's received from the previous prism in the behavior chain, and that's sent to the following prism, to convey information about the current behavior. That's how a prism can influence the ones that come after it.