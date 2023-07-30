**Code must battle-tested before it becomes software.** How should we test the porting/translation of [PRIMA](https://github.com/libprima/prima)?

One may believe it is sufficient to test a few problems and observe whether the result is expected. If yes, then "the implementation is correct". It seems that many people are happy with such a test. **For me, this is a joke** (sorry to say so). 

I would like to elaborate a bit more about the importance of testing and verification, motivated by a conversation with a friend who uses PRIMA in his projects. 

This friend refers to his projects as "**critical projects**", which are directly related to the life and death of humans --- imagine, for example, the designing of a new medicine (although this is not what my friend works on). The robustness of the solver and the reproducibility of the solution can never be exaggerated in such projects. **This is quite different from the machine learning problems whose objective is only to decide how to post advertisements --- nobody will die if the solver does something wrong. In critical projects, however, people may die.** 

So, what kind of tests are sufficient for PRIMA, which is designed for critical projects? 

**No test will be sufficient**. I can only tell that the following tests are necessary. 
1. [A large number (e.g., hundreds) of test problems](https://github.com/matcutest/matcutest), which can represent as much as possible different challenges that may occur in applications. 
2. [**TOUGH tests**](https://github.com/libprima/prima/blob/main/matlab/tests/private/tough.m). In applications, function evaluation may fail, it may return NaN or infinity from time to time, and it is very likely contaminated by noise. Any test is insufficient without trying such problems.
3. [Randomized tests](https://github.com/libprima/prima/blob/b3f85eaf586fe76b242cf56435952082d5de81d8/matlab/tests/private/isequiv.m#L256-L305). It is impossible to cover all the possible difficulties with a fixed set of problems. Some bugs can only be triggered under very particular conditions that are "difficult" to encounter without randomization (a bug that is rarely triggered is still a bug!!!). Therefore, tests must be randomized, and the random seed must be changed periodically (daily or weekly). 
4. [Stress tests](https://github.com/libprima/prima/blob/main/matlab/tests/stress.m). If a solver is designed to solve 100-dimensional problems, then we must test it on (randomized) 1000-dimensional problems and make sure that it does not crash. 
5. [Automated tests](https://github.com/libprima/prima/tree/main/.github/workflows). It is not enough to randomize the tests. Randomized tests must also be executed automatically every day and night, for example, using GitHub Actions. 
6. [Tests on various platforms under different systems using all compilers/interpreters available](https://github.com/equipez/prima/actions). Our software should not crash on any platform. Without thorough tests, the only thing I know is that we do not know what will happen. 
7. [A sufficiently long time of testing](https://github.com/libprima/prima#how). In general, I do not feel confident about a solver if the accumulated testing time is below 10 years. 

Comparing this with "testing a few problems and observing whether the result is expected", I hope it is clear what I meant by "it is a joke" (sorry again for saying so). Recalling that the solvers may serve projects that decide human life, I guess it is clear why such a joke is not enough. 

The [modern Fortran version of PRIMA](https://github.com/libprima/prima) has been tested in this for more than 20 years, summing up the testing time of all the parallel tests. I insist that any porting/translation of PRIMA should go through the same level of tests. Otherwise, we cannot be sure whether it is proper.