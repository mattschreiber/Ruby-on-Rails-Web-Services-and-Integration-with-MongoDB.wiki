Welcome to the Ruby-on-Rails-Web-Services-and-Integration-with-MongoDB wiki!

* mlab directions:
* * using from irb shell
* * require 'mongo'
* * require 'uri'
* * Mongo::Logger.logger.level = ::Logger::INFO
* * db = Mongo::Client.new(ENV['MONGOLAB_URI'])
* * db = db.use('db_name')
* * coll = db[:coll_name]


***

* Deploying to Heroku
* * update yml file to add 
* * production:
* * clients:
* * default:
* * uri:<%=ENV['MONGOLAB_URI']%>
* * options:
* * * connect_timeout: 15

* configuring Environment variable - https://devcenter.heroku.com/articles/config-vars

***

* rails g rspec:install


***
* import Json file into mongo

`def self.load_all(file_path)

  	file = File.read(file_path)

  	hash = JSON.parse(file)

  	self.collection.insert_many(hash)

  end`


***

need to add 

config.generators { |g| g.orm :active_record} to config/application.rb

to be able to run migration for creating Geolocation index (i.e. rails g migration AddIndexToPlaces)


** * custom routing example (from module 2 programming assignment)

#get ’photos/show’

get ’photos/:id/show’, to: ’photos#show’, as: ’photos_show’





