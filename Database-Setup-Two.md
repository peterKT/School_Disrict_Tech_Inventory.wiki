district_printers

Ten tables

1. district_printer_models
Use: describes computer models as a combination of text (i.e. Optiplex 990) and computer type identifier which comes from the computer_types tables
```
+------------------+----------------------+------+-----+---------+----------------+
| Field            | Type                 | Null | Key | Default | Extra          |
+------------------+----------------------+------+-----+---------+----------------+
| printer_model_id | smallint(4) unsigned | NO   | PRI | NULL    | auto_increment |
| printer_no       | varchar(12)          | NO   | MUL | NULL    |                |
| pt_id            | smallint(4) unsigned | NO   |     | NULL    |                |
+------------------+----------------------+------+-----+---------+----------------+
```

2. district_printer_types

3. district_printers

4. locations

5. printer_toner_matrix

6. room_names

7. schools

8. toner

9. toner_color

10. toner_inventory