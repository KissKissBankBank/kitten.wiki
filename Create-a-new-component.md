- group : forms/buttons, simulators, …
- the-name : loan-simulator, label-with-info, …
- theName : loanSimulator, labelWithInfo, …


In kitten:

- create `assets/stylesheets/kitten/{group}/_{the-name}.scss`

        @mixin {theName};


- create `spec/dummy/app/assets/stylesheets/{group}/_{the-name}.scss`

        @include k-{theName}((
          color: $dummy-red
        ));

- edit `spec/dummy/app/assets/stylesheets/application.scss`

        …
        @import "{group}/{the-name}";

- create `app/views/kitten/groups/_{group}.html.erb`

        <% render_component '{group}/{component}', title: '…', description: '…' %>

- create `app/views/kitten/{group}/_{the-name}.html.erb`

        <% example … %>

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
