# Nouveau composant 
L'exemple fait référence au composant `k-LinkBox` et `k-LinkBox--withIcon`

## Identifier le composant 
1ère étape : savoir si le composant est un `atom`, une `molecule` ou un `organism`.
Ici pour cette exemple c'est un `organism`

Comment les différencier les types de composants !! (ça c'est une très bonne question, qui sert presque à rien, étant donné que nous avons décidé de simplifier le rangement en gardant que les `groups`).
Mais pour votre culture personnelle, il est quand même intéressant de les différencier :
- un atom : c'est un composant dans son état le plus simple. (button)
- une molecule : c'est un composant qui vit avec plusieurs `atoms`. (button icon and words)
- un organism : c'est un composant plus complexe qui nécessite plusieurs atoms ou molécules qui peuvent vivre indépendamment les uns des autres.

![](http://www.space48.com/wp-content/uploads/atomic_design2.png)

## Création des différents fichiers : 
### views : 

 créer `kitten/app/views/kitten/components/{type}/{group}/{the-name}.html.erb`
 - `app/views/kitten/components/organisms/box/link-box.html.erb`

        <%= example 'Link box' do %>
          <%= react_component('LinkBox', props: {
            title: 'Lorem Ipsum ',
            text: 'Aenean leo ligula, porttitor eu, vitae eleifend
               ac, enimiquam ante.',
            }
          ) %>
        <% end %>

 create `kitten/app/views/kitten/components/{type}/_{the-name}.html.erb`
 - app/views/kitten/groups/components/organisms/_box.html.erb 

        <%= render_component 'components/organisms/box/link-box' %>
        <%= render_component 'components/organisms/box/link-box-with-icon' %>

create `kitten/app/views/layouts/kitten/components
- app/views/layouts/kitten/components.html.erb
 
        <%= render_group 'components/organisms/box' %>


### Stylesheets :
 - assets/stylesheets/kitten/organisms/box/_link-box.scss
La partie en commentaire va permettre à chacun de comprendre comment est construit le composant, ce à quoi il faire référence …
   - Préciser le group auquel appartient le composant. 
   - Les différents composants modificateurs s'il en possède.
   - Appel de la scss `@include k-LinkBox`.
   - Appel du html - bout de code représentatif de la construction du composant.

   - créer les variables 
      - pour les couleurs se référer au fichier : 
        `kitten/assets/stylesheets/kitten/_default-config.scss`

         @mixin k-LinkBox { … 
           // Base
           $color: map-get($k-colors, 'font-1');
           $background-color: map-get($k-colors, 'background-1');
           $border-color: map-get($k-colors, 'line-1');

           …

           .k-LinkBox { … }
         }

       `assets/stylesheets/_kitten.scss`
        
        `@import kitten/organisms/box/link-box;`

### Les maps
       - `spec/dummy/client/stylesheets/kitten/_{type}.scss`
       soit elle est écrite directement dans ce fichier quand elle est en option,
       soit la map est passée directement dans le _{the-name}.scss 
 
    