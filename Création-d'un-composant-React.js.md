# React.js
    
   - `kitten/components/box/link-box.js`

       import React from 'react' ( indispensable)

Importer les éléments React déjà crée si besoin : 

       import classNames from 'classnames'


      class LinkBox extends React.Component {
 
        renderIcon() {
          if (this.props.iconDisplay) {
            return (
              <div className="k-LinkBox__icon">
                <div dangerouslySetInnerHTML={{__html: this.props.iconSrc}@dnn} />
              </div>
            )
          }
        }

        render() {
          let linkBoxClassNames = classNames(
            'k-LinkBox',
            { 'k-LinkBox--withIcon': this.props.iconDisplay },
          )

Reprendre le code du html et le placer ici.
Les `class` sont remplacées par `className``
Placer des props sur les éléments (title, text, images, ...) qui sont susceptibles d'être modifié.

          return (
            <a className= { linkBoxClassNames } href={ this.props.href }>
              <div className="k-LinkBox__container">
                { this.renderIcon() }
                <div className="k-LinkBox__paragraph">
                  <p className="k-LinkBox__title">{ this.props.title }</p>
                  <p className="k-LinkBox__text">{ this.props.text }</p>
                </div>

                <div className="k-LinkBox__navigation k-LinkBox__navigation--withAnimation">
                  <span title="Suivant" className="k-LinkBox__button
                                                   k-ButtonIcon
                                                   k-ButtonIcon--hydrogen
                                                   k-ButtonIcon--tiny
                                                   k-ButtonIcon--withoutHover
                                                   k-ButtonIcon--verticalArrow">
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


Valeurs pour défaut : 

      LinkBox.defaultProps = {
        iconDisplay: false,
        href: '#',
      }

Ne pas oublier t'exporter le fichier : 

      export default LinkBox


Le fichier .html est remplacé
 - kitten/components/organisms/box/link-box.html.erb

Récapituler les props utilisées ( équivalent des variables pour React)
      <%= example 'Link box' do %>
        <%= react_component('LinkBox', props: {
          title: 'Lorem Ipsum ',
          text: 'Aenean leo ligula, porttitor eu, vitae eleifend
              ac, enimiquam ante.',
          }
        ) %>
      <% end %>


Puis ajouter les les liens des .js crée dans `app-kitten.js``
A classer par ordre alphabétique.

           import LinkBox from 'kitten/components/box/link-box'

Tout en bas du fichier mettre le nom du composant React.

           LinkBox,