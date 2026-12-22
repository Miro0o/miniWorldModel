# Equational Reasoning & Term Rewriting

[TOC]



## Res
### Related Topics
↗ [Universal Algebra (泛代数)](../../../../../../../../🧮%20Mathematics%20&%20Formal%20Science/🧊%20Algebra/🎃%20Algebraic%20Structure%20&%20Abstract%20Algebra%20&%20Modern%20Algebra/👽%20Universal%20Algebra%20%28泛代数%29/Universal%20Algebra%20%28泛代数%29.md)
↗ [Term Algebra & Free Σ-algebra](../../../../../../../../🧮%20Mathematics%20&%20Formal%20Science/🧊%20Algebra/🎃%20Algebraic%20Structure%20&%20Abstract%20Algebra%20&%20Modern%20Algebra/👽%20Universal%20Algebra%20%28泛代数%29/Σ-algebra%20%28Sigma-Algebra%29/Term%20Algebra%20&%20Free%20Σ-algebra.md)

↗ [Mechanized (Formal) Reasoning & Automated Reasoning (Inference)](../../../../../../../../🧮%20Mathematics%20&%20Formal%20Science/🤼‍♀️%20Mathematical%20Logic%20%28Foundations%20of%20Mathematics%29/Mechanized%20%28Formal%29%20Reasoning%20&%20Automated%20Reasoning%20%28Inference%29.md)
↗ [Formal System, Formal Semantics, and Formal Logic](../../../../../../../../🧮%20Mathematics%20&%20Formal%20Science/🤼‍♀️%20Mathematical%20Logic%20%28Foundations%20of%20Mathematics%29/📍%20Formal%20System,%20Formal%20Semantics,%20and%20Formal%20Logic/Formal%20System,%20Formal%20Semantics,%20and%20Formal%20Logic.md) 🤔
- ↗ [Equational Logic](../../../../../../../../🧮%20Mathematics%20&%20Formal%20Science/🤼‍♀️%20Mathematical%20Logic%20%28Foundations%20of%20Mathematics%29/📍%20Formal%20System,%20Formal%20Semantics,%20and%20Formal%20Logic/Classical%20Logic%20%28Standard%20Formal%20Logic%29/First-Order%20Logic%20%28FOL%29%20&%20Predicate%20Calculus%20-（一阶）谓词逻辑/Equational%20Logic.md)
- ↗ [Rewriting Logic](../../../../../../../../🧮%20Mathematics%20&%20Formal%20Science/🤼‍♀️%20Mathematical%20Logic%20%28Foundations%20of%20Mathematics%29/📍%20Formal%20System,%20Formal%20Semantics,%20and%20Formal%20Logic/Deviant%20Logics/Substructural%20Logic/Rewriting%20Logic/Rewriting%20Logic.md)
	- ↗ [Maude System](../../../../../../../../🧮%20Mathematics%20&%20Formal%20Science/🤼‍♀️%20Mathematical%20Logic%20%28Foundations%20of%20Mathematics%29/📍%20Formal%20System,%20Formal%20Semantics,%20and%20Formal%20Logic/Deviant%20Logics/Substructural%20Logic/Rewriting%20Logic/Maude%20System.md)

↗ [Formal Methods & Automated Reasoning](../../../../../CyberSecurity/🏰%20Cybersecurity%20Basics%20&%20Information%20Security%20%28InfoSec%29/🙇‍♂️%20Formal%20Methods%20&%20Automated%20Reasoning/Formal%20Methods%20&%20Automated%20Reasoning.md)
↗ [Program (Formal) Verification](../../../../../CyberSecurity/🏰%20Cybersecurity%20Basics%20&%20Information%20Security%20%28InfoSec%29/🙇‍♂️%20Formal%20Methods%20&%20Automated%20Reasoning/Formal%20Verification%20%28FV%29/Program%20%28Formal%29%20Verification/Program%20%28Formal%29%20Verification.md)

↗ [Software (Program) Techniques & Binary Engineering](../../../../../CyberSecurity/🏰%20Cybersecurity%20Basics%20&%20Information%20Security%20%28InfoSec%29/🍦%20Software%20Security/🪆%20Software%20%28Program%29%20Techniques%20&%20Binary%20Engineering/Software%20%28Program%29%20Techniques%20&%20Binary%20Engineering.md)
↗ [Program Analysis Basics](../../../../../CyberSecurity/🏰%20Cybersecurity%20Basics%20&%20Information%20Security%20%28InfoSec%29/🍦%20Software%20Security/🪆%20Software%20%28Program%29%20Techniques%20&%20Binary%20Engineering/📌%20Program%20Analysis%20Basics/Program%20Analysis%20Basics.md)

↗ [Programming Language Processing & Program Execution](../../../🧞‍♂️%20Programming%20Language%20Processing%20&%20Program%20Execution/Programming%20Language%20Processing%20&%20Program%20Execution.md)
↗ [Program Transformation & Compilation Theory (Compile-time)](../../../🧞‍♂️%20Programming%20Language%20Processing%20&%20Program%20Execution/🚮%20Program%20Transformation%20&%20Compilation%20Theory%20%28Compile-time%29/Program%20Transformation%20&%20Compilation%20Theory%20%28Compile-time%29.md)
↗ [Code (Program) Analysis & Optimization](../../../🧞‍♂️%20Programming%20Language%20Processing%20&%20Program%20Execution/🚮%20Program%20Transformation%20&%20Compilation%20Theory%20%28Compile-time%29/Compilation%20Phase/3️⃣%20Backend%20-%20Programming%20Language%20Synthesis/Code%20%28Program%29%20Analysis%20&%20Optimization/Code%20%28Program%29%20Analysis%20&%20Optimization.md)
- ↗ [Equality Saturation (EqSat)](../../../🧞‍♂️%20Programming%20Language%20Processing%20&%20Program%20Execution/🚮%20Program%20Transformation%20&%20Compilation%20Theory%20%28Compile-time%29/Compilation%20Phase/3️⃣%20Backend%20-%20Programming%20Language%20Synthesis/Code%20%28Program%29%20Analysis%20&%20Optimization/Machine-Independent%20Optimization/Equality%20Saturation%20%28EqSat%29/Equality%20Saturation%20%28EqSat%29.md)
- ↗ [E-Graph & Egg](../../../🧞‍♂️%20Programming%20Language%20Processing%20&%20Program%20Execution/🚮%20Program%20Transformation%20&%20Compilation%20Theory%20%28Compile-time%29/Compilation%20Phase/3️⃣%20Backend%20-%20Programming%20Language%20Synthesis/Code%20%28Program%29%20Analysis%20&%20Optimization/Machine-Independent%20Optimization/Equality%20Saturation%20%28EqSat%29/E-Graph%20&%20Egg.md)

↗ [Database Languages](../../../DSL%20%28Domain%20Specific%20Languages%29/Database%20Languages/Database%20Languages.md)
↗ [Datalog (Data Logic)](../../../GPL%20%28General%20Purpose%20Languages%29/📌%20Logic%20Programming%20Languages/Prolog%20%28Programmation%20en%20Logique%29/Datalog%20%28Data%20Logic%29/Datalog%20%28Data%20Logic%29.md)


### Learning Resources
https://inst.eecs.berkeley.edu/~cs294-260/sp24/
This course aims to give students experience with some of the many declarative techniques for program analysis and optimization. In particular, we will study term rewriting systems, datalog, and equality saturation.
https://inst.eecs.berkeley.edu/~cs294-260/sp24/2024-01-22-term-rewriting
Term Rewriting
- Monday, January 22, 2024
- Equational reasoning is a powerful technique in programming languages and many other domains. In essence, you have a set of equations and you are interested in the consequences of these equations. Maybe you want to prove that two expressions are equal, or maybe you want to simplify an expression.
- Term rewriting is the most common mechanism for equational reasoning; it’s the basis of optimizing compilers, theorem provers, computer algebra systems, and many other systems that need to reason about programs.
- The purpose of this lecture is to give a (rather quick) introduction to term rewriting, so we can discuss various applications via papers in later discussions.


[A Taste of Rewriting](https://inst.eecs.berkeley.edu/~cs294-260/sp24/papers/taste-of-rewrite-systems.pdf)
[Rewriting](https://inst.eecs.berkeley.edu/~cs294-260/sp24/papers/handbook-ar-rewriting.pdf) chapter from the Handbook of Automated Reasoning

Baader, Franz, and Tobias Nipkow. Term rewriting and all that. Cambridge university press, 1998.

 C. Kirchner and H. Kirchner. Rewriting, Solving, Proving. 1999-2006. Available at https://wiki.bordeaux.inria.fr/Helene-Kirchner/lib/exe/fetch.php?media=wiki:rsp.pdf.


### Other Resources



## Intro



## Ref
