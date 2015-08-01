## Namespace

ES7 オブジェクトは、WebModule 名前空間以下に配置(`WebModule.ES7`)されています。  

ES7.js を読み込む前に [`WebModule.publish = true;`](https://github.com/uupaa/WebModule/wiki/WebModule.js) を行うと、
ES7 オブジェクトを [GLOBAL 名前空間以下に直接配置](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global) できます。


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