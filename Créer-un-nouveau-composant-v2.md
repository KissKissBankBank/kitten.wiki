L'exemple fait référence au composant `k-LinkBox` et `k-LinkBox--withIcon 

1ère étape : savoir si le composant est un `atom`, une `molécule` ou un `organism`.
Ici pour cette exemple c'est un `organism`

Comment les différencier les types de composants !! (ça c'est une très bonne question, qui sert presque à rien, étant donné que nous avons décidé de simplifier le rangement en gardant que les `groups`).
Mais pour votre culture personnelle, il est quand intéressant de les différencier :
- un atom : c'est un composant dans son état le plus simple. (button)
- une molecule : c'est un composant qui vit avec plusieurs `atoms. (button icon and words)
- un organisme : c'est un composant plus complexe qui n'hésite plusieurs atoms ou molécules qui peuvent vivre indépendamment les uns des autres.

![](http://bradfrost.com/wp-content/uploads/2013/06/atomic-design.png)
Création des différents fichiers : 
Views : 
 - app/views/kitten/components/{type}organisms/box/link-box.html.erb
 create `spec/dummy/app/assets/stylesheets/{type}/{group}/_{the-name}.scss`

        <%= example 'Link box' do %>
          <%= react_component('LinkBox', props: {
            title: 'Lorem Ipsum ',
            text: 'Aenean leo ligula, porttitor eu, vitae eleifend
               ac, enimiquam ante.',
            }
          ) %>
        <% end %>

  groups: 
  - app/views/kitten/groups/components/organisms/_box.html.erb 

        <%= render_component 'components/organisms/box/link-box' %>
        <%= render_component 'components/organisms/box/link-box-with-icon' %>