# Background
- `organizer_members` is a table with row-level security (RLS) enabled.
- RLS is a database security feature that restricts data access at the row level based on a user's role, identity, or permissions.
> [!NOTE]
> Every query on a table automatically applies its RLS policies.
- `organizer_members` has a policy that allows each organization member can see other members of the same organization.

```sql
-- Members can view their own org's members
CREATE POLICY "Members can view org members"
ON organizer_members FOR SELECT
USING (
  EXISTS (
    SELECT 1 FROM organizer_members om
    WHERE om.organizer_id = organizer_members.organizer_id
    AND om.user_id = auth.uid()
  )
);
```

## How Infinite Recursion Happens
Assume a user runs a query:
```sql
SELECT * FROM organizer_members;
```
Before returning rows, PostgreSQL checks:
```sql
USING ( ...policy condition... )
```
The custom policy runs
```
SELECT 1 FROM organizer_members om ...
```
But this query also accesses `organizer_members`.
Because the subquery reads the same table,
Postgres must again evaluate the RLS policy.
```bash
policy check
 → subquery
   → RLS check
     → subquery
       → RLS check
         → subquery
           ...
```

## Solution
Create a function that overrides the RLS policy using `SECURITY DEFINER`.
```sql
CREATE OR REPLACE FUNCTION get_org_role(p_user_id uuid, p_org_id uuid)
RETURNS varchar AS $$
  SELECT role FROM organizer_members
  WHERE user_id = p_user_id AND organizer_id = p_org_id;
$$ LANGUAGE sql SECURITY DEFINER STABLE;
```
Then, utilize the function in the custom policy.
```sql
CREATE POLICY "Members can view org members"
ON organizer_members FOR SELECT
USING (
  get_org_role(auth.uid(), organizer_id) IS NOT NULL
);
```