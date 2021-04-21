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

### 松弛Relax操作
想像图论中的graph是用毛线和珠子组成的网状结构，两颗珠子之间毛线的长度即edge上的权值，一开始十分松乱的放在桌上。 现在你要求SSP（单源最短路），当发现从源点s到当前点v有两条路径，relax操作可以想象成用力把s和v两点往外撑开。这时候依照生活经验，我们可以很自然的看到s点和v点之间较短的那条边处于紧绷状态，而较长的那条边处于松弛状态。因此非常形象的把这个操作称为松弛操作。

如下图，**松弛结点v和结点w之间的边**

<img width="500" alt="graph" src="https://user-images.githubusercontent.com/62185825/115489149-4a44a300-a28e-11eb-903f-abf62636b207.png">

```
public void relax(int v, int w) {
    // dist[v]：结点s到结点v的距离
    // dist[w]：结点s到结点w的距离
    // 若结点s到结点v的距离 > 结点s到结点w的距离 + 结点v和结点w的距离
    // 即 s -> v > s -> w + w -> v
    if (dist[v] > dist[w] + weight(v, w)) {
        // 设置结点s到结点v的距离 = 结点s到结点w的距离 + 结点v和结点w的距离
        // 即 s -> v = s -> w + w -> v
        dist[v] = dist[w] + weight(v, w);
    }
}
```

### 详解







