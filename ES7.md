## ES7 polyfill APIs

```js
var ES7 = {
    "Object": {
        "prototype": {
//          "observe":          Object_observe,
//          "unobserve":        Object_unobserve,
        }
    },
    "Array": {
        "prototype": {
//          "observe":          Array_observe,
//          "unobserve":        Array_unobserve,
            "has":              Array_includes,
            "includes":         Array_includes,
        }
    }
};
```