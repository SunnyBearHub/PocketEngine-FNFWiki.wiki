**function StartSong()**

Function to be executed when a song starts.

**function BeatHit()**

Function executed at the end of the beat of the song.

**function EventHit()**

Function to be executed when an event with a specific name is executed.

**function OnMisses()**

Function executed when a note is missed.

**function PlayerHit()**

Function executed when a note is hit by the player side.

**function EnemyHit()**

Function executed when the enemy side hits a note.

**function CustomNoteHit()**

Function executed when custom notes are hit.

**function OnCustomMisses()**

Function executed when a custom note is missed.

**function OnPushTrigger()**

If a and b is pressed

But if you want something to happen seperately when you press a, or b then,

Do Function onPushTrigger(num)

num - a or b button

Example:

Function onPushTrigger(num)
      if num == 'A' then
      --triggered when a is pressed

**function FrameUpdate()**

Function executed when a frame is updated.