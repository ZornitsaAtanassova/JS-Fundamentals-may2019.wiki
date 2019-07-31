## _<p align=center>Quick Reference:</p>_ _<p align=center>A simple description of the object methods</p>_
_<p align=center>**In progress...**</p>_


***

## :sparkles: Table of frequently used object methods:

Method description | Returns | Changes the ... | Does not change the ... |
------------------ | ------- |---------------- | ------------------------- |
[*Object.keys(obj);*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/keys) Returns an array of a given object's own property names, in the same order as we get with a normal loop | an array of properties like **strings** | :heavy_multiplication_x: | :heavy_check_mark: |
[*Object.values(obj);*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/values) Returns an array of a given object's own enumerable property values, in the same order as that provided by a for...in loop | an array of values in theirs data type |  |  | 
[*Object.entries(obj);*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/entries) Returns an array of a given object's own enumerable string-keyed property [key, value] pairs | an array of arrays of key-value tuples |  |  |
[*Object.getOwnPropertyNames(obj);*]() |  |  |  |

:bangbang: Since the returned results are mostly arrays, the array methods can be applied chaining!

## :owl: Table with simple examples:
*For examples, this initial object is used:* 
```javascript
                    let obj = {
                            firstName: 'John',
                            lastName: 'Doe',
                            age: 20
                    };
```

Examples | Returns |
------------ | ------------- |
```Object.keys(obj);``` | ```['firstName', 'lastName', 'age']``` |
```Object.keys(obj).length;``` | ```3``` |
```Object.getOwnPropertyNames(obj).length;``` | ```3``` |
```Object.values(obj);``` | ```['John', 'Doe', 20]``` |
```Object.entries(obj);``` | ```[ ['firstName', 'John'], ['lastName', 'Doe'], ['age', 20] ]``` |
```Object.nnn(obj);``` | ```nnn``` |
|  |  |

---

## :owl: Pattern tasks:
*For examples, this initial object is used:*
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
#### 3. Requirement: Return all kays/properties:
> [ 'firstName', 'lastName', 'age' ]
###### 3.1. Implementation:
```javascript
Object.keys(obj);
```
> 'firstName', 'lastName', 'age'
###### 3.2. Implementation:
```javascript
for (let key in obj) {
    ...key...
}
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
#### 6. Requirement: Return array of arrays. All of pairs (_PROPERTY:VALUE_), like array:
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
#### 8. Requirement: Return properties SORTED strings. All of pairs (_PROPERTY:VALUE_), like strings:
> age: 20

> firstName: Peter

> lastName: Pan
###### Implementation:
```javascript
let entries = Object.entries(person).sort((a, b) => a > b);
for (let [key, value] of entries) {
    console.log(`${key}: ${value}`);
}
```
***