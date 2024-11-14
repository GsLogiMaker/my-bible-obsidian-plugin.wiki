**🚧 ...This page is a work in progress... 🚧**

MyBible provides a Javascript API for use with the templating language's `[js]` tag. Access the API by the `mb` module.
```javascript
let text = await mb.scripture("Genesis 1:1")
```

***

### function `mb.randRef`
Returns a random Bible [mb.Reference](https://github.com/GsLogiMaker/my-bible-obsidian-plugin/wiki/Javascript-API#class-mbreference) from a finite pool.

***

### function `mb.ref`
Returns a new bible [mb.Reference](https://github.com/GsLogiMaker/my-bible-obsidian-plugin/wiki/Javascript-API#class-mbreference) object.

***

### function `mb.scripture`
Returns text from the Bible according to the reference.

***

### class `mb.Reference`
A Bible reference.

#### method `mb.Reference.text`
Returns the text of the Bible reference. For example, `new mb.Reference("Genesis 1:1").text()` returns `In the beginning...`.