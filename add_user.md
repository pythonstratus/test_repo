Here's an insert. It follows the existing rows (CREATE_USER/UPDATE_USER = ALS, ORG = CF) and lets the table defaults fill in LOGIN_DATE, UPDATE_DATE and PASSWORD:

```sql
INSERT INTO ENTITY.ENTITY_USER
  (ENTITY_USER_ID, USER_SEID, USER_NAME,
   CREATE_DATE, CREATE_USER, UPDATE_USER, ORG)
SELECT (SELECT NVL(MAX(ENTITY_USER_ID), 0) + 1 FROM ENTITY.ENTITY_USER),
       'VITRB',
       'First Last',   -- replace with the user's name
       SYSDATE, 'ALS', 'ALS', 'CF'
FROM DUAL
WHERE NOT EXISTS (
  SELECT 1 FROM ENTITY.ENTITY_USER WHERE USER_SEID = 'VITRB'
);

COMMIT;

-- Check it
SELECT * FROM ENTITY.ENTITY_USER WHERE USER_SEID = 'VITRB';
```

- **The name:** You didn't give me the user's name, so `'First Last'` is a placeholder. Replace it before you run the script.
- **The ID:** The DDL doesn't show a sequence, so the script uses MAX + 1. Your highest ID right now is 51, so the new user should get 52. If the Triggers tab shows a trigger that fills ENTITY_USER_ID from a sequence, use `ENTITY.<seq_name>.NEXTVAL` instead, or leave the column out.
- **Re-running:** The `NOT EXISTS` check stops a second row from being added if the script runs twice.
- **ISSTAFF and ISLOCKED:** Most of your rows leave these empty, so the script does too. If this user needs `'false'` in either one, add those columns.
