### 入门链接
[优先队列PriorityQueue，堆Heap【数据结构和算法入门8】](https://www.bilibili.com/video/BV1ti4y1879c)<br>
[二叉堆（前半段）](https://www.bilibili.com/video/BV1Eb41147dK)<br>
[二叉堆（前半段）](https://www.bilibili.com/video/BV1vt4y1y7wR)<br>
[二叉堆（前半段）](https://www.bilibili.com/video/BV11t4y1r79L)

### 图解

### 详解
[什么是优先队列？](https://blog.csdn.net/hyb612/article/details/90620517)<br>
[Priority Queue：Intro(簡介)](http://alrightchiu.github.io/SecondRound/priority-queueintrojian-jie.html)<br>
[漫画：什么是二叉堆？](https://mp.weixin.qq.com/s?__biz=MzIxMjE5MTE1Nw==&mid=2653195207&idx=2&sn=12689c6c1a92e7ec3cce4d423019ec2a&chksm=8c99f91dbbee700b8e760d06b27582037ab0713295dacf2b5a7a7f954c0032fe860aa0bf8b74)<br>

### 优先队列的实现方式和时间复杂度
| | 已排序数组 | 未排序数组 | AVL树 | 斐波那契堆 |
| :----: | :----: | :----: | :----: | :----: |
| 插入insert | O(n) | O(1) | O(logn) |||
| 查找最大extractMax | O(1) | O(n) | O(logn) ||
| 删除最小deleteMin | O(1) | O(n) | O(logn) ||
| 包含contains | O(1) | O(n) | O(logn) ||
| 降权decreaseKey | O(n) | O(1) | O(logn) ||

构建堆
一边插入一边做堆化，或全部插入，再做堆化，详见上面的两个视频