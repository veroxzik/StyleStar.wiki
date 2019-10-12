# SSF File Format Specification

### Intro

The SSF file format is heavily based on the SUS file format used by Seaurchin, which in turn is based on the popular BMS format. It is an ASCII format used to represent notes for rhythm games. As such, it should be editable through any standard text editor (although I would not suggest charting it that way).

This does not cover the separate-but-related SSI file format, to be documented later.

## Metadata

General Notes:
1. Strings are generally encased in "double quotes" although it is not strictly required.
2. Many numbers are encoded in Base36, which simply put, counts from 0 to 36 using 0-9 followed by A-Z.

`#TITLE` - Title of the song  
`#ARTIST` - The song's artist  
`#DESIGNER` - The person who made the charting  
`#DIFFICULTY` - Currently accepted values are 0 (Easy), 1 (Normal), and 2 (Hard).  
`#PLAYLEVEL` - The number displayed for the song's level. Acceptable values are 1 to 99. Please follow Dancerush convention for rating levels.  
`#SONGID` - This is used internally for some things, but it's safe to leave it blank (or erase this line). The game will probably get confused if multiple songs have the same SONGID.  
`#WAVE` - Audio file name including extension.  
`#WAVEOFFSET` - Offset in milliseconds. Positive offset means that the song starts before the notes.  
`#JACKET` - Jacket image file name including extension.  
`#COLORFORE` - The main color associated with the song, in hex (e.g. #RRGGBB)  
`#COLORBACK` - The secondary color associated with the song, in hex.  
`#COLORACCENT` - The tertiary color associated with the song, in hex.

### Other Song Information

`#BPMnn` - Creates a BPM table, nn starts at 01 and increments in Base36 up to a max of 35 (Z). (E.g. #BPM01: 120)

## Commands (Whole Measure)

Commands have the following header:

`#mmmnn: xx`  
where:  
`mmm` is the measure number, in decimal  
`nn` is the command  
`xx` is the value

### Valid commands:

`02` - This denotes the time signature. Use 4 for 4/4. ***NOT IMPLEMENTED*** StyleStar will always run in 4/4.

## Commands (Partial Measures)

Commands have the following header:

`#mmmnn: [xx]...`  
where:  
`mmm` is the measure number, in decimal  
`nn` is the command  
`[xx]` is groups of two digit numbers.

The number of groups represents the quantization. This will be explained later.

### Commands

`08` - Change the BPM at the measure denoted by `mmm` to the BPM at index `xx`. (E.g. #00008: 01 would set the BPM at measure 0 to use the BPM at index 1.)

## Notes

Notes have the following header:

`#mmmabc:[de]...`  
where:  
`mmm` is the measure number, in decimal  
`a` is the note class  
`b` is the lane designator, starting at 0 in Base36 (there are only 16 lanes). 0 is the leftmost lane.  
`c` is the group designator, in Base36  
`[de]` is groups of two digit values, where `c` is the note subclass and `d` is the note width in Base36 (max 16)

### Note Class

#### Note Class 1, Single Action Notes

All single action notes require only a single tap or movement to trigger.

For *all* single action notes, field `c` in the header is not present, making the header:
`#mmmab:[de]...`

##### Sub Classes

`1` - Step (Left)  
`2` - Step (Right)  
`3` - Motion (Up)  (NOTE: Lane and Width are ignored for Motion. It will always default to 0 and 16 respectively.)  
`4` - Motion (Down) NOTE: Lane and Width are ignored for Motion. It will always default to 0 and 16 respectively.)

Left and Right notes differ only in their color.

#### Note Class 2 and 3, Holds and Slides

`2` is for Left.  
`3` is for Right.

All holds, slides, and shuffles fall under Note Classes `2` and `3`. Left and Right notes differ only in their color.  
The distinction between holds and slides is determined when parsed.  
Shuffle direction is determined by the previous note. No middle or end point of a slide may end in a shuffle (it will automatically be converted to a hold).

##### Sub Classes

`1` - Start  
`2` - Stop (Non-shuffle)  
`3` - Stop (Shuffle)  
`4` - Midpoint (Non-shuffle)  
`5` - Midpoint (Shuffle)

## Quantization

All partial measure commands and notes can be quantized as necessary. Essentially, this divides the measure into even fractions.

## Examples

Let's look at some examples:

`#00211:14`  
breaks into the following:  
`#002` - Measure 2  
`1` - Note class 1 (single action note)  
`1` - Lane 1 (second from the left)  
`14` - one group consisting of:  
`1` - Step (Left)  
`4` - Note width of 4

So, this will place a single left step, 4 lanes wide, at the beginning of measure 2 in the second lane.

`#01418:0026`  
breaks into the following:  
`#014` - Measure 14  
`1` - Note class 1 (single action note)  
`8` - Lane 8 (nine from the left)  
`0026` - two groups consisting of:  
`00` - No notes  
and  
`2` - Step (Right)  
`6` - Note width of 6

Because there are two groups, this divides the measure. Instead of being at the beginning of measure 14, this will be halfway between measure 14 and measure 15.

Therefore, this will place a single right step, 6 lanes wide, halfway through measure 14 in the ninth lane.

You can, of course, place multiple notes in one line.

`#01714:16161616`  
breaks into the following:  
`#017` - Measure 17  
`1` - Note class 1 (single action note)  
`4` - Lane 4 (five from the left)  
`16161616` - four groups consisting of:  
`1` - Step (Right)  
`6` - Note width of 6

With 4 groups, the measure is divided into fourths. This will place notes at the beginning, 1/4 through the measure, 1/2 through the measure, and 3/4 through the measure.

Therefore, this will place four right steps, 6 lanes wide, at the beginning, 1/4, 1/2, and 3/4 through measure 17 in the fifth lane.

What about hold/slide notes? They're not too bad.

Let's take these two lines:  
`#04131B:0012`  
`#04237B:26`

The first line breaks down:  
`#041` - Measure 41  
`3` - Note class 3 (right hold)  
`1` - Lane 1 (second from the left)  
`B` - Identifier `B`  
`0012` - two groups consisting of:  
`1` - Start note  
`2` - Note width of 2

The second line breaks down:  
`#042` - Measure 42  
`3` - Note class 3 (right hold)  
`7` - Lane 7 (eight from the left)  
`B` - Identifier `B`  
`26` - one group consisting of:  
`2` - End note (non-shuffle)  
`6` - Note width of 6

As you can see, this is actually a slide, because the note changes both lane position and width!

The slide will start with a right note two lanes wide, halfway through measure 41 in the second lane and end in the eighth lane with a note 6 lanes wide at the beginning of measure 42.

What's the point of the identifier?

Well, you can start a hold note, and then on the next line, start a different hold note! You will use a different identifier to let the program know which hold you're referring to. In SSF files, it is *critical* that hold note lines be placed in the correct order, or you will get all sorts of wonky results. After you end a note, you can re-use the identifier later in the song.