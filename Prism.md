Here is a skeleton of a minimal prism, which does nothing.

```javascript
data = {
    state:      {},
    history:    {},
    input:      {},
    output:     {},
    metaInput:  {},
    metaOutput: {}
}

function prism(data, effect) {

    return {
        effect: effect,
        state:  data.state
    };
}
```

`data.history` is an array of the successive values of the state object. `data.history[0]` is the state as it was at the beginning of this mind step (before the prism chain). `data.history[1]` is the state as it was on the previous mind step, ...etc.

`data.state` is the current state, as altered by the prism chain up to now.

`data.input` and `data.metaInput` are the lobule's input and meta-input for the current mind step.

`data.output` and `data.metaOutput` will be the lobule's output and meta-output for the current mind step.

`effect` is a temporary object that's received from the previous prism in the behavior chain, and that's sent to the following prism, to convey information about the current behavior. That's how a prism can influence the ones that come after it.