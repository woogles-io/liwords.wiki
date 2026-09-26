Two approaches:

### Adding brand new lexicon (this letter distribution has not been seen before)

See:

https://github.com/woogles-io/liwords/pull/1952

and 

https://github.com/woogles-io/liwords/pull/1955

Note this is complex.

### Updating an existing lexicon to a new version

- Check the PR for adding CSW24: https://github.com/woogles-io/liwords/pull/1381/files
- Or use the `update-lexicon` Claude Code skill in `.claude/skills/update-lexicon/` (see https://github.com/woogles-io/liwords/pull/1997). It builds and verifies the kwg/kad, makes the code changes and copies the files to EFS. Example: https://github.com/woogles-io/liwords/pull/1996 (NSF26).

## Then, for both cases:

Copy all lexicon files (and letterdistribution / definitions / etc if applicable) to woogles-wg and into the EFS data volume. This volume has been mounted into the `/mnt/efs` directory in the `woogles-wg` machine.

- Word graphs and leaves: `/mnt/efs/data/lexica/gaddag/2024/` (`NEW.kwg`, `NEW.kad`, `NEW.klv2`, `super-NEW.klv2`)
- Legacy leaves folder: `/mnt/efs/data/strategy/NEW/leaves.klv2` (+ `super-leaves.klv2`)
- Word maps: `/mnt/efs/data/lexica/NEW.wmp`
- Definitions: `/mnt/efs/data/lexica/words/NEW.txt`

Copy them **before** deploying the liwords change: the API only picks up kwgs that exist when it starts.

Mounting for reboot:
```
echo "<efs dns name>:/ /mnt/efs nfs4 defaults,_netdev 0 0" | sudo tee -a /etc/fstab
```

- Restart the macondo bot. Macondo serves WordSmog natively (from the `.kad`); there is no `wolges_awsm` any more.
- If any clubs default to the old lexicon (check with a SELECT first), run this query on the prod database:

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