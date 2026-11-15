# Many-Sorted First-Order Logic

[TOC]



## Res
### Related Topics


### Other Resources



## Intro
> 🔗 https://plato.stanford.edu/entries/logic-many-sorted/

Classical logic is the appropriate formal language for describing mathematical structures containing a single universe or domain of discourse. By contrast, many-sorted logic (MSL) allows quantification over a variety of domains (called sorts). For this reason, it is a suitable vehicle for dealing with statements concerning different types of objects, which are ubiquitous in mathematics, philosophy, computer science, and formal semantics. Each sort groups a unique category of objects (for example, points and straight lines are different types of objects in a 2-sorted structure).

Despite the addition of this expressive resource, many-sorted logic “stays inside” first-order logic, so the main metatheorems (completeness, interpolation, and so on) can be proved. Many-sorted logic also serves as a unifying framework for translating various logical systems; for instance, some intensional and higher-order logics have natural translations into many-sorted logic. **Many-sorted first-order logic can be reduced to one-sorted first-order logic, both syntactically and semantically.** Many-sorted first-order logic can also be extended to a many-sorted second-order logic called “sort logic”.

An axiomatic calculus for many-sorted logic was introduced by Hao Wang in Wang (1952), where he made a comparison between one-sorted and many-sorted theories. In 1967, Solomon Feferman gave a sequent calculus for many-sorted logic, proving not only its completeness but also the cut elimination and interpolation theorems (Feferman 1968). Feferman (2008) summarizes some applications of the many-sorted interpolation theorems to model theory. (See the [supplement on early history](https://plato.stanford.edu/entries/logic-many-sorted/early-history.html) for more information.)

Section 1 lays out the basics of many-sorted logic, presenting some examples and explaining how the formal language, structures, and semantics differ or not from classical logic. Section 2 explains how to modify a one-sorted first-order calculus to obtain a many-sorted version; also, completeness is treated and some automated theorem provers are mentioned. Section 3 describes a plan on which many-sorted logic serves as a common framework for translating a variety of logical systems. Sections 4 and 5 apply this plan to second-order logic and non-classical logics (modal and dynamic logic), respectively. Finally, section 6 comments on further results in many-sorted logic.

- [1. Syntax and Semantics](https://plato.stanford.edu/entries/logic-many-sorted/#SyntSema)
    - [1.1 Examples](https://plato.stanford.edu/entries/logic-many-sorted/#Exam)
    - [1.2 Fundamental Ideas](https://plato.stanford.edu/entries/logic-many-sorted/#FundIdea)
    - [1.3 Formal Language](https://plato.stanford.edu/entries/logic-many-sorted/#FormLang)
    - [1.4 Many-sorted Structures](https://plato.stanford.edu/entries/logic-many-sorted/#ManySortStru)
    - [1.5 Semantics](https://plato.stanford.edu/entries/logic-many-sorted/#Sema)
- [2. Calculus](https://plato.stanford.edu/entries/logic-many-sorted/#Calc)
    - [2.1 Deductive Calculi](https://plato.stanford.edu/entries/logic-many-sorted/#DeduCalc)
    - [2.2 Completeness Notions](https://plato.stanford.edu/entries/logic-many-sorted/#CompNoti)
    - [2.3 Completeness of Many-sorted Logic](https://plato.stanford.edu/entries/logic-many-sorted/#CompManySortLogi)
    - [2.4 Automated Theorem Provers](https://plato.stanford.edu/entries/logic-many-sorted/#AutoTheoProv)
- [3. Many-sorted Logic as a Unifying Framework](https://plato.stanford.edu/entries/logic-many-sorted/#ManySortLogiUnifFram)
    - [3.1 Translations](https://plato.stanford.edu/entries/logic-many-sorted/#Tran)
    - [3.2 Correspondence Language for Basic Modal Language](https://plato.stanford.edu/entries/logic-many-sorted/#CorrLangForBasiModaLang)
    - [3.3 General Plan](https://plato.stanford.edu/entries/logic-many-sorted/#GenePlan)
    - [3.4 Level One: Representation Theorems](https://plato.stanford.edu/entries/logic-many-sorted/#LeveOneReprTheo)
    - [3.5 Level Two: the Main Theorem](https://plato.stanford.edu/entries/logic-many-sorted/#LeveTwoMainTheo)
    - [3.6 Level Three: Deductive Correspondence](https://plato.stanford.edu/entries/logic-many-sorted/#LeveThreDeduCorr)
- [4. Second-order Logic as Many-sorted Logic](https://plato.stanford.edu/entries/logic-many-sorted/#SecoOrdeLogiManySortLogi)
    - [4.1 Second-order Logic](https://plato.stanford.edu/entries/logic-many-sorted/#SecoOrdeLogi)
    - [4.2 Translation of Formulas and Conversion of Structures](https://plato.stanford.edu/entries/logic-many-sorted/#TranFormConvStru)
    - [4.3 Semantic Theorems Relating SOL and MSL](https://plato.stanford.edu/entries/logic-many-sorted/#SemaTheoRelaSOLMSL)
    - [4.4 Soundness and Completeness for SOL](https://plato.stanford.edu/entries/logic-many-sorted/#SounCompForSOL)
- [5. Translations Into Many-sorted Logic with a Second-order Appearance](https://plato.stanford.edu/entries/logic-many-sorted/#TranManySortLogiSecoOrdeAppe)
    - [5.1 General Plan](https://plato.stanford.edu/entries/logic-many-sorted/#GenePlan_1)
    - [5.2 Propositional Modal Logics as Many-sorted Logic](https://plato.stanford.edu/entries/logic-many-sorted/#PropModaLogiManySortLogi)
- [6. Further Results](https://plato.stanford.edu/entries/logic-many-sorted/#FurtResu)
    - [6.1 Reduction of Many-sorted Logic to One-sorted Logic](https://plato.stanford.edu/entries/logic-many-sorted/#ReduManySortLogiOneSortLogi)
    - [6.2 The Interpolation Theorem](https://plato.stanford.edu/entries/logic-many-sorted/#InteTheo)
    - [6.3 Interpretability and Theoretical Equivalence](https://plato.stanford.edu/entries/logic-many-sorted/#InteTheoEqui)
    - [6.4 Extension of Many-sorted Logic to Sort Logic](https://plato.stanford.edu/entries/logic-many-sorted/#ExteManySortLogiSortLogi)
- [Bibliography](https://plato.stanford.edu/entries/logic-many-sorted/#Bib)
- [Academic Tools](https://plato.stanford.edu/entries/logic-many-sorted/#Aca)
- [Other Internet Resources](https://plato.stanford.edu/entries/logic-many-sorted/#Oth)
- [Related Entries](https://plato.stanford.edu/entries/logic-many-sorted/#Rel)



## Ref
