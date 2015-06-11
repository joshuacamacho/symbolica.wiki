Symbolica is controlled through its command line interface terminal. Several commands exist to access the functionality of the corresponding mathematical operations.

# Commands

## Terminal Related
### define:
Description: Creates a the given mathematical function and assigns it to the given name.

Syntax: define "function name" = "mathematical function" 
        
            ex. define f(x) = sin(x) 

                define g = cos(x)

                define whatever = tan(x)

### print:
Description: Prints out all of the functions the user has defined up to this point.

Syntax: print

           ex. print

               output: {f(x)=sin(x),g=cos(x),whatever=tan(x)}


### clear:

Description: Clears the terminal screen and restores it to the screen printed when the program first ran

Syntax: clear

           ex. clear

               output: ------------------------Symbolica Terminal------------------------

### exit:

Description: Closes the terminal and exits

Syntax: exit

          ex. exit

              _program exits here_

## Mathematical

### differentiate:

Description: Takes the derivative of a function that the user has defined given the name they assigned to it.

Syntax: differentiate "function name"

          ex. differentiate f(x)
              output: cos(x)

              differentiate g
              output: -sin(x)

              differentiate whatever
              output: sec^2(x)


### integrate:

Description: Takes the integral of a function that the user has defined given the name they assigned to it.

Syntax: integrate "function name"

            ex. integrate f(x)
                output: -cos(x)

                integrate g
                output: sin(x)

                integrate whatever
                output: ln(sec(x))
  

# Navigation
The Symbolica Terminal can be navigated in a similar fashion as the Linux Bash shell or Windows Power Shell

### Up Arrow Key
Scrolls up through the command history and displays the previous command

### Down Arrow key          
Scrolls down through the command history and displays the next command