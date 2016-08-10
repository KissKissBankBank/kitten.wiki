- type : atoms, molecules, organisms, …
- group : forms/buttons, simulators, …
- the-name : loan-simulator, label-with-info, …
- theName : loanSimulator, labelWithInfo, …


In kitten:

- create `assets/stylesheets/kitten/{type}/{group}/_{the-name}.scss`

        @mixin {theName};


- create `spec/dummy/app/assets/stylesheets/{type}/{group}/_{the-name}.scss`

        @include k-{theName}((
          color: $dummy-red
        ));

- edit `spec/dummy/app/assets/stylesheets/application.scss`

        …
        @import "{type}/{group}/{the-name}";

- create `app/views/kitten/groups/{type}/_{group}.html.erb`

        <% render_component '{type}/{groupe}/{component}', title: '…', description: '…' %>

- create `app/views/kitten/{type}/{group}/_{the-name}.html.erb`

        <% example … %>

- edit `app/config/kitten.yml`

        guide-components:
          …
          - {type}:
            - {group}:
              - {the-name}

In the app:

- create `assets/stylesheets/{type}/{group}/_{the-name}.scss`
    
        @import "{type}/{group}/{the-name}";
        @include k-{theName}((color: $kiss-red));

- edit `assets/stylesheets/app/assets/stylesheets/application.scss`
    
        …
        @import "{type}/{group}/{the-name}";


- edit `app/config/kitten.yml`
  
      
        …
        guide-components:
          - {type}:
            - {group}:
              - {the-name}
