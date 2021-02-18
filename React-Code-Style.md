# Introduction

In this doc you can check React code styling and rules of components, context, propTypes etc. Using these rules is strongly advisable when contributing to Corgis project.

## Basic Rules

- Include only one React component per file. If you need a similar component, but not the same, you can create a module.
- Always use JSX syntax and name files as `.jsx`, but not `.js`.
- Do not use React.createElement unless you're initializing the app from a file that is not JSX.
- Use [`prop-types`](https://www.npmjs.com/package/prop-types) package to props, if you need to pass an object of data you can add a separate interface in `types/`.

## Functional Components

The use of Functional Components is preferable to Classes because of their conciseness and the ability to use hooks.

Example:

```jsx
// Function
const HomePage = () => {
  const nearContext = useContext(NearContext);
  const { getDisplayCorgis, displayCorgis } = useContext(ContractContext);

  const signIn = () => {
    nearContext.signIn();
  };

  useEffect(() => {
    getDisplayCorgis();
  }, [getDisplayCorgis]);

  return (
    <div className='home'>
      <Poster requestSignIn={signIn} isLoading={nearContext.isLoading} user={nearContext.user} />
      <ShowCase corgis={displayCorgis} />
    </div>
  );
};

// Class
class HomePage extends Component {
  nearContext = this.props.nearContext;
  contractContext = this.props.contractContext;

  signIn = () => {
    this.nearContext.signIn();
  };

  componentDidMount() {
    this.contractContext.getDisplayCorgis();
  }

  componentDidUpdate() {
    this.contractContext.getDisplayCorgis();
  }

  render() {
    return (
      <div className='home'>
        <Poster requestSignIn={this.signIn} isLoading={this.nearContext.isLoading} user={this.nearContext.user} />
        <ShowCase corgis={this.contractContext.displayCorgis} />
      </div>
    );
  }
}
```

Route example:

```jsx
// Function
<Route exact path='/'>
  <HomePage />
</Route>

// Class
<Route exact path='/'>
  <NearContext.Consumer>
    {(nearContext) => (
      <ContractContext.Consumer>
        {(contractContext) => <HomePage nearContext={nearContext} contractContext={contractContext} />}
      </ContractContext.Consumer>
    )}
  </NearContext.Consumer>
</Route>;
```

## Naming

- Extensions: Use .jsx extension for React components.
- Filename: Use PascalCase for filenames e.g. `CorgiCard.jsx`.
- Reference Naming: Use PascalCase for React components and camelCase for their instances.

```jsx
// Incorrect
import corgiCard from './CorgiCard';

// Correct
import CorgiCard from './CorgiCard';

// Incorrect
const CorgiCard = <CorgiCard />;

// Correct
const corgiCard = <CorgiCard />;
```

- Props Naming: Avoid using DOM component prop names for different purposes.

```jsx
// Incorrect
<Quote style="big" />

// Incorrect
<Quote className="quote--big" />

// Correct
<Quote size="big" />
```

## Alignment

- Follow these alignment styles for JSX syntax.

```jsx
// Incorrect
<Foo superLongParam="bar"
     anotherSuperLongParam="baz" />

// Correct
<Foo
  superLongParam="bar"
  anotherSuperLongParam="baz"
/>

// If props fit in one line then keep it on the same line
<Foo bar="bar" />

// Children get indented normally
<Foo
  superLongParam="bar"
  anotherSuperLongParam="baz"
>
  <Quux />
</Foo>

// Incorrect
{showButton &&
  <Button />
}

// Incorrect
{
  showButton &&
    <Button />
}

// Correct
{showButton && (
  <Button />
)}

// Correct
{showButton && <Button />}

// Correct
{someReallyLongConditional
  && anotherLongConditional
  && (
    <Foo
      superLongParam="bar"
      anotherSuperLongParam="baz"
    />
  )
}

// Correct
{someConditional ? (
  <Foo />
) : (
  <Foo
    superLongParam="bar"
    anotherSuperLongParam="baz"
  />
)}
```

## Spacing

- Always include a single space in your self-closing tag.

```jsx
// bad
<Foo/>

// Please NEVER do this
<Foo                 />

// bad
<Foo
 />

// good
<Foo />
```

- Do not pad JSX curly braces with spaces.

```jsx
// bad
<Foo bar={ baz } />

// good
<Foo bar={baz} />
```

## Props

- Always use camelCase for prop names, or PascalCase if the prop value is a React component.

```jsx
// bad
<Foo
  UserName="hello"
  phone_number={12345678}
/>

// good
<Foo
  userName="hello"
  phoneNumber={12345678}
  Component={SomeComponent}
/>
```

- Omit the value of the prop when it is explicitly `true`.

```jsx
// bad
<Foo
  hidden={true}
/>

// good
<Foo
  hidden
/>

// good
<Foo hidden />
```

- Always include an alt prop on <img> tags.

```jsx
// bad
<img className='logo__image' src={logo} />

// good
<img className='logo__image' src={logo} alt='logo' />

// good
<img className='logo__image' src={logo} alt='' />
```

- Avoid using an array index as key prop, prefer a stable ID.

- Always define explicit defaultProps for all non-required props.

## Tags

- Always self-close tags that have no children.

```jsx
// bad
<Foo hidden></Foo>

// good
<Foo hidden />
```

- If your component has multiline properties, close its tag on a new line.

```jsx
// Incorrect
<Foo
  hidden />

// Correct
<Foo
  hidden
/>
```

## Methods

- Do not use underscore prefix for internal methods of a React component.

```jsx
// Incorrect
const MyComponent = () => {
  const _onClickSubmit = () => {
    // do stuff
  };
};

// Correct
const MyComponent = () => {
  const onClickSubmit = () => {
    // do stuff
  };
};
```
