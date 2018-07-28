DOM: Document Object Model (writes to the screen but was meant for static pages, any update requires a full page refresh)
VirtualDOM: A small virtual portion of the DOM that can be edited dynamically without refreshing the whole model. These cannot write to the screen but talk to the DOM.

PIT mutation testing: Automatically sends mutations to your junits and if the mutation survives, you got bad tests yo.

mapping (keep at this for better understanding.)

React Component vs React Element?
-a component is a function or class that optionally accepts input and returns a react element
-components cannot be children, you must return an element to render as a child

babel translates your JSX into normal javascript. JSX seems to be a bit more user friendly.


A functional component returns the UI of the component
a class component can specify what the UI will look like using the render() method