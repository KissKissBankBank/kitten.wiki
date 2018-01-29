- group : forms/buttons, simulators, …
- the-name : loan-simulator, label-with-info, …
- theName : loanSimulator, labelWithInfo, …


In kitten:

- create `assets/stylesheets/kitten/components/{group}/_{the-name}.scss`

        @mixin {theName};


n'existe pas ?
- create `spec/dummy/app/assets/stylesheets/{group}/_{the-name}.scss`

        @include k-{theName}((
          color: $dummy-red
        ));

- edit `spec/dummy/app/assets/stylesheets/application.scss`

        …
        @import 'app-{the-name}';

N'existe plus ?
- create `app/views/kitten/groups/_{group}.html.erb`

        <% react_component '{component}', props: {
          title: '…',
          description: '…', 
        %>

- create `app/views/kitten/{group}/{the-name}.html.erb`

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
