### Config for Parties Plugin

When you open the plugin's config.yml you see this:

    ---
    # If Players are in a party and the party leader runs any of these
    # commands, all users in party will also run the command
    # Add as many as you want just BY COPYING ONE OF THE PRE-SET LINES and
    # Change the command

    Commands:
      - /spawn
      - /hub
    ...

This is to set the commands that when ran by a party leader, are also ran by the entire party members

To add more commands copy and paste the following and replace the /command with the command to be executed

    - /command

If you still don't understand here is an example:

Bulk is a party leader

He has XFuryMCPE in his party with him

Bulk does /spawn and is teleported to spawn

XFuryMCPE is also teleported to spawn but he didn't run the command

