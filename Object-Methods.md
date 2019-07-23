## _<p align=center>Quick Reference:</p>_ _<p align=center>A simple description of the object methods</p>_
_<p align=center>**In progress...**</p>_


***

## :sparkles: Table of frequently used object methods:

Method description | Returns | Changes the ... | Does not change the ... |
------------ | ------------- |------------- | ------------- |
[*unshift();*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/unshift) Add to the front of an Array | new **length** of the array | :heavy_check_mark: | :heavy_multiplication_x: |
[*shift();*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/shift) Remove from the front of an Array | that removed **element** | :heavy_check_mark: | :heavy_multiplication_x: |
[*push();*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/push) Add to the end of an Array | new **length** of the array | :heavy_check_mark: | :heavy_multiplication_x: |
[*pop();*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/pop) Remove from the end of an Array | that removed **element** | :heavy_check_mark: | :heavy_multiplication_x: |
[*sort();*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort) Sorts the elements of an array. Converting the elements into strings, then comparing their sequences of UTF-16 code | sorted **array** |:heavy_check_mark: | :heavy_multiplication_x: |
 |  |  |  |  | 
---
## :sparkles: Table with simple examples:
*For examples, these initial object is used:* ```let obj = {firstName: 'John', lastName: 'Doe', age: 20};```

Examples | Returns |
------------ | ------------- |
```Object.keys(obj);``` | ```[firstName, lastName, age]``` |
```Object.values(obj);``` | ```[John, Doe, 20]``` |
```Object.keys(obj).length;``` | ```3``` |
```Object.getOwnPropertyNames(obj).length;``` | ```3``` |
```Object.entries(obj);``` | ```[ [firstName, John], [lastName, Doe], [age, 20] ]``` |
```Object.nnn(obj);``` | ```nnn``` |
|  |  |

---
## :sparkles: Pattern tasks:
*For examles used this initial object:*
```javascript
                        let obj = {
                            firstName: 'John',
                            lastName: 'Doe',
                            age: 20
                        };
```

#### 1. Requirement: Return a specific value, for example:
> John
###### 1.1. Implementation:
```javascript
obj.firstName;
```
###### 1.2. Implementation:
```javascript
obj['firstName'];
```
###### 1.3. Implementation:
```javascript
let prop = 'firstName';
obj[prop];
```
***
#### 2. Requirement: Return few of values, for example:
> Doe 

> 20
###### Implementation:
```javascript
let fewProp = ['lastName', 'age'];
for (let prop of fewProp) {
    obj[prop]; 
}
```
***
#### 3. Requirement: Return array of all kays/properties:
> [ firstName, lastName, age ]
###### Implementation:
```javascript
Object.keys(obj);
```
***
#### 4. Requirement: Return array of all values:
> [ John, Doe, 20 ]
###### Implementation:
```javascript
Object.values(obj);
```
***
#### 5. Requirement: Return object. All of pairs (_PROPERTY:VALUE_), like object:
> { firstName: John, lastName: Doe, age: 20 }
###### Implementation:
```javascript
obj;
```
***
#### 6. Requirement: Return array. All of pairs (_PROPERTY:VALUE_), like array:
> [ [firstName, John], [lastName, Doe], [age, 20] ]
###### Implementation:
```javascript
Object.entries(obj);
```
***
#### 7. Requirement: Return strings. All of pairs (_PROPERTY:VALUE_), like strings:
> firstName: Peter

> lastName: Pan

> age: 20
###### Implementation:
```javascript
let entries = Object.entries(person);
for (let [key, value] of entries) {
    console.log(`${key}: ${value}`);
}
```
***