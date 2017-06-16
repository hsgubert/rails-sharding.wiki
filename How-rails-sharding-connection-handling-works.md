First of all, to understand what the `rails-sharding` gem does, it is necessary to understand how ActiveRecord handles its connection to the database, and how we can use its existing interface to connect to shards.

ActiveRecord v5 defines the following class hierarchy:

[ConnectionHandler](https://github.com/rails/rails/blob/v5.0.3/activerecord/lib/active_record/connection_adapters/abstract/connection_pool.rb#L835) -[has many]-> [ConnectionPool](https://github.com/rails/rails/blob/v5.0.3/activerecord/lib/active_record/connection_adapters/abstract/connection_pool.rb#L82) -[has many]-> [Connection](https://github.com/rails/rails/blob/v5.0.3/activerecord/lib/active_record/connection_adapters/abstract_adapter.rb#L63) 
 (Adapter-specific classes)

Let's understand what each one of these classes do.

### [ConnectionHandler](https://github.com/rails/rails/blob/v5.0.3/activerecord/lib/active_record/connection_adapters/abstract/connection_pool.rb#L835)

This is a high-level interface to database connection management. A common running Rails app has only one instance ConnectionHandler, that can be accessed via `ActiveRecord::Base.connection_handler`. The actual `connection_handler` getter is defined in [ActiveRecord::Core#L134](https://github.com/rails/rails/blob/704209b017277f3404dacded2b0bb5c6d81aeb6d/activerecord/lib/active_record/core.rb#L134), which is included into ActiveRecord::Base.

The ConnectionHandler can manage several ConnectionPool, usually one per database. In a vanilla Rails app the ConnectionHandler has a single ConnectionPool. Besides holding several ConnectionPool, the ConnectionHandler also has the feature of automatically dealing with forked processes. If a Rails app is forked, the child (new) process cannot use the same ConnectionPool of the parent process. The ConnectionHandler detects the fork automatically and instanciates a new ConnectionPool for the child process, with the same specification as the parent's. This is completely transparent to the ConnectionHandler user.

To create a new ConnectionPool you need to call [ConnectionHandler#establish_connection](https://github.com/rails/rails/blob/v5.0.3/activerecord/lib/active_record/connection_adapters/abstract/connection_pool.rb#L848),
 which is a poorly named method for me,
 as it doesn't actually establish a connection to the database. It simply creates an empty ConnectionPool associated with a name (just a plain string, which is "primary" by default).


