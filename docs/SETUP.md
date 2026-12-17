# Setup

1. Create a local `.env` from `.env.example`, then set the database URL, JWT secret, agent token, and bootstrap administrator credentials. Keep `.env` out of source control.
2. Install Python dependencies:

```powershell
pip install -r requirements.txt
```

3. Apply database schema and migrations:

```powershell
psql -d asset_sentinel -f database/schemas/schema.sql
psql -d asset_sentinel -f database/migrations/enterprise_migration.sql
psql -d asset_sentinel -f database/migrations/auth_login_activity_migration.sql
psql -d asset_sentinel -f database/migrations/enterprise_registration_migration.sql
```

Apply every migration in `database/migrations/` in version-control order when provisioning a new database; the commands above show the initial enterprise migrations only.

4. Start the backend:

```powershell
python backend/main.py
```

5. Start the frontend:

```powershell
cd frontend
npm run dev
```

