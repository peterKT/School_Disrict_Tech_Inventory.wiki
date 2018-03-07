1. The Web site will notify its user whenever changes are made via email to a local account, i.e. user_name@localhost.
Because the site expects changes, this address appears in many different locations. Rather than force the user to manually search for the provided generic account and change user@local host to real_name@localhost, I plan to make this easier using some sort of simple tool where the user simply enters their local email username one time only.

2. The MySQL tables can be generated using a perl script. That way the user only needs to worry about populating the tables with data.

3. Populating the tables with data may seem somewhat tricky, so I plan to devise a means to transform whatever accumulated records the user might have into CSV files ready to load into the tables using simple commands. The user should only be expected to present their current data in clearly specified formats. 

4.The table definition are out of date.

5.All references to ID numbers in the code need to be eliminated and replaced.