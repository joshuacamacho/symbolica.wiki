#![](http://i.imgur.com/0iWz0wO.png) Integral Calculus


### Capabilities
Symbolica is capable of handling some basic types of integration. Currently, Symbolica supports the integration of any elementary function as well as some basic U-Substitution problems.

### Implementation Details
Integration is implemented recursively, using a tree to break the equation input by different cases. 

Syntax: 
      Integral foo = new Integral();
      System.out.println( foo.eval("cos(x)") );

Output
Syntax: sin(x)

### Examples