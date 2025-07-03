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

Condition Groups let you combine multiple groups of Conditions with `AND/OR` logic to create complex requirements. By default, all connections between Conditions have an `AND` operator, which you can toggle to an `OR` by clicking the operator in the rulecard. Each condition can also be negated by clicking the `NOT` toggle in the Condition's Inspector. To create a new Condition Group, click the button at the top of the Rule Card.

![image](https://github.com/user-attachments/assets/3f430714-3679-4bbc-813e-57e9aa0b6895)

For example, you could create a Joker with the Conditions "[Card is Rank 8 OR Card is Rank 9] AND [Player Money < 10]". The generated code properly handles the boolean logic with appropriate parentheses and operators.

![image](https://github.com/user-attachments/assets/cd75d8b7-7b33-4668-881d-cd68314f9e39)

The vanilla joker 'Seeing Double' utilises Condition Groups to achieve its effect, viewable on the [vanilla remade](https://jokerforge.jaydchw.com/vanilla) page.

# Conditional Triggers (2 Rules With the Same Trigger)

When you create multiple rules with the same Trigger type, Joker Forge intelligently handles the code generation to ensure proper execution order. Rules with conditions are evaluated first, followed by unconditional rules. This prevents conflicts where an unconditional rule might override a conditional one.

The system generates `if`/`elseif`/`else` chains in the calculate function, allowing multiple rules to coexist while maintaining logical flow. This is particularly useful for creating jokers with escalating effects or multiple distinct behaviours triggered by the same event. For example, you could have one rule that gives +4 Mult normally, and another rule that gives +20 Mult if you have exactly $0, creating a risk/reward mechanic.

![image](https://github.com/user-attachments/assets/06172b0b-3eaa-4142-aa9c-814c141b51b8)

A Joker from vanilla Balatro that use this mechanic is 'Sqaure Joker'. If the played hand contains exactly four cards, it will increment its internal variable by four and add the chips of that variable. If that Condition is not satisfied, it will only add the chips.

![image](https://github.com/user-attachments/assets/dd18df01-10d8-422e-a872-8d89cb35ced0)


# Custom Messages

Every Effect in Joker Forge can display a custom message when it triggers. By default, Effects show standard messages like "+10" or "Level Up!", but you can override these with personalised text in the "Custom Message" Field for each effect. Custom messages appear as pop-up text below your joker when the effect activates.

The system handles message timing and display automatically, ensuring your custom text appears at the right moment during scoring. Custom Messages will use the default colour related to that effect, purple for tarot, red for mult, yellow for dollars, etc. To have a joker just show a message as its Effect, you can use the 'Show Message' Effect. This Effect is useful for only showing a message, with parameters for colour. 

![image](https://github.com/user-attachments/assets/7201259c-1ecb-431d-95a5-d481fb5840f4)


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

Game Variables are similar to regular variables except they are tracked from within the game itself, allowing your Effects and Conditions to reference live game state instead of static values. Rather than always adding 5 chips, you could add chips equal to your current money, remaining hands, or ante level. Like variables, Game Variables can replace any value of any Effect or Condition. To use a game variable, open the Game Variables panel, rather from the dock or by pressing 'g', then select an Effect or Condition that you want to use the Game Variable with and then click the desired Game Variable you want to replace the existing value with. 

![image](https://github.com/user-attachments/assets/2e5e3fe0-b440-4b99-800e-851ac02f3593)

When you select a Game Variable, you can also apply a multiplier (like `2 x remaining_hands`) to scale the effect. For example, you could create a Joker that adds chips equal to twice your current money, or gives mult equal to your ante level. The generated code automatically inserts the proper game state
references and handles the mathematical operations.

**Blue Joker's Effect Replicated**

![image](https://github.com/user-attachments/assets/1e5f64e0-27a9-4a9a-b23a-5938256fe3bf)

The vanilla jokers 'Fortune Teller', 'Blue Joker' and 'Joker Stencil' all use Game Variables in different ways, viewable on the [vanilla remade](https://jokerforge.jaydchw.com/vanilla) page.


