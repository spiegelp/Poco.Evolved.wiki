# Concepts
## Unit of work
`IUnitOfWork` defines a basic API to abstract a transaction. It defines an API to create, commit, rollback and dispose transactions. An unit of work is some kind of a containter and manager for the transaction and other necessary resources (e.g. a database connection) to get a piece of work done. 

## Database helper
A database helper knows how to interact with a database. It hides the database specific work (e.g. build and run a SQL script) behind its API to expose a generic, database independent interface to the controllers. `IDatabaseHelper` defines the basic API in the `Poco.Evolved.Core` package. The database specific packages (`Poco.Evolved.LiteDB` and `Poco.Evolved.SQL`) provide an implementation of it for their type of database. 

## Migration controller
All migrations will be run by a migration controller. The abstract class `AbstractMigrationController` implements basic behavior and logic and provides the necessary public and internal API for running migrations. The controllers are database independent by relying on an unit of work and a database helper to get the database specific jobs done. Therefore the controller focuses on how to run migrations and not on how to get it work on the database itself. 

# Ways to run migrations
`Poco.Evolved.Core` provides two ways to run migrations: 
* `SimpleMigrationController` is a simple implementation inspired by Android's built-in SQLite
* `ClassMigrationController` looks for specific classes, which will run the migrations

## SimpleMigrationController
`SimpleMigrationController` is an abstract class which already implements all the managing logic. An application will implement an own controller which inherits `SimpleMigrationController` or better its special sub class in the package for the correspondig database. It must implement the `CurrentVersionNumber` property and the `ApplyMigration` method. 

`CurrentVersionNumber` is the up to date version number of the data model. If the database has an older version, `SimpleMigrationController` will call the `ApplyMigration` method for each outstanding version. `ApplyMigration` will known what to do for each and every version number. 

## ClassMigrationController
`ClassMigrationController` will run migrations by looking for migration classes and let them do the corresponding migration work. A migration class must implement the `IDataMigration` interface. This interface exposes an API to get all relevant data for a migration and finally run it. Futhermore the class must be marked with the `Migration` attribute to be considered by the controller. `ClassMigrationController` will look for all classes implementing `IDataMigration` and with a `Migration` attribute. Every data migration of these classes with a higher version than installed on the database will be run. 