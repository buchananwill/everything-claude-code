---
name: supabase-rls-auth
description: Supabase Row Level Security patterns and authentication client usage. RLS policy design, auth.uid() optimization, server/browser client selection.
axis: domain
origin: ECC-PSDE
---

# Supabase RLS and Authentication

Row Level Security patterns and auth client usage for Supabase projects.

## When to Activate

- Enabling RLS on tables
- Writing RLS policies
- Choosing between server and browser Supabase clients
- Implementing auth checks in server components or API routes

## RLS Policies

### Enable RLS on Every User-Facing Table

```sql
ALTER TABLE projects ENABLE ROW LEVEL SECURITY;
```

### Wrap auth.uid() in SELECT

Per-row function calls are expensive. Wrapping in a subselect lets Postgres evaluate once:

```sql
-- GOOD: Evaluated once per query
CREATE POLICY "Users see own projects"
  ON projects FOR SELECT
  USING ((SELECT auth.uid()) = user_id);

-- BAD: Evaluated per row
CREATE POLICY "Users see own projects"
  ON projects FOR SELECT
  USING (auth.uid() = user_id);
```

### Always Index RLS Policy Columns

```sql
-- The column referenced in USING must be indexed
CREATE INDEX idx_projects_user_id ON projects (user_id);
```

### Multi-Operation Policies

```sql
CREATE POLICY "Users manage own data"
  ON projects FOR ALL
  USING ((SELECT auth.uid()) = user_id)
  WITH CHECK ((SELECT auth.uid()) = user_id);
```

## Auth Client Selection

### Server Components / API Routes

```typescript
import { createServerClient } from '@supabase/ssr'

const supabase = await createServerClient()
const { data: { user } } = await supabase.auth.getUser()

// CRITICAL: Use getUser(), not getSession() for auth verification.
// getSession() reads from the JWT without validating it.
// getUser() makes a round-trip to Supabase Auth to confirm validity.
```

### Client Components

```typescript
import { createBrowserClient } from '@supabase/ssr'

const supabase = createBrowserClient()
```

### Middleware (Token Refresh)

```typescript
// middleware.ts -- refresh auth tokens on every request
import { createServerClient } from '@supabase/ssr'

export async function middleware(request: NextRequest) {
  const supabase = createServerClient(/* cookie config */)
  await supabase.auth.getUser() // refreshes token if needed
  return NextResponse.next()
}
```

## Security Rules

- Never bypass RLS -- always use the Supabase client with the user's JWT, not the service role key
- Service role key (`SUPABASE_SERVICE_ROLE_KEY`) is server-only, never expose to client
- `NEXT_PUBLIC_SUPABASE_ANON_KEY` is safe for client-side (RLS enforces access)
- Least privilege: `REVOKE ALL ON SCHEMA public FROM public;`
