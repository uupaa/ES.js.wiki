## Namespace

ES7 オブジェクトは、WebModule 名前空間以下に配置(`GLOBAL.WebModule.ES7`)されています。  
[GLOBAL 名前空間](https://github.com/uupaa/WebModule/wiki/WebModuleIdiom)に直接配置(`GLOBAL.ES7`)するには、ES7.js を読み込む前に [`WebModule.publish = true;`](https://github.com/uupaa/WebModule/wiki/WebModule.js) を実行してください。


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