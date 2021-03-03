### 入门链接
[二叉排序树](https://www.bilibili.com/video/BV1i4411a7KT)<br>

### 图解
<img width="788" alt="binary_search_tree" src="https://user-images.githubusercontent.com/62185825/109736785-e09a0800-7bff-11eb-9077-10da0d2e4049.gif">

### 详解

### 时间复杂度
| | 先序遍历 | 中序遍历 | 后序遍历 | 层次遍历 | height |
| :----: | :----: | :----: | :----: | :----: | :----: |
| 时间复杂度 | O(n) | O(n) | O(n) | O(n) | O(h) |

| | findMin | findMax | insert | delete | findNode | predecessor | successor |
| :----: | :----: | :----: | :----: | :----: | :----: | :----: | :----: |
| 时间复杂度 | O(h) | O(h) | O(h) | O(h) | O(h) | O(h) | O(h) | O(h) |

**若树严重左偏或右偏，h会变成n**

### 标准写法
步骤1: 定义Tree的接口，即Tree应该有的功能<br>
步骤2: 定义Binary Tree的结点Note<br>
[二叉树](https://github.com/HolmesJJ/CS2040S-Data-Structures-and-Algorithms/wiki/Binary-Tree)

### 要点
* **对于二叉搜索树，可以通过中序遍历得到一个递增的有序序列**
* **前中后序遍历空间复杂度是O(h)，h为二叉树高度，平均情况下，即树左右几乎平衡，h=logn，即O(logn)；最坏情况下，即树严重左偏或右偏，h=n，即O(n)**