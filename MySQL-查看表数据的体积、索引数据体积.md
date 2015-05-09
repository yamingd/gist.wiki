
```

SELECT table_schema, table_name, engine, row_format, table_rows, avg_row_length, 
      (data_length+index_length)/1024/1024 as total_mb, 
      (data_length)/1024/1024 as data_mb, 
      (index_length)/1024/1024 as index_mb, 
      CURDATE() AS today 
      
FROM information_schema.tables 
WHERE table_schema=DATABASE() and table_name='TAB2' 
ORDER BY 7 DESC;

```