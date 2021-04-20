### 入门链接
[图Graph, 深度优先遍历(DFS), 广度优先遍历(BFS)【数据结构和算法入门9】](https://www.bilibili.com/video/BV1254y1976m)<br>
[图的存储及广度、深度优先搜索](https://www.bilibili.com/video/BV1nW411h7q2)<br>
[洛谷 普及组试炼场 - 深度优先搜索（DFS）](https://www.bilibili.com/video/BV14E411q73d)<br>
[洛谷 普及组试炼场 - 广度优先搜索（BFS）](https://www.bilibili.com/video/BV1AE411a7Wp)

### 图解

### 标准写法
### 广度优先搜索BFS（队列）
```

```

### 深度优先搜索DFS（栈）
```

```

|| 广度优先搜索BFS | 深度优先搜索DFS |
| :----: | :----: | :----: |
| 通俗解释 | 类似层次遍历，一行一行搜索 | 一头扎到底 |
| 父边 | 红边为各个结点的父边 | 红边为各个结点的父边 |
|| <img width="300" alt="graph" src="https://user-images.githubusercontent.com/62185825/115404257-bc31d380-a21f-11eb-8299-12433617a765.png"> | <img width="300" alt="graph" src="https://user-images.githubusercontent.com/62185825/115432216-b4325d80-a238-11eb-814b-84c97b0d7964.png"> |
|| **父边构成一棵树，无环** | **父边构成一棵树，无环** |
|| 父边**是**结点s到其它各个结点的**最短距离** | 父边**不是**结点s到其它各个结点的**最短距离** |
| 时间复杂度（邻接表） | O(V + E) | O(V + E) |
| 时间复杂度（邻接矩阵） | O() | O() |
| 数据结构 | **队列Queue**<br>每次访问一个结点，把所有该结点的未访问的邻结点都添加到队列 | **栈Stack**<br>每次访问一个结点，把所有该结点的未访问的邻结点都添加到栈 |
|| 访问了每一个结点<br>访问了每一条边<br>**没有**访问每一条路径<br>这是BFS**不能**用来找到**权重图的最短路径**的原因 | 访问了每一个结点<br>访问了每一条边<br>**没有**访问每一条路径<br>这是DFS**不能**用来找到**权重图的最短路径**的原因 |

* **父边Parent Edge：通过BFS/DFS，通过某条边e第一次访问到当前的结点v，则e为v的父边**

### 适用场景
#### [迷宫问题（maze problem）—— 深度优先与广度优先搜索求解](https://blog.csdn.net/K346K346/article/details/51289478)
迷宫可以以二维数组来存储表示。0表示通路，1表示障碍<br>
<img width="200" alt="graph" src="https://user-images.githubusercontent.com/62185825/115410261-11241880-a225-11eb-97c4-7bfda0bb37fa.png">
