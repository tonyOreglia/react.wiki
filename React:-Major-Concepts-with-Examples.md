This is a summary of major concepts learned whilst
* reading the first chapter of `FULLSTACK REACT: The Complete Guide to ReactJS and Friends` (titled `Your first React Web Applications`)
* Completing the official React introduction tutorial, [here](https://reactjs.org/tutorial/tutorial.html)
[REF](https://github.com/tonyOreglia/react/tree/master/tic-tac-toe) 
* And susbsequently working on my own basic React app [here](https://github.com/tonyOreglia/react/tree/master/chess-board) 


### Important Concepts 
# React Component 
Components are a central concept in React. A React component _is_ a UI component. 

There are two classes of components, parent and child. 

React components are standalone. In other words, each component includes its own markup and view logic. This makes React components easy to reuse. 

React apps are generally organized around components. Thus, a React app is generally talked about in a Component centric way. 

From the code perspective, a React component is a Javascript class that extends React.Component. An example component from the simple [chess UI](https://github.com/tonyOreglia/react/tree/master/chess-board) I've worked on

```javascript
class Game extends React.Component {
  constructor(props) {
    super(props);
    const blackStartingPos = [
      '♜', '♞', '♝', '♛', '♚', '♝', '♞', '♜',
      '♟', '♟', '♟', '♟', '♟', '♟', '♟', '♟']
    const whiteStartingPos = [
      '♙', '♙', '♙', '♙', '♙', '♙', '♙', '♙',
      '♖', '♘', '♗', '♕', '♔', '♗', '♘', '♖']
    this.state = {
      history: [{
        squares: blackStartingPos.concat(Array(32).fill(null), whiteStartingPos)
      }],
      stepNumber: 0,
      selectedSq: null
    };
  }
```

A component class only needs one member function, namely, `render()`. Notice the state and Props referenced in the code above. More on these concepts below. 

Key Concept: **React components can render other React components.** 

### React Component Properties i.e. Props
Props can be passed from a parent component to a child component. In fact, the parent component owns the props of its child components. 

For example, in this `render()` function within the Game component, we are passing down the props 
* squares
* onClick
* selected

to the Board component. Note that, `onClick` is a function. Passing a function to a child component is the canonical way in which to enable child components to pass events and information back up to parent components. 

`key` is a special prop. The value of `key` must be unique for each component instance in an array. React uses this value to create unique bindings for each instance of a particular component. That way React can determine which indexes of the array have been updated. This has to do with the way in which React updates the virtual DOM each time a component is rendered. 
An example of using this property is here
```javascript 
renderSquare(i) {
    let selected = false;
    if (i === this.props.selected) {
      selected = true;
    }
    return (
      <Square
        key={i}
        value={this.props.squares[i]}
        onClick={() => this.props.onClick(i)}
        index={i}
        selected={selected}
      />
    );
  }

  render() {
    let sqs;
    let rows = [];
    for (let i = 0; i < 8; i++) {
      sqs = [];
      for (let j = 0; j < 8; j++) {
        sqs.push(this.renderSquare(j + i*8));
      }
      rows.push(
      <div key={i} className="board-row">
        {sqs}
      </div>
      )
    }
    return (
      <div>
        {rows}
      </div>
    );
  }
}

``` 
In this example, `i` is the index of the square which is being added to an array named `rows`. The index is used as the `key` value since the array is never re-ordered. 

### Component State
Each Component owns it's own State i.e. `this.state`. `this.state` should always be updated using `this.setState()`. For example, this function within the Board component is handling a click on the chess board. 

[REF](https://github.com/tonyOreglia/react/blob/3cacf203fec7fa08a3aae5d86a8e8f9a08710f88/chess-board/src/index.js#L87)
```javascript
  handleClick(i) {
    // unset the selected square if it's reclicked
    if (i === this.state.selectedSq) {
      this.setState({
        selectedSq: null
      });
    return;
    }
```
If an index is clicked but it has already been selected previously, then set the `selectedSq` state to null. In other words, un-select that square. 

Any time the State or Props of a component are updated, the component renders itself. 

State should never be modified outside of `this.setState()`. This is because there is some magic done behind the scenes by `this.setState()` which we do not want to bypass.  More information [here](https://css-tricks.com/understanding-react-setstate/). 

It is very important to aways treat the `this.state` object as immutable. This means care should be taken when updating `this.state` to use functions that do not affect the function parameters, but rather return a new piece of data. 

`Object.assign()` is a common function used to update JS Objects without mutating the state. For example, 
```
Object.assign({}, person, {
  age: 30
})
```

![](https://wecodetheweb.com/2016/02/12/immutable-javascript-using-es6-and-beyond/immutability.png)  

### Render
All React Components require a `render()` method. This is the only required method. 

Render is a function whose output depends on (and only on) `this.props` and `this.state`. Thus, rendering React Components is deterministic.


### Other
React's true power is in creating dynamic interfaces. 

JSX may be used to make the code more readable. This enables using HTML like syntax within the render method. The HTML is transpiled into Javascript. Read about JSX [here](https://reactjs.org/docs/introducing-jsx.html) 


