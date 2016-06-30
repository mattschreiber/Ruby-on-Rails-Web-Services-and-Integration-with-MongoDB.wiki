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
* rails g mongoid:config
* add Mongoid.load!("./config/mongoid.yml") to config/application.rb

***
* import Json file into mongo

      ` def self.load_all(file_path)

  	file = File.read(file_path)

  	hash = JSON.parse(file)

  	self.collection.insert_many(hash)

  end`


***

** * custom routing example (from module 2 programming assignment)

**  get ’photos/show’

** get ’photos/:id/show’, to: ’photos#show’, as: ’photos_show’


***

* Polymorphic - Embedding same document into several different parent type


*** 

* to add updated_time when using upsert (created_time will be nil)

* *     before_upsert do |doc|
* *     doc.set_updated_at
* *     end


***

* Use store_in to map collection name to model name
* *  store_in collection: 'name_of_collection'
* * i.e. class MedicalRecord
* * store_in collection: 'medical'

