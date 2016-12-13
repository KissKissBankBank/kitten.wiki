# Nouveau composant 
L'exemple fait référence au composant `k-LinkBox`.

## Identifier le composant 
1ère étape : savoir si le composant est un `atom`, une `molecule` ou un `organism`.
Ici pour cette exemple c'est un `organism`, car il est composé d'un atom (buttonIcon). 

Comment différencier les différents types de composants ? (ça c'est une très bonne question, qui sert presque à rien, étant donné que nous avons décidé de simplifier le rangement en gardant que les `groups`).
Mais pour votre culture personnelle, il est quand même intéressant de connaître les différences :
- un atom : c'est un composant dans son état le plus simple. (ex: button)
- une molecule : c'est un composant qui vit avec plusieurs `atoms`. (ex: button icon and words)
- un organism : c'est un composant plus complexe qui nécessite plusieurs atoms ou molécules qui peuvent vivre indépendamment les uns des autres.

![](http://www.space48.com/wp-content/uploads/atomic_design2.png)

## Création des différents fichiers

### Commencer par la view

- créer `kitten/app/views/kitten/components/{type}/{group}/{the-name}.html.erb`
exemple : `app/views/kitten/components/organisms/box/link-box.html.erb`

```html  
        <%= example 'Link box' do %>
          <a class="k-LinkBox" href="#">
            <div class="k-LinkBox__container">
              <div class="k-LinkBox__paragraph">
                <p class="k-LinkBox__title">Lorem ipsum dolor sit amet</p>
                <p class="k-LinkBox__text">Aenean leo ligula, porttitor eu, vitae eleifend ac, enimiquam ante.</p>
             </div>

             <div class="k-LinkBox__navigation k-LinkBox__navigation--withAnimation">
               <span title="Suivant" class="k-LinkBox__button
                                            k-ButtonIcon
                                            k-ButtonIcon--hydrogen
                                            k-ButtonIcon--tiny
                                            k-ButtonIcon--withoutHover
                                            k-ButtonIcon--verticalArrow">
                 <svg class="k-ButtonIcon__svg"
                      xmlns="http://www.w3.org/2000/svg"
                   viewBox="0 0 10 10">
                   <path d="M7.828,5L6.414,6.413L2.172,2.172l1.414-1.415L7.828,5z"/>
                   <path d="M7.828,5L3.586,9.243L2.172,7.827l4.242-4.241L7.828,5z"/>
                 </svg>
               </span>
             </div>
           </div>
          </a>
        <% end %>
```


 - créer `kitten/app/views/kitten/components/{type}/_{the-name}.html.erb`
 exemple : `app/views/kitten/groups/components/organisms/_box.html.erb`

```html
        <%= render_component 'components/organisms/box/link-box' %>
```


- créer `kitten/app/views/layouts/kitten/components`
exemple : `app/views/layouts/kitten/components.html.erb`
 
        <%= render_group 'components/organisms/box' %>

Pour voir le composant en dehors du styleguide, taper l'url : kitten/components/organisms/box/link-box

### Stylesheets

- créer `assets/stylesheets/kitten/organisms/box/_link-box.scss`

La partie en commentaire va permettre à chacun de comprendre comment est construit le composant, ceux à quoi il fait référence et va permettre de générer la documentation liée à SassDoc …
   - Préciser le groupe auquel appartient le composant. 
   - Les différents class modificateurs s'il en possède.
   - Ajout des styles scss `@include k-LinkBox`.
   - Exemple html de l'utilisation de ce composant.

Faire un chapitre dans la map
Partie création des styles 
   - créer les variables, pour les couleurs se référer au fichier : 
        `kitten/assets/stylesheets/kitten/_default-config.scss`

```sass
          @mixin k-LinkBox { … 

           // Base
           $color: map-get($k-colors, 'font-1');
           $background-color: map-get($k-colors, 'background-1');
           $border-color: map-get($k-colors, 'line-1');

           …

           .k-LinkBox { … }
         }
```
       assets/stylesheets/_kitten.scss`
       
```sass 
        @import kitten/organisms/box/link-box;
```

### Les maps

- créer `spec/dummy/client/stylesheets/kitten/_{type}.scss`

   - soit elle est écrite directement dans ce fichier quand elle est en option,
   - soit la map est passée directement dans le _{the-name}.scss 
 
    
### Les mixins

- créer `stylesheets/kitten/helpers/typography/_scale.scss`

Site de référence : http://www.modularscale.com/

Modular Scale permet de se référer à une grille de taille de `font` proportionnelle à partir d'un `ratio`, ici on utilise le `ratio 1.125` sur une `base de 1em`.

Pour savoir quelle est la valeur de la `step`, il faut imaginer que chaque step serait une marche d'un escalier et que la step de base serait la `step: 0` qui correspond à une base `font-size: 16px` que l'on a fixé nous-même dès le début.

   ex : step: 1 -> font-size: 18px;
        step: 0 -> font-size: 16px;
        step: -1 -> font-size: 14.2px;
     
     @mixin k-TypographyScale {
       $styles: (
         ParagraphMd: (
           family: 'source-sans',
           step: 0,
         ),
       );
     }

Petits conseils de collègue sympa :
 - Toujours penser à mettre à jour le fichier `CHANGELOG.md`, pour éviter les foudres de Fanny.
 - Le point à la fin de la phrase sinon ce sera les foudres de Bastien !
 - Respecter les 80 caractères sur 1 ligne sinon Sunny risque de vous faire un commentaire du type `80 chars`.