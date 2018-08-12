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


Lifecycle Events:

1.) Constructor: establishes the initial state of the component

2.) Render: draws the UI

3.) componentDidMount: after the constructor is called and the component is mounted to the DOM, this gets called
	-used for things like ajax requests to fetch data

4.) componentDidUpdate: invoked whenever the component updates. Not called on the initial render
        -when we know the component isn't going to remount but we want to update that component with new data, we would put the logic here. Comparing the old data to the new data, if it does not match, update with new data.

5.) componentWillUnmount: invoked whenever a component is removed from the dom
	-such as changing routes
	-a listener that was created in DidMount would need to be removed here to prevent memory leaks

6.) getDerivedStateFromProps: if you want to get the parent component props and set those props on the local state of the component

7.) shouldComponentUpdate: checks conditions set to see if the component should rerender



APIs talk to external resources

When styling within a component, it may be necessary to use className= instead of class=

use path when: you're building nested routes you use path because you want to keep the dynamic portion of the route

use url when: you're building nested link components to get the exact url

If you want to pass props to a component using React router, use render:

`
<Route path={`{match.path}/:topicId`} render ={() => {
    return <Topic props='value' />\
}} />
`


## next steps ## 
* Higher Order Components
* Render props
* New context api for react
* Redux Modex
*