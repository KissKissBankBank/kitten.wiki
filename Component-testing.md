## Testing stack:

To test React components, we use the following stack:

- **Mocha**: JavaScript test framework (https://mochajs.org/)
- **Chai**: Assertion library (`expect`, `should` and `assert`) (http://chaijs.com/)
- **Enzyme**: Testing utility for React (https://github.com/airbnb/enzyme)
- **chai-enzyme**: Adds assertions for Enzyme (https://github.com/producthunt/chai-enzyme)
- **SinonJS**: Test spies, stubs and mocks (http://sinonjs.org/)

## Launch tests

```sh
bin/test assets/javacripts/kitten/components/[file_name]/[component_name].test.js
```

## Configuration

The Mocha configuration is in `/assets/javascrits/kitten/config/test-setup.js`.

## Write tests

We add the tests file in the same folder than the component. E.g.:

```js
// assets/javascripts/kitten/components/box/link-box.js

import React, { Component } from 'react'

export class LinkBox extends Component {
  render() {
    return (
      <a className={ linkBoxClassNames } href={ this.props.href }>
        <div className="k-LinkBox__container">
          <div className="k-LinkBox__paragraph">
            <p className="k-LinkBox__title">{ this.props.title }</p>
            <p className="k-LinkBox__text">{ this.props.text }</p>
          </div>

          <div className="k-LinkBox__navigation k-LinkBox__navigation--withAnimation">
            <span title="Suivant" className="k-LinkBox__button …">
              <svg className="k-ButtonIcon__svg"
                   xmlns="http://www.w3.org/2000/svg"
                   viewBox="0 0 10 10">
                <path d="M7.828,5L6.414,6.413L2.172,2.172l1.414-1.415L7.828,5z"/>
                <path d="M7.828,5L3.586,9.243L2.172,7.827l4.242-4.241L7.828,5z"/>
              </svg>
            </span>
          </div>
        </div>
      </a>
    )
  }
}
```

```js
// assets/javascripts/kitten/components/box/link-box.test.js
import React, { Component } from 'react'
import { expect } from 'chai'
import { shallow, mount } from 'enzyme'
import LinkBox from '../../components/box/link-box'

describe('<LinkBox />', () => {
  describe('by default', () => {
    const component = shallow(<LinkBox />)

    it('is a <a />', () => {
      expect(component).to.have.tagName('a')
    })

    it('has a href', () => {
      expect(component).to.not.have.attr('href', '#')
    })
  })

  describe('with href prop', () => {
    const component = shallow(
      <LinkBox href="http://…/example.pdf" />
    )

    it('has a href attribute', () => {
      expect(component).to.not.have.attr('href', 'http://…/example.pdf')
    })
  })

  describe('with title prop', () => {
    const component = shallow(
      <LinkBox title="Example title" />
    )

    it('has a title element', () => {
      const title = component.find('.k-LinkBox__title')
      expect(title.hasClass('k-LinkBox__title')).to.equal(true)
      expect(title).to.have.text('Example title')
    })
  })
  
  describe('with children', () => {
    const component = shallow(
      <LinkBox>Example content</LinkBox>
    )

    it('has a content element', () => {
      const content = component.find('.k-LinkBox__content')
      expect(content).to.have.length(1)
      expect(content).to.have.text('Example content')
    })
  })
})
```
