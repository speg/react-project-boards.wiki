Welcome to the react-project-boards wiki!

Testing `React.memo`. `props` is shallowly compared. Thus `[] & {}` will not be equal.
We can pass a second argument which receives `prevProps, nextProps` and `returns `true` if they are equal.
Here we naively iterate through `props.data` and compare against `prevProps.data`.

```jsx
const Test = React.memo(props => {
  const [time, setTime] = React.useState(new Date());

  if (props.parent) {
    console.log('Rendering Test Parent.')
    React.useEffect( () => {
      setTimeout(() => {setTime(new Date())}, 3000);
      // force parent to re-render
    }, [])
  } else {
    console.log('Redering test child.', time, props);
  }

  if (props.parent) {
    return e('div', {}, 'Test Parent', e(Test, {data: [1, 2, time.getSeconds()]}))
  } else {
    return e('div', {}, 'Test Child')
  }
}, (prevProps, nextProps) => {
  for (let i=0; i < now.data.length; i++) {
    if (prev.data[i] !== now.data[i]) {
      console.log(prev.data[i], 'not equal', now.data[i])
      return false
    };
  }
  return true});

ReactDOM.render(e(Test, {parent: true}), domContainer)
```