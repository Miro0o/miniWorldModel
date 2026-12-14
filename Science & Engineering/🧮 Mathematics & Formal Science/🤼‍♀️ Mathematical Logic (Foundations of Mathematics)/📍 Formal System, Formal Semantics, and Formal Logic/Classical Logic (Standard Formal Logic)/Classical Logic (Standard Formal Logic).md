# Classical Logic (Standard Formal Logic)

[TOC]



## Res
### Related Topics
↗ [Logic (and Critical Thinking)](../../../../../Philosophy%20&%20Its%20History/Classical%20Philosophy/Western%20Philosophy%20&%20Its%20History/🎼%20Logic%20%28and%20Critical%20Thinking%29/Logic%20%28and%20Critical%20Thinking%29.md)
↗ [Analytic Philosophy](../../../../../Philosophy%20&%20Its%20History/Modern%20Philosophy/Analytic%20Philosophy/Analytic%20Philosophy.md)

↗ [Mechanized (Formal) Reasoning & Automated Reasoning (Inference)](../../Mechanized%20%28Formal%29%20Reasoning%20&%20Automated%20Reasoning%20%28Inference%29.md)

↗ [Algebraic Structure & Abstract Algebra & Modern Algebra](../../../🧊%20Algebra/🎃%20Algebraic%20Structure%20&%20Abstract%20Algebra%20&%20Modern%20Algebra/Algebraic%20Structure%20&%20Abstract%20Algebra%20&%20Modern%20Algebra.md)
↗ [Universal Algebra (泛代数)](../../../🧊%20Algebra/🎃%20Algebraic%20Structure%20&%20Abstract%20Algebra%20&%20Modern%20Algebra/👽%20Universal%20Algebra%20%28泛代数%29/Universal%20Algebra%20%28泛代数%29.md)
↗ [Term Algebra & Free Σ-algebra](../../../🧊%20Algebra/🎃%20Algebraic%20Structure%20&%20Abstract%20Algebra%20&%20Modern%20Algebra/👽%20Universal%20Algebra%20%28泛代数%29/Σ-algebra%20%28Sigma-Algebra%29/Term%20Algebra%20&%20Free%20Σ-algebra.md)

↗ [Axiomatic Semantics (Hoare-Style Logic)](../../../../Natural%20Science%20&%20Engineering%20and%20Technology/Applied%20Science/🖥️%20Information%20Science%20&%20Computer%20Science%20and%20Engineering/🔑%20CS%20Core/👩‍💻%20Computer%20Languages%20&%20Programming%20Methodology/🐢%20Programming%20Language%20Theory%20%28PLT%29/Programming%20Language%20&%20Formal%20Semantics/Axiomatic%20Semantics%20%28Hoare-Style%20Logic%29/Axiomatic%20Semantics%20%28Hoare-Style%20Logic%29.md)

↗ [Logic Programming Languages](../../../../Natural%20Science%20&%20Engineering%20and%20Technology/Applied%20Science/🖥️%20Information%20Science%20&%20Computer%20Science%20and%20Engineering/🔑%20CS%20Core/👩‍💻%20Computer%20Languages%20&%20Programming%20Methodology/GPL%20%28General%20Purpose%20Languages%29/📌%20Logic%20Programming%20Languages/Logic%20Programming%20Languages.md)


### Other Resources



## Intro
> [!links]
> ↗ [Logic (and Critical Thinking) / Logical Reasoning](../../../../../Philosophy%20&%20Its%20History/Classical%20Philosophy/Western%20Philosophy%20&%20Its%20History/🎼%20Logic%20%28and%20Critical%20Thinking%29/Logic%20%28and%20Critical%20Thinking%29.md#Logical%20Reasoning)
> Among various methods of logical reasoning, deductive reasoning is deemed to be the best. Among various methods of deductive reasoning, classical logic (standard formal logic) lays the foundation of all other methods of deductions. 

> [!quote] GPT 6.0 Astra
> https://chatgpt.com/share/6abfada4-0500-83ec-a068-c4896dd9161d
> https://chatgpt.com/share/6abfadb2-47f4-83ec-8b4a-27d20510d311
> 
> ![](../../../../../Assets/Pics/ChatGPT%20Image%20Oct%202,%202026,%2008_51_24%20PM.png)
> ![](../../../../../Assets/Pics/Logic%20and%20Model%20Theory%20Connections.png)

> 🔗 https://en.wikipedia.org/wiki/Classical_logic

**Classical logic** (or **standard logic**) or **Frege–Russell logic)** is the intensively studied and most widely used class of [deductive logic](https://en.wikipedia.org/wiki/Deductive_reasoning "Deductive reasoning"). Classical logic has had much influence on [analytic philosophy](https://en.wikipedia.org/wiki/Analytic_philosophy "Analytic philosophy").

Each logical system in this class shares characteristic properties:
1. [Law of excluded middle](https://en.wikipedia.org/wiki/Law_of_excluded_middle "Law of excluded middle") and [double negation elimination](https://en.wikipedia.org/wiki/Double_negation_elimination "Double negation elimination")
2. [Law of noncontradiction](https://en.wikipedia.org/wiki/Law_of_noncontradiction "Law of noncontradiction"), and the [principle of explosion](https://en.wikipedia.org/wiki/Principle_of_explosion "Principle of explosion")
3. [Monotonicity of entailment](https://en.wikipedia.org/wiki/Monotonicity_of_entailment "Monotonicity of entailment") and [idempotency of entailment](https://en.wikipedia.org/wiki/Idempotency_of_entailment "Idempotency of entailment")
4. [Commutativity of conjunction](https://en.wikipedia.org/wiki/Commutativity_of_conjunction "Commutativity of conjunction")
5. [De Morgan duality](https://en.wikipedia.org/wiki/De_Morgan_duality "De Morgan duality"): every [logical operator](https://en.wikipedia.org/wiki/Logical_operator "Logical operator") is dual to another

While not entailed by the preceding conditions, contemporary discussions of classical logic normally only include [propositional](https://en.wikipedia.org/wiki/Propositional_calculus "Propositional calculus") and [first-order](https://en.wikipedia.org/wiki/First-order_logic "First-order logic") logics. In other words, the overwhelming majority of time spent studying classical logic has been spent studying specifically propositional and first-order logic, as opposed to the other forms of classical logic.

Most semantics of classical logic are [bivalent](https://en.wikipedia.org/wiki/Principle_of_bivalence "Principle of bivalence"), meaning all of the possible denotations of propositions can be categorized as either true or false.

> [!quote]
> 🔗 https://web.ntnu.edu.tw/~algo/Logic.html
> 
> 直覺主義邏輯：自訂規則。
> 
> 經典邏輯：符合下述六種規則。也符合五種運算的真值表。
> 
> 排中律　　　　law of excluded middle              $⊢ (A ∨ ¬A)$
> 無矛盾律　　　law of noncontradiction             $⊢ ¬(A ∧ ¬A)$
> 追加無謂前提　monotonicity of entailment       $(A ⊢ B) ⊢ (A , X ⊢ B)$
> 消滅重複前提　idempotency of entailment       $(A , A ⊢ B) ⊢ (A ⊢ B)$
> 且運算交換律　commutativity of conjunction   $(A ∧ B) ⊢ (B ∧ A)$
> 笛摩根對偶　　De Morgan duality                      $¬(A ∨ B) ⊢ (¬A ∧ ¬B)$
> 
> 順帶一提，邏輯學家依據上述六種規則，創造五種邏輯運算的真值表。先有本章的內容，才有上章的內容。
> 
> 好久好久以前，邏輯學沒有真值表，邏輯學只有規則表。邏輯推論過程冗長，令人望而生畏。直到真值表橫空出世，邏輯學搖身一變宛如數學，自此邏輯學就變得平易近人了。



## Ref
