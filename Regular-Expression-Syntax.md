## _<p align=center>Quick Reference:</p>_ _<p align=center>A simple description of the [Regular Expression](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions) syntax</p>_
_<p align=center>**In progress...**</p>_
###### _<p align=center>**References:**</p>_
###### _<p align=center>:point_right: [MDN Web Docs - Mozilla Developer Network](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions) :eyes:</p>_
###### _<p align=center>:point_right: [javascript.info - The Modern JavaScript Tutorial](https://javascript.info/regexp-introduction) :eyes:</p>_
###### _<p align=center>:point_right: [W3Schools.com - The World's Largest Web Developer Site](https://www.w3schools.com/jsref/jsref_obj_regexp.asp) :eyes:</p>_
###### _<p align=center>:point_right: [W3Schools.bg - Web Design & Web Development](https://js.w3schools.bg/%D1%80%D0%B5%D0%B3%D1%83%D0%BB%D1%8F%D1%80%D0%BD%D0%B8-%D0%B8%D0%B7%D1%80%D0%B0%D0%B7%D0%B8/) :eyes:</p>_
###### _<p align=center>:point_right: [Tutorials Point - The Biggest Online Tutorials Library, It's all Free](https://www.tutorialspoint.com/javascript/javascript_regexp_object) :eyes:</p>_
###### _<p align=center>:point_right: [SoftUni, JS Fundamentals Module may 2019](https://softuni.bg) :eyes:</p>_
###### _<p align=center>:point_right: [RegExr.com - An online tool to learn, build, & test Regular Expressions](https://regexr.com/) :eyes:</p>_
###### _<p align=center>:point_right: [RegEx101.com - Online RegEx tester and debugger](https://regex101.com/) :eyes:</p>_


***
Regular expressions are patterns of character combinations, used in strings to match, change or replace substrings. In JavaScript, regular expressions are also objects from JS Global Standard Built-in objects - RegExp. Regular expressions vary between programming languages. Of course, there’s a lot in common, but they are somewhat different in Perl, Ruby, PHP, etc.

## :sparkles: Basic syntax:
##### * Literal - short syntax `/.../`
> ```javascript
>/pattern/flags;
>```
##### * Constructor - dynamically syntax `(...)`
> ```javascript
>new RegExp(pattern[, flags]);
>```
##### * Factory
> ```javascript
>RegExp(pattern[, flags]);
>```
---

## :sparkles: Flags (Modifiers)
Regular expressions have 6 optional flags that affect the search.
To include flags with the regular expression, use these syntaxes:
> ```javascript
>let reg = /pattern/flags;
>let reg = new RegExp('pattern', 'flags');
>```

Flag (Modifier) | Description |
------------ | ------------- |
[*g*](https://www.w3schools.com/jsref/jsref_regexp_g.asp) | Global search (match). Find all matches (without it – only the first one) |
[*i*](https://www.w3schools.com/jsref/jsref_regexp_i.asp) | Case-insensitive search. Ignore case, no difference between `A` and `a`|
[*m*](https://www.w3schools.com/jsref/jsref_regexp_m.asp) | Multiline search. In the multiline mode, they match not only at the beginning and end of the string but also at start/end of the line. It only affects the behavior of `^` and `$`.|
[*s*](https://javascript.info/regexp-character-classes) | "dotAll". Allows `.` to match newline characters. |
[*u*](https://javascript.info/regexp-unicode) | Unicode. Treat pattern as a sequence of Unicode code points |
[*y*](https://javascript.info/regexp-sticky) | Sticky. Matches only from the index indicated by the lastIndex property of this regular expression in the target string (and does not attempt to match from any later indexes). |

#### :owl: Examples:
```javascript
let str = 'Is this all there is?\nIs this begins?';

let patt0 = 'is'; // Търся само ПЪРВОТО срещнато!
let patt1 = /is/; // Търся само ПЪРВОТО срещнато!
let patt2 = /is/g; // Търся ВСИЧКИТЕ!
let patt3 = /is/gi; // Търся всичките, независимо от РЕГИСТЪРА!
let patt4 = /^is/mgi; // Търся само в началото (или края) на всеки РЕД, независимо от регистъра!
let patt5 = /\?$/mgi; // Търся само в (началото или) края на всеки РЕД, независимо от регистъра!

console.log(str + '\n');
console.log(str.match(patt0) + '\n' + 
            str.match(patt1) + '\n' + 
            str.match(patt2) + '\n' + 
            str.match(patt3) + '\n' +
            str.match(patt4) + '\n' +
            str.match(patt5)
);
```
###### Output:
```
Is this all there is?
Is this begins?

is
is
is,is,is
Is,is,is,Is,is
Is,Is
?,?
```
---

## :sparkles: Brackets - Groups, Sets and Ranges `([...-...])`
![Image of pattern anatomy](https://github.com/ZornitsaAtanassova/JS-Fundamentals-may2019/blob/master/31.LAB_RegularExpression-17.07/pattern-anatomy.png)

Brackets | Description |
------------ | ------------- |
(...) | Groups multiple tokens together and creates a capture group for extracting a substring or using a backreference. |
[...] | Several characters, character classes or character ranges inside square brackets […] mean to “search for any character among given” |
---

## :sparkles: Character classes
Character classes match a character from a specific set. There are a number of predefined character classes and you can also define your own sets.

Character class | Description |
------------ | ------------- |
(...) | Groups multiple tokens together and creates a capture group for extracting a substring or using a backreference. |
[...] | Several characters, character classes or character ranges inside square brackets […] mean to “search for any character among given” |
---

## :sparkles: Anchors
---

## :sparkles: Escaped characters
---

## :sparkles: Groups & References
---

## :sparkles: Quantifiers & Alternations
---





## :sparkles: Metacharacters (Meta sequences)
---

## :sparkles: Literal characters
---

## :sparkles: Quantifiers


***