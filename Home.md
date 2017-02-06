
# Project Name >> Project Achilles

# Target

This project aim to construct a parser to join in just one file the 'foo.c' and 'foo.h' files.
This parser must to implements the minimum changes in way to write a C programming.

# How to work

Write in just one file the C code.

After you wrote your file, you must use the parser, that it will generate two files, one 'foo.c' and 'foo.h'.

If you write a 'my_file.jr', after you parser it with AchillesParser, you will receive two files: 'my_file.h' and 'my_file.c'

# New Syntax:

It is added two new private words in this parser **func** and **text**.

But to this words work as private words, these must be the first words in declarations of a function.

These will not work as private words, if you use these as variable name, function name, struct name, and so on.

Inner of the function you can use these words in the begging of the statement.


## func
This word in the begging of the function declaration, tell to the parser that it is a function that must be a declaration in the header file.

## text
This word in the begging of the function declaration, tell to the parser that it is a function that must **NOT** be a declaration in the header file.

# How to use the parser

java 
