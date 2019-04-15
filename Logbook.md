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

  * The session of Friday 12 is cancelled due to lack of participants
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
  * Course is closed to 4 places
  * Course summary whiteboard v1
  * Course summary whiteboard v2

### @slack

  * Yet another online JavaScript book: <http://speakingjs.com/>

### Course is closed to 4 places

Places are reserved for the ones with more attendance:

  * `Alice da Costa`
  * `Jose Fontenla`
  * `Salvador Puglisi`
  * `Renata Montenegro`

Other attendants are welcome as listeners

### Course summary whiteboard

**v1**

[[images/course-summary-v1.jpg]]

**v2**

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

  * Today session is cancelled due to lack of participants

2018 November, 23
-----------------

### 5th session (4h)

_TODO: Add participants_

### @slack

_TODO: Add contents from slack_

### Session: Control Flow: Loops

_TODO: Add session contents_

2018 November, 30
-----------------

### Review session (3h)

Participants:

  * `Jose Fontenla`
  * `David Espín`
  * `Marc Casamitjana`

### @slack

_TODO: Add contents from slack_

### Session: Review

  * Control flow review
  * Introduction to data structures

_TODO: Add session contents_

2018 December, 12
-----------------

### @whatsapp

  * `Renata Montenegro` left the group

2019 January, 11
----------------

### 6th session (3h)

_TODO: Add participants_

### @slack

_TODO: Add contents from slack_

### Session: Data structures: Objects and Arrays

_TODO: Add session contents_

2019 January, 18
----------------

### 7th session (3h)

_TODO: Add participants_

### @slack

_TODO: Add contents from slack_

### Session: Functions: `arguments`, `call`, `apply`

_TODO: Add session contents_

2019 January, 25
----------------

### 8th session (3h)

_TODO: Add participants_

### @slack

_TODO: Add contents from slack_

### Session: Functions: Scope, call stack, IIFEs

_TODO: Add session contents_

2019 February, 1
----------------

### 9th session (3h)

_TODO: Add participants_

### @slack

_TODO: Add contents from slack_

### Session: Recursive algorithms

  * Recursive loop
  * Factorial
  * Fibonacci
  * Tree flatten
  
_TODO: Add session contents_

2019 February, 15
-----------------

### 10th session (3h)

_TODO: Add participants_

### @slack

_TODO: Add contents from slack_

### Session: Recursive algorithms II

  * Array iteration
  * JSON to HTML (initial implementation)

_TODO: Add session contents_

2019 March, 1
-------------

### 11th session (3h)

_TODO: Add participants_

### @slack

_TODO: Add contents from slack_

### Session: Recursive algorithms III

  * JSON to HTML (finished algorithm)

_TODO: Add session contents_

2019 April, 5
-------------

### 1st Coding Dojo (4h)

Participants:

  * Alice da Costa
  * Jose Fontenla
  * Marc Casamitjana
  * Jose Rodríguez

### @slack

_TODO: Add contents from slack_

### Coding Dojo: Roman Numbers Kata

_TODO: Add session contents_

2019 April, 12
--------------

### 12th session (3h)

_TODO: Add participants_

### @slack

_TODO: Add contents from slack_

### Session: Debugger and exception handling

_TODO: Add session contents_