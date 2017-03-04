# Mince
Mince is an interpreted programming language made in a month because I had nothing else to do.
It is fully functional and supports:
* Classes
* Primitive types (number, bool, string, etc...)
* Advanced types (Socket, File, etc...)
* Functions
* If, else if and else statements
* While loops, until loops, for loops and for each loops

It contains classes like File, Socket, Date, Time, etc... that let you manipulate files, send messages, tell the date and things of that nature. Mince, at the moment, is used only for console applications, but in theory could work for WinForms, game development, etc... Mince is only the language, libraries can be made for it to support those things, and making libraries is very easy.

## Getting Started
Mince is super simple, especially if you've programmed before. The classic "Hello World" example is as easy as two lines:

    console.print("Hello world!"); // prints hello world
    console.readKey(); // waits for keypress before ending program

## Variables
Creating variables is also rather simple.

    global myVar = "foo bar"; // this variable can now be accessed anywhere
    myOtherVar = 1 + 1; // variables without 'global' can only be accessed within their scope

    myVar = 25; // variables can be re-assigned like this
    free myVar; // now myVar no longer exists

## If statements
If statements are mostly the same as in other languages. Brackets between 'if' and '{' are optional.

    input = console.readLine();
    if input == "foo" {
        // do something here
    } else if input == "bar" {
        // do something else here
    } else {
        // do something even else here
    }

## Loops
Loops in Mince don't differ much from other languages either.
### While loops
While loops are the fastest kind of loops, and are recommended.

    i = 0;
    while i < 10 {
        // do something
        i++;
    }

### Until loops
Until loops are simply inverted while loops

    i = 0;
    until i == 10 {
        // do something here
        i++;
    }

### Foreach loops
Foreach loops are the 2nd fastest kind of loop, and are done like this

    array = [ "a", "b", "c", "d" ]
    foreach item in array {
        // do something with item here
    }

### For loops
The slowest kind of loop, avoid these if possible

    for i = 0 : i < 10 : i++; {
        // do something here
    }