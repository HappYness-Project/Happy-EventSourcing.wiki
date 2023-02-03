# Command for Postgres


### Migration for db.
`dotnet ef migrations add InitialMigration --project HP.Infrastructure --startup-project HP.Api`

### Database update. 
`dotnet ef database update FirstInit --project HP.Infrastructure --startup-project HP`