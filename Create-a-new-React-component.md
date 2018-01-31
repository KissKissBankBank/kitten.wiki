## Style

This project follows the [JavaScript Standard Style Guide](http://standardjs.com/).

## Structure

```js
// [assets/javascripts/kitten/foobar.js]

// Imports (librairies, other components…).
import React, { Component } from 'react'
import classNames from 'classnames'
import objectAssign from 'core-js/library/fn/object/assign'
import OtherComponent from 'kitten/components/other-component'

// React component class.
class FooBar extends Component {

  // Constructor.
  constructor(props) {
    super(props) // props if you use this.props in your constructor.
    …
    this.handleClick = this.handleClick.bind(this)
  }

  // Mount/Unmount/Receive/Update…
  componentDidMount() {}
  componentWillUnmount() {}
  componentWillReceiveProps() {}
  componentWillUpdate() {}

  // Component methods.
  getFoobarId() {
    return 'k-FooBar'
  }

  // Component listener callbacks.
  handleClick(event) {
    event.stopPropagation()
    event.preventDefault()

    …
  }

  // Rendering.
  render() {
    const foobarClassName = classNames('k-FooBar', this.props.className)

    return(
      <div 
        ref="foobar" 
        id={ this.getFoobarId() }
        className={ foobarClassName }
        onClick={ this.handleClick }
      >
        <h1>{ this.props.title }</h1>

        <OtherComponent />
      </div>
    )
  }
}

// Type checking.
FooBar.propTypes = {
  title: React.PropTypes.string,
}

// Default props.
FooBar.defaultProps = {
  title: 'FooBar',
}

// Export component.
export default FooBar
```

## Importation in Kitten

```js
// [lib/kitten/configuration.rb]

components: [
  { path: 'components/{the-name}/{component-name}',
    name: 'the-component-name'
  },
],
```

## Importation in view

```js
// [app/views/kitten/components/foobar.html.erb]

<%= example `Foobar` do %>
  <%= react_component `Foobar` %>
<% end %>
```

## Importation in app

To use this component, you must add it to the application client and save it in the map of the components that can be accessed on the application.

```js
// [client/entries/app-kitten.js]

…
import FooBar from 'kitten/components/foobar'
…
ReactOnRails.register({
  …,
  FooBar,
  …,
})
```