#![](http://i.imgur.com/Npb3YdC.png) Differential Calculus

### Capabilities
Symbolica is capable of taking the derivative of just about any differentiable function. Even complex expressions involving the chain rule, product rule, and quotient rule are evaluated correctly.

### Implementation Details
In order to handle parsing a string representing a mathematical function, the differential package contains a Parse_Tree object. The Parse_Tree class inherits from the Binary_Tree class which implements the standard Binary Tree interface. Each node holds a Token object which keeps track of the left operand, right operand, and the binary operator which separates them.

```java
public class Parse_Tree extends Binary_Tree<Token>{

    public HashSet<String> elementaries;
    public Derivative f_prime;
    
    public Parse_Tree(String f){
        super(new Token());
        f_prime = new Derivative();
        elementaries = fill_elementaries();
        f_prime.f_prime = fill_tree(f);
        
    }
```
### Examples

**Chain Rule**

Input:

    define f(x) = sin(ln(x))
    differentiate f(x)

Output:
    
    cos(ln(x))1/(x)

**Chain and Product Rule**

Input:

    define g(x) = sin(cos(x))x^(7)
    differentiate g(x)

Output:
   
    x^(7)cos(cos(x))(-sin(x)) + sin(cos(x))7x^(6)

**Quotient Rule**

Input:

    sin(x)/ln(x)

Output:

    (ln(x)cos(x) - sin(x)(1/x))/(ln(x))^2
