This is a summary of major concepts from the first chapter of `FULLSTACK REACT: The Complete Guide to ReactJS and Friends`

Part I, chapter 1 is titled `Your first React Web Applications`

### Important Concepts 
# React Component 
Components are a cetral concept in React. A React component is a UI component. 

There are two classes of components, parent and child. 

React components are standalone. Each component includes it's own markup and view logic. This makes React component easy to reuse. 

React apps are generally organized around components. Thus, a React app is generally talked about in a Component centric way. 

**React components can render other React components.** 

### Data Object Model 

### React Component Properties i.e. Props
Props can be passed from a parent component to a child component. In fact, the parent component owns the props of its child components. 

`key` is a special prop. The value of `key` must be unique for each component instance. React uses this value to create unique bindings for each instance of a particular component. 

Functions may be passed to children via Props. This is the standard method of enabling children to communicate events up to parent Components. 

### Component State
Each Component owns it's own State i.e. `this.state`. `this.state` can be updated using `this.setState()`. 

Any time the State or Props of a component are updated, the component renders itself. 

State should never be modified outside of `this.setState()`. This is because there is some magic done behind the scenes by `this.setState()` which we do not want to bypass.  

`this.state` object should be treated as immutable. This means care should be taken when updating `this.state` to use functions that do not affect the function parameters, but rather return a new piece of data.  

### Render
All React Components require a `render()` method. This is the only required method. 

Render is a function of (and only of) `this.props` and `this.state`. Thus, rendering React Components is deterministic.  


### Other
React's true power is in creating dynamic interfaces. 

JSX may be used to make the code more readable. This enables using HTML like syntax within the render method. The HTML is transpiled into Javascript.


