L'application a quatre objets principaux, l'objet Film, l'objet Seance, l'objet Village et l'objet User.
voici le schéma des tables dans le fichier.

# Base de données

## db/schema.rb :

```ruby
ActiveRecord::Schema.define(version: 20160518101051) do

  # These are extensions that must be enabled in order to support this database
  enable_extension "plpgsql"

  create_table "films", force: :cascade do |t|
    t.string   "titrefilm"
    t.string   "description"
    t.datetime "created_at",  null: false
    t.datetime "updated_at",  null: false
  end

  create_table "roles", force: :cascade do |t|
    t.string   "name"
    t.datetime "created_at", null: false
    t.datetime "updated_at", null: false
  end

  create_table "roles_users", id: false, force: :cascade do |t|
    t.integer "user_id", null: false
    t.integer "role_id", null: false
  end

  create_table "seances", force: :cascade do |t|
    t.string   "projection"
    t.string   "caisse"
    t.datetime "horaire"
    t.datetime "created_at",        null: false
    t.datetime "updated_at",        null: false
    t.text     "commentaire"
    t.integer  "film_id"
    t.integer  "village_id"
    t.integer  "billets_adultes"
    t.integer  "billets_enfants"
    t.integer  "billets_scolaires"
    t.string   "version"
    t.string   "statut"
  end

  create_table "users", force: :cascade do |t|
    t.string   "email",            null: false
    t.string   "crypted_password"
    t.string   "salt"
    t.datetime "created_at"
    t.datetime "updated_at"
    t.string   "username"
    t.string   "telephone"
    t.string   "role"
    t.string   "name"
  end

  add_index "users", ["email"], name: "index_users_on_email", unique: true, using: :btree

  create_table "villages", force: :cascade do |t|
    t.string   "salle"
    t.datetime "created_at", null: false
    t.datetime "updated_at", null: false
    t.string   "espace"
  end

end
```

# Modèles

![Modèles](http://ahp.li/16a1fc00daf2104c2cd1.png)

Une association est créée entre les tables Films et Villages avec la table Seances, elles sont liées pas avec les colonnes film_id (qui aura le même nombre que l'id du film correspondant à la séance) et avec village_id (qui aura le même nombre que l'id du village correspondant à la séance). Et les tables Films et Villages sont liés à travers la Séance. Ceci grâce aux modèles :

## models/seance.rb

```ruby
class Seance < ActiveRecord::Base
  
	belongs_to :film, :inverse_of => :seances
	belongs_to :village, :inverse_of => :seances 	
       validates :film_id, :presence => true
       validates :village_id, :presence => true
       validates :horaire, :presence => true
    
     before_create :setup_default_value_for_new_seances
  
	def self.lieuxtest
		lieuxtest = Hash[ 
			"lamastre" => Seance.order(horaire: :asc).map{ |seance| seance if seance.village.salle.upcase == "LAMASTRE" },
			"vernoux"  => Seance.all.order(horaire: :asc).map{ |seance| seance if seance.village.salle.upcase == "VERNOUX" },
			"chalencon" => Seance.all.order(horaire: :asc).map{ |seance| seance if seance.village.salle.upcase == "CHALENCON" },
			"hors-circuit" => Seance.all.order(horaire: :asc).map{ |seance| seance if seance.village.salle.upcase != "LAMASTRE" && 
    					seance.village.salle.upcase != "VERNOUX" && seance.village.salle.upcase != "CHALENCON" },
    		"tous les lieux" => Seance.all.order(horaire: :asc).map{|seance| seance }			
			]
	end
	
    private	

	def setup_default_value_for_new_seances
	    if self.billets_adultes.blank?
	        self.billets_adultes = 0
	    end
	    if self.billets_enfants.blank?
	        self.billets_enfants = 0
	    end
	    if self.billets_scolaires.blank?
	        self.billets_scolaires = 0
	    end
    end    
end
```
Ici on remarque aussi des conditions, une séance doit avoir un film_id, un village_id et un horaire (la date et horaire du film) pour être validée. Ensuite, une condition pour que les billets (enfants, adultes et scolaires) est une valeur de 0 au moment de créer une séance pour éviter une erreur sql qui n'accepte pas que sa valeur soit nulle. Et une méthode self.lieuxtest avec une array qui va permettre de regrouper les séances par lieux de la tournée du cinéma d'Ecran Village ou "tous les lieux". Ceci permet de jongler avec des calendriers par lieu et des séances par lieu. Pour les vues, j'utilise ensuite une variable 'lieu' avec en début de page
 
```ruby
<% lieu = params[:lieu] %>
```

## models/film.rb

```ruby
class Film < ActiveRecord::Base	
	has_many :seances, :dependent => :destroy, :inverse_of => :film
	has_many :villages, :through => :seances 	
	accepts_nested_attributes_for :seances, :allow_destroy => true
	validates :id, :uniqueness => true
       validates :titrefilm,:uniqueness => true
end
```
Ici on remarque les conditions qui détruisent les séances qui se rapportent à un film si on supprime un film, la relation avec le lieu à travers la séance et l'unicité de l'id d'un film et de son titre, ceci par soucis de la méthode qui permet de récupérer les films venant du site d'Ecran Village à partir d'un fichier .json.

## models/village.rb

```ruby
class Village < ActiveRecord::Base
	has_many :seances, :inverse_of => :village
	has_many :films, :through => :seances
end
```

Ici on remarque juste le lien avec les seances et avec les films à travers elles.

## models/ability.rb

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
    # alias_action :update, :destroy, :create, :to => :write   
    if user.role == "admin"        
      can :manage, :all   
      # can :write, :all         
      can :update, :all
      can :destroy, :all      
      can :import, :all
      can :rails_admin
      can :dashboard 
    end 
    # https://github.com/CanCanCommunity/cancancan/wiki/Defining-Abilities
  end
end
```

Ici ce fichier est là pour les permissions suivant les roles des utilisateurs. Le rôle manager, celui des bénévoles pour les projections et la caisse des séances, peut modifier une séance pour s'inscrire et modifier les utilisateurs. En réalité dans les vues, il ne pourra éditer que la projection ou la caisse pour les séances et il ne pourra modifier que son utilisateur (lui-même). 

# Controlleurs

![controlleurs](http://ahp.li/163d61f90f3e64544dd0.png)

## controllers/application_controller.rb

```ruby
class ApplicationController < ActionController::Base

  before_action :set_locale

  def set_locale
		I18n.locale = :fr 
  end
  
  rescue_from CanCan::AccessDenied do |exception|
  redirect_to main_app.root_path, :alert => exception.message  
   # Rails.logger.debug "Access denied on #{exception.action} #{exception.subject.inspect}" 
  end

  def current_ability
   @current_ability ||= Ability.new(current_user) 
  end  

  # Prevent CSRF attacks by raising an exception.
  # For APIs, you may want to use :null_session instead.
  protect_from_forgery with: :exception

 private
  # Overwrite the method sorcery calls when it
    # detects a non-authenticated request.
    def not_authenticated
      # Make sure that we reference the route from the main app.
      redirect_to main_app.login_path
    end    
end
```
On définit la locale fr pour qu'il prenne en compte les fichiers de traduction en français de certaines extensions. Les conditions pour Cancancan sont là pour les permissions et en dessous Sorcery sert à l'authentification, si on a pas les permissions, on est redirigé vers la page de connexion.

##controllers/films_controller.rb

```ruby
class FilmsController < ApplicationController

require 'httparty'

  before_action :set_locale
  
  def set_locale
    I18n.locale = :fr 
  end
 
  before_action :set_film, only: [:show, :edit, :update, :destroy] 

  # GET /films
  # GET /films.json
  def index
    @films = Film.all
    @seances=Seance.all 
  end

  # GET /ecranvillage.json       
  def ecranvillage    
       @films = Film.all             
       response = HTTParty.get('http://www.ecranvillage.net/wp-json/ecranvillage-api/v2/export')
       puts response.body, response.code, response.message, response.headers.inspect    
       JSON.parse(response.body).each do |item|    
       nouveaux_films = Film.new( :id => item["id"], :titrefilm => item["titrefilm"], :description => item["description"] )
       nouveaux_films.save
    end    
  end

  # GET /films/1
  # GET /films/1.json
  def show
  end

  # GET /films/new
  def new
    @film = Film.new
  end

  # GET /films/1/edit
  def edit
  end

  # POST /films
  # POST /films.json
  def create
    @film = Film.new(film_params)
    
    respond_to do |format|
      if @film.save
        format.html { redirect_to films_url, notice: 'le Film a bien été créé.' }
        format.json { render :show, status: :created, location: @film }
      else
        format.html { render :new }
        format.json { render json: @film.errors, status: :unprocessable_entity }
      end
    end
  end

  # PATCH/PUT /films/1
  # PATCH/PUT /films/1.json
  def update
    respond_to do |format|
      if @film.update(film_params)
        format.html { redirect_to films_url, notice: 'le Film a bien été modifié.' }
        format.json { render :show, status: :ok, location: @film }
      else
        format.html { render :edit }
        format.json { render json: @film.errors, status: :unprocessable_entity }
      end
    end
  end

  # DELETE /films/1
  # DELETE /films/1.json
  def destroy
    @film.destroy
    respond_to do |format|
      format.html { redirect_to films_url, notice: 'le Film a bien été supprimé.' }
      format.json { head :no_content }
    end
  end         
  
  private
    # Use callbacks to share common setup or constraints between actions.
    def set_film
      @film = Film.find(params[:id])
      @seances = Seance.all
    end

    # Never trust parameters from the scary internet, only allow the white list through.
    def film_params
      params.require(:film).permit(:titrefilm, :description, :created_at, :updated_at)
    end
end
```
 
Ici on définit les pages et les requêttes POST ou GET pour chaque page des Films. Nous avons un CRUD (Create, Read, Update, Destroy), la page ecranvillage est intéressante, c'est elle qui permet grâce à une gem (librairie) Httparty de récupérer les films en .json du site d'Ecran Village. Si on se rend sur la page ecranvillage, l'application va inspecter le lien de l'api-ecranvillage et rentrer le nouveaux films qui ne sont pas encore créer dans la base de données avec leur description, leur titre et leur id.

## controllers/public_controller.rb

```ruby
class PublicController < ApplicationController

  before_action :set_locale

  def set_locale
    I18n.locale = :fr 
  end

  def bienvenue    
    @seances = Seance.all
    lieu = params[:lieu]
    @date = params[:date] ? Date.parse(params[:date]) : Date.today
      respond_to do |format|
        format.pdf do
         render :pdf => "bienvenue.pdf",
                :orientation => 'Landscape',      
                :layout => "layouts/pdf.html",
                :disable_javascript => false,
                show_as_html: params[:debug].present?
        end 
      format.html
    end
  end
end
```

Ici, c'est juste la page de bienvenue avec le calendrier des séances. C'est la page root de l'application, il n'y a pas de paramètres requis pour cette page. Pour la page bienvenue on appelle les paramètres @date pour les dates du calendrier. Le calendrier fait appel à un fichier lib/calendar.rb et à un helper, la page bienvenue va aussi chercher le fichier helpers/seances_helper.rb avec la méthode 'seances'. Sinon on a aussi un format pdf avec wicked_pdf.

## controllers/seances_controller.rb

```ruby
class SeancesController < ApplicationController
  before_action :require_login
  before_action :set_seance, only: [:show, :edit, :update, :destroy]
  
  before_action :set_locale

  def set_locale
    I18n.locale = :fr 
  end 

  def index         
    @seances = Seance.all      
    lieu = params[:lieu]
    respond_to do |format|
        format.pdf do       
        render :pdf => "calendrier.pdf",
          :orientation => 'Landscape',      
          :layout => "layouts/pdf.html",
          :disable_javascript => false,
          show_as_html: params[:debug].present?
        end 
      format.json
      format.html
      end          
  end 

  def seances_passees         
    @seances = Seance.all      
    respond_to do |format|
        format.pdf do       
        render :pdf => "calendrier.pdf",
          :orientation => 'Landscape',      
          :layout => "layouts/pdf.html",
          :disable_javascript => false,
          show_as_html: params[:debug].present?
        end 
      format.html
      end 
  end 
  
  def calendrier    
    @seances = Seance.all
    @seances_horaire = @seances.group_by(&:horaire)
    lieu = params[:lieu]
    @date = params[:date] ? Date.parse(params[:date]) : Date.today 
      respond_to do |format|
      format.pdf do
        render :pdf => "calendrier.pdf",
          :orientation => 'Landscape',      
          :layout => "layouts/pdf.html",
          :disable_javascript => false,
          show_as_html: params[:debug].present?
        end 
      format.html
      end     
  end

  def mes_seances
    @seances = Seance.all 
    lieu = params[:lieu]
    @users = User.all
    user = current_user
  end

  def a_completer
    @seances = Seance.all      
    lieu = params[:lieu]
  end

  def entrees
    @seances = Seance.all
    range = params[:range]        
    @date = params[:date] ? Date.parse(params[:date]) : Date.today    
  end

  # GET /seances/1
  # GET /seances/1.json
  def show
  end

  # GET /seances/new
  def new
    @seance = Seance.new(params[:seance])
    @film = Film.all
    @village = Village.all    
  end

  # GET /seances/1/edit
  def edit
  end

  # POST /seances
  # POST /seances.json
  def create    
    film_selectionne = Film.find_by_id(params["seance"]["film_id"])     
    village_selectionne = Village.find_by_id(params["seance"]["village_id"])     
    seance = Seance.new(seance_params)      
    seance.film_id = film_selectionne.id            
    seance.village_id = village_selectionne.id
    seance.save
    Film.find(seance.film_id)      
    Village.find(seance.village_id) 
    redirect_to films_url, notice: 'la Séance a bien été créée.'       
  end
  

  # PATCH/PUT /seances/1
  # PATCH/PUT /seances/1.json
  def update
    respond_to do |format|
      if @seance.update(seance_params)
        format.html { redirect_to seance_path, notice: 'La séance a bien été modifié.' }
      else
        format.html { render :edit }
        format.json { render json: @seance.errors, status: :unprocessable_entity }
      end
    end
  end
  
  # DELETE /seances/1
  # DELETE /seances/1.json
  def destroy    
    @seance.destroy 
    respond_to do |format|
      format.html { redirect_to films_url, notice: 'La Séance a bien été suprimée.' }
      format.json { head :no_content }
    end
  end

  private
    # Use callbacks to share common setup or constraints between actions.
    def set_seance
      @seance = Seance.find(params[:id])
      @films = Film.all 
      @villages = Village.all          
    end

  
    # Never trust parameters from the scary internet, only allow the white list through.
    def seance_params
      params.require(:seance).permit(:version, :projection, :caisse, :horaire, :commentaire, :billets_scolaires, :billets_enfants, :billets_adultes, :film_id, :village_id, :statut)
    end
end
```

Ici plusieurs pages sont créées. L'objet séances est un CRUD, la page index correspond à la liste des séances à venir, j'ai rajouté une page pour les séances passées, une pour les séances à compléter, une pour les séances où est déjà inscrit l'utilisateur connecté, une page calendrier (avec des calendriers par lieu), une page avec un calcul des entrées inscrites par film et par lieu pour la billetterie. Dans la page create on voit la méthode qui lie les tables de données avec l'association entre la colonne village_id qui obtiendra la même valeur que village.id (l'id du lieu où aura lieu la séance) et entre la colonne film_id et film.id qui auront ainsi les même valeurs. Ceci permet grâce aux associations de table et aux méthodes de Rails d'utiliser des méthodes comme : 

```ruby
<%= @seance.village.salle %> = le lieu de la seance
<%= @village.seances.where(statut: "seances scolaires").count %> le nombre de séances scolaire pour le village 
<%= @seance.film.titrefilm %> = le titre du film de la séance, <%= @film.seances.count %> = le nombre de séances pour le film, etc...
```

Très pratique, c'est la magie de Rails !

