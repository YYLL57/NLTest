# NLTest


NLTest 是yyll新的开发的框架（搭配不同测试子项（Userstep\Step下的VI）形成不同的测试配方）。部分依据了Ytester开发经验（序列编辑器），使用Ytester同样的变量及表达式引擎库，又不同于Ytester。比如他是真的开源的源码随便改，单线程的，使用RUNVI（会有根阻塞问题，不过反正是单线程的阻塞就阻塞吧），像TestStand一样使用接线面板上的输入输出来配置参数。目前Ver0.10版本已经可以凑合用了。

特点：生成EXE后，类似TS可配置单步骤、可自定义组织成序列，可选择序列运行；

优点：步骤封装在EXE中具备保密性；框架开源可魔改；步骤多态可组合测试更自由灵活；

NLTest is a new framework developed by yyll, which combines different test sub items (VI under Userstep \ Step) to form different test formulas. Partially based on Ytester development experience (sequence editor), using the same variables and expression engine library as Ytester, but different from Ytester. For example, he is truly open-source and can easily modify the source code. He uses RUNVI (which may have root blocking issues, but if it is a single thread blocking issue, it should be blocked anyway) and uses the input and output configuration parameters on the wiring panel like TestStand. At present, Ver0.10 version is already usable.

Features: After generating EXE, it can be configured as a single step similar to TS, and can be custom organized into a sequence, with the option to run in sequence;

Advantages: The steps encapsulated in EXE have confidentiality; The framework is open source and can be modified by magic; Step polymorphism allows for more flexible and free combination testing;


![image](https://github.com/YYLL57/NLTest/blob/main/sss1.png)


![image](https://github.com/YYLL57/NLTest/blob/main/sss1b.png)


![image](https://github.com/YYLL57/NLTest/blob/main/sss2.png)
