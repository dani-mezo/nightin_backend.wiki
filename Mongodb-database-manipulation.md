List databases

```
mongo¶
> show dbs¶
<db1>
<db2>
```

How to clear mongodb database

```
mongo¶
>use <db1>¶
>db.dropDatabase();¶
```

How to list all collection
```
mongo¶
>use <db1>¶
>show collections¶
<collection1>
<collection2>
```

How to list content of collection

```
mongo¶
>use <db1>¶
>db.<collection1>.find();¶
```