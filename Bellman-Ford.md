### 入门链接
[贝尔曼-福特算法(Bellman–Ford algorithm)油管最好的三个讲解](https://www.bilibili.com/video/BV11b411S79w)<br>
[图解贝尔曼-福特算法](https://www.bilibili.com/video/BV1TJ411H793)



### 详解
[最短路径算法—Bellman-Ford(贝尔曼-福特)算法分析与实现](http://www.wutianqi.com/blog/1912.html)<br>
[深入理解Bellman-Ford（SPFA）算法](https://blog.csdn.net/u011893609/article/details/81232124)<br>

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

### 要点
* **E条边，V个结点，时间复杂度是O(EV)**


