# Security notes for contributors

## Do not commit secrets

Connection strings, database passwords, API keys, JWT/signing keys and other
credentials must **never** be committed to this repository. This is a public
repository; anything pushed here is considered exposed and must be rotated.

## Local configuration

Use `dotnet user-secrets` (per developer, stored outside the repo) or
environment variables instead of editing `appsettings.json`:

```powershell
# Connection string (LocalDB example)
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=(localdb)\MSSQLLocalDB;Database=LibraryDatabase;Trusted_Connection=True;MultipleActiveResultSets=true"
```

The checked-in `appsettings.json` only contains a LocalDB/trusted-connection
placeholder and no credentials.

`appsettings.*.local.json` and `.env` files are ignored by `.gitignore` and can
be used for machine-specific overrides.

## If you think a secret was committed

1. Rotate the credential immediately.
2. Treat it as compromised — do not rely on deleting the commit.
3. See the repository owner's secret-rotation and history-purge runbook.
