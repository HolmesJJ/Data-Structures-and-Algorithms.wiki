### 入门链接
[快速排序算法](https://www.bilibili.com/video/BV1at411T75o)<br>
[八分半时间带你了解快速排序（思路讲解加代码展示）](https://www.bilibili.com/video/BV1mE411M7SH)

### 图解
<img width="788" alt="bubble_sort" src="https://user-images.githubusercontent.com/62185825/106123266-aff42800-6194-11eb-88e9-6ec711f7d5ad.gif">

### 详解
[白话经典算法系列之六 快速排序 快速搞定](https://blog.csdn.net/morewindows/article/details/6684558)<br>
[快速排序的三种实现方式以及非递归版本](https://blog.csdn.net/a1414345/article/details/74160831)<br>
[快速排序最好，最坏，平均复杂度分析](https://blog.csdn.net/weshjiness/article/details/8660583)<br>
[快速排序最坏的情况啥时候出现？](https://blog.csdn.net/sinat_36246371/article/details/52829301)<br>
[马士兵说：分析快速排序的时间复杂度和空间复杂度](https://www.bilibili.com/video/BV1xb411T7dN)<br>
[[数据结构与算法] 排序(三) 平均时间复杂度O(nlogn)](https://blog.csdn.net/qq_25800311/article/details/89288536)

### 标准写法（交换左右指针法）
```

```

### 要点
* 最坏情况有3种，**升序，降序，所有的元素都相同**。若题目规定要排的是**升序**，那**原数组是降序**的情况**最坏** **O(n^2)**，因为还要做**交换**的操作；对于**降序**的题目，则**原数组是升序**的情况**最坏** **O(n^2)**
* **递归版**的**平均空间复杂度**是 **O(logn)**，**最差空间复杂度**是 **O(n)**，空间复杂度就是递归的深度，递归的时候使用的栈空间；**非递归版**的空间复杂度是 **O(1)**