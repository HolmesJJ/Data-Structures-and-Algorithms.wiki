### 加权图Weighted Graph
|| 边权Edge Weight |
| :----: | :----: |
| 一般定义 | 边上的**权值**，代表两个结点的**距离**（不同场景有不同的意思） |
| 表示方法 | w(e) |
| 图例 | <img width="260" alt="graph" src="https://user-images.githubusercontent.com/62185825/115443676-20678e00-a246-11eb-95e0-93955fc61d4f.png"> |
| 邻接表 | 链表上的结点也要储存边权的值 |
| 邻接矩阵 | 矩阵中aij上不再是0或1，而是边权的值 |

### 算法比较
|| [贝尔曼-福特Bellman-Ford](https://github.com/HolmesJJ/CS2040S-Data-Structures-and-Algorithms/wiki/Bellman-Ford) | [狄克斯特拉Dijkstra’s](https://github.com/HolmesJJ/CS2040S-Data-Structures-and-Algorithms/wiki/Dijkstra%E2%80%99s) | [弗洛伊德Floyd Warshall](https://github.com/HolmesJJ/CS2040S-Data-Structures-and-Algorithms/wiki/Floyd-Warshall) |
| :----: | :----: | :----: | :----: |
| 时间复杂度<br>E条边，V个结点 | O(EV) |  |  |
| 使用条件 | 无限制 | **所有的边权 >= 0** |  |
| 数据结构 | 无，三层for循环 | **优先队列**或**AVL树** |  |



