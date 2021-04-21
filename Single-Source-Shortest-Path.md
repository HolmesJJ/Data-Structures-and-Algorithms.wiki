### 加权图Weighted Graph
|| 边权Edge Weight |
| :----: | :----: |
| 一般定义 | 边上的**权值**，代表两个结点的**距离**（不同场景有不同的意思） |
| 表示方法 | w(e) |
| 图例 | <img width="260" alt="graph" src="https://user-images.githubusercontent.com/62185825/115443676-20678e00-a246-11eb-95e0-93955fc61d4f.png"> |
| 邻接表 | 链表上的结点也要储存边权的值 |
| 邻接矩阵 | 矩阵中aij上不再是0或1，而是边权的值 |

### 入门链接
[【算法】最短路径查找—Dijkstra算法](https://www.bilibili.com/video/BV1zz4y1m7Nq)<br>
[Dijkstra(迪杰斯特拉)算法理解](https://www.bilibili.com/video/BV1QK411V7V4)<br>
[图论-轻松上手-Dijkstra（迪杰斯特拉）算法演示](https://www.bilibili.com/video/BV1KA411t74k)<br>

[图论-轻松上手-Floyd（弗洛伊德）算法演示](https://www.bilibili.com/video/BV1fK4y1b7hh)<br>
[弗洛伊德算法完备算法详解](https://www.bilibili.com/video/BV15E411B74j)<br>
[最短路径Floyd算法](https://www.bilibili.com/video/BV1LE411R7CS)<br>

[图论最短距离(Shortest Path)算法动画演示-Dijkstra(迪杰斯特拉)和Floyd(弗洛伊德)](https://www.bilibili.com/video/BV1q4411M7r9)<br>

### 算法比较
|| [贝尔曼-福特Bellman-Ford](https://github.com/HolmesJJ/CS2040S-Data-Structures-and-Algorithms/wiki/Bellman-Ford) | 狄克斯特拉Dijkstra’s |
| :----: | :----: | :----: |
| 时间复杂度<br>E条边，V个结点 | O(EV) |  |
| 使用条件 | 无限制 | 所有的边权 >= 0 |




