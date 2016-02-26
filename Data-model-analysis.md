# Database description 

## schema qwat_dr: 

![qwat_dr](https://rawgit.com/qwat/qwat-data-model/master/diagram/qwat_dr.svg)

## schema qwat_od 

![qwat_od](https://rawgit.com/qwat/qwat-data-model/master/diagram/qwat_od.svg)

## schema qwat_vl 

![qwat_vl](https://rawgit.com/qwat/qwat-data-model/master/diagram/qwat_vl.svg)

## schema qwat_sys

![qwat_sys](https://rawgit.com/qwat/qwat-data-model/master/diagram/qwat_sys.svg)

Because the tool used to generate the previous diagrams (dbvisualizer) cannot represent inherited relationships we have to find them out by ourselves.
Here is how to find them with sql : 

```sql
SELECT parnsp.nspname AS par_schemaname
    , parcla.relname AS par_tablename
    , chlnsp.nspname AS chl_schemaname
    , chlcla.relname AS chl_tablename
 FROM pg_catalog.pg_inherits
 JOIN pg_catalog.pg_class AS chlcla ON (chlcla.oid = inhrelid)
 JOIN pg_catalog.pg_namespace AS chlnsp ON (chlnsp.oid = chlcla.relnamespace)
 JOIN pg_catalog.pg_class AS parcla ON (parcla.oid = inhparent)
 JOIN pg_catalog.pg_namespace AS parnsp ON (parnsp.oid = parcla.relnamespace)
```

it shows that only qwat_vl.value_list_base is used as a parent table of **37** children
