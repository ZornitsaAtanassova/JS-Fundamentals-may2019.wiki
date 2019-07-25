## _<p align=center>Quick Reference:</p>_ _<p align=center>A simple description of the [Regular Expression](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions) syntax</p>_
_<p align=center>**In progress...**</p>_


***
Regular expressions are patterns of character combinations, used in strings to match, change or replace substrings. In JavaScript, regular expressions are also objects from JS Global Standard Built-in objects - RegExp. Regular expressions vary between programming languages. Of course, there’s a lot in common, but they are somewhat different in Perl, Ruby, PHP, etc.

## :sparkles: Basic syntax:
### 1. Declaring:
##### * Literal - short syntax `/.../`
> ```javascript
> /pattern/flags;
>```
##### * Constructor - dynamically syntax `(...)`
> ```javascript
> new RegExp(pattern[, flags]);
>```
##### * Factory
> ```javascript
> RegExp(pattern[, flags]);
>```

### 2. Pattern anatomy - Groups, Sets, Ranges _`/([...-...])/flags`_
![Image of pattern anatomy](https://github.com/ZornitsaAtanassova/JS-Fundamentals-may2019/blob/master/31.LAB_RegularExpression-17.07/pattern-anatomy.png)

### 3. Special characters:
Special characters | Meaning |
------------------------------- | ------- |
`[...]` | **Bracket - Set and Range.** Several characters, character classes or character ranges inside square brackets […] mean to “search for any character among given” |
`(...)` | **Bracket - Group.** Groups multiple tokens together and creates a capture group for extracting a substring or using a backreference |
`\` | A **backslash** precedes a special character represent character class, like: w, W, d, D, s, S, b, B ... etc. Or represent the predefined characters like: \\, \| +, ., ?|
`^` | **Anchor - Begining of string** or **Negation** if it is included in set brackets [ ] |
`$` | **Anchor - End of string** |
`{1,3}` | **Quantifier** |
`*` | **Quantifier - star** |
`+` | **Quantifier - plus** |
`?` | **Quantifier - lazy or optional** |
`\|` | **Quantifier - alternation** |
`.` |  |
---


## :sparkles: Flags (Modifiers)
Regular expressions have 6 optional flags that affect the search.
To include flags with the regular expression, use these syntaxes:
> ```javascript
> let reg = /pattern/flags;
> let reg = new RegExp('pattern', 'flags');
>```

Flag (Modifier) | Description |
--------------- | ----------- |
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

## :sparkles: Character classes - Sets `/.../` `/[...]/`, Ranges `/[...-...]/` and Meta sequences `/\.../`
Character classes match a character from a specific set. There are a number of predefined character classes and you can also define your own sets.

Syntax |Set, Range or Meta sequence | Description |
------ | -------------------------- | ----------- |
[ABC] | character set | Match any character **in the set** |
[^ABC] | negated set | Match any character that is **not in the set** |
[A-C] | range | Matches a character having a character code **between** the two specified characters inclusive |
[\w] | range of alpha-numerics | Matches any **word** character (**alphabetic, numeric & underscore**). Only matches **low-ASCII** characters. No accented, that means: non-roman, non-cyrillic or hieroglyphics characters. Equivalent to **[A-Za-z0-9_]** |
[\W] | range of not alpha-numeric | Matches any character that is **not a word** character (alphabetic, numeric & underscore). Equivalent to **[^A-Za-z0-9_]** |
[\d] | range of digits | Matches any **digit** character (0-9). Equivalent to **[0-9]** |
[\D] | range of not digits | Matches any character that is **not a digit** character (0-9). Equivalent to **[^0-9]** |
[\s] | range of whitespaces | Matches any **whitespace** character (spaces, tabs, line breaks :arrow_heading_down:) |
[\S] | range of not whitespaces | Matches any character that is **not a whitespace** character (spaces, tabs, line breaks :arrow_heading_down:) |
[.] | dot | Matches any character **except linebreaks :arrow_heading_down:**. Equivalent to **[^\n\r]** |
[\s\S] | match any | A character set that can be used to match **any** character, including line breaks, without the "dotALL" flag (s). An alternative is **[^]**, but it is not supported in all browsers |

#### :owl: Examples:
Pattern | String | Output |
------- | ------ | ------ |
`[aeiou]` | gl`i`b j`o`cks v`e`x dw`a`rv`e`s! | `ioeae` |
`[^aeiou]` | `gl`i`b j`o`cks v`e`x dw`a`rv`e`s!` | `glb jcks vx dwrvs!` |
`[g-sA-Z]` | ab`C`def`ghijklmnopqrs`tuvw`X`yz | `CghijklmnopqrsX` |
`[\w]` | `mon`, `fr`è`re_`Учим`_`Î`nv`ăţă`m_`大字 | `monfrre__nvm_` |
`[\W]` | mon`, `fr`è`re_`Учим`_`Î`nv`ăţă`m_`大字` | `, èУчимÎăţă大字` |
`[\d]` | +`1`-(`444`)-`555`-`1234` | `14445551234` |
`[\D]` | `+`1`-(`444`)-`555`-`1234 | `+-()--` |
`[\s]` | glib` `jocks:arrow_heading_down:vex` `dwarves! | ` `:arrow_heading_down:` ` |
`[\S]` | `glib` `jocks` `vex` `dwarves!` | `glibjocksvexdwarves!` |
`[.]` | `glib jocks`:arrow_heading_down:`vex dwarves!` | `glib jocks vex dwarves!` |
`[\s\S]` | `glib jocks vex dwarves!` | `glib jocks vex dwarves!` |
---

## :sparkles: Anchors
Anchors are unique in that they match a position within a string (same index), not a character

Syntax |Meaning | Description |
------ | ------ | ----------- |
`^` | beginning | Matches the **beginning** **of the string**, or the beginning **of a line** if the multiline flag (m) is enabled. This matches a position, not a character |
`$` | end | Matches the **end** of the string, or the end of a line if the multiline flag (m) is enabled. This matches a position, not a character |
`\b` | word boundary | Matches a word **boundary** position between a word character and non-word character or position (start/end of the string). See the word character class (w) for more info |
`\B` | not word boundary | Matches **any** position that **is not a word boundary**. This matches a position, not a character |

#### :owl: Examples:
Pattern | String | Output |
------- | ------ | ------ |
_`1 solve:`_ `/^\w/` | `s`he sells sea shells | `s` |
_`2 solve:`_ `/^[a-z]+/` | `she` sells sea shells | `she` |
_`3 solve:`_ `/^\w+/` | `she` sells sea shells | `she` |
_`4 solve:`_ `/^\w+/gm` | `she` sells:arrow_heading_down:`sea` shells | `shesee` |
| ----------------- | ----------------- |----------- |
_`1 solve:`_ `/\w$/` | she sells sea shell`s` | `s` |
_`2 solve:`_ `/[a-z]+$/` | she sells sea `shells` | `shells` |
_`3 solve:`_ `/\w+$/` | she sells sea `shells` | `shells` |
_`4 solve:`_ `/\w+$/gm` | she `sells`:arrow_heading_down:sea `shells` | `sellsshells` |
| ----------------- | ----------------- |----------- |
`/ls\b/` | she sel`ls` sea shel`ls` | `lsls` |
`/s\B/` | `sss`he `s`ells `s`ea `s`hells | `ssssss` |
---

## :sparkles: Quantifiers & Alternations
Syntax |Meaning | Description |
------ | ------ | ----------- |
`+` | One or more | Matches 1 or more of the preceding token |
`*` | Zero or more | Matches 0 or more of the preceding token |
`?` | Zero or one | Matches 0 or 1 of the preceding token, effectively making it optional |
`{3}` | Exactly 3 | Matches the specified quantity of the previous token. Matches exactly 3 |
`{3,}` | 3 or more  | Matches the specified quantity of the previous token. Matches 3 or more |
`{1,3}` | Between 1 and 3 | Matches the specified quantity of the previous token. Matches 1 to 3 |
`*?` | Lazy |  |
`*+` | Possessive |  |
`\|` | Alternation | Acts like a boolean OR. Matches the expression before or after the \|. It can operate within a group, or on a whole expression. The patterns will be tested in order |

#### :owl: Examples:
Pattern | String | Output |
------- | ------ | ------ |
`/a+/g` | `a` `aa` `aaa` b`a`b b`aa`b | `aaaaaaaaa` |
`/ba*/g` | a `ba` `baa` aaa `ba` `b` | `babaabab` |
`/ba?/g` | `ba` `b` a | `bab` |
`/a{3}/g` | a aa `aaa` `aaa`a | `aaaaaa` |
`/a{3,}/g` | a aa aaa aaaa | `` |
`/a{1,3}/g` | a aa aaa aaaa | `` |
`/b(a\|e\|i)d/g` | `bad` bud bod `bed` `bid` | `badbedbid` |
---

## :sparkles: Groups & References. Group constructs

***
## _<p align=center>:point_down: References:</p>_
###### _<p align=center>:point_right: [MDN Web Docs - Mozilla Developer Network](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions) :eyes:</p>_
###### _<p align=center>:point_right: [javascript.info - The Modern JavaScript Tutorial](https://javascript.info/regexp-introduction) :eyes:</p>_
###### _<p align=center>:point_right: [W3Schools.com - The World's Largest Web Developer Site](https://www.w3schools.com/jsref/jsref_obj_regexp.asp) :eyes:</p>_
###### _<p align=center>:point_right: [W3Schools.bg - Web Design & Web Development](https://js.w3schools.bg/%D1%80%D0%B5%D0%B3%D1%83%D0%BB%D1%8F%D1%80%D0%BD%D0%B8-%D0%B8%D0%B7%D1%80%D0%B0%D0%B7%D0%B8/) :eyes:</p>_
###### _<p align=center>:point_right: [Tutorials Point - The Biggest Online Tutorials Library, It's all Free](https://www.tutorialspoint.com/javascript/javascript_regexp_object) :eyes:</p>_
###### _<p align=center>:point_right: [SoftUni, JS Fundamentals Module may 2019](https://softuni.bg) :eyes:</p>_
###### _<p align=center>:point_right: [RegExr.com - An online tool to learn, build, & test Regular Expressions](https://regexr.com/) :eyes:</p>_
###### _<p align=center>:point_right: [RegEx101.com - Online RegEx tester and debugger](https://regex101.com/) :eyes:</p>_
***