- Check the PR for adding NSF22: https://github.com/domino14/liwords/pull/1135
- Must also create the lexicon files: https://github.com/domino14/liwords/pull/1131
- Must update wolges-awsm for Wordsmog (update on ECS).
This change makes it possible to not have to update the code for wolges-awsm to add a new lexicon (probably):
https://github.com/andy-k/wolges-awsm/commit/948dadb76ef47e43d3cb0e31955c02df14ba9c06


Copy all lexicon files to ecs cluster and docker cp them into the EFS data volume:

![image](https://user-images.githubusercontent.com/585318/220814206-f526405c-f7e4-4629-9afe-c2b429b62d13.png)

- Restart the macondo bot + wolges_awsm. The latter needs to be restarted to play WordSmog properly
- Run this query on the prod database:

```sql
BEGIN;

UPDATE tournaments
SET extra_meta = jsonb_set(
    extra_meta,
    '{defaultClubSettings, lexicon}',
    '"CSW24"',
    false
)
WHERE type = 'club'
  AND extra_meta->'defaultClubSettings'->>'lexicon' = 'CSW21';

COMMIT;
```

replacing the lexicon strings appropriately, if there are any clubs using the old lexicon.