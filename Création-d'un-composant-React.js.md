# React.js
    
- créer `kitten/components/box/link-box.js`

       import React from 'react'
       import classNames from 'classnames'

```js
      class LinkBox extends React.Component {
 
        renderIcon() {
          if (this.props.iconDisplay) {
            return (
              <div className="k-LinkBox__icon">
              </div>
            )
          }
        }

        render() {
          let linkBoxClassNames = classNames(
            'k-LinkBox',
            { 'k-LinkBox--withIcon': this.props.iconDisplay },
          )
````

- Reprendre le code du html et le placer ici.

Les `class` sont remplacées par `className`
Placer des `props` sur les éléments (title, text, images, ...) qui sont susceptibles d'être modifié.

          return (
            <a className= { linkBoxClassNames } href={ this.props.href } >
              <div className="k-LinkBox__container">
                { this.renderIcon() }
                <div className="k-LinkBox__paragraph">
                  <p className="k-LinkBox__title">{ this.props.title } </p>
                  <p className="k-LinkBox__text">{ this.props.text } </p>
                </div>

                <div className="k-LinkBox__navigation k-LinkBox__navigation--withAnimation">
                  <span title="Suivant" className="k-LinkBox__button
                                                   k-ButtonIcon
                                                   k-ButtonIcon--hydrogen
                                                   k-ButtonIcon--tiny
                                                   k-ButtonIcon--withoutHover
                                                   k-ButtonIcon--verticalArrow">
                    <svg className="k-ButtonIcon__svg"> … </svg>
                  </span>
                </div>
              </div>
            </a>
          )
        }
      }


Valeurs pour défaut : 

      LinkBox.defaultProps = {
        iconDisplay: false,
        href: '#',
      }

Ne pas oublier d'exporter le composant : 

      export default LinkBox

Puis ajouter les liens des .js crée dans `app-kitten.js`.
Rentre accessible le composant dans l'application
A classer par ordre alphabétique.

           import LinkBox from 'kitten/components/box/link-box'

Tout en bas du fichier mettre le nom du composant React.

           LinkBox,

Le fichier .html est modifié
- `kitten/components/organisms/box/link-box.html.erb`

Récapituler les props utilisées : 

      <%= example 'Link box' do %>
        <%= react_component('LinkBox', props: {
          title: 'Lorem Ipsum ',
          text: 'Aenean leo ligula, porttitor eu, vitae eleifend
              ac, enimiquam ante.',
          }
        ) %>
      <% end %>


