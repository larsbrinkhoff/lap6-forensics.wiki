So you want to play with a LINC computer?  Good for you!  It combines the charm of a lights-and-switches minicomputer with the immediate accessibility of a home computer.  It comes standard with many useful and fun peripherals, and has a wide bank of I/O capabilities like a microcontroller.

Prerequisites:
- What is the LINC? https://gunkies.org/wiki/LINC
- What is LAP6?  It's the _LINC Assembly Program version 6_, which is a set of software tools all rolled into one: operating system, text editor, assembler, file system, tape utilities, and document printing.  It was written by Mary Allen Wilkes.
- Emulator based on SIMH: https://github.com/open-simh/simh  
  Or https://github.com/larsbrinkhoff/open-simh for new development.  
  As of now, there is a pull request with many improvements: https://github.com/open-simh/simh/pull/583  
  And a branch with experimental updates: https://github.com/larsbrinkhoff/open-simh/tree/lars/linc-addon
- Documentation: http://bitsavers.org/pdf/washingtonUniversity/linc
- Tape images: https://github.com/larsbrinkhoff/lap6-forensics/tree/master/tapes

Wilkes writing LAP on a LINC at her parent's home.
<img width="670" height="705" alt="image" src="https://github.com/user-attachments/assets/4770c293-738a-4ab6-8e39-c5400653a9e5" />

## Computer components

The LINC has a CRT display, a keyboard, a speaker, two tape drives, and an operator panel with lights, switches, and buttons.  The memory was originally 1K 12-bit words; hence a _quarter_ is 256 words which is also the size of a tape block.  Later the memory was expanded to 2K, but a quarter is still the same size and program code can only execute in the lower 1K.

<img width="1164" height="579" alt="image" src="https://github.com/user-attachments/assets/f1eed877-5a42-4248-85dc-fb16f9ab7750" />

## Glossary

The LINC and LAP6 are surrounded by terminology that is unfamiliar to people today.  You are encouraged to gloss over this glossary now, and refer back to it later.  This tutorial will use a mix of these words and corresponding modern terms.

*⊟* - assembler syntax for setting the address of the following instruction.  
*\#* - assembler syntax for defining a *tag*.  
*α* - an address between 0 and 17.  
*β* - an address between 1 and 17.  
*Binary* - *order* code stored on tape.  
*Block* - 256 *words* on tape.  
*CASE* - a shift key used to access the upper case of a key.  
*Chime* - the sound the *gong* makes.  
*Convert* - assembling the *current manuscript* into a *binary* stored in tape *blocks* 340-347.  
*Current line* - the line being edited in the *current manuscript*; marked with an underscore at the right margin.  
*Current manuscript* - the *manuscript* currently being edited.  
*Entry* - a named entity on a tape; may have a *manuscript* and a *binary*.  
*EOL* - end of line; a key used to enter text and commands, and a *keyboard code* use to break lines in text.  
*Equality* - a *number letter combination* naming a numeric quantity in the program; assigned with =.  
*File* - a tape with an *index*.  
*Gong* - sound device activated when the program halts.  
*Grid* - bitmap for a character displayed on the *scope*.  
*h* - bit 11 of an address.  
*Half word* - six bits inside a word; either bits 0-5 or 6-11; typically used to store *keyboard codes*.  
*i* - assembler syntax for *indexing* and other things.  
*Index* - a tape directory of *entries*; normally two *blocks* 426-427.  
*Indexing* - incrementing the *X* part of a *word*.  
*Jasper* - the name of a cat used in the first LINC medical experiment.  
*Keyboard code* - a six-bit number representing keys typed as well as characters in a text.  
*LAP* - *LINC* assembly program; normally stored in *blocks* 300-337.  
*LINC* - laboratory instrument computer.  
*Link* - a one bit register holding the carry out of the accumulator.  
*Locate* - to make another *manuscript* line the *current line*.  
*Location symbol* - *⊟*.  
*Octal* - the prevalent number base on the LINC.  
*Order* - instruction.  
*Origin character* - *⊟*.  
*p* - assembler syntax for the address of the current instruction.  
*Manuscript* - text file, source code.  
*Manuscript display* - a window into the *current manuscript* visible on the *scope*.  
*Meta* - a *LAP* command entered at the bottom of the *scope*.  
*Number Letter Combination* - a symbolic name in a program, also called symbol; may be a *tag* or an *equality*.  
*Quarter* - 256 *words* of memory.  
*Register* - memory location; a *word*.  
*Scope* - display.  
*Speaker* - sound device receiving a signal from either Z bit 11 or S bit 1.  
*Tag* - a *number letter combination* naming a location in the program; marked with \#.  
*Tape* - a LINCtape with 512 *blocks* of 256 words each.  
*Word* - 12 consecutive bits of memory; the smallest addressable memory unit.  
*Working area* - tape region holding the entire *current manuscript*; normally *blocks* 350-425.  
*X* - bits 0-9 of a *word*; may hold an address into the first 1K of memory; may be subject to *indexing*.  
*Y* - a full 11-bit address; may be inside S or bits 0-10 of a *word*.  

## Operating the emulator

When you start the emulator you will get the prompt `sim>`.  At this point, you can type SIMH commands to control the computer.  You may want to read the [SIMH Users' Guide](https://tangentsoft.com/pidp8i/uv/doc/simh/main.pdf) to familiar yourself with the operations.  SIMH commands are case insensitive, and will often appear here in upper case.  When the emulator is running you will no longer see the prompt, but you can type <kbd>Control</kbd>+<kbd>E</kbd> to stop the computer and get back to the prompt.  Any typing done here uses the normal keyboard layout.

When the emulator starts, it will open a new window for the LINC display.  Typing in this window sends keystrokes from the emulated keyboard, and uses a different layout based on the LINC keyboard.  There are also a few keys for operator controls.  This is documented below.

There is a third type of input which is not (yet) available on the emulator.  That is pushing buttons and switches and turning knobs on the real control panel of the LINC.  Sometimes in this tutorial these operations are referred to since they are linked to the inner workings of the computer.  If the text says "push <kbd>DO</kbd>" that refers to the panel, and if it says "type `DO`" that refers to the SIMH command.

## Starting LAP6

To start LAP6, mount a tape on drive 0 with LAP6 conventionally starting from block 300.  You do this by typing to SIMH `ATTACH TAPE0 ...`, and then `BOOT TAPE0`.  This is a shortcut for toggling RCG (0701) into the left switches, 7300 into the right switches, pushing the panel button <kbd>DO</kbd>, and then pushing <kbd>START 20</kbd>.  On the emulator this can be done with the SIMH commands `DEPOSIT LSW 0701`, `DEPOSIT RSW 7300`, `DO`, and then `GO 20`.

Once LAP6 has started, a line editor is entered.  Most keys add text to the current line.  <kbd>Del</kbd> (also mapped from <kbd>Backspace</kbd>) deletes the entire line.  The _ underscore cursor indicates the current line.  There are no lines visible under the current line, even though they are there in memory.  You should be able to write something like this.
<img width="510" height="261" alt="image" src="https://github.com/user-attachments/assets/368bd942-245d-44d6-8b55-ee8745e7e3ae" />

To restart LAP6 and erase all text, press <kbd>F2</kbd> which is a shortcut for pushing the button <kbd>START 20</kbd>.  Note, you can only do this in the text editor ("manuscript display"), because in other circumstances something else will be loaded at address 20.

## The Soroban keyboard

<kbd>Enter</kbd> is called <kbd>EOL</kbd>, and is used to end lines and terminate command.
To type any "upper case" character, first type <kbd>CASE</kbd> which is mapped to <kbd>Shift</kbd>.

This is the original LINC keyboard.  
<img width="795" height="379" alt="image" src="https://github.com/user-attachments/assets/44551555-083a-4f50-8802-b7be38d28b77" />

The emulators maps the LINC keys onto corresponding keys on a standard PC keyboard like this.  Note that symbols that are unshifted on a PC keyboard may need <kbd>CASE</kbd> to type on the emulator.  
<img width="1003" height="367" alt="image" src="https://github.com/user-attachments/assets/c041b1a0-614a-4261-95ab-8455f73509d7" />

## Tapes and files

LAP6 can store documents on a tape, called _a file_.  Documents in the _file_ are called _entries_.  An entry can have a name up to eight characters.  An entry can have both a _manuscript_ (text) and a _binary_ (program code).  Two fixed blocks 426-427 on the tape holds the directory of all entries, called the _file index_.  This is the file index on a tape with the LAP6 manuscripts.  There are only M type entries, because there are no binaries on this tape.  
<img width="413" height="347" alt="image" src="https://github.com/user-attachments/assets/5dd37086-6981-4430-8dd9-2cc7fe0d8019" />

## Meta commands

To issue a LAP6 command, first type <kbd>CASE</kbd> <kbd>EOL</kbd>, which is META.  For convenience you can also type <kbd>Alt</kbd> on the emulator.  LAP6 will display a right arrow 🡒 at the bottom of the display to indicate it's ready to accept a command.

To move to a line, type META and then the line number, terminated by <kbd>EOL</kbd>.  To move up and down by pages, type <kbd>CASE</kbd> <kbd>Q</kbd> and <kbd>CASE</kbd> <kbd>0</kbd>, or <kbd>PageUp</kbd> and <kbd>PageDown</kbd> for convenience.  To move by lines, type <kbd>CASE</kbd> <kbd>W</kbd> and <kbd>CASE</kbd> <kbd>1</kbd>, or <kbd>Up</kbd> and <kbd>Down</kbd>.

Important META commands:
- DX (unit) - display file index.
- AM file,unit - add (append) manuscript to the editor.
- SM file,unit - save manuscript to a file (tape).
- CV - _convert_ (assemble) the manuscript currently in editor.
- LO (file,unit) - load and run the latest converted program, or the specified entry.
- SB file,unit - take the latest converted program and save binary into the specified entry.

Any META command that accesses a tape will take a long time.  A real LINC machine would provide feedback from spinning tape drives, but the emulator doesn't have those.  But it does have the speaker, which can play data from the S address register if you type to SIMH `SET MUS ENABLED S10`.  LAP6 will buzz when accessing the tape, and trill when it passes over tape blocks.  If you type `SET MUS SCOPE` a window pops up and displays the audio signal.

## Sound on the speaker

To play music, type to SIMH `SET MUS ENABLED Z0` to have the emulator play sound from the Z register.  A specially prepared tape (music.linc) should be mounted and started from drive 1.  A music data tape (music0.linc) should be mounted on drive 0.  LAP6 will start normally.  The file has manuscripts with music notation.  To play an entry, <kbd>F2</kbd> clear the current manuscript if necessary, `META AM` load a manuscript, and type `META FM`.  The `META F` command runs code from block 317, receiving the next character after F.  On the music tape, it holds a program to handle music.  `META FM` is for converting the current manuscript and then playing the result.  `META FP` will play the latest converted music.  Type any key to exit back to LAP6.

## Program call and return conventions

- A program LO-aded from LAP6 will be started from location 1.  It should probably jump from there to address 20, which is the normal starting address for most programs.
- A program must exit back to LAP6 with an RCG 7|300 instruction at location 15-16.
- Other than that, locations 1-17 normally don't have any code since they are frequently used as indirect address registers.  Location 0 is used to return from subroutines.
- If a program exits by a key stroke detected with KST, it's prudent to consume it with KBD before jumping to 15.

## A simple program example

Here is a simple "hello line" program.  Make sure to make the "i" in there is lower case, not upper case!  See the emulator keyboard above to find odd symbols like ⊟ or the lower case i.

```
    ⊟1
    JMP 20  [START HERE
    0       [CLEAR LOCATION 2 - X COORDINATE
    ⊟15
    RCG     [EXIT HERE
    7|300   [TO LAP6
    ⊟20
    CLR     [CLEAR ACCUMULATOR - Y COORDINATE
#1A DIS i 2 [PLOT A POINT ON SCOPE 0 AND ADVANCE X
    KST     [CHECK WHETHER KEY STRUCK
    JMP 1A  [NO? LOOP
    KBD     [YES? CONSUME
    JMP 15  [EXIT
```

You may want to save your masterpiece with `META SM HELLO,0`.  To assemble this, type `META CV`.  This will first load the assembler from tape, so be patient.  When done, it will display errors if any (none if you typed it right), memory allocations, and a symbol table.  Press <kbd>EOL</kbd> to advance and get back to the manuscript.  To run it, type `META LO`.  It should display a horizontal line across the middle of the CRT.  Type any key to exit.

It's easy to make a tiny mistake, leaving you with a blank screen and no indication what's going on.  The front panel lights would have been good to have in this situation.  Fortunately there is an equivalent in the SIMH command line.  You can type <kbd>Control</kbd>+<kbd>E</kbd> (the standard SIMH break key) to stop the simulation and examine the machine state.  Type `EXAMINE P` to check whether P is pointing to a reasonable instruction address.  Type `EXAMINE -M 0-25` to see if the instructions there match what you typed.

## Programming model

The LINC programming model looks something like this.
<img width="1000" height="600" alt="bild" src="https://github.com/user-attachments/assets/30f0db3b-a8af-47bd-abc2-3de2525cc2ad" />

Light green boxes mean "new" features added in the final 1965 design.  Light blue means internal registers.

A is the accumulator through which all arithmetic and logic operations are done.  L is the link bit, which is essentially the carry out of A.  Z is an auxiliary register which holds the low result of a multiplication, character data for display, and bits shifted left out of A.  OVF indicates addition overflow.  IEN is interrupt enable.

P is also called the Instruction Location (IL) and is the code address currently executing.  C is the control register which holds the current instruction.

S is the memory address register, and B is the memory buffer.  Any time the computer is accessing memory, the address and data go through these two registers.  S is 12 bits wide, but only 11 are used for addressing.  Bit 11 is called the *h* bit, and is used by various instructions to select an operation.

R holds the current state of six digital relay outputs.  One of the relays can be attached to a Teletype and used for printing.

There are three banks of switches: 12 left switches, 12 right switches, and 6 sense switches.  The left and right switches can be read into A.  The sense switches can be used in skip instructions.

Some instructions have a four-bit field which can be used to address the first sixteen locations in memory for various purposes.  The P register is only 10 bits wide, so only the low 1K can be used for code.  The address space is divided into eight quarters; for tape data transfers, a quarter is specified as the target or source.

## Instruction set

Arithmetic is done in one's complement.

Instruction formats are:

<table>
  <tr>
    <td>11</td><td>10</td><td>9</td><td>8</td><td>7</td><td>6</td>
    <td>5</td><td>4</td><td>3</td><td>2</td><td>1</td><td>0</td>
  </tr>
  <tr><td colspan="12">opcode</td></tr>
  <tr><td colspan="7">opcode</td><td>i</td><td colspan="4">n</td></tr>
  <tr><td colspan="7">opcode</td><td>i</td><td colspan="4">α</td></tr>
  <tr><td colspan="7">opcode</td><td>i</td><td colspan="4">β</td></tr>
  <tr><td colspan="6">opcode</td><td>u</td><td>i</td><td>u</td><td colspan="3">opcode</td></tr>
  <tr><td colspan="2">opcode</td><td colspan="10">X</td></tr>
<table>

Where *"i"* is a flag bit that is used in various different ways, *"n"* means a four-bit small immediate number, *"α"* is a four-bit address into the low locations at 0-17, *"β"* is a four-bit address except 0 is treated specially, *"u"* is a tape drive unit, and *"X"* is a 10-bit address.

### Miscellaneous, rotate, shift, ...

In the three shift instructions ROL, ROR, and SRC, i means to include the link.  In OPR and KBD, i means to wait until the operation is done; without i, proceed immediately to next instruction.  In SAM, i means to proceed immediately to next instruction; without i, wait until the operation is done.  In SET, i means to treat the next location as the immediate value; without i next location holds the address of the value.  In DIS and XSK, i means to increment location α.

| Instruction | Description                                            |
| ------- | ---------------------------------------------------------- |
| HLT     | Halt the computer and chime a gong.                        |
| CLR     | Clear accumulator, link, and Z.                            |
| ATR     | Copy accumulator to R.                                     |
| RTA     | Copy R to accumulator.                                     |
| NOP     | No operation.                                              |
| COM     | Complement accumulator.                                    |
| LSW     | Copy left switches to accumulator.                         |
| RSW     | Copy right switches to accumulator.                        |
| ROL i n | Rotate accumulator left *n* bits.                          |
| ROR i n | Rotate accumulator right left *n* bits.<br>Bits shifted out are also shifted into Z. |
| SCR i n | Arithmetic right shift left *n* bits.<br>Bits shifted out are also shifted into Z. |
| OPR i n | Perform digital I/O against port *n*.                      |
| KBD i   | Read keyboard key code into accumulator.                   |
| SET α   | Copy word addressed by next location to location *α*.      |
| SET i α | Copy next location to location *α*.                        |
| SAM i n | Sample A/D port *n*.                                       |
| DIS i α | Display a point at coordinates specified by location *α* and the accumulator.<br>*h* in location *α* selects the display channel. |
| XSK i α | Skip next instruction if location α is 1777, then increment α.|
| ADD X   | Add location *X* to accumulator.                           |
| STC X   | Store accumulator in location *X*, then clear accumulator. |
| JMP X   | Jump to location *X*.                                      |

### Skip instructions

Skipping means to skip the next instruction if some conditions are met.
Skip instructions can be combined to form the logical disjunction of the conditions.
In all skip instructions, i means to invert the skip condition.

| Instruction | Description                                            |
| ------- | ---------------------------------------------------------- |
| SXL i n | Skip if external input level is -3V.                       |
| KST i   | Skip if keyboard key has been struck.                      |
| SNS i n | Skip if sense switch n is up.                              |
| PIN i   | Skip if pause interrupt enabled.                           |
| AZE i   | Skip if accumulator is ±0.                                 |
| APO i   | Skip if accumulator is positive.                           |
| LZE i   | Skip if link is zero.                                      |
| IBZ i   | Skip if the tape head is in an interblock zone.            |
| OVF i   | Skip if the overflow flag is zet.                          |
| ZZZ i   | Skip Z bit 0 is zero.                                      |

### Tape instructions

Tape instructions transfer one or more blocks of 256 words in one go between a tape unit and a memory quarter.  The block number, number of blocks, and quarter is described by the word after the instruction.  The tape unit can be 0, 1, 4, or 5.  The standard tape instructions below use *u* to select between unit 0 or 1.  The MTT instruction is used for units 4 and 5.  The i bit means to keep the tape spinning when the instruction is done.

| Instruction | Description                                            |
| ------- | ---------------------------------------------------------- |
| RDC i u | Read tape block and check.                                 |
| RCG i u | Read tape group and check.                                 |
| RDE i u | Read tape block.                                           |
| MTB i u | Move towards tape block.                                   |
| WRC i u | Write tape block and check.                                |
| WCG i u | Write tape group and check.                                |
| WRI i u | Write tape block.                                          |
| CHK i u | Check tape block.                                          |

### Indexing instructions

The indexing group of instructions all locate the operand in the same way.  The address can access the full 11-bit range of the 2K memory.  Three addressing modes use indirect addressing.  One mode can pre-increment the address.

The MUL instruction uses h to select between multiplying as integers or as fractions.  The half word instructions use h to select the upper or lower half of a word.  The DSC instruction uses h to select the display channel.

This table describes the addressing modes.  Y is the address of the operand.  C(a) means the the contents of location a.
| i   | β   | Y      | Effect                                                                 |
| --- | --- | ------ | ---------------------------------------------------------------------- |
| 0   |  0  | C(p+1) | The next location has the address of the operand.                      |
| 1   |  0  | p+1    | The next location is the operand.                                      |
| 0   | ≠0  | C(β)   | Location β has the address of the operand.                             |
| 1   | ≠0  | C(β)+1 | First increment location β, then use it as the address of the operand. |

| Instruction | Description                                             |
| ------- | ----------------------------------------------------------- |
| LDA i β | Load accumulator from memory.                               |
| STA i β | Store accumulator in memory.                                |
| ADA i β | Add memory to accumulator.                                  |
| ADM i β | Add memory to accumulator and store back in both.           |
| LAM i β | Link add to memory.                                         |
| MUL i β | Multiply giving a 22-bit result in A and Z.                 |
| LDH i β | Load accumulator from half word in memory.                  |
| STH i β | Store accumulator in half word in memory.                   |
| SHD i β | Skip if half word is different from accumulator.            |
| SAE i β | Skip if accumulator is equal to memory.                     |
| SRO i β | Skip if memory bit 0 is 0, then rotate.                     |
| BCL i β | Bit clear, *and* accumulator with the complement of memory. |
| BSE i β | Bit set, *or* accumulator with memory.                      |
| BCO i β | Bit complement, *xor* accumulator with memory.              |
| DSC i β | Display character.                                          |

### Summary of load and store instructions

|                  | Load into accumulator  | Load into *α*
| ---              | ---                    | ---
| From *X*¹        | ADD *X*²
| From *Y*³        | LDA<br>*Y*             | SET *α*<br>*Y*
| From C(*β*)⁴     | LDA *β*
| From C(*β*+1)⁵   | LDA i *β*
| From immediate   | LDA i<br>immediate       | SET i *α*<br>immediate

|                | Store from accumulator
| ---            | ---
| Into *X*¹      | STC *X*
| Into *Y*³      | STA<br>*Y*
| Into C(*β*)⁴   | STA *β*
| Into C(*β*+1)⁵ | STA i *β*
| Into next word | STA i

¹ A 10-bit address.  
² If the accumulator is ±0 before.  
³ An 11-bit address.  
⁴ The location addressed by *β*.  
⁵ The location addressed by pre-incremented *β*.