This page will walk you through taking dialogue you've written and getting it into the game.

# Setup

For starters, you're going to need to format your dialogue. All dialogue is stored in the game as a `.csv` file, the sort of thing that Google Sheets or Microsoft Excel can export for you. However, "csv" just means "comma separated values", so you could also create your file in Notepad. Since characters all only have a single portrait, the system is pretty simple! Let's take a look at one sample dialogue file in both table and raw plaintext form.

## Dialogue CSV (Table)

Each row of this table (not counting the header) get treated as separate lines of dialogue that show one at a time in order in the dialogue box. Note that you only need to specify the speaker is when the speaker *changes*. 

| CharacterID | Dialogue |
| --- | --- |
| fih | I am some guy talking about text |
| | "Even better, I pause when I have punctuation in my text. Wow! Isn’t that so cool?" |
| | "I’m going to waste your time now. Whatever you do, don’t press the next line button again. Chromatica, am I right? What’s the deal with it? I hear that it’s a game about watching paint dry. Sound boring. I’m more of a fish guy myself. Some would even call me the King Fisher. Far superior game if I do say so my-" |
| NONE | \*gunshots\* |
| egg | This is what happens to people that ask Ethan about the status of the fish tasks. |
| garonic | Hi guys! Did you guys know that you can [color=#FF0000]talk in colors![/color] wow! [s]dont[/s] [u]look[/u] at the [i]awesome[/i] [b]formatting![/b] |
| | "[wave]Wait, is that a[/wave] [shake amp=30.0]dead body?[/shake]" |
| egg | No. |
| garonic | oh ok. |


## Dialogue CSV (Plaintext)

Each row of this text file is the same thing as each row of the above table.

```
CharacterID,Dialogue
fih,I am some guy talking about text
,"Even better, I pause when I have punctuation in my text. Wow! Isn’t that so cool?"
,"I’m going to waste your time now. Whatever you do, don’t press the next line button again. Chromatica, am I right? What’s the deal with it? I hear that it’s a game about watching paint dry. Sound boring. I’m more of a fish guy myself. Some would even call me the King Fisher. Far superior game if I do say so my-"
NONE,*gunshots*
egg,This is what happens to people that ask Ethan about the status of the fish tasks.
garonic,Hi guys! Did you guys know that you can [color=#FF0000]talk in colors![/color] wow! [s]dont[/s] [u]look[/u] at the [i]awesome[/i] [b]formatting![/b]
,"[wave]Wait, is that a[/wave] [shake amp=30.0]dead body?[/shake]"
egg,No.
garonic,oh ok.
```

## Formatting notes
* You only need to specify the CharacterID of the speaker when in the first line of when the speaker changes! Leave blank otherwise. The dialogue player only needs to be told who is speaking when the speaker updates.
* Write NONE as the CharacterID if the line (and the ones following it until the next stated CharacterID) are not spoken by a character. This is great for things like signposts or paper notes.
* The CharacterID for any character needs to be consistently written across all dialogue files!
* The use of quotation marks in the above sample is not a constant. Quotation marks are only used to make sure that special punctuation characters (like commas and other quotation marks!) don't break the file. Remember, a comma in a CSV separates a value, so you surround the whole value with quotes to use a comma.
* You can use all kinds of [cool formatting stuff](https://docs.godotengine.org/en/stable/tutorials/ui/bbcode_in_richtextlabel.html) in your dialogue, as seen in the above example.

# Implementation

## Importing the file

After following the above format and creating your CSV, you'll want to put it in the game directory. Chromatica stores dialogue at this address:
`chromatica\systems\dialogue\data`. The file containing the conversation should be given an appropriate file name that indicates what it's about and who is in it. Conversations should also be organized into subfolders within the `data` folder depending on which area of the game (domains, hub village) they take place in.

At this point you can open up Godot. The first thing you'll want to do is find the CSV file you just added in the bottom left FileSystem panel. Select it, then go to the top left Import panel. Change the "Import As" setting to "Keep File (exported as is)". We do this because by default, the engine assumes CSV files are part of a broader "CSV Translation" feature that we aren't using. The conversation will not appear in an exported build if you don't change from the default setting!
<img align="left" width="360" height="260" alt="image" src="https://github.com/user-attachments/assets/aa1f8240-d9cf-4fa5-822d-122e6dd6a6ab" />

<img width="360" height="278" alt="image" src="https://github.com/user-attachments/assets/0084ec01-e89a-44e2-a1aa-6b6b8f14198e" />

## Checking the NPC Data

We have a system called NPCData. When the dialogue player sees what you wrote in the CharacterID column, it checks its internal list of in-game characters (including their names and portraits) to display them properly. If every character who speaks in your conversation has already been set up in the dialogue system, you can skip this section! Otherwise, you'll need to quickly define them.

Let's take a look at an example NPC. Take a look at `temp/fih.tres`. In the inspector, you'll see that this NPC is simply defined by a world sprite, a dialogue portrait sprite, and a name. 

So, to define an NPC that hasn't yet been set up, go to the folder `character/npc/`. Right click the folder and hit "Create new", then "Resource". In the popup window, search NPCData. Name the new file the same thing as the CharacterID that represents this character in the script. Then fill out their proper name (as would appear in the dialogue box name tag), and throw in whatever placeholder sprites you'd like for both of the sprite fields.

Lastly, you'll need to inform the dialogue player that this character actually exists. Open the scene `ui/dialogue/dialogue.tscn` and select the root node DialoguePlayer. At the top of the inspector you'll see "Npc Id Table". This table has two columns: One with the CharacterID as specified in your table, and another with a link to the NPCData file you just created. Hit the "Add Key/Value Pair" button and add this information. Save the scene.

## Testing your conversation

Now it's time to test the file in-game. To do so, we'll make use of a demo scene that will let you quickly load in your file. In the FileSystem, look for `temp/test_csvparser.tscn` and open it up. This scene has only a handful of nodes:

* The scene root, TestScripts, holding the `test_csvparser.gd` script that connects everything in the scene together
* A label with a brief description of what the scene does
* A button that returns to the title screen
* A DialogueStarter node, a custom type we created for you to easily load your script in.

When the scene starts, the TestScripts node orders the DialogueStarter to begin playing its dialogue. The DialogueStarter summons the game's dialogue box and feeds it your CSV file, scanned and formatted specifically for the game.

Click on the DialogueStarter. In the top of the Inspector window in the top right, you'll see that it has a variable called "Dialogue Csv" that you can edit. You can type in the path of your CSV file, but instead click on the file button to the right to search for it. Select your file from the file picker, save the scene, run it, and you'll see your dialogue in game!

If anything's not working, feel free to ask either programming leads. Just ping us on Discord, include any error messages you get.

# Bonus: Triggering conversations from scratch

This is a bonus because for the time being there isn't really a game world for you to *have* these conversations in, but the system is fully prepared for it as shown in our build demo. To trigger a conversation in any scene, all you need is to create a new DialogueStarter node, give it a reference to the CSV file you want, and then have another node in-game command the DialogueStarter to fire off. 

For an example, open up `world/rooms/test_rooms/build_1_sample.tscn`. Notice that there are two nodes in the scene tree called "Interactable" and "Interactable2". They each have two necessary children for starting a conversation: a DialogueStarter, and a CollisionShape2D that defines where you need to stand and interact with to talk. Click on one of the Interactable nodes, then click the Signals tab at the top right. This node has a signal called "Interacted" that automatically fires off when the player uses it. You'll see that the signal is connected to the DialogueStarter node's function to initiate dialogue.

So, you can make your own by finding `world/interactable/interactable_region.tscn`, then dragging it into the scene tree. You'll have to give it a new CollisionShape2D node as a child, and quickly set that one's shape up as a small box. Then, give the InteractableRegion one more child node: A DialogueStarter. Give it the link to the dialogue it shoudl play, then click back over to the InteractableRegion. Go to the Signals tab, double click on `interacted()`. In the popup window, click on this InteractableRegion's DialogueStarter, then at the bottom hit "Pick". You'll see the `start_dialogue()` function, which you can select, then confirm your choices to establish the signal. Your InteractableRegion should now play dialogue!