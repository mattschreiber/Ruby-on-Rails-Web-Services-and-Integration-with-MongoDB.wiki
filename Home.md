# Welcome to the Ruby-on-Rails-Web-Services-and-Integration-with-MongoDB wiki!

### mlab directions:
```````using from irb shell```````
```````require 'mongo'```````
```````require 'uri'```````
```````Mongo::Logger.logger.level = ::Logger::INFO```````
```````db = Mongo::Client.new(ENV['MONGOLAB_URI'])```````
```````db = db.use('db_name')```````
```````coll = db[:coll_name]```````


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


***

### Format Version Solution (vendor media type)

  * Use/define a different media type from format
    - `type / vnd. producer's name followed by product's name [+suffix]`

  * Register the format within your application, with a format abbreviation
  (e.g., `v2json`)

```ruby
#config/initializers/mime_types.rb`
# Be sure to restart your server when you modify this file.
# Add new mime types for use in respond_to blocks:
Mime::Type.register "application/vnd.myorgmovies.v2+json", :v2json
```

  * Now have access to `version 2` of our model
    - note replacement of `name` with `first/last_name`


***
support compression

config.middleware.use Rack::Deflater


***

If **HTTP_IF_UNMODIFIED_SINCE** is supplied
* Use **fresh_when** to populate response with current Etag and Last-Modified
* Continue if request date later than or equal to current state
* Else report conflict and make no changes