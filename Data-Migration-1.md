Let's face it. The toughest part about this project will be getting all your inventory information into the database. The following documentation tries to give step-by-step directions for this. A number of Perl scripts are provided that take care of the most tedious parts. What you will be asked to do, essentially, is prepare some text files containing your information in very specific formats. The scripts will take care of data validation, error alerting, and uploading.

There are five of them:
* create_locations_upload.pl
* computer_data_upload.pl
* printer_data_upload.pl
* projector_data_upload.pl
* board_data_upload.pl

Several tables can easily be set up manually. For example, the mounts table only contains a few entries: 'wall-mounted', 'movable', and the like. 

For bulk loading, you will want to employ MySQL's LOAD DATA INFILE feature.
The syntax, as a reminder is

LOAD DATA INFILE 'file_name.csv' INTO TABLE table_name FIELDS TERMINATED BY ',' (column_one,column_two,column_three);

where file_name is the name of the comma-separated-value file you have created and the column specifiers refer to the names of the fields in the table you are trying to add to. 

This functionality is nowadays turned off by default so you need to turn it back on. I found the easiest way to do this is simply add the following line to the configuration file my.cnf

secure_file_priv=""

in the mysqld section.  Then restart MySQL. Again, this setup assumes you are working on a standalone desktop or laptop where security is no concern. Now you can load data from csv files in any location if the entire path is specified, otherwise the default location is in /var/lib/msyql/inventory (the directory created along with the database).

Finally, to avoid permission problems, make the /tmp directory and everything in it readable and writeable by anyone. Otherwise you will get stuck with some files you can't delete plus some scripts expect to be able to create files in this location.
