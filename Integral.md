#![](http://i.imgur.com/p54k9rx.png) ∫ Integral Calculus


### Capabilities
Symbolica is capable of handling some basic types of integration. Currently, Symbolica supports the integration of any elementary function as well as some basic U-Substitution problems.

### Implementation Details
Integration is implemented recursively, using a tree to break the equation input by different cases. A new integral instance is created and passing the equation into the **eval()** function creates the tree and solves the integral. Then **get_antiderivative()** is called to return the evaluated integral. 

```java
    Integral foo = new Integral();
    foo.eval( "cos(x)" );
    System.out.println( foo.get_antiderivative() );
```
Output

        sin(x)

A token class is used in the tree. It looks like this
```java
    // Token Class to be used in integral tree 
    public class Node {
        String data; // The current function being evaluated
        String termConnect; // Operator connecting the children
        Node leftchild;
        Node rightchild;
    }
```
The eval function starts the recursive method, aptly named **recurse()**. Psuedocode for the recursive method

      
        public String recurse(Node n, String input){

            set current node data equal to input
            
            if( The input is multiple terms separated by a + or - ){
                  //Recursive case
                  Split the input and store in children by calling
                  recurse on the input split by + or -
                  return the children connected by a + or -
            }
            if( The input is being multiplied by a constant ){

                //Recursive case that has two seperate cases itself 
                if( The input is multiple terms separed by a + or - ){
                    //Recursive case
                    Split the input and store in children by calling
                    recurse on the input split by + or -
                    return the children connected by a + or -

                }else{
                    //Base case
                    Make new CommonIntegralMap instance
                    return the evaluted integral for the base part of input
                }
            }//end if

                if( The input is not multiple terms ){
                    //Base case
                    Make new CommonIntegralMap instance
                    return the evaluted integral for the base part of input 
                }
        }


This diagram gives a picture of how a function like (2/3)*(cos(x)+1)+sin(x)+x^(2) would get broken up into the tree

![](http://i.imgur.com/k7gYDr2.png)

The function is broken apart until the base function is found. Then the CommonIntegralMap class is called and the tree returns up, connecting the children with the appropriate operator.
```java
        CommonIntegralMap m= new CommonIntegralMap();
        return m.getIntegral(input);
```
### Examples
**Base function**

    define f(x) = cos(x)
    integrate f(x)
Output

    sin(x)

**Constant multiplier rule and addition/subtraction rule**

    define f(x) = (2/3)*cos(x)-(1/2)*x^(4/7)+49*(cos(x)-sin(x))+1
    integrate f(x)
Output
    
    (2/3)*sin(x)-(1/2)*(7/11)*x^(11/7)+49*(sin(x)--cos(x))+1*x

**Basic U-sub**

    define f(x) = e^(sin(x))*cos(x)
    integrate f(x)
Output

    e^(sin(x))