### 入门链接
[5分钟学会最经典的数据结构哈希表](https://www.bilibili.com/video/BV1cX4y1K7Tk)<br>
[带你快速理解 哈希表（散列表）的运作原理](https://www.bilibili.com/video/BV1MC4y1p7rP)<br>
[9-4 哈希表](https://www.bilibili.com/video/BV11W41187eR)<br>
[哈希表HashMap【数据结构和算法入门6】](https://www.bilibili.com/video/BV1si4y1b7Rs)

### 图解（拉链法Chaining 和 开放寻址法Open Addressing）
<img width="788" alt="hash_table" src="https://user-images.githubusercontent.com/62185825/108453034-95e5cb00-72a4-11eb-924e-8b0edad6674a.jpg"><br>
<img width="788" alt="hash_table" src="https://user-images.githubusercontent.com/62185825/108452937-66cf5980-72a4-11eb-8507-014029252731.jpg">

### 详解
[数据结构 Hash表（哈希表）](https://blog.csdn.net/u011109881/article/details/80379505)<br>
[哈希表（散列表）原理详解](https://blog.csdn.net/duan19920101/article/details/51579136/)<br>
[散列表（哈希表）及其存储结构和特点详解](http://data.biancheng.net/view/107.html)<br>
[互联网公司面试经——你不得不知道的哈希表](https://www.cnblogs.com/hunternet/p/11324945.html)<br>
[Hash时取模一定要模质数吗](https://www.zhihu.com/question/20806796)<br>
[哈希表中数组的容量为什么是质数](https://blog.csdn.net/Mark2When/article/details/71076416)

### 标准写法


### Java中HashMap和TreeMap

* HashMap和TreeMap的method都很像，均属于Java集合Map，**但是HashMap没有与顺序相关的method**
* **HashMap是基于哈希表（符号表Symbol Table），TreeMap是基于红黑树（字典树Dictionary）**
* Map<Key, Value>中所有的键值对的类型都是一致，例如Map<Integer, String>代表全部的key都是Integer，全部的value都是String
* 所有的key都不重复，若存在键值对key=1 value="abc"，若再插入key=1 value="def"，原来的值abc就会被覆盖
* **containsValue效率不高，介于O(n)和O(n^2)之间**，更接近于O(n)，取决于key的hash重合度，如果所有的value都分布于单独的key，则复杂度就是O(n)

| HashMap | TreeMap |
| :----: | :----: |
| containsKey | containsKey |
| containsValue | containsValue |
| entrySet | entrySet |
| get | get |
| isEmpty | isEmpty |
| keySet | keySet |
| put | put |
| putAll | putAll |
| remove | remove |
| values | values |
|| ceilingEntry |
|| ceilingKey |
|| descendingKeySet |
|| firstEntry |
|| firstKey |
|| floorEntry |
|| floorKey |
|| headMap |
|| higherEntry |
|| higherKey |
|| ...(and more) |

[TreeMap和HashMap的区别](https://blog.csdn.net/qq_41672180/article/details/97122462)<br>
[HashMap与TreeMap的应用与区别](https://blog.csdn.net/IT_ZJYANG/article/details/51867143)<br>
[HashMap和TreeMap区别详解以及底层实现](https://blog.csdn.net/xlgen157387/article/details/47907721)<br>
[Java TreeMap](http://www.yiidian.com/java-collection/java-treemap.html)<br>
[Java HashMap](http://www.yiidian.com/java-collection/java-hashmap.html)

### 要点
1. **哈希表是符号表的一种**
2. **哈希冲突collision是无法避免的**，对于值k1和k2，当h(k1) = h(k2)，就会产生冲突
3. 一般假设哈希函数计算的时间复杂度为**cost(h) = O(1)**
4. **搜索最好和平均的时间复杂度是O(1 + cost(h))；使用拉链法Chaining时，当全部的值都存在同一个key的位置下，最差的时间复杂度是O(n + cost(h))**
5. **插入最好和平均的时间复杂度是O(1 + cost(h))，使用拉链法Chaining时，头插法最坏的时间复杂度是O(1 + cost(h))；尾插法最坏的时间复杂度是O(n + cost(h))**
