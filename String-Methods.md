## _<p align=center>A simple description of the string methods</p>_
_<p align=center>**In progress...**</p>_


***

## :sparkles: Table of frequently used string methods:

Method description | Returns |
------------ | ------------- |
[*concat(variable, 'some string', variable, ...);*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/concat) Concatenates the string arguments | a new string |
[*indexOf('substring', fromIndex);*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/indexOf) Finds the index of the **first** occurrence of the specified value, starting the search at _fromIndex_ | **index** of the first met, or **-1** if it is not found |
[*lastIndexOf('substring');*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/lastIndexOf) Finds the index of the **last** occurrence of the specified value | **index** of the last met, or **-1** if it is not found |
[*substr(startIndex, count of characters);*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/substr) _Is not strictly deprecated (as in "removed from the Web standards")_ | a new string: portion of the string |
[*substring(startIndex, endIndex);*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/substring) Give the part of the string between the start and end indexes (exclude), or to the end of the string | a new string: range of the string |
[*replace(searchPattern, replacement);*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/replace) If search pattern is a string, only the first occurrence will be replaced. If it is RegEx replace each matches | a new string|
[*split('some separator');*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/split) Splits a String object into an array of strings by separating the string into substrings | a new array |
[*includes('substring');*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/includes) Determines whether one string may be found within another string | **true**, or **false** |
[*repeate('some string', count);*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/repeat) Repeate specified chars or string | a new string | :heavy_check_mark: |
 |  |  |  |  | 
---
## :sparkles: Table with simple examples:
*For examples, these initial strings are used:* 
```javascript
let strA = 'Hello';
let strB = 'World';
let strC = 'Hello, World!';
let strD = 'kicegicIceeb';
```

Examples | Returns |
------------ | ------------- |
```strA.concat(', ', strB, '!');``` | ```Hello, World!``` |
```strC.indexOf('llo', 0);``` | ```2``` |
```strC.lastIndexOf('l');``` | ```10``` |
```strC.substr(7, 5);``` | ```World``` |
```strC.substring(7, 12);``` | ```World``` |
*`1 instance:`* ```strC.replace('ice', '');``` | ```kgicIceeb``` |
*`2 instance:`* ```strC.replace(/ice/gi, '');``` | ```kgiceb``` |
*`1 instance:`* ```strC.split(' ');``` | ```[ 'Hello,', 'World!' ]``` |
*`2 instance:`* ```strC.split();``` | ```[ 'Hello, World!' ]``` |
```strC.includes('! ');``` | ```false``` |
```strC.repeate('!', strC.length);``` | ```Hello, World!!!!!!!!!!!!!!``` |
|  |  |

---
## :sparkles: Pattern tasks:
*Each task manipulates a different string*

#### 1. Requirement: Return only upper cases:
> H W I J S D
###### Implementation:
```javascript
let strA = 'Hello, World! I\'m a JavaScript Developer.';

function upperCase(str) {
    let uppers = '';
    for (let i = 0; i < str.length; i++) {
        let charCode = str.charCodeAt(i);
    
        if (charCode >= 65 && charCode <= 90) {
            uppers += `${str[i]} `;
        } else {
            str[i];   // Everything else!
        }
    }
    return uppers;
}
console.log(upperCase(strA));
```
***
#### 2. Requirement: Remove all occurrence substrings. 
*For example remove substring 'ice' from string 'kicegicIceeb'. Тhe rest should be:*
> kgb
###### Implementation:
```javascript
let strB = 'kicegicIceeb';

function removeAllOccurrence(substr, str) {
    let old;
    while (old !== str) {
        old = str;
        str = str.replace(substr, '');
    }
    return str;
}
console.log(removeAllOccurrence('ice', strB));
```
***
#### 3. Requirement: Replace some substring with repetitive character:
> This code is so s*** F*!!! H*** can freeze over.
###### Implementation:
```javascript
let strC = 'This code is so shit FK!!! Hell can freeze over.';
let censor = ['shit', 'Hell', 'FK'];

function censorWords(str, censor) {
    censor.forEach(item => {
        const index = str.indexOf(item);

        if (index !== -1) {
            const censoredLen = 1;
            const firstChars = item.substr(0, censoredLen);
            const hiddenChars = '*'.repeat(item.length - censoredLen);

            str = str.replace(item, firstChars + hiddenChars);
        }
    });
    return str;
}
console.log(censorWords(strC, censorList));
```
***
#### 4. Requirement:
***