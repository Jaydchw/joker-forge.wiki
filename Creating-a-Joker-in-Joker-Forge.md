# Initial Steps

To create a Joker in Joker Forge, navigate to the 'Jokers' [tab](https://jokerforge.jaydchw.com/jokers) and add a new joker. From here you will be prompted to edit the Jokers' general information like name, cost, rarity, and image. To edit the Joker's description, this is contained in a separate tab inside of that modal. From here, you have a plethora of options for formatting the description, including colour, line breaks, scale, and animations. Once you are done, rather close the modal or click 'Save Changes'. Joker Forge will also automatically save your changes in the background if you decide to refresh, prompting you to rather start fresh or resume upon finding a save file.

**Edit Joker Info Modal with 8 Ball Joker**
![image](https://github.com/user-attachments/assets/faffaa9c-d331-4324-bd3a-1718584a889f)


To set rules for your Joker you must open the 'Rule Builder'. This is where your Joker's effects will be defined. Joker's can have a series of rules related to it that dictate what the Joker actually does in-game. Each one of these rules can have three types of blocks associated with it.

Joker Forge splits up a Joker's effect into three separate blocks, Triggers, Conditions, and Effects:

* **Triggers** -  When the rule will trigger (When a Hand is Played, When a Card is Scored, When a Blind is Selected, When Jokers are Finished Scoring)
* **Conditions** - Checks that the Joker needs to pass to actually play the efffect (Hand Type, Card Rank, Player Money, Blind Type)
* **Effects** - What the Joker does when both the trigger and the condition is satisfied (Add Mult, Add Dollars, Add Tarot Card, Destroy Joker, Retrigger Card)

All rules **must** have atleast one Trigger and one Effect to function. Rules can have as many Conditions and Effects, but only one Trigger. Joker Forge will automatically handle the chaining of Effects and Conditions. Some Conditions and Effects are exclusive to a certain trigger while others are more general. For example, the 'Card Rank' Condition and the 'Retrigger' Effect are exclusive to the 'When a Card is Scored' Trigger. This system is designed to abstract the complexities of programming into more managable and trackable blocks. 

To create a rule for a joker, select the Trigger for that rule in the Block Palette panel. From here, that rule is selected, and the Block Palette will automatically filter to Effects and Conditions that are compatible for that Trigger. To add one, click on it in the Block Palette and it will add to that rule. Conditions and Effects will have associated parameters with them, to alter them click on the Condition/Effect you would like to change parameters for and those parameters will appear on the Inspector panel.

**Rule Builder Opened with 8 Ball Joker**
![image](https://github.com/user-attachments/assets/b5be9d0d-3377-4762-97ca-d16da8d32f36)

Jokers like [Joker](https://balatrowiki.org/w/Joker) become: **'When a Hand is Played (Trigger) > Add 4 Mult (Effect)'**

![image](https://github.com/user-attachments/assets/14e7bf19-98e2-4116-bdbe-08ad392d41b4)

[Droll Joker](https://balatrowiki.org/w/Droll_Joker) becomes: **'When a Hand is Played (Trigger) > If Hand Type Contains Flush (Condition) > Add 12 Mult (Effect)'**

![image](https://github.com/user-attachments/assets/71ae58ee-55a1-4f01-8be8-ca8c16ce2862)

More involved jokers like [Mime](https://balatrowiki.org/w/Mime) become: **'When a Card is Held in Hand (Trigger) > Retrigger (Effect)'**

![image](https://github.com/user-attachments/assets/46bc9337-1c7f-4ae7-8c44-5fb6ee5f4844)

And [Riff-Raff](https://balatrowiki.org/w/Riff-Raff) becomes: **'When a Blind is Selected (Trigger) > Create Random Joker (Effect) + Create Random Joker (Effect)'**

![image](https://github.com/user-attachments/assets/c07e3927-aaaa-4d70-a228-c71d991286fd)

To see many more examples of vanilla Jokers remade with Joker Forge, there is a [page](https://jokerforge.jaydchw.com/vanilla) on the site dedicated to it.



