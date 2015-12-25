

###[Mixins](https://facebook.github.io/react/docs/reusable-components.html)

Components are the best way to reuse code in React, but sometimes very different components may share some common functionality. These are sometimes called cross-cutting concerns. React provides mixins to solve this problem.

__Note: currently React ES6 doesn't support Mixins__

###[propType](https://facebook.github.io/react/docs/reusable-components.html)
As your app grows it's helpful to ensure that your components are used correctly. We do this by allowing you to specify propTypes. React.PropTypes exports a range of validators that can be used to make sure the data you receive is valid. When an invalid value is provided for a prop, a warning will be shown in the JavaScript console