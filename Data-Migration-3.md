Table: manufacturers  
Data Entry Fields: mf (12 characters max.)  
Here you enter top manufacturers like Dell, HP, NEC and so forth. Include all the makers of your computers and projectors. Printer brand names are handled differently so ignore them for now. Note, some classroom displays come like the Smart UF70 come with integrated projectors. So include those manufacturer names here as well. A number of popular brands are pre-loaded.

Table: computer_types  
Data Entry Fields: computer_type (18 characters max.)  
Another text string. A number of common types like Desktop and Laptop are pre-loaded.

Table: computer_models  
Data Entry Fields: ct_id, model (up to 20 characters), mf_id  
Here you use the model field exclusively for model information, not brand-name or manufacturer. The mf_id (manufacturer ID) and ct_id (computer type ID) will take care of completing this table. The model field is for things like: Latitude E5470, Optiplex 990, MacBook Pro, and so forth. When combined, these three values will create descriptors like 'Dell Latitude E5470 Laptop' and 'Dell Optiplex 990 Desktop'. All three components will be bundled together with a unique computer_model ID.

The easiest way to populate this table I think is to first manually enter the manufacturer names in the manufacturers table then enter the computer types in that table. Display the results to get the corresponding ct_id (computer type ID) and mf_id (manufacturer ID). With these numbers, you can pretty easily fill out a spreadsheet with all your computer model descriptors in one column as text entries, then one column for computer type ID numbers and a third column for manufacturer ID numbers. Thus for the above example, your line entry would look like this:

    3	    Optiplex     990	    2

where 3 equals the manufacturer ID for Dell and 2 equals the computer type ID for desktop. Then you need to save as a CSV file again and upload using LOAD DATA INFILE. Don't forget to specify the order of the columns in this command. In this example it would be like this (mf_id,model,ct_id). That way the table can figure out which field to put your data in.

Table: teachers  
Data Entry Fields: last_name, first_name (both up to 20 characters), school_id  
In the event you want to loan mobile devices to people, you will need this table to  keep track. There is a field to identify the building where that person can be found so you need to include that ID number too. It is taken from your schools table. A default school_id of 24 is entered (needed by some of the scripts) so your entries will be assigned ID numbers starting from 25.Also, ID number one is pre-populated with text for use in some of the scripts so your teacher ID numbers will start with two, not one.

Now on to the biggest table of all, computers.

Data Entry Fields: model_id, computer_name (up to 24 characters), asset_tag (up to 24 characters), service_tag (up to 16 characters), teacher_id, location_id.  

The asset_tag field is optional, so if you don't use asset tags or something similar, just ignore. model_id comes from the computer_models table and is used to define exactly what you are talking about here. The teacher_id is only used if the device is something that is loaned to a person and best described as assigned to them, not to a physical location. You can ignore this field until you get around to assigning devices. The location_id field is taken from the locations table and uniquely describes a specific place where the device should be. The service_tag is a service_tag or serial number for the device.

Don't panic! If you have a bunch of spreadsheets with computer-like devices accounted for in different ways you are probably thinking you need to enter location IDs and model IDs as numerical values where you previously simply wrote out 'Building A' and 'Optiplex 990'. Not to worry. We are going to hack into those files and transform them into something that can be uploaded to the computers table. What you need to do is organize them into a standard format first.

We are assuming you already have some sort of record of where stuff is. If not then you need to start from scratch by visiting every room on your campus and writing down what devices it contains that you want to keep track of. You will need to make a note of model numbers, brand names, serial numbers, and so forth. But again, I am assuming you already have something like that. If so, here's what you need to do.

For mobile devices assigned to people, all you need is the building name where that person spends most of their time (otherwise Unknown). Use this exact phrase to define the room name: See Person

That guarantees the device will be registered and available for assignment in another step.
  
Put everything together in one big spreadsheet that contains the following columns:

    Model
    Device Name ('None' if device is not named)
    Asset Number ('None' if not used)
    Serial Number ('Unknown' if not known, but make note to find it)
    Building Name
    Room Name

You likely already have all this data but it's not in the right format for our purposes. So what we need to do is re-format it as described below. This is a one-time task. Once the data is inside the database, everything is much easier.

So now you have a (possibly massive) spreadsheet that contains the following information, all in nice, neat columns unlike here.

    Model	  		    Name            Asset          Serial        Building	    Room

    Dell 11 Chromebook   	    None   	    None           233J2D2       Laurel High      Mobile Cart D2
    Dell 11 Chromebook   	    None   	    None           DZ1J2D2       Laurel High      Mobile Cart D3
    Dell Optiplex 790 Tower   	    LHSEC-01   	    None           7VB8ZQ1       Laurel High      Main Office
    Dell Optiplex 390 Tower   	    LH-OCTHER       None           FFFJTV1       Laurel High      Counselor
    Dell Optiplex 3020 Tower   	    STRM102-03      None           J99SY12       Haytown   	  102
    Dell Latitude D610 Laptop       LP-D610-01      None           1PGT7B1       West Grove       Main Store 
    Dell Latitude D610 Laptop       WG-LAP02        None           9YGT7B1       West Grove       Main Store
    Dell Optiplex 390 Tower   	    WGRM13-02       None           FF1JTV1       West Grove       13
    Dell Optiplex 3020 Tower   	    WGRM18-01       None           F3CCT52       West Grove       18
    Dell 11 Chromebook   	    None   	    None           37CD952       Oak Lane Middle  Mobile Cart A
    Dell Optiplex 3010 Tower   	    OLSEC-02        10966          DYJPBZ1       Oak Lane Middle  Office
    Dell Optiplex 980 Tower   	    OL-PSYCH        451-0/11       J0HXDQ1       Oak Lane Middle     5  
    Dell Optiplex 745 Tower   	    OL-208          451-0/12       32ZVCD1       Oak Lane Middle     208
    Dell Optiplex 390 Tower   	    OL-26   	    451-0/13       FFJGTV1       Oak Lane Middle     26

You have a model descriptor in the first column, a device name if available (or use None), asset number (if used, otherwise None), serial number or service tag, building name, room name.

Now, what you need to do is sort this big list several times. First, sort on column A, the model. Here, you need to bring your model descriptor into some sort of conformity. If you say Optiplex 990 in one field and OPT 990 in another, you need to get them on the same page so when you sort on the model column, all models are grouped together and some are not scattered about the list in other locations. Once all model descriptors have been adjusted so the sheet can be sorted into blocks of identical models, go ahead and do so. 

Then consult your computer_models table for the model_id that matches each descriptor. It will be a number. Take that number and replace all the text descriptors for that model. This way, you can replace 100 or more model descriptors in one quick step.

Next, for the computer name field, just make sure each device either has a name or has the word “None” (no quotes). No sorting needed.

For asset number, it can be whatever you already have. If you don't use asset numbers, enter “None” (no quotes). No sorting needed. If you have a lot of “None”s, just drag the word down through the empty cells to populate.

Same for serial number. Use what you already have on the sheet. You really should have these. Now would be a good time to collect them if you don't. Otherwise use the word “Unknown” (no quotes).

Now sort on column five (Building Name). Repeat the exercise used for model descriptors. Get all you building names to look the same, i.e. Building A, Bld. A, bld. a should all be expressed identically. Make sure no cell is empty. You can use the word “Unknown” if you have something on your list that is lost or missing.

Now you can run a sort based on this column that groups all rows in the same building together. Again as with models, consult the schools table to find the school ID number for the building and replace all occurrences of the text descriptor with the numerical value. Also as with models, because the list is sorted, replacing identical text with identical numbers is pretty easy to do for many rows at a time. Note the availability of the number 24 to represent “Unknown”.

Finally, when all is done, you are left with a beautiful sheet with almost everything we need to populate the database. 

It should look like this, where ID numbers have replaced model descriptors and building names:


    1	    None	    None	    233J2D2	    25	    Mobile Cart D2
    1	    None	    None	    DZ1J2D23        25	    Mobile Cart D3
    2	    LHSEC-01	    None	    7VB8ZQ1	    25	    Main Office
    3	    LH-OCTHER	    None	    FFFJTV1	    25	    Counselor
    4	    HAYRM102-03	    None	    J99SY12	    26	    102
    8	    WG-D610-01	    None	    1PGT7B1	    27	    Main Store
    8	    WG-LAP02	    None	    9YGT7B1	    27	    Main Store
    3	    WGRM13-02	    None	    FF1JTV1	    27	    13
    4	    WGRM18-01	    None	    F3CCT52	    27	    18
    1	    None	    None	    37CD952	    28	    Mobile Cart A
    5	    OLSEC-02	    10966	    DYJPBZ1	    28	    Office
    6	    OL-PSYCH	    451-0/11	    J0HXDQ1	    28	    5
    8	    OL-208	    451-0/12	    32ZVCD1	    28	    208
3	OL-26		451-0/13	FFJGTV1	28	26

Again, there are six columns:
1. 1. Model ID Number
1. 2. Computer Name (or None)
1. 3. Asset Tag (or None)
1. 4. Serial Number
1. 5. Building ID Number
1. 6. Room Name (which can be a number)

The only problem is the room name. You look down the list and if you have a lot of different rooms in several different buildings, you can't imagine repeating what we did for models and building names: picking through them all and substituting an ID number for it. Not to worry. Although a room name ID is available (from the room_names table), what we really want is a location ID, which is a number that identifies both the building and the name of the room, and we have a handy utility to help with that. So all you need to do is make sure the name of the room on each row matches a name available in the room_names table. 

I am hoping that you already have a list showing what room each computer-like device is in so this information is available. Otherwise, you will have to go out and collect this info. Without it, no inventory system is going to be worth much.

Anyway, having just entered your room names in the room_names table, I expect it will be easy enough to quickly sort the list on column six (Room Name) and spot check to make sure you don't have some mismatching entries for the same room name. Main Office should be Main Office and not Main Off., for example. Correct such occurrences so all room names have an exact match in the room_names table you recently created. Because you will have created that table based on what is available on this sheet, there should be very few if any entries that need to be fixed.

If an oddball room sneaks in, the program that uploads this data to the database will complain and stop until you fix it.

Great, now everything is ready. You have a spreadsheet with six columns. Save this in a comma-separated CSV format (not tab-separated) text file with the name 

computer_list.csv

and place a copy in the /tmp directory. 

Then run computer_data_upload.pl

You will be prompted for the user name and password to use to load data into your inventory database.

The program will manipulate your text file, substituting a location ID number for the building ID number and room name text.

If no problems arise, the data then will be uploaded to the database. You will never need to do this again! Once in the database, the information will be infinitely easier to manage.  In the event an error is encountered, the user will be presented with information on what and where it is. A transitional file in /tmp called computer_data_upload.csv should then be deleted and data_upload.pl re-run after the error is fixed.

Now on to your printers.