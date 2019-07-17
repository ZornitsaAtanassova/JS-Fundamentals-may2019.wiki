## _<p align=center>A simple description of the object methods</p>_
_<p align=center>**In progress...**</p>_


***

## :sparkles: Table of frequently used object methods:

Method description | Returns | Changes the array | Does not change the array |
------------ | ------------- |------------- | ------------- |
[*unshift();*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/unshift) Add to the front of an Array | new **length** of the array | :heavy_check_mark: | :heavy_multiplication_x: |
[*shift();*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/shift) Remove from the front of an Array | that removed **element** | :heavy_check_mark: | :heavy_multiplication_x: |
[*push();*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/push) Add to the end of an Array | new **length** of the array | :heavy_check_mark: | :heavy_multiplication_x: |
[*pop();*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/pop) Remove from the end of an Array | that removed **element** | :heavy_check_mark: | :heavy_multiplication_x: |
[*sort();*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort) Sorts the elements of an array. Converting the elements into strings, then comparing their sequences of UTF-16 code | sorted **array** |:heavy_check_mark: | :heavy_multiplication_x: |
[*reverse();*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reverse) Reverses an array | reversed **array** | :heavy_check_mark: | :heavy_multiplication_x: |
[*indexOf();*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf) Default finds the index of the first met search item | the first met **index**, or **-1** if it is not present | :heavy_multiplication_x: | :heavy_check_mark: |
[*includes();*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes) Determines whether an array includes a certain value | **true**, or **false** | :heavy_multiplication_x: | :heavy_check_mark: |
[*join();*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/join) Create a new string by concatenating all of the elements in an array with separator | new **string** with some separator | :heavy_multiplication_x: | :heavy_check_mark: |
[*toString();*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/toString) Create a new string by concatenating all of the elements in an array by commas | new **string** with commas | :heavy_multiplication_x: | :heavy_check_mark: |
[*forEach();*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach) Loop over an Array and executes a provided function once for each array element | **function return** | could | could |
[*map();*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map) Creates a new array. Loop over an Array and executes a provided function once for each array element | **new array** | :heavy_multiplication_x: | :heavy_check_mark: |
[*filter();*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter) Creates a new array with all elements that **pass the test** implemented by the provided function | **new array** | :heavy_multiplication_x: | :heavy_check_mark: |
[*slice();*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice) Copy a portion(or all) of an array into a new array object selected from begin to end (end not included) | **new array** | :heavy_multiplication_x: | :heavy_check_mark: |
[*splice();*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/splice) Changes the contents of an array by **removing** or **replacing** existing elements and/or **adding** new elements | **changed array** and **new array** | :heavy_check_mark: | :heavy_multiplication_x: |
 |  |  |  |  | 
---
## :sparkles: Table with simple examples:
*For examles used this initial object:* ```let obj = {firstName: 'John', lastName: 'Doe', age: 20};```

Examples | Returns |
------------ | ------------- |
```obj.firstName;``` | ```John``` |
```obj['firstName'];``` | ```John``` |
```let prop = 'firstName'; obj[prop];``` | ```John``` |

|  |  |  |

*The initial array: ```arr = ['a', 'b']``` after was modified by applied methods, now looks like this: ```arr = ['ab', 'cd', 'ef', '...']```*

---