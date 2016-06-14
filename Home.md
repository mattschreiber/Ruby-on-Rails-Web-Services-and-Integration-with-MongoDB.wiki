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

* rails g rspec:install