## Datamodel introspection

### schema qwat_dr:

![qwat_dr](https://rawgit.com/qwat/qwat-data-model/master/diagram/qwat_dr.png)

### schema qwat_od

![qwat_od](https://rawgit.com/qwat/qwat-data-model/master/diagram/qwat_od.png)

### schema qwat_vl

![qwat_vl](https://rawgit.com/qwat/qwat-data-model/master/diagram/qwat_vl.png)

### schema qwat_sys

![qwat_sys](https://rawgit.com/qwat/qwat-data-model/master/diagram/qwat_sys.png)

Because the tool used to generate the previous diagrams (postgresql_autodoc) cannot represent inherited relationships Here is how to find them in sql :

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

### Network elements

It appears that there is no true inheritance for network elements.
There are just id shared between tables.

Although the comment on **network_element** table says that it inherits from **node**, there's not foreign key
between them, which seems dangerous for model integrity.

Integrity seems to be delegated to triggers that does not prevent against modifications on some tables.

For example nothing prevents us to delete a node which is however described as a pivotal table (having geometry field) for all network elements. The simple next statement will lead into orphan elements:

    delete from qwat_od.node where id = 116

Furthermore since all is handled by nested triggers it's very difficult to debug and follow what happens in database.

Example of the call graph triggered when we try to insert a new valve (from qgis):

```
└── insert into vw_element_valve
    └── trigger ft_element_valve_insert
        ├── insert into vw_node_element
        │   └── trigger ft_node_element_insert
        │       ├── insert into network_element
        │       └── fn_node_create
        │           └── insert into node
        └── insert into valve
            └── trigger ft_value_node_set_type
                └── fn_node_set_type
                    ├── delete from node
                    └── update node
```


## Triggers

triggers are used to propagate object creation in the database

## Code organisation

- lack of licence file and contributors list: fixed in [#dc3d26](https://github.com/qwat/QWAT/commit/dc3d26)
    - still needs licence for sql code (but most of it is generated in python)

## Documentation

- no documentation system: added sphinx documentation coupled with readthedoc for hosting : see [#26](../../issues/26)

## Python code

Python code mostly doesn't respect python guide style : https://www.python.org/dev/peps/pep-0008/

How to to check pep8 on all python files :

  ```find . -name "*.py" | xargs pep8 --exclude=E501```

That was fixed partially with *autopep8* in [#4beee5](https://github.com/qwat/QWAT/commit/4beee5)
