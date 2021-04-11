### 入门链接
[优先队列PriorityQueue，堆Heap【数据结构和算法入门8】](https://www.bilibili.com/video/BV1ti4y1879c)

### 详解
[什么是优先队列？](https://blog.csdn.net/hyb612/article/details/90620517)<br>
[Priority Queue：Intro(簡介)](http://alrightchiu.github.io/SecondRound/priority-queueintrojian-jie.html)<br>

### 优先队列的实现方式和时间复杂度
| | 已排序数组 | 未排序数组 | AVL树 | 斐波那契堆 |
| :----: | :----: | :----: | :----: | :----: |
| 插入insert | O(n) | O(1) | O(logn) |||
| 查找最大extractMax | O(1) | O(n) | O(logn) ||
| 删除最小deleteMin | O(1) | O(n) | O(logn) ||
| 包含contains | O(1) | O(n) | O(logn) ||
| 降权decreaseKey | O(n) | O(1) | O(logn) ||

