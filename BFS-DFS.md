### 入门链接
[图Graph, 深度优先遍历(DFS), 广度优先遍历(BFS)【数据结构和算法入门9】](https://www.bilibili.com/video/BV1254y1976m)<br>
[图的存储及广度、深度优先搜索](https://www.bilibili.com/video/BV1nW411h7q2)<br>
[洛谷 普及组试炼场 - 深度优先搜索（DFS）](https://www.bilibili.com/video/BV14E411q73d)<br>
[洛谷 普及组试炼场 - 广度优先搜索（BFS）](https://www.bilibili.com/video/BV1AE411a7Wp)

### 图解

### 标准写法
### 深度优先搜索DFS（堆栈）
```

```

### 广度优先搜索BFS（队列）
```

```

### 要点
* **父边Parent Edge：通过BFS/DFS，通过某条边e第一次访问到当前的结点v，则e为v的父边**
* 广度优先搜索BFS
    * 如图：红边为各个结点的父边<br><img width="300" alt="graph" src="https://user-images.githubusercontent.com/62185825/115404257-bc31d380-a21f-11eb-8299-12433617a765.png">
    * **父边构成一棵树，无环**
    * 父边**是**结点s到其它各个结点的**最短距离**
* 深度优先搜索DFS
    * 如图：红边为各个结点的父边<br><img width="300" alt="graph" src="https://user-images.githubusercontent.com/62185825/115432216-b4325d80-a238-11eb-814b-84c97b0d7964.png">
    * **父边构成一棵树，无环**
    * 父边**不是**结点s到其它各个结点的**最短距离**
* 最短路径

### 适用场景
#### [迷宫问题（maze problem）—— 深度优先与广度优先搜索求解](https://blog.csdn.net/K346K346/article/details/51289478)
迷宫可以以二维数组来存储表示。0表示通路，1表示障碍<br>
<img width="200" alt="graph" src="https://user-images.githubusercontent.com/62185825/115410261-11241880-a225-11eb-97c4-7bfda0bb37fa.png">
