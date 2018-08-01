# Ouvrir la boîte de Pandore

On se connecte avec son email et son mot de passe après s'être enregistrer.

Il va vous falloir un compte admin pour accéder à toutes les onglets, sinon, par défaut on s'enregistre en simple visiteur et on a accès à rien de nouveau.

Pour cela, allez dans le fichier 

app/views/users/_form.html.erb et vers la ligne 48 :

```ruby
[...]
   <% if can? :manage, User %>
   <div class="field">       
    <%= f.label :role, :value => 'Permissions' %><br>    
    <%= f.select :role, User::ROLES %>
  </div>
<% end %>
[...]
```

Effacez les lignes avec 'if' et 'end' et remplacez le bloc par :

```ruby   
   <div class="field">       
    <%= f.label :role, :value => 'Permissions' %><br>    
    <%= f.select :role, User::ROLES %>
  </div>
```

ces lignes que l'on enlève sont les autorisations gérées par cancancan, les permissions sont éditées dans 

app/models/ability.rb

```ruby
class Ability
  include CanCan::Ability
 
  def initialize(user)
    # Define abilities for the passed in user here. For example:
    
    user ||= User.new # guest user (not logged in)

    if user.role == "manager"
       can :read, Village
       can :update, User
       can :update, Seance
       cannot :update, Village
       cannot :destroy, User 
       cannot :destroy, Seance
    end 
       
    if user.role == "admin"        
       can :update, :all 
       can :destroy, :all 
       can :manage, :all
       can :import, :all      
       can :rails_admin
       can :dashboard 
    end   
    #
    # The first argument to `can` is the action you are giving the user
    # permission to do.
    # If you pass :manage it will apply to every action. Other common actions
    # here are :read, :create, :update and :destroy.
    #
    # The second argument is the resource the user can perform the action on.
    # If you pass :all it will apply to every resource. Otherwise pass a Ruby
    # class of the resource.
    #
    # The third argument is an optional hash of conditions to further filter the
    # objects.
    # For example, here the user can only update published articles.
    #
    #   can :update, Article, :published => true
    #
    # See the wiki for details:
    # https://github.com/CanCanCommunity/cancancan/wiki/Defining-Abilities    
  end
end
```

* Le role 'guest' n'a droit de voir que ce que le public voit
 
* le role 'manager' est pour les bénévoles, ils ne peuvent qu'éditer leur nom dans les champs projection, caisse, commentaires, le nombre d'entrées d'une séance et éditer leur utilisateur, mot de passe, telephone, nom, prénom, email (sauf leur role).

* le role admin à accès à tout

Donc en enlevant ces lignes, vous pourrez en vous enregistrant vous choisir un role 'admin', puis vous remettez ensuite les balises enlevées précedement. 

J'ai choisi de donner les privilèges après que les utilisateurs soient inscrits, ils me préviennent et je leur donne le role de 'manager' ou 'admin' en les éditants.

![édition role (permission)](http://ahp.li/e7efe339bcb6197c16c7.png)

## Quelques captures d'écran

( Prises à différentes étapes de l'évolution de l'application, d'où des changements)

# Vues pour guest (public) :

### Vue de la page d'accueil avec un calendrier et le choix vers des calendriers par lieux.

![calendrier visiteur](http://ahp.li/d86bf577817ffa576bf5.png)

### Vues pour la page Films (mis à jour depuis 3 semaines) avec les films avec les séances correspondantes.

![Films du mois avec les séances à venir et passées](http://ahp.li/bc2c1ce15c56d4df49c4.png)

# Vues pour manager (bénévole):

### Calendrier des bénévoles (pour la projection et/ou la caisse) avec possibilité d'éditer la séance en cliquant dessus. 

![calendrier](http://ahp.li/80a9e3dd9bb89d50d08c.png)

### Page Films pour les bénévoles.

![films](http://ahp.li/0552c6d5a00ae63b6262.png)

### Page des séances pour les bénévoles.

![Séances](http://ahp.li/881eb92cbe5222a75f80.png)

### Des pages en pdf ici pour les séances passées.

![Séances passées pdf](http://ahp.li/9f0f4d0425450f24a4cf.png)

### Séances passées.

![Séances passées](http://ahp.li/d7efc8f30b5e8fe3656f.png)

### Édition d'une séance et de ses entrées.  

![édition séance bénévole](http://ahp.li/1f83fdbdba12b841d0de.png)

##

![éditions entrées](http://ahp.li/23f733455b42bf738a1d.png)

### Utilisateurs.

![utilisateurs](http://ahp.li/ade9dd9e89aae2fe0ebd.png)

### Les entrées ( calcul des billets par film, lieu et totaux)

![entrées](http://ahp.li/c8b9e1ea5a8b59b1969e.png)

##

![entrées totaux](http://ahp.li/bc6c69dbdbcbc8deabb1.png)

##

![entrées film](http://ahp.li/eb9f4e69aaf008024fff.png)

# Vues pour admin :

### Les calendriers

![Calendrier admin](http://ahp.li/ef5e7bfddd0550bde8d7.png)

### Séances à venir.

![séances à venir](http://ahp.li/155074e404cc843c3156.png)

### Séances passées.

![séances passées](http://ahp.li/d7efc8f30b5e8fe3656f.png)

### Édition d'une séance.

![édition séance](http://ahp.li/7654061c00342b600b08.png)

### Utilisateurs.

![Utilisateurs](http://ahp.li/d303d53b3bbd91fd3970.png)

### Villages (lieux)

![Villages](http://ahp.li/6a0d302aaad0aa96da5a.png)

### Films.

![Films](http://ahp.li/444551e7904ba9ba6f44.png)

### De la page Films en administrateur, on a tous les boutons pour créer un lieu, un film ou une séance et le bouton 'Importer les nouveaux films' qui va automatiquement importer les nouveaux films à partir d'un fichier .json depuis le site d’Écran Village. 

![Films et boutons](http://ahp.li/06739b5070d143557504.png)

### Édition d'un film. 

![édition Films](http://ahp.li/2e47e73be9ed54602b40.png)

### Import de nouvelles séances à partir d'un lien en .json.

![Import Films](http://ahp.li/fd55a5f1ed069609ddde.png)

### Interface de Rails_admin

![rails_admin](http://ahp.li/28969e796f840d997e79.png)

### Liste des Films depuis Rails_admin.

![films admin](http://ahp.li/95ad665445cc3ac97c96.png)

### Onglet import depuis Rails-admin (on peut aussi exporter en .cvs, ou .json ou xml).

![import](http://ahp.li/a8ba81a5ac5c1a912641.png)
