
Here is an example session demonstrating the "group" API.

```
[Dejavu]

[system] » √  success   Ready

i› javascript
Javascript mode on. Type code to evaluate, end with 'exit'.
i› js: n = new cn.Consnet({enableLog: true})
Consnet {
  net: { pair: {}, left: {}, right: {}, value: {} },
  enableLog: true
}

i› js: n.linkItemsToGroup("family", "Member", ["dad", "mum", "sis", "bro"])
undefined

i› js: n.linkItemsToGroup("friends", "Member", ["dog", "cat", "sis", "bro"])
undefined

i› js: n.findItemsInGroupsIntersection([{group:"family", linkType:"Member"}, {group:"friends", linkType:"Member"}])
[ 'sis', 'bro' ]

i› js: n.findItemsInGroupsUnion([{group:"family", linkType:"Member"}, {group:"friends", linkType:"Member"}])
[ 'dad', 'mum', 'sis', 'bro', 'dog', 'cat' ]

i› js: n.findItemsInGroup("family", "Member")
[ 'dad', 'mum', 'sis', 'bro' ]
```