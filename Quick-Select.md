### 找到n个未排序的数中第k大的数

### 传统方法1
1. 排序
2. 返回第k大的数
* 时间复杂度为O(nlogn + k)

### 传统方法2
<img width="400" alt="bubble_sort" src="https://user-images.githubusercontent.com/62185825/109105183-5ae20c80-7768-11eb-9290-82b1b671f88e.png">

1. 遍历数组，储存在遍历过程中遇到的前k大的数
2. 返回第k大的数
* 时间复杂度为O(nk)

### 快速选择算法
### 详解
[经典算法之快速选择算法](https://www.cnblogs.com/shawshawwan/p/9220818.html)<br>
[快速选择(QuickSelect)的平均时间复杂度分析](https://blog.csdn.net/hamburry/article/details/41087841)<br>
[Top K 问题的最优解 - 快速选择算法（Quickselect）](https://zhuanlan.zhihu.com/p/64627590)<br>
[Quick Select Algorithm 快速选择算法](https://www.jianshu.com/p/52f90fe2b141)

### 要点
* **时间复杂度是O(n)，空间复杂度是O(1)**