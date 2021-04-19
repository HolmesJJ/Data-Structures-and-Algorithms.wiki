### 入门链接
[贝尔曼-福特算法(Bellman–Ford algorithm )油管最好的三个讲解](https://www.bilibili.com/video/BV11b411S79w)<br>
[图解贝尔曼-福特算法](https://www.bilibili.com/video/BV1TJ411H793)

### 松弛操作
想像图论中的graph是用毛线和珠子组成的网状结构，两颗珠子之间毛线的长度即edge上的权值，一开始十分松乱的放在桌上。
现在你要求SSP（单源最短路），当发现从源点s到当前点u有两条路径，relax操作可以想象成用力把s和u两点往外撑开。这时候依照生活经验，我们可以很自然的看到s点和u点之间较短的那条边处于紧绷状态，而较长的那条边处于松弛状态。因此非常形象的把这个操作称为松弛操作。

### 详解
[最短路径算法—Bellman-Ford(贝尔曼-福特)算法分析与实现](http://www.wutianqi.com/blog/1912.html)<br>
[深入理解Bellman-Ford（SPFA）算法](https://blog.csdn.net/u011893609/article/details/81232124)<br>
