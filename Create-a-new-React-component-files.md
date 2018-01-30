#Create a new React component (what folders, files and where …)

- group : pages, components, layouts, karl …
- the-name : buttons, form, icons, …
- theName : button, button-icon, tag-button, …


In kitten:
- edit `lib/kitten/configuration.rb``

        components: [
          { path: 'components/{the-name}/{component-name},
            name: 'the-component-name
          },
        ],

**Stylesheets**

- create `assets/stylesheets/kitten/{group}/{the-name}/_{theName}.scss`

        @mixin k-{theName};

- edit `assets/stylesheets/kitten/_components.scss`
  
        @import 'kitten/{group}/{the_name}/{theName};


**Javascripts**

- create `assets/javascripts/kitten/components/{the_name}/{theName}.js`
    
         export class {theName} extends Component { …

- create `assets/javascripts/kitten/karl/{the_name}/{theName}.js`

      example
         export const karl{theName} = () => { …


**Views**

- create `app/views/kitten/{group}/{the-name}/{theName}.html.erb`

        <% example … do %>
          <% react_component '{component}', props: {
            title: '…',
            description: '…', 
          %>
        <% end %>


- edit `spec/dummy/client/entries/app-kitten.js`

        import { theName } from 'kitten/{group}/{the-name}/{theName}

        ReactOnRails.register({
          {theName}
        })


In the app:

- create `assets/stylesheets/{group}/_{the-name}.scss`
    
        @import "{group}/{the-name}";
        @include k-{theName}((color: $kiss-red));

- edit `assets/stylesheets/app/assets/stylesheets/application.scss`
    
        …
        @import "{group}/{the-name}";


- edit `app/config/kitten.yml`
  
      
        …
        guide-components:
          - {group}:
            - {the-name}
