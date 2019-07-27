## _<p align=center>Quick Reference:</p>_ _<p align=center>A simple description of the [RegExp](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp) object methods</p>_
_<p align=center>**In progress...**</p>_


***
[*RegExp*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp) is one of [JavaScript Standard Built-in objects](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects). It falls into the category "Text processing" along with object [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String). These objects represent strings and support manipulating them. Regular expressions are patterns used to match character combinations in strings.

## :sparkles: Table of all(2) methods used by RegExp object:

Method description | Returns |
------------------ | ------- |
[*test(string);*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp/test) ... | **true** or **false** |
[*exec(string);*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp/exec) ... | an **array** of ...  or **null** |

### :owl: : Table with simple examples:
*For examples, this initial string is used:* 
```javascript
let strA = 'Hello, World!';
```

Examples | Returns |
-------- | ------- |
```strA.charAt(strA.length - 1);``` | ```!``` |
---

## :sparkles: Table of methods used by String object above RegExp:

Method description | Returns |
------------------ | ------- |
[*match(pattern);*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/match) ... | ... |
[*split(pattern);*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/split) ... | ... |
[*replace(pattern, substring);*]() ... | ... |
[*search(pattern);*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/search) ... | ... |
[*matchAll(pattern);*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/matchAll) ... | ... |


### :owl: : Table with simple examples:
*For examples, this initial string is used:* 
```javascript
let strA = 'Hello, World!';
```

Examples | Returns |
-------- | ------- |
```strA.charAt(strA.length - 1);``` | ```!``` |
---

## :sparkles: :owl: Pattern tasks:
*Each task manipulates a different string*

#### 1. Requirement: Return only upper cases
> H W I J S D
###### Implementation:
```javascript
const strA = 'Hello, World! I\'m a JavaScript Developer.';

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
#### 2. Requirement: Find all occurrence substrings
*For example substring 'the' from the string. Тhe return should be:*
> The substring 'the' meets 7 times.
###### Implementation: (_used method: indexOf()_)
```javascript
const strB = 'The indexOf() method returns the index within \
the calling String object of the first occurrence of the specified value, \
starting the search at fromIndex. For example, there is ...';
const substrB = 'the';

function howManyAsSubstr(strB, substrB) {
    let counter = 0;
    let fromIndex = 0;

    while (strB.indexOf(substrB, fromIndex) !== -1) {
        fromIndex = strB.indexOf(substrB, fromIndex) + 1;
        counter++;
    }
    return counter;
}
console.log(`The substring 'the' meets ${howManyAsSubstr(strB, substrB)} times.);
```
***
#### 3. Requirement: Find all occurrence words (substring surrounded by whitespaces)
> The word ' the ' meets 6 times.
###### Implementation: (_used method: split()_)
```javascript
const strB = 'The indexOf() method returns the index within \
the calling String object of the first occurrence of the specified value, \
starting the search at fromIndex. For example, there is ...';
const substrB = 'the';

function howManyAsWord(strB, substrB) {
    let counter = 0;
    let wordsArr = str.split(' ');

    for (let word of wordsArr) {
        if (word === substrB) {
            counter++;
        }
    }
    return counter;
}
console.log(`The substring 'the' meets ${howManyAsWord(strB, substrB)} times.`);
```
***
#### 4. Requirement: Remove all occurrence substrings 
*For example remove substring 'ice' from string 'kicegicIceeb'. Тhe rest should be:*
> kgb
###### Implementation:
```javascript
const strB = 'kicegicIceeb';
const substrB = 'ice';

function removeAllOccurrence(substr, str) {
    let old;
    while (old !== str) {
        old = str;
        str = str.replace(substr, '');
    }
    return str;
}
console.log(removeAllOccurrence(substrB, strB));
```
***
#### 5. Requirement: Replace some substring with repetitive character:
> This code is so s*** F*!!! H*** can freeze over.
###### 5.1. Implementation: (_used methods: padStart() or padEnd()_)
```javascript
...
```
###### 5.2. Implementation: (_used methods: replace() and repeate()_)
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
#### 6. Requirement: ... 
***