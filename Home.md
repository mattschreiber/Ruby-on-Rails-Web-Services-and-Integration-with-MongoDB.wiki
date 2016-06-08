Welcome to the Ruby-on-Rails-Web-Services-and-Integration-with-MongoDB wiki!

* mlab directions:
* * require 'mongo'
* * require 'uri'
* * db = Mongo::Client.new(ENV['MONGOLAB_URI'])
* * db = db.use('db_name')
* * coll = db[:db_name]