# Tic-Tac-Toe in Assembly

A two-player Tic-Tac-Toe game written in 8086 Assembly. It runs in the terminal through DOSBox.

![Start screen](1.png)

## Features

- Two players take turns, with X going first
- Numbered board: enter a cell number to place your mark
- Win and draw detection
- Rules screen at the start

## How to play

1. Player 1 is **X** and Player 2 is **O**.
2. On your turn, type the number of an empty cell.
3. The first player with three marks in a row, column or diagonal wins.

## Run it

You need [DOSBox](https://www.dosbox.com/) and TASM (Turbo Assembler).

1. Clone the repository:
   ```bash
   git clone https://github.com/jawadurrehman48/Tic-Tac-Toe-.git
   ```
2. Copy `mycode.asm` into the folder that contains `TASM.EXE` and `TLINK.EXE`, and mount that folder in DOSBox.
3. Assemble, link and run:
   ```
   tasm mycode.asm
   tlink mycode.obj
   mycode.exe
   ```

## Screenshots

**Game rules**

![Game rules](2.png)

**Winning the game**

![Player 1 wins](3.png)

## Authors

- Romina Nadeem
- [Jawad Ur Rehman](https://github.com/jawadurrehman48)
