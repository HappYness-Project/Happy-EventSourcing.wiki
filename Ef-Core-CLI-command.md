# Command for Creating a database.


### Migration for db.
`dotnet ef migrations add InitialMigration --project HP.Infrastructure --startup-project HP.Api`

### Database update. 
`dotnet ef database update InitialMigration --project HP.Infrastructure --startup-project HP.Api`