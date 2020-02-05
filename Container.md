### Definition:
This class provides all other basic components with main fields and methods.
* **Extends**:  `BaseComponent`
### Usage:
* A class is used to create components, that can includes some forms, grids, panels, buttons and e.t.c. 

`class MyClass extends Core.Container {
constructor(props) {
super(props){...}
}
}`
### Info:
#### State: in dev
#### Properties:
<table><tr><th>Property Name</th><th>Definition</th><th>Type</th><th>Default</th></tr><tr><td>width</td><td>width of component</td><td>{string/number}</td><td>100%</td></tr><tr><td>height</td><td>height of component</td><td>{string/number}</td><td>100%</td></tr><tr><td>targetId</td><td>an Id of element which this component should be rendered</td><td>{string}</td><td>null</td></tr><tr><td>config</td><td>configuration of component</td><td>{object}</td><td>{ }</td></tr><tr><td>displayTitle</td><td>should the component display the title</td><td>{boolean}</td><td>true</td></tr><tr><td>title</td><td>title of component</td><td>{string}</td><td>Default Container</td></tr><tr><td>items</td><td>an array, with child elements of component</td><td>{object}</td><td>[ ]</td></tr><tr><td>style</td><td>css for component</td><td>{object}</td><td>[ ]</td></tr><tr><td>reference</td><td>query dom reference</td><td>{string}</td><td>null</td></tr><tr><td>store</td><td>an array, with data of component</td><td>{object}</td><td>[ ]</td></tr><tr><td>cls</td><td>name of the CSS/SASS class</td><td>{string}</td><td>null</td></tr></table>

#### Methods:

<table><tr><th>Method name</th><th>Params</th><th>Definition</th><th>Return</th></tr><tr><td>setWidth(value)<br></td><td>value {string/number}<br></td><td>The method sets special width to component.<br></td><td>Component</td></tr><tr><td>getWidth()<br></td><td>none</td><td>The method gets current width of component.</td><td>width {number}</td></tr><tr><td>setHeight(value)<br></td><td>value {string/number}</td><td>The method sets special height to component.</td><td>Component</td></tr><tr><td>getHeight()<br></td><td>none</td><td>The method gets current height of component.</td><td>height {number}</td></tr><tr><td>getId()<br></td><td>none</td><td>The method gets unique ID of component.</td><td>id {number}</td></tr><tr><td>setAttribute(name, value)<br></td><td>name {string}; value {string}</td><td>The method sets special attribute to dom element.</td><td>Component</td></tr><tr><td>getAttribute(name)</td><td>name {string}</td><td>The method gets the value of the attribute by its name.</td><td>Attribute value {string}</td></tr><tr><td>getStore()</td><td>none</td><td>The method gets component's store.</td><td>Store {object}</td></tr><tr><td>getElement()</td><td>none</td><td>Method gets DOM of component.</td><td>DOM {object}</td></tr><tr><td>render(target)</td><td>target {string}</td><td>The method renders component at the given `target` into params or `targetId` in props.</td><td>Component</td></tr><tr><td>setTitle(title)</td><td>title {string}</td><td>The method sets title of current component.</td><td>Component</td></tr><tr><td>getTitle()</td><td>none</td><td>The method gets title of current component, even if this not displayed.</td><td>title {string}</td></tr></table> 

