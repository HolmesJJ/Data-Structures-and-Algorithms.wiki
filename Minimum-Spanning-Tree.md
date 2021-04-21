### 加权无向图Weighted Undirected Graph
|| 边权Edge Weight |
| :----: | :----: |
| 一般定义 | 边上的**权值**，代表两个结点的**距离**（不同场景有不同的意思） |
| 表示方法 | w(e) |
| 图例 | <img width="260" alt="graph" src="https://user-images.githubusercontent.com/62185825/115536545-7ed74f80-a2cc-11eb-8749-f19fe967c4d6.png"> |
| 邻接表 | 链表上的结点也要储存边权的值 |
| 邻接矩阵 | 矩阵中aij上不再是0或1，而是边权的值 |

### 定义
|| 生成树Spanning Tree | 最小生成树Minimum Spanning Tree |
| :----: | :----: | :----: |
| 定义 | 生成树是连接所有节点的边的**无环**子集 | 生成树的**所有边的边权之和最小** |
| 图例 | <img width="260" alt="graph" src="https://user-images.githubusercontent.com/62185825/115536569-872f8a80-a2cc-11eb-905b-6bc983ed85a0.png"> | <img width="260" alt="graph" src="https://user-images.githubusercontent.com/62185825/115536640-9adaf100-a2cc-11eb-91ff-3d413e0b85ae.png"> |

|| 割Cut（两个Partition） | 横割Crosses a Cut（横跨两个Partition的边） |
| :----: | :----: | :----: |
| 定义 | **图的所有结点分成两个不相交的子集的组件Partition** | 若**与边相连的两个结点分别在两个组件Partition**中，则该**边会横割Crosses a cut两个分区Partition** |
| 图例 | <img width="350" alt="graph" src="https://user-images.githubusercontent.com/62185825/115561656-5b220280-a2e8-11eb-9c45-14d70c88c772.png"> | <img width="350" alt="graph" src="https://user-images.githubusercontent.com/62185825/115561689-65440100-a2e8-11eb-90f3-b56b85d421f1.png"> |

### 入门链接
[最小生成树(Kruskal(克鲁斯卡尔)和Prim(普里姆))算法动画演示](https://www.bilibili.com/video/BV1Eb41177d1)<br>
[最小生成树](https://www.bilibili.com/video/BV1PW411877b)<br>
[【数据结构】prim算法和kruskal算法求最小生成树](https://www.bilibili.com/video/BV1vV411m78c)<br>

### 详解
[算法: 最小生成树](https://www.jianshu.com/p/c046fcaa190c)

### 属性
* **无环**
* 若把图中的**最小生成树切开两部分**（移除其中一条边），则两部分**依然是最小生成树**
* 对于可通过在最小生成树上的某两个结点添加一条边（原图就存在的边，只是标红）形成的每一个环，**形成的环上的最大边权的边肯定不在最小生成树中**，这意味着**添加的那条边才是该环上边权最大的边**
    * 如下左图中的**红边是该图的最小生成树**，下右图中上面**新添加一条红边**后，其中的**几条红边（这里是所有红边）形成了一个环**，这条**新添加的红边就是该环上边权最大的边**

<img width="350" alt="graph" src="https://user-images.githubusercontent.com/62185825/115539087-235a9100-a2cf-11eb-93bc-acb427d1e634.png">
<img width="350" alt="graph" src="https://user-images.githubusercontent.com/62185825/115539109-2c4b6280-a2cf-11eb-9610-4b9f1b680efa.png">

* 对于可通过在最小生成树上的某两个结点添加一条边（原图就存在的边，只是标红）形成的每一个环，**形成的环上的最小边权的边可能在或可能不在最小生成树中**
    * 最小生成树是形成的树中**所有边的边权之和最小**，**不一定每一条边的边权最小**，这也是为什么**不能用最小生成树求最短路径**的原因
* **横跨两个组件Partition的边所有边中，边权最小的边肯定在最小生成树中**，这意味着对于某一个结点，**与该结点相连的所有边中，边权最小的边肯定在最小生成树中**，如下图，若A的边权最小，则A肯定是在最小生成树中，**这是普里姆Prim算法的核心**

<img width="350" alt="graph" src="https://user-images.githubusercontent.com/62185825/115564864-75111480-a2eb-11eb-8894-3903cd12d490.png">

* 对于**V个结点**的图，最小生成树有**V-1条边**
* **所有边权均不相同的无向图最小生成树是唯一的**

### 最小生成树 最短路径 最短路径树
|| 最小生成树Minimum Spanning Tree | 最短路径Shortest Path | 最短路径树Shortest Path Tree |
| :----: | :----: | :----: | :----: |
| 定义 | 最小生成树能够保证**整个图的所有路径之和最小**，但**不能保证任意两点之间是最短路径** | 最短路径是**从一点出发，到达目的地的路径最小** | 以一个结点为根，然后**根结点到其他所有结点的距离最短**，然后形成了一棵树，把不必要的边删除 |
| 总结 | 遇到**求所有路径之和最小**的问题用最小生成树&并查集解决 | 遇到**求两点间最短路径问题**的用最短路径，例如从一个城市到另一个城市最短的路径问题 |
| 区别 | 最小生成树构成后**所有的点都被连通** | 最短路径只要到达目的地走的是最短的路径即可，**与所有的点连不连通没有关系** |

### 算法比较
|| [普里姆Prim's](https://github.com/HolmesJJ/CS2040S-Data-Structures-and-Algorithms/wiki/Prim's) | [克鲁斯克尔Kruskal's](https://github.com/HolmesJJ/CS2040S-Data-Structures-and-Algorithms/wiki/Kruskal's) | [Boruvka's](https://github.com/HolmesJJ/CS2040S-Data-Structures-and-Algorithms/wiki/Boruvka's) |
| :----: | :----: | :----: | :----: |
| 时间复杂度<br>E条边，V个结点 |  |  |  |
| 数据结构 | **优先队列**或**AVL树** |  |  |

深度优先和广度优先也可以生成树，但是不是最小

### 适用场景
* 网络设计
    * 电话网络Telephone networks
    * 电气网络Electrical networks
    * 计算机网络Computer networks
    * 以太网自动配置Ethernet autoconfig
    * 道路网Road networks
    * 瓶颈路径Bottleneck paths
* 纠错码Error correcting codes
* 脸部验证Face verification
* 聚类分析Cluster analysis
* 图像配准Image registration
