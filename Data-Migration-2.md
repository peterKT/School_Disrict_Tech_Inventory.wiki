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

