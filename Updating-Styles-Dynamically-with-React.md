In most cases, the CSS styling is done within a separate CSS file and referenced in the React code via classes. However, there may be times that you'll need to update a specific styling property dynamically. Creating a new class for a single property seems like overkill. 

In this case, the styling property can be overridden dynamically. For example (where style is specified), 
```javascript
  let button = <button className="light-square" onClick={props.onClick} style={{ background: 'rgb(255, 246, 124)' }}>
    {props.value}
  </button>
```
REF: [here](https://github.com/tonyOreglia/react/blob/3cacf203fec7fa08a3aae5d86a8e8f9a08710f88/chess-board/src/index.js#L13) 

In this case, the background property is changed to emphasize a square that has been clicked.

Here is a good, more general reference regarding dynamic styles with React native: https://medium.com/@henrytran/basics-dynamic-styles-with-react-react-native-29f41e552164
