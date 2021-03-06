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

### 标准写法（简易版拉链法HashMap）
步骤1: 哈希结点HashNode
```
// 一个HashNode包括一对key和value
public class HashNode<K, V> {

    private final K key;
    private V value;

    // 这里使用拉链法，需要使用LinkedList记录下一个结点
    private HashNode<K, V> next;

    public HashNode(K key, V value) {
        this.key = key;
        this.value = value;
    }

    public K getKey() {
        return key;
    }

    public V getValue() {
        return value;
    }

    public void setValue(V value) {
        this.value = value;
    }

    public HashNode<K, V> getNext() {
        return next;
    }

    public void setNext(HashNode<K, V> next) {
        this.next = next;
    }
}
```

步骤2: HashMap **add(), get(), remove()**
```
public class HashMap<K, V> {

    // 定义哈希表扩容的临界值，需要根据实际情况调整
    private final static double CRISIS = 0.7;

    // 定义哈希表的桶数组
    private ArrayList<HashNode<K, V>> bucketArray;
    // 定义哈希表的桶的数量
    private int numBuckets;
    // 定义哈希结点HashNode的数量
    private int size;

    public HashMap() {
        bucketArray = new ArrayList<>();
        // 初始化桶的数量，需要根据实际情况调整
        // 不能设置太小，否则哈希表会一直进行扩容的操作，性能下降
        // 不能设置太大，否则会浪费内存空间
        numBuckets = 10;
        // 初始化哈希结点的数量为0
        size = 0;
        // 初始化桶的值
        for (int i = 0; i < numBuckets; i++) {
            bucketArray.add(null);
        }
    }

    // 根据获取到的key，计算这个key的哈希值
    // 这里的大前提是假设hashCode是唯一的，应该寻找更好的方法给不同的key计算唯一值
    // 使用取模的操作计算这个key应该在哈希表的哪个桶里
    private int getBucketIndex(K key) {
        int hashCode = key.hashCode();
        return hashCode % numBuckets;
    }

    // 添加一个键值对
    public void add(K key, V value) {
        // 获取哪个桶
        int bucketIndex = getBucketIndex(key);
        // 获取当前的这个桶的第一个哈希结点HashNode
        HashNode<K, V> head = bucketArray.get(bucketIndex);
        // 遍历这个链中的全部HashNode，看看是否有相同的key
        // 这里的大前提是假设hashCode是唯一的，应该寻找更好的方法给不同的key计算唯一值
        // 若有，替换这个key的值为新的值
        while (head != null) {
            // 比较两个key用hashCode比较
            if (head.getKey().hashCode() == key.hashCode()) {
                head.setValue(value);
                return;
            }
            head = head.getNext();
        }
        // 若无，把新的值插入该链的头部（头插法）
        head = bucketArray.get(bucketIndex);
        HashNode<K, V> newHashNode = new HashNode<>(key, value);
        newHashNode.setNext(head);
        bucketArray.set(bucketIndex, newHashNode);
        // 哈希结点+1
        size++;
        // 判断当前的哈希结点的数量是否已经占据了70%的桶，需要根据实际情况调整
        if ((1.0 * size) / numBuckets >= CRISIS) {
            generateBiggerBucketArray();
        }
    }

    // 生成一个更大的桶
    private void generateBiggerBucketArray() {
        // 把原来的桶数组临时存放
        ArrayList<HashNode<K, V>> temp = bucketArray;
        bucketArray = new ArrayList<>();
        // 桶的数量扩大一倍
        numBuckets = 2 * numBuckets;
        // 初始化桶的值
        for (int i = 0; i < numBuckets; i++) {
            bucketArray.add(null);
        }
        // 把原来的桶的哈希头结点headNode移动到新的桶
        // 注意位置会改变，因为numBuckets的改变会导致取模的值改变
        for (HashNode<K, V> headNode: temp) {
            while (headNode != null) {
                add(headNode.getKey(), headNode.getValue());
                // 这是个LinkedList，需要移动整个链
                headNode = headNode.getNext();
            }
        }
    }

    // 根据key获取值
    public V get(K key) {
        // 获取哪个桶
        int bucketIndex = getBucketIndex(key);
        // 获取当前的这个桶的第一个哈希结点HashNode
        HashNode<K, V> head = bucketArray.get(bucketIndex);
        // 遍历这个链中的全部HashNode，看看是否有相同的key
        // 这里的大前提是假设hashCode是唯一的，应该寻找更好的方法给不同的key计算唯一值
        // 若有，则返回该值
        while (head != null) {
            // 比较两个key用hashCode比较
            if (head.getKey().hashCode() == key.hashCode()) {
                return head.getValue();
            }
            head = head.getNext();
        }
        // 若无，返回空值
        return null;
    }

    // 根据key删除一个哈希结点
    public V remove(K key) {
        // 获取哪个桶
        int bucketIndex = getBucketIndex(key);
        // 获取当前的这个桶的第一个哈希结点HashNode
        HashNode<K, V> head = bucketArray.get(bucketIndex);
        // LinkedList删除结点的方法（双指针法）
        HashNode<K, V> prev = null;
        // 遍历这个链中的全部HashNode，看看是否有相同的key
        // 这里的大前提是假设hashCode是唯一的，应该寻找更好的方法给不同的key计算唯一值
        // 若有，则跳出循环，并记录当前的结点位置
        while (head != null) {
            // 比较两个key用hashCode比较
            if (head.getKey().hashCode() == key.hashCode()) {
                break;
            }
            prev = head;
            head = head.getNext();
        }
        // 若无，则说明当前的key并没有对应的值，返回空值
        if (head == null) {
            return null;
        }
        // 若prev不为空，说明要删除的值不是桶的第一个值
        if (prev != null) {
            prev.setNext(head.getNext());
        }
        // 若prev为空，说明要删除的值刚好是桶的第一个值
        else {
            bucketArray.set(bucketIndex, head.getNext());
        }
        // 哈希结点-1
        size--;
        // 返回被删除的结点的值
        return head.getValue();
    }

    public int size() {
        return size;
    }

    public boolean isEmpty() {
        return size == 0;
    }
}
```

### Java中HashMap和TreeMap
* HashMap和TreeMap的method都很像，均属于Java集合Map，**但是HashMap没有与顺序相关的method**
* **HashMap是基于哈希表（符号表Symbol Table），TreeMap是基于红黑树（字典树Dictionary）**
* Map<Key, Value>中所有的键值对的类型都是一致，例如Map<Integer, String>代表全部的key都是Integer，全部的value都是String
* 所有的key都不重复，若存在键值对key=1 value="abc"，若再插入key=1 value="def"，原来的值abc就会被覆盖
* **containsValue效率不高，介于O(n)和O(n^2)之间**，更接近于O(n)，取决于key的hash重合度，如果所有的value都分布于单独的key，则复杂度就是O(n)
* **hashMap的get方法中会比较两个key的hash值和比较两个key是否相等**，因此**一定要Override hashCode()和equals()**
```
public V get(Object key) {
    if (key == null) return getForNullKey();
    int hash = hash(key.hashCode());
    for (Entry<K, V> e = table[indexFor(hash, table.length)]; e != null; e = e.next) {
        Object k;
        if (e.hash == hash &&((k = e.key) == key) || key.equals(k)))
            return e.value;
    }
    return null;
}
```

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

### Java Hash Functions
**Integer**
* hashCode始终是32位整数
* 每个32位整数都会获得唯一的hashCode
```
public static int hashCode(int value) {
    return value;
}
```

**Long**
* long是64位，int是32位，而hash值是int类型，因此需要将64位转化为小于等于32位
* 让高位和低位都能够参与到hash运算中，让结果离散
* 核心逻辑：long的hash值是通过将前半段和后半段异或得到的
* [为什么XOR是组合哈希的默认方法？](https://www.imooc.com/wenda/detail/592012)

<img width="500" alt="hash_table" src="https://user-images.githubusercontent.com/62185825/110206394-4d3f2c00-7eb8-11eb-871c-9686a1a3d270.png">

```
public static int hashCode(long value) {
    return (int)(value ^ (value >>> 32));
}
```

**String**
* [科普：为什么 String hashCode 方法选择数字31作为乘子](https://segmentfault.com/a/1190000010799123)
* [为什么Java String哈希乘数为31？](https://juejin.cn/post/6844903683361079309)
* **31是质数，且31 = 2^5 - 1**
```
public static int hashCode(byte[] value) {
    int h = 0;
    int length = value.length >> 1;
    for (int i = 0; i < length; i++) {
        h = 31 * h + getChar(value, i);
    }
    return h;
}
```

### 时间复杂度分析
若n为元素value的总数量，m是桶key的总数量
* 一个元素i被放在一个桶j的概率为**P = 1/m**（元素i只可能被放在其中一个桶j），此时桶j中的元素就会+1
* 一个元素i没有被放在一个桶j的概率**1 - P = 1 - 1/m**，此时桶j中的元素无变化

根据两点分布，可以得到一个元素i在一个桶j的分布列

|| 元素i在桶j | 元素i不在桶j |
| :----: | :----: | :----: |
| 桶j中的元素X | 1 | 0 |
| 概率P | 1/m | 1 - 1/m |

* **一个元素i被放在一个桶j的期望：E(X) = Pr(X == 1) * 1 + Pr(X == 0) * 0 = Pr(X == 1) = 1/m**
* **一个桶中元素的期望（个数）= 对于n个元素，每个元素被放在一个桶中元素的期望（个数）的和 = nE(X) = n/m**
* **n/m是平均每个桶的元素数量，一般情况下n和m不会差很远，可以认为是O(1)**

### 要点
* **哈希表是符号表的一种**
* **key的位置是固定的，不能随意变化**
* **哈希冲突collision是无法避免的**，对于值k1和k2，当h(k1) = h(k2)，就会产生冲突
* 一般假设哈希函数计算的时间复杂度为**cost(h) = O(1)**
* **若n为元素value的总数量，m是桶key的总数量，搜索（插入需要区分头插法还是尾插法）的时间复杂度是O(n/m + cost(h))**
    * **搜索最好和平均的时间复杂度是O(1 + cost(h))，即o(1)；使用拉链法Chaining时，当全部的值都存在同一个key的位置下，最差的时间复杂度是O(n + cost(h))**
    * **插入最好和平均的时间复杂度是O(1 + cost(h))，即o(1)；使用拉链法Chaining时，头插法最坏的时间复杂度是O(1 + cost(h))；尾插法最坏的时间复杂度是O(n + cost(h))**
    * **插入n个元素的期望最高时间复杂度是Θ(logn / loglogn)**，等同于将n个球放进m = n个容器中，容器中最多有多少个球
* **拉链法总空间O(m + n)**
    * 表大小: m
    * 链表大小: n
