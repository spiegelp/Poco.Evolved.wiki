# Poco.Evolved.SQL
Poco.Evolved.SQL is a specific implementation of Poco.Evolved for SQL databases. It uses generic SQL to be compatible with every database using ANSI SQL.

Furthermore, Poco.Evolved.SQL has special support for the following databases to utilize their specific features: 
* Firebird
* SQLite

Be sure to read the article [Concepts and architecture](https://github.com/spiegelp/Poco.Evolved/wiki/Concepts-and-architecture) to get an overview of the concepts of Poco.Evolved. The code examples use a SQLite database. However any database using ANSI SQL should be supported. You will find a full code example in [Poco.Evolved.SQL.Demo](https://github.com/spiegelp/Poco.Evolved/tree/master/Poco.Evolved.SQL.Demo). 

## Run migrations with SimpleMigrationController
Create your own controller by inherting the abstract `SQLSimpleMigrationController`. Your controller has to implement the `CurrentVersionNumber` property and the `ApplyMigration` method. `ApplyMigration` will be called for every outstanding version, if `CurrentVersionNumber` is more recent than the version number on the database. 

```c#
public class SQLDemoSimpleMigrationController : SQLSimpleMigrationController
{
    public override long CurrentVersionNumber
    {
        get
        {
            // the up to date version number of the data model
            return 2;
        }
    }

    public SQLDemoSimpleMigrationController(
        IUnitOfWorkFactory<SQLUnitOfWork> unitOfWorkFactory,
        IDatabaseHelper<SQLUnitOfWork> databaseHelper)
        : base(unitOfWorkFactory, databaseHelper) { }

    protected override void ApplyMigration(
        SQLUnitOfWork unitOfWork,
        long versionNumber,
        out string description,
        out string checksum)
    {
        description = null;
        checksum = null;

        switch (versionNumber)
        {
            case 1:
                // give the database connection and the transaction to the DAO to create a new table
                PersonDao.CreateTable(unitOfWork.Connection, unitOfWork.Transaction);

                description = "create persons table";

                break;

            case 2:
                // let the DAO insert some persons
                PersonDao.InsertPersons(unitOfWork.Connection, unitOfWork.Transaction);

                description = "insert persons";

                break;
        }
    }
}
```

To apply the migrations, instantiate the controller and call the `ApplyMigrations` method: 

```c#
// open a database connection
using (IDbConnection connection = OpenDatabaseConnection())
{
    // instantiate the controller
    //     - factory for units of work to run every migration in an own transaction
    //     - helper for SQLite databases used by the controller to manage the table with the installed versions
    SQLDemoSimpleMigrationController simpleMigrationController = new SQLDemoSimpleMigrationController(
        new SQLUnitOfWorkFactory(connection),
        DatabaseHelperFactory.CreateDatabaseHelper(DatabaseType.SQLite)
    );

    // apply the outstanding migrations
    simpleMigrationController.ApplyMigrations();
}
```