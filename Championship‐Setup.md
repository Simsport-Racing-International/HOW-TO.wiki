# Championship Setup
This page guides you through all the steps (in order) to successfully setup a championship

1. Setup the championship in the simgrid
    1. Ensure the dates don't clash with major motorsport events
    2. Make simgrid banner graphic from the default template [TODO add link]()
    3. Made a calendar graphic from the default template [TODO add link]()
2. Ensure all the races are added with the correct time and date
3. If its a new championship (in ACC) ensure that its registered to an accweb server id and get it documented [here](https://discord.com/channels/260538954175086593/1006583757928681512/1225773524069650432).
4. Go to the tracker Admin Panel and create the championship on the index page of the panel
    1. The championship name is the most important. This is a unique identifier for a championship. Whatever you put in this field should be present in the server name (for ACC) and should no clash with other names. I.e., if there is a championship called 'GT3' there can be no other championship that contain 'GT3' in the name. So be careful.
    2. Ensure the Simgrid ID is added
    3. Race- (and in the future Practice) server IDs are used for autostarting the servers. Please ensure you've done step 3.
5. Once you've created the championship in the admin panel, you can automatically populate the races from simgrid via the discord bot using `/set-tracker-races <leaderboard-championsip-id> <simgrid-championship-id>`. Note; if you already created races manually, you can use `/update-tracker-races` instead.
6. In the admin panel you can now select your championship at the top of the index page and hit 'edit races'. This gives a Google login prompt.
     1. If you have never done this, you probably don't have permissions for delegated logins. Send a DM to Sem.
     2. Login with your google account and ignore the security notification. I.e., hit 'continue' twice.
     3. You should now see all the races of your championship. Check the date, time and event lenth.
     4. Press 'submit' even if you didnt change anything, as this will populate the google calendar and ensure your events show up in [discord](https://discord.com/channels/260538954175086593/774909885816766485)
7. For ACC ensure your championship gets added to the website. [Instructions](https://discord.com/channels/260538954175086593/1006583757928681512/1323963693519601737)