The following tables are for classroom display technologies like smartboards and projectors.

Table: projector_models  
Data Entry Fields: model (up to 12 characters), mf_id  
mf_id comes from your manufacturers table. The model field is simply the model number of your projectors. Like printer models, this field is a string like M311X or UF70. 

Table: projectors  
Data Entry Fields: model_id, location_id  
Take the projector_model ID number and match it up with a location ID to create this table.

To help out, you can use projector_data_upload.pl just like with the printers. The spreadsheet needs to be formatted in three columns:

    Projector Model
    Building
    Room Name

Sort and replace printer models with printer model ID numbers. Repeat for building names. Then saved as a comma-separated text file to you /tmp director with the name projectors.csv

The program will convert room names to room name ID numbers and figure out the location ID be pairing the room ID with the buildng ID, and then upload everything to the projectors table.

Table: lamps  
Data Entry Fields: lamp_no (up to 12 characters), model_id, stock_qty, school_id  
Like printers with their toner cartridges, projectors need lamps. Here you need the lamp number from the box it came in and the projector model ID number that it goes with. stock_qty is how many you have and school_id is from the schools table. Note that we are using a building ID, not a location ID with the idea that the lamps are stored in a well-known location in each building.

Table: mounts  
Data Entry Fields:mount (up to 15 characters)  
This is a simple table with just a few entries. Some displays are mounted on walls so you can enter “Wall-mount”. Others are on rolling carts or stands. So just enter those descriptors here. We will need the auto-generated ID number for them to fill out the smartboards table.

Table: screens  
Data Entry Fields: screen (up to 20 characters)  
The screen field describes your classroom instructional technology device in full:
Smart 680, Smart UF70, Intelliboard 77X, and so forth. The brand name comes first, then the model. We will use the auto-generated ID number to fill out the smartboards table. Just one entry for each make and model.

Table: smartboards  
Data Entry Fields: screen_id, serial_no, mount_id, location_id  
Take the screen ID number from the screens table and match it up with a serial number and mount ID along with the location ID to create a table that defines the exact location of your instructional technology equipment. 

Again, board_data_upload.pl will help with this. What you need to do is create a spreadsheet with the following columns:

    Screen Make & Model
    Serial Number ('Unknown' if not available)
    Mount Type (Rolling, Wall-mount, etc.)
    Building
    Room Name

Next, as before, sort on Screen Make & Model and substitute the ID number from your new screens table. Same with mount types and buildings. Just sort and replace text with numbers from the mounts table and the schools table. If you fail to have your serial numbers available, you just need to enter the word Unknown.

So now you have a five-column spreadsheet with mostly numbers. The second column has serial number (which can be a mix of letters and numbers) and the last column is composed of room names. Save in commas-separated text format at screens.csv and place a copy in your /tmp directory. 

Now run board_data_upload.pl to populate the smartboards table. Once populated, all your board info will be available to you via the Web site.
