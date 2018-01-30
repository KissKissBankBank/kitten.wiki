#Create a new React component (what folders, files and where …)

- group : pages, components, layouts, karl …
- the-name : buttons, form, icons, …
- theName : button, button-icon, tag-button, …


In kitten:

**Stylesheets**

- create `assets/stylesheets/kitten/{group}/{the-name}/_{theName}.scss`

        @mixin k-{theName};


- edit `spec/dummy/app/assets/stylesheets/application.scss`

        …
        @import 'app-{the-name}';


- edit `assets/stylesheets/kitten/_components.scss`
  
        @import 'kitten/{group}/{the_name}/{theName};

**Javascripts**

- create `assets/javascripts/{group}/{the_name}/{theName}.js`
    
         export class {theName} extends Component { …

- create `assets/javascripts/kitten/{group}/{the_name}/{theName}.js`
     example :
         export const karl{theName} = () => { …


**Views**
- create `app/views/kitten/{group}/{the-name}/{theName}.html.erb`

        <% example … do %>
          <% react_component '{component}', props: {
            title: '…',
            description: '…', 
          %>
        <% end %>

- edit `app/config/kitten.yml`

        guide-components:
          …
            - {group}:
            - {the-name}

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
