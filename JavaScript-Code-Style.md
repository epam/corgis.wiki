## Introduction

In this document you can check the general JavaScript code styling and rules. Using these rules is strongly advisable when contributing to Corgis project.

## Variable declaration

- One variable declaration per line is preferable to multiple
- Use let only when you know the value will be updated, otherwise use const

```javascript
const foo = 'foo';
const num = 2;
let bar = 'bar';

bar = foo; // this one is fine
foo = bar; // will be error
```

## Tabs and indentation

- Do not use tab character, use spaces instead
- Tab size is 2 spaces
- Indentation is 1 tab size (2 spaces)
- Continuation indent is 1 tab size
- Empty lines must not keep indents
- Blank lines can be added for readability
- 2 consecutive blank lines are allowed
- `case` branches in switch statements must be indented

```javascript
function foo() {
  const bar = 'bar';

  switch (bar) {
    case 'bar':
      alert('Expected...');
      break;

    case 'foo':
      alert('Unexpected...');
      break;

    default:
      alert('default');
      break;
  }
}
```

## Semicolons and quotation

- Statements must always be terminated with semicolon.
- Single quotes are preferred to double quotes. Exceptionally, double quotes might be used if single quotes would require escaping

```javascript
const foo = 'just a string';
const bar = "I'm using single quotes inside";
```

## Spaces

- Do not add before:
  - function declaration
  - function call

```javascript
function foo() {
  return 0;
}

foo();
```

- Add after:
  - `if`
  - `for`
  - `while`
  - `switch`
  - `catch`

```javascript
if (i > 10) {
  for (var j = 0; j < 10; j++) {
    switch (j) {
      case 0:
        alert('zero');
        break;

      case 1:
        alert('one');
        break;

      default:
        alert('default');
        break;
    }
  }
}
```

### Around operators

- Add around:
  - assignment operators (=, +=, ...)
  - logical operators (&&, ||)
  - equality operators (==, ===, !=, !==)
  - relational operators (<, >, <=, >=)
  - bitwise operators (&, |, ^, ...)
  - additive operators (+, -) and multiplication operators (\*,/,%)
  - shift operators (<<,>>,>>>, ...)

```javascript
const a = 0;
const b = i == j || j > 5;
const c = (j << 2) & 4;
const d = (a += 1);
const e = a + d;
```

- Do not add around:
  - unary operators (!, -, +, ++, --)

```javascript
j++;
bar = !foo;
```

### Before left brace

- Add before:
  - function
  - `if`
  - `else`
  - `for`
  - `while`
  - `do`
  - `switch`
  - `try`
  - `catch`
  - `finally`

### Before keywords

- Add before:
  - `else`
  - `while`
  - `catch`
  - `finally`

```javascript
var foo = function () {
  if (bar) {
    try {
      baz();
    } catch (error) {
      alert('Failure: ' + error.message);
    } finally {
      alert('Finally!!');
    }
  } else {
    doSomethingElse();
  }
};
```

### Within

- Do not add within:
  - brackets
  - object literal braces
  - function call, function declaration, `if`, `for`, `while`, `switch` or `catch` parentheses

### In ternary operators

- Add
  - before `?`
  - after `?`
  - before `:`
  - after `:`

```javascript
const c = j > 5 ? 'j > 5' : 'j <= 5';
```

### Other

- Add
  - after comma
  - after property name-value separator (:)
- Do not add
  - before comma
  - before semicolon
  - before property name-value separator (:)

## Braces

We use egyptian braces.
Also, braces are required in every block elements, even if they are oneliners (`if`, `while`, `do...while`, `try...catch...finally`, etc...)

```javascript
// do this
async function foo() {
  const bar = await fetchBar();

  if (!!bar) {
    doSomething();
  }
}

// but not this
async function foo() {
  const bar = await fetchBar();

  if (!!bar) doSomething();
}
```

## Wrapping

We use a soft wrap of 120 characters long. Also:

- Function declaration arguments may wrap if long and aligned when multiline.
- Function call arguments may wrap if long and aligned when multiline.
- Object literals must always be chopped

```javascript
foo() {};

foo() {
  // do something
};

foo(arg1, arg2);

foo(
  arg1,
  arg2,
  ...
  arg10,
);

foo(
  arg1,
  arg2,
  ...
  arg10,
) {};

foo(
  arg1,
  arg2,
  ...
  arg10,
) {
  // do something
};
```
