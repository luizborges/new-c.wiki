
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

To run the parser, just type on the terminal the following commands:

> java -jar "AchillesParser.jar" main.jr

In this example, the file 'main.jr' will be parsing and generates two files: 'main.c' and 'main.h'

# Examples

See various examples in the folder 'examples'

## main.jr

    // some header.h
    # include "foo.h"
    #define define1
    #define define2
    #define define3z

    # include <stdio.h>
    #include <stdlib.h>

    extern int i;

    typedef struct {
	int door;
    } car;

    /**
     * this function will be declared in header file,
     * because of the initial private word func
     */
    func int func(int text) { 
        printf("this is a example!\n");
    }
    
    /**
     * this function will not be declared in header file,
     * because of the initial private word text
     */
    text int main (int argc, char **argv)
    {
    	printf("hellow world!!\n");
    	return 0;
    }
    
    #undef CLASS
    #undef SUPER_CLASS
    #undef SUPER

You must open terminal and type de following command to execute the programming:

    java -jar "AchillesParser.jar" main.jr

In terminal you will see the following results, demonstrated the execution of the programming:

    Initing Parser Programming...
    
    Initing Parser... File: "main.jr"
    Finished Parser - Time:: Milliseconds: 38
    
    End of the Programming.
    Finished Parser - Time:: Milliseconds: 43

The AchillesParser will generates two files.

**main.c**

	# include "main.h"
	
	
	 int func ( int text ) {
	printf ( "this is a example!\n" ) ;
	}

	 int main ( int argc , char **argv )
	{
	printf ( "hellow world!!\n" ) ;
	return 0 ;
	}


**main.h**

	# include "foo.h"
	# define define1
	# define define2
	# define define3z
	# include < stdio.h >
	# include < stdlib.h >
	extern int i ;
	typedef struct {
	int door ;
	} car ;
          	
	 int func ( int text ) ;
	# undef CLASS
	# undef SUPER_CLASS
	# undef SUPER

**Observations**

* See that the parser will generates the files in the same directory that the father file.
* You can pass many files you want to AchillesParser, the order execution will the the order passed to programming.