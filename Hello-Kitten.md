### Hello Kitten

Partial views:
# Hello Kitten

## Git

Une branche develop, et directement un branche hello-kitten qui sera merge ensuite dans develop.

## Heroku

Synchro auto des branches sur deux heroku différents. Penser à passer en ENV des variables du type HOST qui seront différentes sur les 2 environnements de prod (de même que les clés API pourront l'être). Par exemple pour que le mailer fonctionne sur les 2 environnements, si on change le hostname dans production.rb.

## Bootstrap

Mettre dans vendor/assets. Penser aux manifests, penser à config/initializers/assets.rb.

## Views et layouts

### shared/navbar.html.erb
```html
NAVBAR
```

### shared/jumbotron.html.erb
```html
JUMBOTRON
```

### shared/alerts.html.erb
```html
ALERTS
```

### shared/footer.html.erb 
```html
FOOTER
```

### layouts/application.html.erb
```html
<!DOCTYPE html>
<html>
  <head>
    <title> Kitten Project </title>
    <%= csrf_meta_tags %>
    <%= csp_meta_tag %>
    <%= stylesheet_link_tag    'application', media: 'all' %>
    <%= javascript_include_tag 'application' %>
    <meta name="viewport" content="width=device-width, initial-scale=1">
  </head>
  <body>
    <div id="navbar> <%= render partial: "shared/navbar" %> </div>
    <div id="jumbotron> <%= render partial: "shared/jumbotron" %> </div>
    <div id="alerts> <%= render partial: "shared/alerts" %> </div>
    <div id="main"> <%= content_for?(:main) ? yield(:main) : yield %> </div>
    <div id="footer> <%= render partial: "shared/footer" %> </div>
  </body>
</html>
```

### layouts/devise.html.erb

Pour pouvoir faire du front sur toutes les pages de devise en même temps : 
```html
<% content_for :main do %>
  <div class="devise">
    <%= content_for?(:devise) ? yield(:devise) : yield %>
  </div>
<% end %>
<%= render template: 'layouts/application' %>
```

### static_pages#home

Faire un petit static_pages#home sur laquelle on route root.
