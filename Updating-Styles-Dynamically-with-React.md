In most cases, the CSS styling is done within a separate CSS file and referenced in the React code via classes. However, there may be times that you'll need to update a specific styling property dynamically. Creating a new class for a single property seems like overkill. 

In this case, the styling property can be overridden dynamically. See the format used [here](https://github.com/tonyOreglia/react/blob/master/chess-board/src/index.js#L11) 

In this case, the background property is changed to emphasize a square that has been clicked: 

![](https://drive.google.com/file/d/1QLM7ITT6ojPUu4v8bH9c_uBuqe4LMzrB/view?usp=sharing)


Here is a good, more general reference regarding dynamic styles with React native: https://medium.com/@henrytran/basics-dynamic-styles-with-react-react-native-29f41e552164
