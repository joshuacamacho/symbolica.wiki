#![](http://i.imgur.com/0iWz0wO.png) Integral Calculus


### Capabilities
Symbolica is capable of handling some basic types of integration. Currently, Symbolica supports the integration of any elementary function as well as some basic U-Substitution problems.

### Implementation Details
Integration is implemented recursively, using a tree to break the equation input by different cases. A new integral instance is created and passing the equation into the **eval()** function creates the tree and solves the integral. Then **get_antiderivative()** is called to return the evaluated integral. 

```java
        Integral foo = new Integral();
        foo.eval("cos(x)");
        System.out.println(foo.get_antiderivative());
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
The eval function starts the recursive method, aptly named **recurse()**

```java       
        public String recurse(Node n, String input){
		n.data = input ; // set current node to input
		if( multipleTerms(input) ){
                    // check if input has multiple terms separated by + or -
                    // example: cos(x)+sin(x) would be two terms
                    // eample: 45*cos(x) is one term
                    // if it is multiple terms set children calling recurse()
                    // Store the + or - in termConnect
                    // return the children connected by termConnect
			String top=getTopTerm(s);
			String bottom=getBottomTerm(s);
                        n.termConnect=getTermConnect(s);
			n.leftchild=new Node();
			n.rightchild=new Node();
			n.leftchild.data=recurse(n.leftchild,top);
			n.rightchild.data=recurse(n.rightchild,bottom);
			return n.leftchild.data + n.termConnect + n.rightchild.data;
		}
		if(constantMultiplier(s)){
			if(multipleTerms(getBase(s))){
				String mult=getMult(s);
				s=getBase(s);
				String top=getTopTerm(s);
				String bottom=getBottomTerm(s);
                                n.termConnect=getTermConnect(s);
				n.leftchild=new Node();
				n.rightchild=new Node();
				n.leftchild.data=recurse(n.leftchild,top);
				n.rightchild.data=recurse(n.rightchild,bottom);
				return mult+ "*(" + n.leftchild.data + n.termConnect + n.rightchild.data+")";
			}else{
				String mult=getMult(s);
				s=getBase(s);
				CommonIntegralMap m= new CommonIntegralMap();
				return mult+"*"+m.getIntegral(s);
			}
		}
		if(!multipleTerms(s)){
			CommonIntegralMap m= new CommonIntegralMap();
			return m.getIntegral(s);
		}
		return "Unable to evaluate";
	}
```

This diagram gives a picture of how a function like (2/3)*(cos(x)+1)+sin(x)+x^(2) would get broken up into the tree

![](http://i.imgur.com/Tsuntec.jpg)

The function is broken apart until the base function is found. Then the CommonIntegralMap class is called and the tree returns up, connecting the children with the appropriate operator.
```java
        CommonIntegralMap m= new CommonIntegralMap();
        return m.getIntegral(input);
```
### Examples