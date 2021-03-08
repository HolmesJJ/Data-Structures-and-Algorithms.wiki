### 题目
**峰值元素是指其值⼤于上下左右相邻值的元素**。给定⼀个二维数组arr，找到峰值并返回其索引。**二维数组可能包含多个峰值，返回任何⼀个峰值所在位置即可**。

### 详解
[二维峰值查找](https://blog.csdn.net/qq_40736036/article/details/88650499)

### 算法思路
**算法1：顺序搜索 (Brute Force)**
* **思路：从左上⻆[0][0]到右下⻆[n][m]遍历每个元素，依次与上下左右的元素⽐较**
* **T(m, n) = O(mn)**

**算法2：全局最大值Global Max和局部最大值Local Max**

<img width="500" alt="2d_peak_finding" src="https://user-images.githubusercontent.com/62185825/110273543-c6996480-8007-11eb-9464-f358630d0809.png">

* **思路：**
    1. **找到每一列的最大值C1, C2, Cm O(mn)**
    2. **所有每一列的最大值按顺序排成一列Lm**
    3. **找到Lm中的局部峰值O(logm)**
    * **T(m, n) = O(mn) + O(logm)**