Logbook
=======

2018 September, 28
------------------

### Whatsapp group "JavaScript Training" is created

Group members:

  * `Pau Fracés` <pfraces@gmail.com>
  * `Alice da Costa` <adacostac@gmail.com>
  * `David Espín` <loscabezonesdavid@gmail.com>

### @whatsapp

  * Fridays are proposed as standard training day starting from `October, 5`
  * `Salvador Puglisi` <puglisisalva@gmail.com> joined the group

### Course contents

The course will cover the topics exposed on:

  * "Eloquent Javascript" by Marijn Haverbeke
  * "JavaScript: The Good Parts" by Douglas Crockford
  * "Async JavaScript" by Trevor Burnham
  * "JavaScript Patterns" by Stoyan Stefanov

2018 October, 3
---------------

### @whatsapp

  * `Javier Luna` <javidevictoria@gmail.com> joined the group
  
2018 October, 4
---------------

### @whatsapp

  * `Jose Fontenla` <jfontenla.glez@gmail.com> joined the group
  * `Renata Montenegro` <rmonteal14@gmail.com> joined the group

2018 October, 5
---------------

### 1st session (4h)

  * `Alice da Costa`
  * `Jose Fontenla`
  * `Salvador Puglisi`
  * `David Espín`
  * `Javier Luna`
  * `Renata Montenegro`

### @whatsapp

  * We meet at 16:00 to get lunch before the session
  * Session is supposed to start at 17:00

### Slack "Curso JavaScript" workspace is created

A github repository "curso-javascript" is also created and all members have
forked it in its own github account

Other resources such as a forum and a shared folder were created too but at the
end of the day we end up using only whatsapp and slack for communication

### @slack

  * Shared resource URLs
  * Shared group member emails
  * Shared npm proxy setup

### Resources

  * [Slack workspace](https://cursojavascriptsede.slack.com)
  * [Github repository](https://github.com/pfraces/js-training)

### Npm proxy

Remove proxy (local)

```
npm config rm proxy
npm config rm https-proxy
```

Remove proxy (global)

```
git config --global --unset proxy
git config --global --unset http.proxy
```

Set proxy (local)

```
npm config set proxy <url>
npm config set https-proxy <url>
```

Set proxy (global)

```
git config --global proxy <url>
git config --global http.proxy <url>
```

### Session: Development environment

_TODO: Add session contents_

2018 October, 8
---------------

### @slack

  * [Semantic Versioning](https://semver.org/)
  * [Markdown](https://daringfireball.net/projects/markdown/)
  * [Markdown cheatsheet (PDF)](https://guides.github.com/pdfs/markdown-cheatsheet-online.pdf)

2018 October, 9
---------------

### @whatsapp

  * The session of Friday 12 is cancelled due to lack of assistance
  * The session of Friday 19 is cancelled due to lack of teacher availability
  * The 2nd session is postponed until Friday 26

2018 October, 23
----------------

### @whatsapp

  * We meet at 16:00 to get lunch before the session
  * Session is supposed to start at 17:00

2018 October, 24
----------------

### @whatsapp

  * `Marc Casamitjana` joined the group _(TODO: Add email)_

2018 October, 26
----------------

### 2nd session (4h)

  * `Alice da Costa`
  * `Jose Fontenla`
  * `Salvador Puglisi`
  * `Renata Montenegro`

### @whatsapp

  * We meet at 16:00 to get lunch before the session
  * Session is supposed to start at 17:00

### @slack

  * Shared dependencies for unit testing in `node.js`
  * Is floating point math broken?

### Unit Testing dependencies

```
npm install --save-dev mocha expect.js
```

**package.json**

```json
{
  "devDependencies": {
    "expect.js": "^0.3.1",
    "mocha": "^5.2.0"
  }
}
```

### Is floating point math broken?

  * <https://stackoverflow.com/questions/588004/is-floating-point-math-broken>
  * <https://stackoverflow.com/questions/12511057/float-sum-with-javascript>

### Session: Types, statements and expressions

_TODO: Add session contents_

2018 October, 28
----------------

### @slack

  * [Statically vs Dynamically Typed Languages](https://android.jlelse.eu/magic-lies-here-statically-typed-vs-dynamically-typed-languages-d151c7f95e2b)
  * [Expressions and statements](http://2ality.com/2012/09/expressions-vs-statements.html)

### Statically vs Dynamically Typed Languages

[[images/statically-vs-dynamically-typed.png]]

2018 November, 2
----------------

### 3rd session (4h)

  * `Alice da Costa`
  * `Jose Fontenla`
  * `Salvador Puglisi`
  * `Renata Montenegro`

### @whatsapp

  * We meet at 16:00 to get lunch before the session
  * Session is supposed to start at 17:00

### @slack

  * Copy by value, copy by reference

### Copy by value, copy by reference

**By value:**

[[images/copy-by-value.jpg]]

**By reference:**

[[images/copy-by-reference.jpg]]

### Session: Variables and references

_TODO: Add session contents_

2018 November, 3
----------------

### @whatsapp

  * Documentation is proposed to be updated and pushed to the github repository to be reviewed
  * Documentation is expected to be in markdown format
  * Course summary whiteboard v1
  * Course summary whiteboard v2

### Course summary v1

[[images/course-summary-v1.jpg]]

### Course summary v2

[[images/course-summary-v2.jpg]]

Changes:

  * Removed functional programming
  * Removed observables
  * Removed typescript
  * Added development workflows
  * Moved async programming to grammar

2018 November, 9
----------------

### 4th session (4h)

  * `Alice da Costa`
  * `Jose Fontenla`
  * `Salvador Puglisi`
  * `Marc Casamitjana`
  * `David Espín`
  * `Javier Luna`
  * `Renata Montenegro`

### @whatsapp

  * We meet at 16:00 to get lunch before the session
  * Session is supposed to start at 17:00
  * Shared **Kebab Maria Claret** contact: `93 528 33 27`

### @slack

  * Shared `ES Lint` configuration for the course

### ES Lint configuration

**.eslintrc.json**

```json
{
  "extends": "eslint:recommended",
  "parserOptions": { "ecmaVersion": 3 },
  "env": { "commonjs": true, "mocha": true, "node": true },
  "rules": {
    "quotes": [ "error", "single" ],
    "semi": [ "error", "always" ],
    "no-console" : "off"
  }
}
```

### Session: Control Flow: Branches

_TODO: Add session contents_

2018 November, 15
-----------------

### @slack

  * [VS Code keyboard shortcuts (PDF)](https://code.visualstudio.com/shortcuts/keyboard-shortcuts-windows.pdf)

2018 November, 16
-----------------

### @whatsapp

  * Today's session is cancelled due to lack of assistance

2018 November, 23
-----------------

### 5th session (4h)

  * `Alice da Costa`
  * `Jose Fontenla`
  * `Salvador Puglisi`
  * `Javier Luna`
  * `Renata Montenegro`

### @whatsapp

  * We meet at 16:00 to get lunch before the session
  * Session is supposed to start at 17:00

### @slack

  * Loop anathomy
  * Basic loop

### Loop anathomy

```
Loop {
  Condición
  Bloque de sentencia
  Incremento
}
```

### Basic loop

```js
while (true) {              // Bucle infinito
	if (it >= max) { break; } // Condición de salida del bucle
	statements;               // Sentencias a ejecutar en bucle
	it++;                     // Incremento de iterador
}
```

### Session: Control Flow: Loops

_TODO: Add session contents_

2018 November, 30
-----------------

### Review session (3h)

  * `Jose Fontenla`
  * `David Espín`
  * `Marc Casamitjana`

### @whatsapp

  * We meet at 17:30 to hangout before the session
  * Session is supposed to start at 18:00

### Session: Review

  * Control flow review
  * Introduction to data structures

**Arrays:**

  * Collections of any length
  * Access: square braquets, dot notation (only for attributes)
  * Iteration: `for`, `while`
  * Exercise: `at(arr, index)`
  * Exercise: `sum2(a, b)`, `sumAll(arr)`

**Objects:**

  * Interfaces, duck typing
  * Access: square brackets, dot notation
  * Reflexion: `for..in`, `in` operator, `Object.keys()`
  * Exercise: `area({ start: { x, y }, end: { x, y } })`
  * Exercise: `keys(obj)`

**Other data structures:**

  * Tuples
  * Tables
  * Matrix
  * Trees

2018 December, 1
----------------

### @whatsapp

  * Values and references

### Values and references

[[images/values-and-references.jpg]]

2018 December, 4
----------------

### @whatsapp

  * The session of December 7 is cancelled due to lack of assistance

2018 December, 12
-----------------

### @whatsapp

  * Sessions are postponed until January 11 due to christmas holidays
  * `Renata Montenegro` left the group

2019 January, 11
----------------

### 6th session (3h)

  * `Alice da Costa`
  * `Jose Fontenla`
  * `Salvador Puglisi`
  * `Marc Casamitjana`
  * `José Rodríguez`

### @whatsapp

  * We meet at 17:30 to hangout before the session
  * Session is supposed to start at 18:00

### Session: Data structures: Objects and Arrays

  * Arrays: access and iteration
  * Objects: access and reflection

2019 January, 18
----------------

### 7th session (3h)

  * `Alice da Costa`
  * `Jose Fontenla`
  * `Salvador Puglisi`
  * `David Espín`
  * `Marc Casamitjana`
  * `José Rodríguez`

### @whatsapp

  * We meet at 17:30 to hangout before the session
  * Session is supposed to start at 18:00

### Session: Functions

  * Function statements vs function expressions
  * Function scope vs block scope
  * Call stack
  * `arguments`
  * `call` and `apply`
  * IIFEs

2019 January, 25
----------------

### 8th session (3h)

  * `Jose Fontenla`
  * `David Espín`
  * `Marc Casamitjana`
  * `José Rodríguez`
  * `Javier Luna`

### @whatsapp

  * We meet at 17:30 to hangout before the session
  * Session is supposed to start at 18:00

### Session: Scope

  * Lexical scope
  * Global scope
  * Module scope
  * Browser scope, HTTP static server

2019 February, 1
----------------

### 9th session (3h)

  * `Alice da Costa`
  * `Jose Fontenla`
  * `Salvador Puglisi`
  * `Marc Casamitjana`
  * `José Rodríguez`

### @whatsapp

  * We meet at 17:30 to hangout before the session
  * Session is supposed to start at 18:00

### Session: Recursion

  * Recursive loop
  * Factorial
  * Fibonacci
  * Tree flatten

2019 February, 8
----------------

### @whatsapp

  * Today's session is canceled due to business party

2019 February, 15
-----------------

### 10th session (3h)

  * `Alice da Costa`
  * `Jose Fontenla`
  * `Salvador Puglisi`
  * `Marc Casamitjana`
  * `José Rodríguez`

### @whatsapp

  * We meet at 17:30 to hangout before the session
  * Session is supposed to start at 18:00

### @slack

  * Online code editor: <https://stackblitz.com>
  * HTML nested lists

### HTML nested lists

```html
<ol>
   <li>
       <p>First numbered Item</p>
       <ul>
           <li>one thing</li>
           <li>two things</li>
           <li>three things</li>
       </ul>
   </li>
   <li>
       <p>Second numbered Item</p>
       <ul>
           <li>one thing</li>
           <li>two things</li>
           <li>Three things</li>
       </ul>
   </li>
</ol>
```

### Session: Recursion II

  * Array iteration the LISP way
  * JSON to HTML (initial implementation)

2019 February, 19
-----------------

  * The session of February 22 is cancelled due to a member request

2019 March, 1
-------------

### 11th session (3h)

  * `Alice da Costa`
  * `Jose Fontenla`
  * `Salvador Puglisi`
  * `Marc Casamitjana`
  * `José Rodríguez`
  * `David Espín`
  * `Javier Luna`
  * `Roberto Cámara`

### @whatsapp

  * We meet at 17:30 to hangout before the session
  * Session is supposed to start at 18:00

### @slack

  * JavaScript HTML tree representation

### JavaScript HTML tree representation

```js
const appDiv = document.getElementById('app');
appDiv.innerHTML = node2html({
  tag: 'ul', children: [
    { tag: 'li', children: [ 'foo' ] },
    { tag: 'li', children: [ 'bar' ] },
    { tag: 'li', children: [
      'qux',
      { tag: 'ol', children: [
        { tag: 'li', children: [ 'foo' ] },
        { tag: 'li', children: [ 'bar' ] },
        { tag: 'li', children: [ 'qux' ] },
      ]}
    ]}
  ]
});
```

### Session: Recursion III

  * Tree traversal
  * JSON to HTML (finished algorithm)

2019 March, 6
-------------

### @whatsapp

  * Sessions are postponed 2 weeks due to heavy project workload
  * Sessions are postponed 1 more week due to teacher's birthday
  * Sessions are postponed 1 more week, until April 5 due to lack of assistance

2019 April, 5
-------------

### 1st Coding Dojo (4h)

  * `Alice da Costa`
  * `Jose Fontenla`
  * `Marc Casamitjana`
  * `José Rodríguez`

### @whatsapp

  * We meet at 17:30 to hangout before the session
  * Session is supposed to start at 18:00

### @slack

  * <http://codingdojo.org/>
  * <http://codingdojo.org/WhatIsCodingDojo/>
  * <http://codingdojo.org/KataCatalogue/>
  * [VS Code live share quick start](https://docs.microsoft.com/en-us/visualstudio/liveshare/quickstart/share)

### Coding Dojo: Roman Numbers Kata

_TODO: Add session contents_

2019 April, 12
--------------

### 12th session (3h)

  * `Alice da Costa`
  * `Jose Fontenla`
  * `Salvador Puglisi`
  * `Marc Casamitjana`
  * `José Rodríguez`

### @whatsapp

  * We meet at 17:30 to hangout before the session
  * Session is supposed to start at 18:00

### @slack

  * [Debugging current file in VS Code](https://stackoverflow.com/a/46505566)

### Session: Debugger and exception handling

_TODO: Add session contents_

### Basics completed!

[[images/basics-completed.jpg]]

2019 April, 15
--------------

### @whatsapp

  * Course summary v3

### Course summary v3

[[images/course-summary-v3.jpg]]