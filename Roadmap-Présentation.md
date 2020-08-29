# Roadmap présentation générale

L'idée générale est une plannification (avec front soon as back is done) : 
1. Lundi: une app sur heroku, bootstrap branché, devise for user, products with seed
2. Mardi: on ajoute des produits dans un panier, on passe la commande (sans stripe, sans mails)
3. Mercredi: on ajoute Stripe et Mailer
4. Jeudi: on ajoute admin et active storage

Le principe est de mettre dans une même journée des tâches qu'on peut faire en parrallèle (un front de User en même temps qu'un back de Cart, ou bien le back de Product et le back de User). 

## Hello Kitten

### Git

Une branche develop, et directement un branche hello-kitten qui sera merge ensuite dans develop.

### Heroku

Synchro auto des branches sur deux heroku différents. Penser à passer en ENV des variables du type HOST qui seront différentes sur les 2 environnements de prod (de même que les clés API pourront l'être). Par exemple pour que le mailer fonctionne sur les 2 environnements, si on change le hostname dans production.rb.

### Bootstrap

Mettre dans vendor/assets. Penser aux manifests, penser à config/initializers/assets.rb.

### Views et layouts

#### shared/navbar.html.erb
```html
NAVBAR
```

#### shared/jumbotron.html.erb
```html
JUMBOTRON
```

#### shared/alerts.html.erb
```html
ALERTS
```

#### shared/footer.html.erb 
```html
FOOTER
```

#### layouts/application.html.erb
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

#### layouts/devise.html.erb

Pour pouvoir faire du front sur toutes les pages de devise en même temps : 
```html
<% content_for :main do %>
  <div class="devise">
    <%= content_for?(:devise) ? yield(:devise) : yield %>
  </div>
<% end %>
<%= render template: 'layouts/application' %>
```

#### static_pages#home

Faire un petit static_pages#home sur laquelle on route root.

## Le front pour la suite

Ne mettre que des noms de classes relatives à la structure dans le html, laisser le plus possible le design dans le scss. Grâce à SASS on peut faire appel à des classe bootstrap sans les mettre dans le html (voir [sass-semantically-extend-bootstrap](https://www.sitepoint.com/sass-semantically-extend-bootstrap/))

## Users and Products

User généré par devise + prévoir un first & last name.

Product avec title:string, description:text, price:int, au départ juste un picture:string (une URL).

## Carts and Orders

Je vois le Cart comme une table de jointure entre User et Product avec un attribut prix, qui serait une resource imbriquée dans user dans les routes : 
```ruby
resources :users do
  resources :carts 
end
```

Je vois Order comme juste le prix total, associé à un user également, et à l'identifiant du strip checkout.

## Admin 

Je suis pour un devise for admin qui parait plus flexible et serait un bon entrainement pour nous, parce que dans Happy Minute on a deux vrais types d'utilisateur, je pense que ça vaut le coup d'aller plus loin qu'un boolean sur user.

## Faire marcher les API

Penser qu'il y a en tout 7 environnements : nos 5 locaux (plus 5 prod test pour chacun éventuellement...), et 2 en prod. Si on a besoin d'API key pour tester, la personne qui inclu l'appel à l'API nous dit comment avoir nos clés, et en particulier aux personnes qui gèrent chaque heroku prod.
