This page will walk you through taking dialogue you've written and getting it into the game.

# Setup

For starters, you're going to need to format your dialogue. All dialogue is stored in the game as a `.csv` file, the sort of thing that Google Sheets or Microsoft Excel can export for you. However, "csv" just means "comma separated values", so you could also create your file in Notepad. Since characters all only have a single portrait, the system is pretty simple! Let's take a look at one sample dialogue file in both table and raw plaintext form.

## Dialogue CSV (Table)

Each row of this table (not counting the header) get treated as separate lines of dialogue that show one at a time in order in the dialogue box. Note that you only need to specify the speaker is when the speaker *changes*. 

| CharacterID | Dialogue |
| --- | --- |
| Fitzgerald | I am some guy talking about text |
| | sometimes I do not explicitly state my character ID |
| | Just use the previous ID in that case |
| | "If I'm feeling particularly mean, I even put in commas that you need to deal with" |
| | "When special characters are involved, the value is wrapped in quotes" |
| | """Fish seven""" |
| NONE | "This will be a special character ID for when there is no character portrait, just a dialogue box" |
| | Birch trees be like ""ohoho my bark is peeling""" |```

## Dialogue CSV (Plaintext)

Each row of this text file is the same thing as each row of the above table.

```
CharacterID,Dialogue
Fitzgerald,I am some guy talking about text
,sometimes I do not explicitly state my character ID
,Just use the previous ID in that case
,"If I'm feeling particularly mean, I even put in commas that you need to deal with"
,"When special characters are involved, the value is wrapped in quotes"
,"""Fish seven"""
NONE,"This will be a special character ID for when there is no character portrait, just a dialogue box"
,"Birch trees be like ""ohoho my bark is peeling"""
```

# Implementation

After following the above format and creating your CSV, you'll want to put it in the game directory. Chromatica stores dialogue at this address:
`chromatica\systems\dialogue\data`. The file containing the conversation should be given an appropriate file name that indicates what it's about and who is in it. Conversations should also be organized into subfolders within the `data` folder depending on which area of the game (domains, hub village) they take place in.

At this point you can open up Godot. The first thing you'll want to do is find the CSV file you just added in the bottom left FileSystem panel. Select it, then go to the top left Import panel. Change the "Import As" setting to "Keep File (exported as is)". We do this because by default, the engine assumes CSV files are part of a broader "CSV Translation" feature that we aren't using. The conversation will not appear in an exported build if you don't change from the default setting!
<img align="left" width="360" height="260" alt="image" src="https://github.com/user-attachments/assets/aa1f8240-d9cf-4fa5-822d-122e6dd6a6ab" />

<img width="360" height="278" alt="image" src="https://github.com/user-attachments/assets/0084ec01-e89a-44e2-a1aa-6b6b8f14198e" />

Now it's time to test the file in-game. To do so, we'll make use of a demo scene that will let you quickly load in your file. In the FileSystem, look for `temp/test_csvparser.tscn` and open it up. This scene has only a handful of nodes:

* The scene root, TestScripts, holding the `test_csvparser.gd` script that connects everything in the scene together
* A label with a brief description of what the scene does
* A button that returns to the title screen
* A DialogueStarter node, a custom type we created for you to easily load your script in.

When the scene starts, the TestScripts node orders the DialogueStarter to begin playing its dialogue. The DialogueStarter summons the game's dialogue box and feeds it your CSV file, scanned and formatted specifically for the game.

Click on the DialogueStarter. In the top of the Inspector window in the top right, you'll see that it has a variable called "Dialogue Csv" that you can edit. You can type in the path of your CSV file, but instead click on the file button to the right to search for it. Select your file from the file picker, save the scene, run it, and you'll see your dialogue in game!

TODO NPCData
