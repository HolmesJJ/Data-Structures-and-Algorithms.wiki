### 入门链接
[贝尔曼-福特算法(Bellman–Ford algorithm)油管最好的三个讲解](https://www.bilibili.com/video/BV11b411S79w)<br>
[图解贝尔曼-福特算法](https://www.bilibili.com/video/BV1TJ411H793)

### 详解
[算法/最短路径/Bellman-Ford贝尔曼福特算法](https://blog.csdn.net/Carinya/article/details/71513904)<br>
[深入理解Bellman-Ford（SPFA）算法](https://blog.csdn.net/u011893609/article/details/81232124)

### 松弛Relax操作
想像图论中的graph是用毛线和珠子组成的网状结构，两颗珠子之间毛线的长度即edge上的权值，一开始十分松乱的放在桌上。 现在你要求SSP（单源最短路），当发现从源点s到当前点v有两条路径，relax操作可以想象成用力把s和v两点往外撑开。这时候依照生活经验，我们可以很自然的看到s点和v点之间较短的那条边处于紧绷状态，而较长的那条边处于松弛状态。因此非常形象的把这个操作称为松弛操作。

如下图，**松弛结点v和结点w之间的边**

<img width="500" alt="graph" src="https://user-images.githubusercontent.com/62185825/115489149-4a44a300-a28e-11eb-903f-abf62636b207.png">

### 标准写法
#### 松弛操作
```
private void relax(int v, int w) {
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

#### 核心部分（松弛所有的边）
```
public void bellmanFord() {
    // 源点的距离为0
    dist[srcIndex] = 0;
    // 从源点开始
    for (int i = 0; i < adjList.size(); i++) {
        // 源点的位置不一定是第一个结点，因此一次遍历不一定能松弛所有的边
        // 例如 dist[MAX_VALUE, MAX_VALUE, MAX_VALUE, ..., 0];
        // 此时源点是最后一个结点，那么前面的全部结点的初始值都是Integer.MAX_VALUE
        // 遍历前面的全部结点时都不会进行松弛操作
        // 因此需要多套一层遍历在外面，确保所有的边都完成松弛操作
        for (int j = 0; j < adjList.size(); j++) {
            ArrayList<AdjListNode> list = adjList.getNodes().get(j).getRoot();
            for (int k = 0; k < list.size(); k++) {
                relax(list.get(k).getIndex(), j, list.get(k).getWeight());
            }
        }
    }
}
```


```
public class BellmanFord<T> {

    // 源点的下标
    private int srcIndex;
    // 源点到每一条边的距离
    private int[] dist;
    private AdjacencyList<T> adjList;

    public BellmanFord(int srcIndex, AdjacencyList<T> adjList) {
        this.srcIndex = srcIndex;
        this.adjList = adjList;
        this.dist = new int[adjList.size()];
        // 初始化源点到其它顶点之间的距离为无穷大
        Arrays.fill(dist, Integer.MAX_VALUE);
    }

    private void relax(int i, int j, int w) {
        // Integer.MAX_VALUE + 任何值都会变成负数
        if (dist[j] == Integer.MAX_VALUE) {
            return;
        }
        if (dist[i] > dist[j] + w) {
            dist[i] = dist[j] + w;
        }
    }

    private boolean isRelax(int i, int j, int w) {
        // Integer.MAX_VALUE + 任何值都会变成负数
        if (dist[j] == Integer.MAX_VALUE) {
            return false;
        }
        return dist[i] > dist[j] + w;
    }

    public void bellmanFord() {
        // 源点的距离为0
        dist[srcIndex] = 0;
        // 从源点开始
        for (int i = 0; i < adjList.size(); i++) {
            // 源点的位置不一定是第一个结点，因此一次遍历不一定能松弛所有的边
            // 例如 dist[MAX_VALUE, MAX_VALUE, MAX_VALUE, ..., 0];
            // 此时源点是最后一个结点，那么前面的全部结点的初始值都是Integer.MAX_VALUE
            // 遍历前面的全部结点时都不会进行松弛操作
            // 因此需要多套一层遍历，确保所有的边都完成松弛操作
            for (int j = 0; j < adjList.size(); j++) {
                ArrayList<AdjListNode> list = adjList.getNodes().get(j).getRoot();
                for (int k = 0; k < list.size(); k++) {
                    relax(list.get(k).getIndex(), j, list.get(k).getWeight());
                }
            }
        }
    }

    private boolean negativeWeightCycleExist() {
        //判定负权环
        //对每个结点的路径更新后，若图中不存在负权环则无法再缩减距离
        //遍历所有的边，若第n次操作仍然可以进行松弛操作，则说明存在负权环
        for (int i = 0; i < adjList.size(); i++) {
            ArrayList<AdjListNode> list = adjList.getNodes().get(i).getRoot();
            for (int j = 0; j < list.size(); j++) {
                if (isRelax(list.get(j).getIndex(), i, list.get(j).getWeight())) {
                    return true;
                }
            }
        }
        return false;
    }

    public void print() {
        if (negativeWeightCycleExist()) {
            System.out.println("存在负权环！");
        } else {
            System.out.print("最短距离： ");
            for (int i = 0; i < dist.length; i++) {
                System.out.print(dist[i] + " ");
            }
            System.out.println();
        }
    }
}
```

### 要点
* **E条边，V个结点，时间复杂度是O(EV)**


