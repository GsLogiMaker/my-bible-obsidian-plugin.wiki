MyBible provides a Javascript API for use with the templating language's `[js]` tag. Access the API by the `mb` module.
```javascript
let text = await mb.scripture("Genesis 1:1")
```

### function `mb.randRef`
Returns a random Bible `Reference` from a pool.

### function `mb.ref`
Returns a new bible `Reference` object.

### function `mb.scripture`
Returns text from the Bible according to the reference.

### class `mb.Reference`
A Bible reference.