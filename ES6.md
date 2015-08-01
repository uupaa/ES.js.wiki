## Namespace

ES6 オブジェクトは、WebModule 名前空間以下に配置(`WebModule.ES6`)されています。  

ES6.js を読み込む前に [`WebModule.publish = true;`](https://github.com/uupaa/WebModule/wiki/WebModule.js) を行うと、
ES6 オブジェクトを [GLOBAL 名前空間以下に直接配置](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global) できます。


## ES6 polyfill APIs

```js
var ES6 = {
    "Object": {
        "assign":           Object_assign,          // Object.assign(target:Object, sources ...):Object
        "is":               Object_is,              // Object.is(value1:Any, value2:Any):Boolean
    },
    "Array": {
        "of":               Array_of,               // Array.of(values ...):Array
        "from":             Array_from,             // Array.from(items:Arguments|NodeList|ArrayLike, mapFn:Function = null, thisArg = null):Array
        "prototype": {
            "entries":      Array_entries,          // Array#entries():ArrayIterator
            "keys":         Array_keys,             // Array#keys():ArrayIterator
            "fill":         Array_fill,             // Array#fill(value:Any, start:Integer = 0, end:Integer = this.length):this
            "find":         Array_find,             // Array#find(predicate:Function, thisArg:Object = null):Any
            "findIndex":    Array_findIndex,        // Array#findIndex(predicate:Function, thisArg:Object = null):Any
            "values":       Array_values,           // Array#values():ArrayIterator
            "copyWithin":   Array_copyWithin,       // Array#copyWithin(target:Integer, start:Integer, end:Integer = this.length):this
        }
    },
    "String": {
      //"raw":              String_raw              // String.raw(template, substitutions...)
        "fromCodePoint":    String_fromCodePoint,   // String.fromCodePoint(codePoints ...):String
        "prototype": {
            "repeat":       String_repeat,          // String#repeat(count:Integer):String
            "codePointAt":  String_codePointAt,     // String#codePointAt(pos:Integer = 0):Integer
            "has":          String_includes,        // String#has(searchString:String, position:Integer = 0):Boolean
            "includes":     String_includes,        // String#includes(searchString:String, position:Integer = 0):Boolean
          //"normalize":    String_normalize,       // String#normalize(form:String):String
            "startsWith":   String_startsWith,      // String#startsWith(searchString:String, position:Integer = 0):Boolean
            "endsWith":     String_endsWith,        // String#endWith(searchString:String, endPosition:Integer = 0):Boolean
        }
    },
    "Number": {
        "isNaN":            Number_isNaN,           // Number.isNaN(number:Any):Boolean
        "isFinite":         Number_isFinite,        // Number.isFinite(number:Any):Boolean
        "isInteger":        Number_isInteger,       // Number.isInteger(number:Any):Boolean
        "isSafeInteger":    Number_isSafeInteger,   // Number.isSafeInteger(number:Any):Boolean
        "parseInt":         global.parseInt,        // Number.parseInt(string:String, radix:Integer):Integer
        "parseFloat":       global.parseFloat,      // Number.parseFloat(string:String):Number
        "NaN":              global.NaN,
        "EPSILON":          2.2204460492503130808472633361816E-16,
        "MAX_VALUE":        1.7976931348623157E+308,
        "MIN_VALUE":        5E-324,
        "MAX_SAFE_INTEGER": 9007199254740991,
        "MIN_SAFE_INTEGER": -9007199254740991,
        "POSITIVE_INFINITY":Infinity,
        "NEGATIVE_INFINITY":-Infinity,
    },
    "Math": {
        "acosh":            function(x) { return                       Math.log(x + Math.sqrt(x * x - 1)); },
        "asinh":            function(x) { return x === -Infinity ? x : Math.log(x + Math.sqrt(x * x + 1)); },
        "atanh":            function(x) { return Math.log( (1 + x) / (1 - x) ) / 2; },
        "cbrt":             function(x) { var y = Math.pow( Math.abs(x), 1 / 3 ); return x < 0 ? -y : y; },
        "clz32":            Math_clz32,
        "cosh":             function(x) { var y = Math.exp(x); return (y + 1 / y) / 2; },
        "expm1":            function(x) { return Math.exp(x) - 1; },
        "fround":           Math_fround,
        "hypot":            Math_hypot,
        "imul":             Math_imul,
        "log10":            function(x) { return Math.log(x) / Math.LN10; },
        "log1p":            function(x) { return Math.log(1 + x); },
        "log2":             function(x) { return Math.log(x) / Math.LN2; },
        "sign":             function(x) { var y = Number(x); return (y === 0 || isNaN(y)) ? y : (y > 0 ? 1 : -1); },
        "sinh":             function(x) { var y = Math.exp(x); return (y - 1 / y) / 2; },
        "tanh":             Math_tanh,
        "trunc":            function(x) { return x < 0 ? Math.ceil(x) : Math.floor(x); },
        "LOG2E":            1.442,
        "LOG10E":           0.4342944819032518,
    },
    "Set":                  Set,
    "WeakSet":              WeakSet,
    "Map":                  Map,
    "WeakMap":              WeakMap,
};
```