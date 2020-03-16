Here is a skeleton of a minimal prism, which does nothing.

```javascript
effect = {}

function prism(consnet, effect) {

    return effect;
}
```

`consnet` is the system main memory.

`effect` is a temporary object that's received from the previous prism in the behavior chain, and that's sent to the following prism, to convey information about the current behavior. That's how a prism can influence the ones that come after it.