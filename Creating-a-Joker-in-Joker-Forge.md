# Initial Steps

To create a Joker in Joker Forge, navigate to the 'Jokers' [page](https://jokerforge.jaydchw.com/jokers) and add a new joker. From here you will be prompted to edit the Jokers' general information like name, cost, rarity, and image. To edit the Joker's description, this is contained in a separate tab inside of that modal. From here, you have a plethora of options for formatting the description, including colour, line breaks, scale, and animations. Once you are done, rather close the modal or click 'Save Changes'. Joker Forge will also automatically save your changes in the background if you decide to refresh, prompting you to rather start fresh or resume upon finding a save file.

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

# Description Styling

Joker Forge has many formatting options for description styling. You can use colour code like `{C:red}` or `{C:mult}` for red mult text, `{C:chips}` or `{C:blue}` for blue chips text, and `{C:money}` for yellow money text. You can rather type these yourself, or highlight the text you want to change the format of and click a colour in the selection. Line breaks can be added by adding a `[s]` tag or by pressing enter while typing. Variables from your Joker, rather game variables, user-defined variables, or random chance, can be reference by using `#1#`, `#2#`, etc., which will be replaced with actual values in-game. All text styling default to SMODS will be available here, even if there is not a button for it on the interface. For more detail on text styling, I would recommend reading the [Text Styling](https://github.com/Steamodded/smods/wiki/Text-Styling) page on the SMODS wiki.

**Edit Joker Info Modal, Description Styling for Ramen Joker**
![image](https://github.com/user-attachments/assets/3a0f9743-1792-49d5-bfdd-38f233e49346)

The description also includes an auto-format button which is on by default. As you type, text like `+1 discard` will automatically convert to `{C:attention}+1{} discard`, and `x3 mult` will convert to `{X:red,C:white}X3{} Mult`.

# Random Chance Groups

Random Chance Groups allow you to create Effects that only trigger based on probability. Instead of effects always happening, you can set them to occur with specific odds like "1 in 4 chance" or "3 in 7 chance". To create a Random Chance Group, either click the button at the top of the Rule Card for an empty one, or select an effect you want to have random chance, and click the button in the Inspector panel to wrap it in one. 

![image](https://github.com/user-attachments/assets/58cccf91-ce18-4705-afa3-0ed7902d1a32)

To edit the probability that a Random Chance Group has, you can click it to select it in the Rule Card, then in the inspector edit the numerator and demoninator. You may add multiple effects to a random chance group, or have multiple effects across different random chance groups. This ensures that you can pair Effects together with the same `pseudorandom()` check whilst having other Effects with different probability `pseudorandom()` checks. To add an Effect to an existing Random Chance Group, just select that group in the Rule Card and click on a new Effect to add it to the group. In this example, I have created a Joker that has a 1/4 chance to create a tarot card, and a 1/12 chance to add 100 chips and create a spectral card when a card is scored.

![image](https://github.com/user-attachments/assets/831094e8-88cf-4064-9256-cc62e0c5942a)

Although there are many vanilla jokers that deal with probability, not many deal with probability in groups. However, I would still advise going to the [vanilla remade](https://jokerforge.jaydchw.com/vanilla) page.

# Condition Groups

# Conditional Triggers (2 Rules With the Same Trigger)

# Custom Messages

# Variable Management

Joker Forge automatically manages variables for your Joker's dynamic values. Each 'value' parameter for each Effect or Condition can be instead changed to a variable. To create a variable, open the variables panel, either from the dock or by pressing 'v', then define a variable with a name and an initial value. You may also edit variables here if you wish to change their name or initial value later. 

![image](https://github.com/user-attachments/assets/8dc2fb09-cf79-447f-8bda-d2c9e4377411)

Once you have done that, you can now click the 'variable' button above a value parameter in the inspector, enabling varaible mode and allowing you to select one of your created variables from a dropdown menu. In this example, I have set the 'Add Chips' effect to add 'jay' number of chips.

![image](https://github.com/user-attachments/assets/77c62e6c-5a75-498b-aa7e-482a5584b6e3)

To change the number that the variable represents, there exists a unique Effect 'Modify Internal Variable'. From here you can select one of your variables from the dropdown, select an operation (Set to value, Increment by value, Decrement by value, Multiply by value, Divide by value), then input what value you want related to the operation. In this example, every hand played my custom Joker increments the variable 'jay' by 1, then adds 'jay' amount of chips.

![image](https://github.com/user-attachments/assets/551603b1-9cfa-4dce-a15e-62e3880113ef)

To compare a variable to a value, there is a special Condition 'Internal Variable'. This functions very similar to the 'Modify Internal Variable' Effect, you input your variable, an operator, and a value. In this example, my Joker increments 'jay' by 1 for each card scored, then when 'jay' is greater than 4, it starts adding 30 chips with each hand.

![image](https://github.com/user-attachments/assets/0c060f53-d280-4085-aa00-1ce4c7f7b769)

For a greater understanding on how variables work, I would recommend taking a look at Jokers like 'Hit the Road', 'Madness', or 'Red Card', in the [vanilla remade](https://jokerforge.jaydchw.com/vanilla) page

# Game Variables


