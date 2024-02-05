### Which lexica get played most often?

```sql
SELECT
    DATE(created_at) as game_date,
    COUNT(*) FILTER (WHERE request LIKE '%CSW21%') as CSW21_games,
    COUNT(*) FILTER (WHERE request LIKE '%NWL20%') as NWL20_games,
    COUNT(*) FILTER (WHERE request LIKE '%FRA24%') as FRA24_games,
    COUNT(*) FILTER (WHERE request LIKE '%RD28%') as RD28_games,
    COUNT(*) FILTER (WHERE request LIKE '%DISC2%') as DISC2_games,
    COUNT(*) FILTER (WHERE request LIKE '%NSF23%') as NSF23_games,
    COUNT(*) FILTER (WHERE request LIKE '%OSPS49%') as OSPS49_games
FROM
    public.games
WHERE
    created_at > current_date - interval '1 year'
GROUP BY
    game_date
ORDER BY
    game_date desc;
```