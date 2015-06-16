## ES7 polyfill APIs

ES7 オブジェクトは WebModule 名前空間に配置されています。  
利用時は `window.WebModule.ES7.xxx` と記述してください。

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