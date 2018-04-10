You need to gather all your printer information together in one big spreadsheet. After formatting this just a little, a utility will do a big chunk of the remaining formatting then upload your info to the printers table.

The sheet should have three columns.

    Printer Model
    Building 
    Room Name

This represents your inventory. The sheet should look like this, only longer:

    HP LaserJet 4600	            Laurel High		    Office
    Dell Color LaserJet 5000	    Laurel High		    205
    HP LaserJet P1006		    West Grove		    16

In the first column, there should be a brand-name, model, and model number separated by spaces. If you don't have these values or used shortcuts for any of them, you need to edit the line so it has all these text strings. The model number itself should be one continuous text string with no spaces or punctuation.

You will already have identified your building names, so use the ones now found in the schools table. Same with room names. Use only the room names found in your room_names table.

The following tables will now need to be populated. It's easier than it looks.

Table: printer_types  
Data Entry Fields: type (up to 25 characters)  
Here just enter your model types along with Brand: Dell Color LaserJet, HP LaserJet, etc. Just the model descriptor, no details. Take these directly from what you have in your spreadsheet so every printer type listed there is correctly represented. Again, there should be a brand name followed by a type: HP Multifunction, Epson InkJet, and so forth.

Table: printer_models  
Data Entry Fields: printer_no (up to 12 characters), pt_id  
Here you want your model numbers and then the printer type ID from the printer_types table. For field printer_no from HP LaserJet 1320n, for example, you only want the  “1320n” part. The easiest way to do this part is sort your spreadsheet on the Printer Model column, delete all duplicates. Make sure not to misspell anything, then enter the model number (which can be a combination of numbers and letters) into the printer_no field and the identifying type ID from the printer_types table into the pt_id field.

Table: printers  
Data Entry Fields: printer_model_id, location_id  
Going back to the original text file, printers.csv, make sure it is in the /tmp directory and then run printer_data_upload.pl  

This utility will convert building ID numbers and room names into location IDs, then upload the data to the printers table, from which your Web site will call the numbers to recreate the full descriptions of each printer and its location.



Table: toner_color  
Data Entry Fields: toner_color (up to seven characters)  
Very simple. Printer toner cartridges come in a limited number of colors: black, yellow, cyan, magenta, and also a few that might be described as “multi” that combine these colors one toner package.

Table: toner  
Data Entry Fields: toner_no (up to 12 characters), toner_color_id, toner_alias (up to eight characters)  
For toner_no, enter the number on the box, the same number you need to order replacement toner. Then enter the toner color ID from the toner_color table. Sometimes toner numbers have a shorter version like 26A for number CF226A that manufacturers allow you to use when re-ordering. You can enter that number in the toner_alias field. Otherwise that field will automatically get the default value “None”.

Table: toner_inventory  
Data Entry Fields: toner_id, location_id, quantity   
If you want to keep track of your toner, this is the place to do it. There are three numbers needed.

Table: printer_toner_matrix  
Data Entry Fields: printer_model_id, toner_id.  
This table matches up printer models with their toner and will be used by the system to make it easy to re-order toner. The easiest way to fill this out is via LOAD DATA INFILE from a text file that has model numbers in one column, and toner cartridge number ID numbers in another. If more than one cartridge is needed (for color printers) you will have multiple entries for the same model ID along with the different toner ID numbers:

    2	    5
    2	    2
    2	    3
    2	    4
    3	    17
    3	    16
    3	    15
    3	    6

Otherwise you will have just one number to represent the printer model, and one number to represent the toner cartridge it matches. If you don't know what toner cartridges go with you printers, it's easy to look it up at staples.com. Enter the toner info in the toner table then use the toner ID along with the printer ID in this table. It's a little tedious, but you only need to do this once. 
