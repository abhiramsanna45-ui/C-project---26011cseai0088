# File Copy, Merge & Line-Numbered Viewer

## What the project does
A menu-driven C program that copies a text file, merges 2-10 text files into one,
and writes (and displays) a line-numbered copy.

It reads with `fgets` into fixed buffers, checks every `fopen`, reports read/write
errors, closes all streams, and removes partial output after a failure.

## How to compile and run
    gcc -std=c11 -Wall -Wextra -pedantic file_utility.c -o file_utility
    ./file_utility          (Windows: file_utility.exe)

## Sample input and output
`a.txt` contains Apple, Banana. `b.txt` contains Cherry, Mango.

    Choice: 2
    Number of files (2-10): 2
    Source file: a.txt
    Source file: b.txt
    Destination file: merged.txt
    Success: merged.txt created.

    Choice: 3
    Source file: merged.txt
    Destination file: numbered.txt
    Success: numbered.txt created.
    1: Apple
    2: Banana
    3: Cherry
    4: Mango

## Limitations
Intended for text files. An existing destination file is overwritten. On Windows,
do not give the same file as source and destination using two different paths.
