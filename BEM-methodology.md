# Introduction

BEM (Block, Element, Modifier) is a component-based approach to web development. The idea behind it is to divide the user interface into independent blocks. This makes interface development easy and fast even with a complex UI, and it allows reuse of existing code without copying and pasting.

More information you can find [here](https://en.bem.info/methodology/).

Almost all examples will be in jsx style for html and SCSS for CSS since we are using React and SCSS.

## Block

A functionally independent page component that can be reused. In HTML, blocks are represented by the class attribute.

- The block name describes its purpose ("What is it?" — `menu` or `button`), not its state ("What does it look like?" — `red` or `big`).

Example:

```jsx
// Correct
<div className='quote'></div>

// Incorrect
<div className='meaningful-text'></div>
```

- You shouldn't set the external geometry (margin) or positioning for the block.
- You shouldn't use CSS tag or ID selectors when using BEM.

### Guidelines

### Nesting

- Blocks can be nested in each other.
- You can have any number of nesting levels.

Example:

```jsx
// `header` block
<header className='header'>
  {/* Nested `logo` block */}
  <div className='logo'></div>

  {/* Nested `nav` block */}
  <nav className='nav'></nav>
</header>
```

## Element

- The element name describes its purpose ("What is this?" — item, text, etc.), not its state ("What type, or what does it look like?" — red, big, etc.).

- The structure of an element's full name is block-name\_\_element-name. The element name is separated from the block name with a double underscore (\_\_).

Example with React:

```jsx
<div className='poster-footer'>
  <h2 className='poster-footer__title'>Corgis Display</h2>

  <img className='poster-footer__image' src={raritySampleSVG} alt='' />
</div>
```

### Guidelines

### Nesting

- Elements can be nested inside each other.

- You can have any number of nesting levels.

- An element is always part of a block, not another element. This means that element names can't define a hierarchy such as block\_\_elem1\_\_elem2.

Example:

```jsx
// Correct
<div className='colorpicker'>
  <label className='colorpicker__result' style={{ backgroundColor: color }}>
    <input className='colorpicker__input' type='color' value={color} onChange={(event) => handleColor(event)} />
    <div className='colorpicker__select'>w</div>
  </label>

  <div className='colorpicker__description'>
    <p className='colorpicker__title'>{title || 'Colorpicker'}</p>
    <p className='colorpicker__hex'>{color}</p>
  </div>
</div>

// Incorrect
<div className='colorpicker'>
  <label className='colorpicker__result' style={{ backgroundColor: color }}>
    <input className='colorpicker__result__input' type='color' value={color} onChange={(event) => handleColor(event)} />
    <div className='colorpicker__result__select'>w</div>
  </label>

  <div className='colorpicker__description'>
    <p className='colorpicker__description__title'>{title || 'Colorpicker'}</p>
    <p className='colorpicker__description__hex'>{color}</p>
  </div>
</div>
```

SCSS example:

```scss
.colorpicker {
  &__result {
    // styles
  }

  &__input {
    // styles
  }

  &__description {
    // styles
  }

  &__title {
    // styles
  }
}
```

This allows you to change a block's DOM structure without making changes in the code for each separate element.

Example:

```jsx
<div className='colorpicker'>
  <p className='colorpicker__title'>{title || 'Colorpicker'}</p>

  <label className='colorpicker__result' style={{ backgroundColor: color }}>
    <input className='colorpicker__input' type='color' value={color} onChange={(event) => handleColor(event)} />
    <div className='colorpicker__select'>w</div>
  </label>

  <div className='colorpicker__description'>
    <p className='colorpicker__hex'>{color}</p>
  </div>
</div>
```

### Membership

An element is always part of a block, and you shouldn't use it separately from the block.

Example:

```jsx
// Incorrect
<p className='colorpicker__title'>{title || 'Colorpicker'}</p>

<p className='colorpicker__hex'>{color}</p>

<div className='colorpicker'>
  {...}
</div>
```

## Modifier

An entity that defines the appearance, state, or behavior of a block or element.

- The modifier name describes its appearance ("What size?" or "Which color?" and so on —
  `small` or `blue`), its state ("How is it different from the others?" — `disabled`, `focused`, etc.) and its behavior ("How does it behave?" or "How does it respond to the user?" — such as `left-top`).

- The modifier name is separated from the block or element name by two hyphens (--).

- The structure of the modifier's full name follows the pattern:

* block--modifier

* block\_\_element--modifier

Example:

```jsx
// size: 'small' | 'big'
<div className={classNames('quote', `quote--${size}`)}>
  <p className='quote__text' style={{ color }}>
    <FaQuoteLeft size={quoteIconSize} /> {text} <FaQuoteRight size={quoteIconSize} />
  </p>
</div>
```

_*Note*_:

- `classNames` is used to make beautiful classnames and easy bind modifiers. More information [here](https://www.npmjs.com/package/classnames).

- `<FaQuoteLeft />` and `<FaQuoteRight />` are part of `react-icons` package.

### Guidelines

### A modifier can't be used alone

```jsx
// Correct
<div className='quote quote--small'>
  {...}
</div>

// Incorrect
<div className='quote--small'>
  {...}
</div>
```
