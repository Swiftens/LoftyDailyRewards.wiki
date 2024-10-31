    # Has no limit. Add as many days as you want.
    days:
      1:
        lore:
          - '&7- &a$2,000'
        rewards:
          - 'eco give {player} 2000'

While the days don't have to be appended in order, they have to use the number of the day they are supposed to represent. This is because the plugin calls the number of the day and its rewards.

Under each day are two lists that needs to be added inside the day.

**lore**  
&ensp; This is a list of strings that are added at the lore of each day below the lore in config.yml.  
&ensp; An empty string list `lore: []` would not add any lore in the item.

**rewards**  
&ensp; This is a list of commands that are run by the console everytime a player claims a day.  
&ensp; Placeholders do work on these commands and {player} changes to the player's name.