# Avant de lancer localement l'application

Une fois que vous avez récupérer l'application, il y a quelques étapes que j'explique dans le README de l'application.
Je vais détailler un peu plus précisemment.

## Database

J'ai utiliser Postresql pour la database, mais par défault, Rails peut fonctionner sans (il utilisera une base de données sql...)
Vous avez le choix, soit vous configurez des tables de données avec Postresql (à mettre en place), soit vous configurez Rails pour utiliser Mysql.
Les configurations dans rails se trouvent dans 
config/databases.yml
celui qui est place ressemble à ça :

```ruby
development:
  adapter: postgresql
  encoding: unicode
  pool: 5
  timeout: 5000
  username: plannings_ecranvillage
  password: ecran2015
  database: plannings_ecranvillage_development 
  host: 127.0.0.1

# Warning: The database defined as "test" will be erased and
# re-generated from your development database when you run "rake".
# Do not set this db to the same as development or production.

test:
  adapter: postgresql
  encoding: unicode
  pool: 5
  timeout: 5000
  username: plannings_ecranvillage
  password: ecran2015  
  database: plannings_ecranvillage_test
  host: 127.0.0.1 

production:
  adapter: postgresql
  encoding: unicode
  pool: 5
  timeout: 5000
  username: plannings_ecranvillage
  password: ecran2015
  database: plannings_ecranvillage_production
  host: 127.0.0.1
```

Si vous préférez ne pas avoir à créer de base de données, effacez la ligne gem 'pg' dans le fichier Gemfile, ajouter une ligne gem 'sqlite3' (par défaut)
rails génère par défaut un fichier comme celui-ci (remplacer celui en place par ces lignes)
config/databases.yml

```ruby
# SQLite version 3.x
#   gem install sqlite3-ruby (not necessary on OS X Leopard)
development:
  adapter: sqlite3
  database: db/development.sqlite3
  pool: 5
  timeout: 5000

# Warning: The database defined as "test" will be erased and
# re-generated from your development database when you run "rake".
# Do not set this db to the same as development or production.
test:
  adapter: sqlite3
  database: db/test.sqlite3
  pool: 5
  timeout: 5000

production:
  adapter: sqlite3
  database: db/production.sqlite3
  pool: 5
  timeout: 5000
```

## Tables et executables

faire la migration des tables :

```bash
$ rake db:migrate
```

* Normallement si tout c'est bien passer, ça devrait fonctionner.
Essayer de lancer l'application maintenant en developpement :

```bash
$ rails s
```

Si tout va bien vous devriez pouvoir ensuite l'ouvrir dans votre navigateur à cette adresse 

* [http://localhost:3000](http://localhost:3000)

* [suite](../wiki/Les-Permissions)

## Installation:

* To configure the application, you can clone it, run

```bash
$ git clone https://github.com/rodinux/plannings_ecranvillage.git
```
or fork it , as you want. 

* Go on your application and install gems :

```bash
$ cd plannings_ecranvillage
$ bundle install
```

## Deployment instructions

* It is possible you want to change the database, (I personnally use postgresql), if you want to use it without postgesql and without creating first a database, it is very easy. You need to make few changes, in the file config/database.yml, replace all by :

## config/database.yml

```ruby
# SQLite version 3.x
#   gem install sqlite3-ruby (not necessary on OS X Leopard)
development:
  adapter: sqlite3
  database: db/development.sqlite3
  pool: 5
  timeout: 5000

# Warning: The database defined as "test" will be erased and
# re-generated from your development database when you run "rake".
# Do not set this db to the same as development or production.
test:
  adapter: sqlite3
  database: db/test.sqlite3
  pool: 5
  timeout: 5000

production:
  adapter: sqlite3
  database: db/production.sqlite3
  pool: 5
  timeout: 5000
```

* You always need to migrate the database before running :

```bash
$ rake db:migrate
```

* To sart the application locally :

```bash
$ rails s
```


if you got it without issues you can now try the application on this link :

* [http://localhost:3000](http://localhost:3000)

* [next step](../wiki/Les-Permissions)

That's all :)

![application en développement](http://ahp.li/b9420d2fcf7fff2c986b.png)

