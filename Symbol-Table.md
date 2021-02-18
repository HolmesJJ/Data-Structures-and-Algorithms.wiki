### 入门链接
[符号表（Symbol Tables）](https://www.cnblogs.com/programnote/p/4729467.html)

### 详解
[《常见算法与数据结构》符号表ST（1）——基本介绍](https://blog.csdn.net/hk2291976/article/details/51406050)<br>
[《常见算法与数据结构》符号表ST（2）——初等实现分析和有序符号表](https://blog.csdn.net/hk2291976/article/details/51406756)

### 要点
1. 注意符号表不像二叉树，无前驱predecessor后继successor查询
2. 符号表的搜索**不是基于比较的**
2. 用AVL树实现符号表，查询的时间复杂度是**O(logn)**，插入的时间复杂度是**O(logn)**