## ES5 polyfill APIs

ES5 オブジェクトは WebModule 名前空間に配置されています。  
利用時は `window.WebModule.ES5.xxx` と記述してください。

```js
var ES5 = {
    "Object": {
        "keys":             Object_keys,        // Object.keys(obj:Any):Array
        "create":           Object_create,      // Object.create(proto:Object, properties:Object):Object
        "seal":             function(o) { return o; },      // Object.seal(obj:Object):Object
        "freeze":           function(o) { return o; },      // Object.freeze(obj:Object):Object
        "isFrozen":         function(o) { return false; },  // Object.isFrozen(obj:Object):Boolean
        "isSealed":         function(o) { return false; },  // Object.isSealed(obj:Object):Boolean
        "isExtensible":     function(o) { return true; },   // Object.isExtensible(obj:Object):Boolean
        "preventExtensions":function(o) { return o; },      // Object.preventExtensions(obj:Object):Object
    },
    "String": {
        "prototype": {
            "trim":         String_trim,        // String#trim():String
        }
    },
    "Date": {
        "now":              Date_now,           // Date.now():Integer
        "prototype": {
            "toJSON":       Date_toJSON,        // Date#toJSON():JSONObject
        }
    },
    "Function": {
        "prototype": {
            "bind":         Function_bind,      // Function#bind(context:that, ...:Any):Function
        }
    },
    "JSON": {
        "parse":            JSON_parse,         // JSON.parse(str:String):Any
        "stringify":        JSON_stringify,     // JSON.stringify(obj:Any):Object
    },
    "Array": {
        "isArray":          Array_isArray,      // Array.isArray(obj:Any):Boolean
        "prototype": {
            "indexOf":      Array_indexOf,      // Array#indexOf(obj:Any, index:Integer = 0):Integer
            "lastIndexOf":  Array_lastIndexOf,  // Array#lastIndexOf(obj:Any, index:Integer = 0):Integer
            "forEach":      Array_forEach,      // Array#forEach(fn:Function, that:this):void
            "map":          Array_map,          // Array#map(fn:Function, that:this):Array
            "some":         Array_some,         // Array#some(fn:Function, that:this):Boolean
            "every":        Array_every,        // Array#every(fn:Function, that:this):Boolean
            "filter":       Array_filter,       // Array#filter(fn:Function, that:this):Array
            "reduce":       Array_reduce,       // Array#reduce(fn:Function, initialValue:Any):Any
            "reduceRight":  Array_reduceRight   // Array#reduceRight(fn:Function, initialValue:Any):Any
        }
    }
};
```