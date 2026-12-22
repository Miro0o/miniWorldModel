# Linear Temporal Logic (LTL)

[TOC]



## Res
### Related Topics
↗ [Zeroth-Order Logic & Propositional Logic (PL) - (零阶) 命题逻辑](../../../../Classical%20Logic%20(Standard%20Formal%20Logic)/Zeroth-Order%20Logic%20&%20Propositional%20Logic%20(PL)%20-%20(零阶)%20命题逻辑.md)


### Other Resources



## Intro
### Syntax of LTL
↗ [(Zeroth-Order Logic) Propositional Logic - (零阶) 命题逻辑 /Propositional Formula & Syntax](../../../../Classical%20Logic%20(Standard%20Formal%20Logic)/Zeroth-Order%20Logic%20&%20Propositional%20Logic%20(PL)%20-%20(零阶)%20命题逻辑.md#Propositional%20Formula%20&%20Syntax)
↗ [Computation-Tree Logic (CTL*) /Syntax & Notation of CLT*](Computation-Tree%20Logic%20(CTL*)%20Family.md#Syntax%20&%20Notation%20of%20CTL*)

> LTL formulas can be seen as CTL* formulas of the form $\forall\psi$ where $\psi$ is a path formula **without path quantifiers**

![](../../../../../../../../Assets/Pics/Screenshot%202025-09-23%20at%2020.13.26.png)
![](../../../../../../../../Assets/Pics/Screenshot%202025-09-23%20at%2020.13.36.png)

About Util:
- strong Util
- weak Util

| 执行路径                        | \(pUq\) | \(pWq\) |
| --------------------------- | ------- | ------- |
| $p,p,q,\ldots$              | True    | True    |
| $p,p,p,p,\ldots$ 永远只有 \(p\) | False   | True    |
| $p,\neg p,\neg q,\ldots$    | False   | False   |
| 当前 $q$ 已成立                  | True    | True    |

#### Minimal Syntax of LTL


### Semantics of LTL
![](../../../../../../../../Assets/Pics/Screenshot%202025-09-23%20at%2020.15.10.png)
#### Semantic Equivalence of LTL



## SAT Problem on LTL
↗ [(Zeroth-Order Logic) Propositional Logic - (零阶) 命题逻辑 /SAT Problem! ⭐](../../../../Classical%20Logic%20(Standard%20Formal%20Logic)/Zeroth-Order%20Logic%20&%20Propositional%20Logic%20(PL)%20-%20(零阶)%20命题逻辑.md#SAT%20Problem!%20⭐)
↗ [(Formal) Model Checking (MC)](../../../../../../../Natural%20Science%20&%20Engineering%20and%20Technology/Applied%20Science/🖥️%20Information%20Science%20&%20Computer%20Science%20and%20Engineering/CyberSecurity/🏰%20Cybersecurity%20Basics%20&%20Information%20Security%20(InfoSec)/🙇‍♂️%20Formal%20Methods%20&%20Automated%20Reasoning/🧳%20(Formal)%20Model%20Checking%20(MC)/(Formal)%20Model%20Checking%20(MC).md)



## Ref
