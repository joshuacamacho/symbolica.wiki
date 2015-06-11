
# Differential Calculus
![](http://i.imgur.com/8X8iBpO.png?1)

### Capabilities
Symbolica is capable of taking the derivative of just about any differentiable function. Even complex expressions involving the chain rule, product rule, or quotient rule are evaluated correctly.

### Implementation Details
In order to handle parsing the string that represents a mathematical function, the differential package contains a Parse_Tree 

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