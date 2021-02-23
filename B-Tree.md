### 入门链接
[【动画版】数据结构-B树【宁哥算法课堂】](https://www.bilibili.com/video/BV1et4y117wc)<br>
[B树自在人心，看不懂，我当场把这个树吃掉！](https://www.bilibili.com/video/BV1Aa4y1j7a4)<br>
[B树和B+树](https://www.bilibili.com/video/BV1qE411273M)<br>
[B-树插入删除关键字数据结构](https://www.bilibili.com/video/BV1mE411v7EJ)

### 图解
<img width="788" alt="b-tree" src="https://user-images.githubusercontent.com/62185825/108858915-a93bc200-7627-11eb-98c3-30eb4f6a256c.png">

### 详解
[B树和B+树的插入、删除图文详解](https://www.cnblogs.com/nullzx/p/8729425.html)<br>
[推导B树的最大高度和最小高度得出B树的高度范围](https://blog.csdn.net/ASJBFJSB/article/details/100114403)<br>
[经典数据结构 [ B树，B+树 ]+B树的应用](https://blog.csdn.net/linzhiqiang0316/article/details/80212897)

### 要点
* **B树是已排序的**
* **每层的结点个数 = 上层的结点数 + 上层的关键字数**
* **每个结点的子结点数 = 这个结点的关键字数 + 1**
* **递推最后的结果就是叶子层的结点数 = 所有的关键字数 + 根节点个数，就是N + 1**


### 适用场景
* 操作系统的文件索引和数据库索引