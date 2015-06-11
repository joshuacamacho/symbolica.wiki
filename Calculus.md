# Differential Calculus
Differential calculus is handled by the Calculus.Differential package. To see an in depth explanation of the inner-workings of the Calculus.Differential package, go to the [Differential]   (https://github.com/joshuacamacho/symbolica/wiki/Differential) page.
The following rules are included for computing derivatives

    Constant Rule           dy/dx C           =  0
    Power Rule              dy/dx x^(n)       =  nx^(n-1)
    Addition Rule           dy/dx f(x) + g(x) =  f'(x) + g'(x)
    Difference Rule         dy/dx f(x) - g(x) =  f'(x) - g'(x)
    Product Rule            dy/dx f(x)g(x)    = f(x)g'(x) + f'(x)g(x)
    Quotient Rule           dy/dx f(x)/g(x)   = (f'(x)g(x) - f(x)g'(x))/[g(x)]^(2)
    Chain Rule              dy/dx f(g(x))     = f'(g(x))g'(x)

# Integral Calculus
Integral calculus is handled by the Calculus.Integral package. To see an in depth explanation of the inner-workings of the Calculus.Differential package, go to the [Integral]   (https://github.com/joshuacamacho/symbolica/wiki/Integral) page.
The following rules are included for solving integrals

    Constant Rule             ∫ a dx         =  a*x + C
    Power Rule                ∫ x^n dx       =  x^(n+1)/(n+1) + C
    Constant Multiplier Rule  ∫ cf(x) dx     =  c∫ f(x) dx
    Sum Rule                  ∫(f + g) dx    =  ∫f dx + ∫g dx
    Difference Rule           ∫(f - g) dx    =  ∫f dx - ∫g dx
    Basic U-Sub               ∫f(g(x))*g'(x) =  f'(g(x)) + C
