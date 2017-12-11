Three different MySQL databases are used for this system: COMPUTERS, district_printers, projectors. Each one was developed at a different stage of my personal learning curve so while they do pretty much the same things for different types of inventory items, they are designed differently. 

COMPUTERS
Six tables
1. computer_models
+----------+---------------------+------+-----+---------+----------------+
| Field    | Type                | Null | Key | Default | Extra          |
+----------+---------------------+------+-----+---------+----------------+
| model_id | tinyint(3) unsigned | NO   | PRI | NULL    | auto_increment |
| ct_id    | tinyint(3) unsigned | NO   |     | NULL    |                |
| model    | varchar(20)         | NO   |     | NULL    |                |
+----------+---------------------+------+-----+---------+----------------+
Use: describes computer models as a combination of text (i.e. Optiplex 990) and computer type identifier which comes from the computer_types tables.

2. computer_types
+---------------+---------------------+------+-----+---------+----------------+
| Field         | Type                | Null | Key | Default | Extra          |
+---------------+---------------------+------+-----+---------+----------------+
| ct_id         | tinyint(3) unsigned | NO   | PRI | NULL    | auto_increment |
| computer_type | varchar(18)         | NO   | UNI | NULL    |                |
+---------------+---------------------+------+-----+---------+----------------+
Use: contains computer types as text: Desktop, Laptop, Chromebook, etc.

3. computers
+---------------+----------------------+------+-----+-------------------+-----------------------------+
| Field         | Type                 | Null | Key | Default           | Extra                       |
+---------------+----------------------+------+-----+-------------------+-----------------------------+
| computer_id   | smallint(4) unsigned | NO   | PRI | NULL              | auto_increment              |
| model_id      | tinyint(3) unsigned  | NO   |     | NULL              |                             |
| room_id       | smallint(4) unsigned | NO   |     | 176               |                             |
| computer_name | varchar(24)          | NO   |     | unknown           |                             |
| asset_tag     | varchar(24)          | NO   |     | unknown           |                             |
| service_tag   | varchar(16)          | NO   |     | unknown           |                             |
| date_changed  | timestamp            | NO   |     | CURRENT_TIMESTAMP | on update CURRENT_TIMESTAMP |
| notes         | varchar(50)          | YES  |     | NULL              |                             |
| teacher_id    | smallint(4) unsigned | NO   |     | 143               |                             |
| school_id     | smallint(4) unsigned | NO   |     | 23                |                             |
+---------------+----------------------+------+-----+-------------------+-----------------------------+
Use: Every computer has a record in this table. model_id comes from the computer_models table. room_id comes from the rooms table. computer_name is the computer name (BD_ROOM5_02, WN_E5420_15). Devices with no names are unknown. asset_tag is only useful if your system requires them. service_tag is any known serial number. teacher_id is helpful if you need to keep track of mobile devices. If so, they can be assigned a teacher_id from the teaches table. Otherwise the device will be assigned teacher_id 143. This ID is selected in some of the queries to weed out devices not assigned to a person. school_id comes from the schools table.

It's clear that to populate this table from a CSV file will require extensive editing with numerical values required for multiple fields. But it does allow huge numbers of devices to be uploaded and once that's done, it's much easier to add individual computers.

4. rooms
+-----------+----------------------+------+-----+---------+----------------+
| Field     | Type                 | Null | Key | Default | Extra          |
+-----------+----------------------+------+-----+---------+----------------+
| room_id   | smallint(4) unsigned | NO   | PRI | NULL    | auto_increment |
| room      | varchar(20)          | NO   |     | NULL    |                |
| school_id | smallint(4) unsigned | NO   |     | NULL    |                |
+-----------+----------------------+------+-----+---------+----------------+
Use: room is a room number or text descriptor, for example Gym Office, 132, or Cafeteria. school_id is from the schools table. Combining room with school_id gives a unique identifier for each room, even if it has the same name as many other rooms in different buildings.

5. schools
+-----------+----------------------+------+-----+---------+----------------+
| Field     | Type                 | Null | Key | Default | Extra          |
+-----------+----------------------+------+-----+---------+----------------+
| school_id | smallint(4) unsigned | NO   | PRI | NULL    | auto_increment |
| school    | varchar(20)          | NO   |     | NULL    |                |
+-----------+----------------------+------+-----+---------+----------------+
Use: school is text: the name of the school or building.

6. teachers
+------------+----------------------+------+-----+---------+----------------+
| Field      | Type                 | Null | Key | Default | Extra          |
+------------+----------------------+------+-----+---------+----------------+
| teacher_id | smallint(4) unsigned | NO   | PRI | NULL    | auto_increment |
| last_name  | varchar(20)          | YES  |     | NULL    |                |
| first_name | varchar(20)          | YES  |     | NULL    |                |
+------------+----------------------+------+-----+---------+----------------+
Use: there may be times when you need to keep track of equipment assigned to people. This table would need those names. It will only be queried if you need to assign a device to a person or see who has been assigned a device. To assign a device, you need to make sure you have created a record for the person here first.
