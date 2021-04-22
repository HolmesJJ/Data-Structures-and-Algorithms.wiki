### 入门链接
[【算法】最短路径查找—Dijkstra算法](https://www.bilibili.com/video/BV1zz4y1m7Nq)<br>
[Dijkstra(迪杰斯特拉)算法理解](https://www.bilibili.com/video/BV1QK411V7V4)<br>
[图论-轻松上手-Dijkstra（迪杰斯特拉）算法演示](https://www.bilibili.com/video/BV1KA411t74k)<br>
[图论最短距离(Shortest Path)算法动画演示-Dijkstra(迪杰斯特拉)和Floyd(弗洛伊德)](https://www.bilibili.com/video/BV1q4411M7r9)

### 详解
[【数据结构】图（最短路径Dijkstra算法）的JAVA代码实现](https://blog.csdn.net/qq_38410730/article/details/79587768)

### 使用条件
* **所有的边权 >= 0**
* 解释：Dijkstra算法可以很好地解决**无负权图**的最短路径问题，但如果出现了负权边，Dijkstra算法就会失效。例如下图中，若A为源点，首先会将点B和点C的dis值变为-1和1，接着由于点B的dist值最小，因此用点B去更新其未访问的邻接点(虽然并没有)。在这之后点B标记为已访问，于是将无法被从点C出发的边CB更新，因此最后dist(B)就是-1，但显然A到B的最短路径应该是A -> C -> B，即-4。

<img width="350" alt="graph" src="https://user-images.githubusercontent.com/62185825/115515598-e2a34d80-a2b7-11eb-9da6-f36afb09bc7d.png">

### 标准写法
```
public class AdjacencyList<T> {

    private ArrayList<Node<T>> nodes;

    // 结点v的数量
    public AdjacencyList(ArrayList<Node<T>> nodes) {
        this.nodes = nodes;
    }

    public int size() {
        return nodes.size();
    }

    // 在下标为i的结点v和在下标为j的结点w之间添加一条边，权重为w
    public void addEdge(int i, int j, int w) {
        nodes.get(i).add(j, w);
    }

    // 在下标为i的结点v和在下标为j的结点w之间移除一条边
    public void removeEdge(int i, int j) {
        nodes.get(i).remove(j);
    }

    public ArrayList<Node<T>> getNodes() {
        return nodes;
    }

    public void print() {
        for (Node<T> node : nodes) {
            System.out.println("这是顶点: " + node.getData() + " 的链表: ");
            for (int j = 0; j < node.size() - 1; j++) {
                System.out.print(nodes.get(node.getRoot().get(j).getIndex()).getData() + " -> ");
            }
            if (node.size() > 0) {
                System.out.print(nodes.get(node.getRoot().get(node.size() - 1).getIndex()).getData());
            }
            System.out.println();
        }
    }
}
```

### 要点
* 维护一个集合，每次需要找到最小的距离，优先队列或AVL树搜索的时间复杂度是0(logn)
* E条边，V个结点，时间复杂度是