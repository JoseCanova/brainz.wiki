``` sql
CREATE DATABASE mboriginal
  WITH OWNER = postgres
       TEMPLATE = template0
       ENCODING = 'UTF8'
       STRATEGY = WAL_LOG
       TABLESPACE = mbspace
       LOCALE = 'en_US.UTF-8'
       LC_COLLATE = 'en_US.UTF-8'
       LC_CTYPE = 'en_US.UTF-8'
       CONNECTION LIMIT = 100

```
```sql
CREATE SCHEMA mbschema AUTHORIZATION postgres;
```

```sql
psql -U postgres -c "CREATE DATABASE ..."
```

```sql
CREATE TABLESPACE brainzspace LOCATION '/mnt/wwn-part2/postgres_tablespaces/brainzspace';
```

```sql
select 'drop table "' || tablename || '" cascade;' from pg_tables where schemaname='public';
```