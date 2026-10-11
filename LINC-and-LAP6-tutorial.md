Prerequisites:
- What is the LINC? https://gunkies.org/wiki/LINC
- What is LAP6?  It's the _LINC Assembly Program 6_, which is a set of software tools all rolled into one: operating system, text editor, assembler, file system, tape utilities, and document printing.  It was written by Mary Allen Wilkes.
- Emulator: https://github.com/open-simh/simh  
  Or https://github.com/larsbrinkhoff/open-simh for new development.  
  As of now, there is a pull request with many improvements: https://github.com/open-simh/simh/pull/583  
  And a branch with experimental updates: https://github.com/larsbrinkhoff/open-simh/tree/lars/linc-addon
- Documentation: http://bitsavers.org/pdf/washingtonUniversity/linc
- Tapes: https://github.com/larsbrinkhoff/lap6-forensics/tree/master/tapes

To start LAP6, mount a tape on drive 0 with LAP6 starting from block 300, and type `BOOT TAPE0`.  This is a shortcut for toggling RCG (0701) into the left switches, 7300 into the right switches, and pushing <kbd>DO</kbd>.

Once LAP6 has started, a line editor is entered.  Most keys add text to the current line.  DEL (or Backspace) deletes the entire line.

To restart LAP6 and erase all text, press F2 which is a shortcut for pushing START 20.  Note, you can only do this in the text editor ("manuscript display"), because in other circumstances something else will be loaded at address 20.

To type any "upper case" character, first type CASE which is mapped to Shift.

This is the original LINC keyboard.
<img width="795" height="379" alt="image" src="https://github.com/user-attachments/assets/44551555-083a-4f50-8802-b7be38d28b77" />

The emulators maps the LINC keys onto corresponding keys on a standard PC keyboard like this.  Note that symbols that are unshifted on a PC keyboard may need CASE to type on the emulator.
<img width="875" height="352" alt="image" src="https://github.com/user-attachments/assets/99a6c7f9-8942-4354-b48d-4aefeb054359" />

LAP6 can store documents on a tape, called _a file_.  Documents in the _file_ are called _entries_.  An entry can have a name up to eight characters.  An entry can have both a _manuscript_ (text) and a _binary_ (program code).  A fixed block on the tape holds the list of all entries, called the _file index_.

Enter is called EOL, and is used to end lines and terminate command.  To issue a LAP6 command, first type CASE EOL, which is META.  For convenience you can also type Alt.

To move to a line, type META and then the line number, terminated by EOL.  To move up and down by pages, type CASE Q and CASE 0, or PageUp and PageDown for convenience.  To move by lines, type CASE W and CASE 1, or Arrow Up and Arrow Down.

Important meta commands:
- DX (unit) - display file index.
- AM file,unit - add (append) manuscript to the editor.
- SM file,unit - save manuscript to a file (tape).
- CV - convert manuscript currently in editor.
- LO (file,unit) - load and run latest converted program, or the specified entry.
- SB file,unit - take the latest converted program and save binary into the specified entry.

Any meta command that accesses a tape will take a long time.  A real LINC machine would provide feedback from spinning tape drives, but the emulator doesn't have those.  But it does have the speaker, which can play data from the S address register if you type `SET MUS ENABLED S10`.  LAP6 will buzz when accessing the tape, and trill when it passes over a tape block.  If you type `SET MUS SCOPE` a window pops up and displays the audio signal.

Program call and return conventions:
- A program LO-aded from LAP6 will be started from location 1.  It should probably jump from there to address 20, which is the normal starting address for most programs.
- A program must exit back to LAP6 with an RCG 7|300 instruction at location 15-16.
- If a program exits by a key stroke detected with KST, it's prudent to consume it with KEY before jumping to 15.

A simple "hello line" program would be:

```
    ⊟1
    JMP 20  [START HERE
    ⊟15
    RCG     [EXIT HERE
    7|300   [TO LAP6
    ⊟20
    CLR     [CLEAR ACCUMULATOR - Y COORDINATE
    STA 1   [CLEAR LOCATION 1 - X COORDINATE
#1A DIS i 1 [PLOT A POINT ON SCOPE 0 AND ADVANCE X
    KST     [CHECK WHETHER KEY STRUCK
    JMP 1A  [NO? LOOP
    KEY     [YES? CONSUME
    JMP 15  [EXIT
```

To assemble this, type META CV.  This will will first load the assembler from tape, so be patient.  When done, it will display errors if any (none if you typed it right), memory allocations, and a symbol table.  Press EOL to advance and get back to the manuscript.  To run it, type LO.  It should display a horizontal line across the middle of the CRT.  Type any key to exit.

To play music, a specially prepared tape should be mounted and started from drive 1.  A music data tape should be mounted on drive 0.  LAP6 will start normally.  The file has manuscripts with music notation.  To play an entry, F2 clear the current manuscript if necessary, AM load a manuscript, and type META FM.  The META F command runs code from block 317, receiving the next character after F.  On the music tape, it holds a program to handle music.  META FM is for converting the current manuscript and then playing the result.  META FP will play the latest converted music.  Type any key to exit back to LAP6.