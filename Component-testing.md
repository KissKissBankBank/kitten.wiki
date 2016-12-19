## Testing stack:

To test React components, we use the following stack:

- **Mocha** : JavaScript test framework (https://mochajs.org/)
- **Chai** : BDD / TDD assertion library (`expect`, `should` and `assert`) (http://chaijs.com/)
- **Enzyme** : JavaScript Testing utility for React (https://github.com/airbnb/enzyme)
- **chai-enzyme** : Add assertions for Enzyme (https://github.com/producthunt/chai-enzyme)
- **SinonJS** : Test spies, stubs and mocks (http://sinonjs.org/)

## Launch test

```sh
bin/test
```

## Test configuration

The Mocka configuration is in the file `/assets/javascrits/kitten/config/test-setup.js`.

## Write tests

We choose to put tests file in the same folder that component file.

```js
// /assets/javascrits/kitten/components/box/link-box.js

import React from 'react'

export default class LinkBox extends React.Component {
  render() {
    return (
      <a className= { linkBoxClassNames } href={ this.props.href }>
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
// /assets/javascrits/kitten/components/box/link-box.tests.js

import React from 'react'
import { expect } from 'chai'
import { shallow, mount } from 'enzyme'
import LinkBox from '../../components/box/link-box'

const component = shallow(
  <LinkBox href="http://…/historique.pdf"
           title="Votre historique"
           text="Télécharger votre historique complet" />
)

describe('<LinkBox />', () => {
  it('is a <a />', () => {
    expect(component).to.have.tagName('a')
  })

  it('has a href', () => {
    expect(component).to.not.have.attr('href', 'http://…/historique.pdf')
  })

  it('has a title', () => {
    const title = component.find('.k-LinkBox__title')

    expect(title).to.have.length(1)
    expect(title).to.have.text('Votre historique')
  })

  it('has a text', () => {
    const text = component.find('.k-LinkBox__text')

    expect(text).to.have.length(1)
    expect(text).to.have.text('Télécharger votre historique complet')
  })
})
```
