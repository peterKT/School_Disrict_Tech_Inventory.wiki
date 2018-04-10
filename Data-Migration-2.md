Location IDs

We will start with location data because this system revolves around the concept of locations to uniquely describe places where the equipment you need to keep track of is found. The locations table consists of three numbers: school_id, room_name_id, and location_id, the last being automatically generated when the first two are entered. You will use location_id in multiple tables to define where each and every piece of equipment can be found. But first you need to create this large table by generating school IDs and room name IDs.

Table: schools  
Data Entry Fields: school (20 characters max.)  
Let's start with your building names. Simply enter them in the schools table by hand. If there are more than a few, you can bulk load the building names by using MySQL's LOAD DATA INFILE capability. Every time you enter a building name, the table generates an associated school ID number. A default ID 24 for “Unknown” has been pre-loaded so your new ID numbers will start at the number 25.

Table: room_names  
Data Entry Fields: room_name (20 characters max. No tabs please.)    
Now add room names to the room_names table. What your need here is a list of all the different room names used in all your different buildings. Just one entry for each name. If you have room 1 in 10 different buildings, just enter it once. You may have quite a long list, i.e. 1, 2, 3... 101, 102, 103.... 201, 202, 203 .... Shop, Main Office, Cafeteria, Library, etc. Save as a .csv file and use LOAD DATA INFILE to populate.

Important: No duplicates allowed. Make sure you have no duplicate room_names. Weed them out beforehand or delete them if you see them when you run this mysql command

SELECT room_name FROM room_names ORDER BY room_name;

Also, no tabs anywhere in the room name text field, just spaces if necessary.

A pre-loaded room name “See Person” takes up the first ID, so your ID numbering will start with two.

Table: locations  
Data Entry Fields: school_id, room_name_id  
Here's where a bit of work is required. You already have lists of your various locations expressed as building names and room names. You probably have a bunch of spreadsheets organized by buildings that contain long lists of rooms and all the stuff in those rooms. Or you may have a long lists of devices with entries showing what rooms those devices are in. Whatever you have, you don't have a list of numerical values identifying those buildings and names. So you need to create one to populate the location table. 

First, combine all your spreadsheets together to create one big list with the first column consisting of building names and, for each building, a second column for every room name it contains. Your worksheet will look something like this:

    Building A	    Office
    Building A	    103
    Building B	    Study Room
    Building C	    103
    Building C	    Office
    Building A	    104
    Building A	    105
    Building D	    101
    Building D	    102

It will likely be very long, possibly hundreds of lines.

Note, there should be two columns only. Room names can have spaces but not tabs.

Now sort by column one so all the building names are together in blocks if not already so ordered. Then go to the schools table and SELECT * to get the school_id associated with each building name. Take this number and paste it into the sheet replacing all occurrences of the building names with their respective ID numbers. This can be done quickly by dragging the number down the column, replacing text strings with numerical values. Remove duplicates; no two lines the same.

    1,4
    2,4

OK

    1,4
    1,4

Not okay.

Save the file in CSV format into your /tmp directory with the name master_file.csv

Make sure to select commas as the field separator, not tabs or some other element.

It should look something like this now when opened with a text editor:

    1,103
    1,104
    1,105
    1,Office
    2,Study Room
    3,103
    3,Office
    4,101
    4,102

Great, half done. Now the hard part. How to convert millions of room names to ID numbers? You could get the ID number the same way, by SELECT * on the room_name table. But unlike building names, there are hundreds of these things on your work sheet. Sure you can sort on them and do them two or three at a time, but it will take hours. So I devised a simple little helper program to handle this: create_locations_upload.pl  This utility needs to have access to your /tmp directory so make sure /tmp is readable/writable by MySQL. You can run create_locations_upload.pl by navigating to its download location in a terminal window. CHMOD it to make it executable. Then just type ./create_locations_upload.pl
and hit the enter key. It expects the file master_list.csv located in your /tmp directory. If it runs into an error, like a room name not entered in the database, you will get an error and asked to start over.

In that unlikely event, add the room name to your room_names table. Then delete the master_list.csv file in /temp and rename the auto-generated backup file master_list.csv.bak to master_list.csv. It will be a copy of your original file and just needs the name put back the way it was.

Now you can run the utility again and hopefully not encounter any more errors.

The utility will take your master_list file, convert all the text strings to ID numbers, then upload the data to the locations table. It will also prepare your capability to assign mobile devices to people by grabbing your school ID numbers and using them with the special room_name 'See Person' which is room_name ID 1 to create location IDs that will be used when you assign mobile devices to people.

In the end, you will get a fully populated locations table full of room name ID numbers and school (building) ID numbers, along with their associated location ID numbers. We will use these later in a number of the other tables.
