The following is a guide to converting Underscore functions to native JavaScript (ES6/ES2015+).

Underscore | Native JavaScript
-- | --
[`_.bind()`](https://underscorejs.org/#bind) | [`.bind()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_objects/Function/bind)
[`_.compact()`](https://underscorejs.org/#compact) | [`.filter(Boolean)`](https://www.reindex.io/blog/you-might-not-need-underscore/#create-a-copy-of-an-array-with-all-falsy-values-removed)
[`_.contains()`](https://underscorejs.org/#contains) | :no_entry_sign: [`.includes()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
[`_.each()`](https://underscorejs.org/#each) | [`for`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for)<br>[`for...in`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for...in)<br>[`.forEach()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach)
[`_.every()`](https://underscorejs.org/#every) | [`.every()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/every)
[`_.extend()`](https://underscorejs.org/#extend) | :no_entry_sign: [`Object.assign()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/assign)
[`_.filter()`](https://underscorejs.org/#filter) | [`.filter()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)
[`_.find()`](https://underscorejs.org/#find) | :no_entry_sign: [`.find()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/find)
[`_.findIndex()`](https://underscorejs.org/#findIndex) | :no_entry_sign: [`.findIndex()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/findIndex)
[`_.indexOf()`](https://underscorejs.org/#indexOf) | [`.indexOf()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf)
[`_.isArray()`](https://underscorejs.org/#isArray) | [`Array.isArray()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/isArray)
[`_.keys()`](https://underscorejs.org/#keys) | [`Object.keys()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/keys)
[`_.map()`](https://underscorejs.org/#map) | [`.map()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map)
[`_.some()`](https://underscorejs.org/#some) | [`.some()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/some)
[`_.values()`](https://underscorejs.org/#values) | :no_entry_sign: [`Object.values()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/values)
