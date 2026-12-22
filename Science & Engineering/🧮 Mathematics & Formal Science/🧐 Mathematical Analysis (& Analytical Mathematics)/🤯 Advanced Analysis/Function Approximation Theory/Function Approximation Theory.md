# Function Approximation Theory

[TOC]



## Res
### Related Topics
↗ [Models of Computation & Abstract Machines & Beyond](../../../🤼‍♀️%20Mathematical%20Logic%20%28Foundations%20of%20Mathematics%29/😶‍🌫️%20Theory%20of%20Computation/📍%20Models%20of%20Computation%20&%20Abstract%20Machines%20&%20Beyond/Models%20of%20Computation%20&%20Abstract%20Machines%20&%20Beyond.md)

↗ [Stochastic Approximation Methods](../../../🧑‍🦯‍➡️%20Operations%20Research%20%28OR%29%20&%20Optimization%20&%20Rational%20Decision-Making/Mathematical%20Optimization%20%28Programming%29/🦋%20Optimization%20Algorithms%20&%20Computation/🐟%20Numerical%20Optimization/Stochastic%20Approximation%20Methods/Stochastic%20Approximation%20Methods.md)


### Other Resources



## Intro
> 🔗 https://en.wikipedia.org/wiki/Approximation_theory

In [mathematics](https://en.wikipedia.org/wiki/Mathematics "Mathematics"), **approximation theory** is concerned with how [functions](https://en.wikipedia.org/wiki/Function_\(mathematics\) "Function (mathematics)") can best be [approximated](https://en.wikipedia.org/wiki/Approximation "Approximation") with simpler functions, and with [quantitatively](https://en.wikipedia.org/wiki/Quantitative_property "Quantitative property") [characterizing](https://en.wikipedia.org/wiki/Characterization_\(mathematics\) "Characterization (mathematics)") the [errors](https://en.wikipedia.org/wiki/Approximation_error "Approximation error") introduced thereby. What is meant by _best_ and _simpler_ will depend on the application.

A closely related topic is the approximation of functions by [generalized Fourier series](https://en.wikipedia.org/wiki/Generalized_Fourier_series "Generalized Fourier series"), that is, approximations based upon summation of a series of terms based upon [orthogonal polynomials](https://en.wikipedia.org/wiki/Orthogonal_polynomials "Orthogonal polynomials").

One problem of particular interest is that of approximating a function in a [computer](https://en.wikipedia.org/wiki/Computer "Computer") mathematical library, using operations that can be performed on the computer or calculator (e.g. addition and multiplication), such that the result is as close to the actual function as possible. This is typically done with [polynomial](https://en.wikipedia.org/wiki/Polynomial "Polynomial") or [rational](https://en.wikipedia.org/wiki/Rational_function "Rational function") (ratio of polynomials) approximations.

The objective is to make the approximation as close as possible to the actual function, typically with an accuracy close to that of the underlying computer's [floating point](https://en.wikipedia.org/wiki/Floating_point "Floating point") arithmetic. This is accomplished by using a polynomial of high [degree](https://en.wikipedia.org/wiki/Degree_of_a_polynomial "Degree of a polynomial"), and/or narrowing the domain over which the polynomial has to approximate the function. Narrowing the domain can often be done through the use of various addition or scaling formulas for the function being approximated. Modern mathematical libraries often reduce the domain into many tiny segments and use a low-degree polynomial for each segment.


### Universal Approximation Theorem
> [!links]
> ↗ [Statistical (Data-Driven) Learning & Machine Learning (ML)](../../../../Natural%20Science%20&%20Engineering%20and%20Technology/Applied%20Science/🖥️%20Information%20Science%20&%20Computer%20Science%20and%20Engineering/🧠%20Computing%20Methodologies/👽%20Artificial%20Intelligence/🗝️%20AI%20Basics%20&%20Major%20Techniques/Statistical%20%28Data-Driven%29%20Learning%20&%20Machine%20Learning%20%28ML%29/Statistical%20%28Data-Driven%29%20Learning%20&%20Machine%20Learning%20%28ML%29.md)
> ↗ [Connectionist AI & Artificial Neural Networks (ANN) & Deep Learning](../../../../Natural%20Science%20&%20Engineering%20and%20Technology/Applied%20Science/🖥️%20Information%20Science%20&%20Computer%20Science%20and%20Engineering/🧠%20Computing%20Methodologies/👽%20Artificial%20Intelligence/🗝️%20AI%20Basics%20&%20Major%20Techniques/🌌%20Knowledge%20Representation%20%28Syntax%20Level%29%20and%20Reasoning%20%28KRR%29/🌊%20Connectionist%20AI%20&%20Artificial%20Neural%20Networks%20%28ANN%29%20&%20Deep%20Learning/Connectionist%20AI%20&%20Artificial%20Neural%20Networks%20%28ANN%29%20&%20Deep%20Learning.md)
> ↗ [Neural Network Models](../../../../Natural%20Science%20&%20Engineering%20and%20Technology/Applied%20Science/🖥️%20Information%20Science%20&%20Computer%20Science%20and%20Engineering/🧠%20Computing%20Methodologies/👽%20Artificial%20Intelligence/🗝️%20AI%20Basics%20&%20Major%20Techniques/🌌%20Knowledge%20Representation%20%28Syntax%20Level%29%20and%20Reasoning%20%28KRR%29/🌊%20Connectionist%20AI%20&%20Artificial%20Neural%20Networks%20%28ANN%29%20&%20Deep%20Learning/2️⃣%20Neural%20Network%20Models%20🗿/Neural%20Network%20Models.md)
> ↗ [Activation Functions (Transfer Functions)](../../../../Natural%20Science%20&%20Engineering%20and%20Technology/Applied%20Science/🖥️%20Information%20Science%20&%20Computer%20Science%20and%20Engineering/🧠%20Computing%20Methodologies/👽%20Artificial%20Intelligence/🗝️%20AI%20Basics%20&%20Major%20Techniques/🌌%20Knowledge%20Representation%20%28Syntax%20Level%29%20and%20Reasoning%20%28KRR%29/🌊%20Connectionist%20AI%20&%20Artificial%20Neural%20Networks%20%28ANN%29%20&%20Deep%20Learning/3️⃣%20Model%20Training%20%28Classical%20ML%20&%20NN%29/Model%20Tuning%20&%20Hyperparameter%20Optimization%20%28HPO%29/Activation%20Functions%20%28Transfer%20Functions%29.md)

> 🔗 https://en.wikipedia.org/wiki/Universal_approximation_theorem

In the field of [machine learning](https://en.wikipedia.org/wiki/Machine_learning "Machine learning"), the **universal approximation theorems** (**UATs**) state that [neural networks](https://en.wikipedia.org/wiki/Artificial_neural_network "Artificial neural network") with a certain structure can, in principle, approximate any [continuous function](https://en.wikipedia.org/wiki/Continuous_function "Continuous function") to any desired degree of accuracy. These theorems provide a mathematical justification for using neural networks, assuring researchers that a sufficiently large or deep network can model the complex, non-linear relationships often found in real-world data.

The best-known version of the theorem applies to [feedforward networks](https://en.wikipedia.org/wiki/Feedforward_neural_network "Feedforward neural network") with a single hidden layer. It states that if the layer's [activation function](https://en.wikipedia.org/wiki/Activation_function "Activation function") is non-[polynomial](https://en.wikipedia.org/wiki/Polynomial "Polynomial") (which is true for common choices like the [sigmoid function](https://en.wikipedia.org/wiki/Sigmoid_function "Sigmoid function") or [ReLU](https://en.wikipedia.org/wiki/Rectifier_\(neural_networks\) "Rectifier (neural networks)")), then the network can act as a "universal approximator." Universality is achieved by increasing the number of neurons in the hidden layer, making the network "wider." Other versions of the theorem show that universality can also be achieved by keeping the network's width fixed but increasing its number of layers, making it "deeper."

These are [existence theorems](https://en.wikipedia.org/wiki/Existence_theorem "Existence theorem"). They guarantee that a network with the right structure _exists_, but they do not provide a method for finding the network's parameters ([training](https://en.wikipedia.org/wiki/Mathematical_optimization "Mathematical optimization") it), nor do they specify exactly how large the network must be for a given function. Finding a suitable network remains a practical challenge that is typically addressed with optimization algorithms like [backpropagation](https://en.wikipedia.org/wiki/Backpropagation "Backpropagation").



## Ref
