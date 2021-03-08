### 入门链接
[【老九学堂】二分查找法](https://www.bilibili.com/video/BV1LJ411X76n)<br>
[LeetCode算法实战：十分钟彻底搞懂二分查找](https://www.bilibili.com/video/BV1DE411w7hr)

### 图解
<img width="788" alt="binary_search" src="https://user-images.githubusercontent.com/62185825/110278885-1893b780-8013-11eb-96fc-e38856531a15.gif">

### 详解
[二分查找有几种写法？它们的区别是什么？](https://www.zhihu.com/question/36132386)<br>
[详解二分查找算法](https://www.cnblogs.com/kyoner/p/11080078.html)

### 标准写法

### 场景分析：Tutorial分配
**题目**
1. **学生有想要的Tutorial**
2. **每个Tutorial的学生人数不可以超过15人**

**解答**
* **MaxStudents(x) = 如果我们提供x个Tutorials，则返回最多学生的Tutorials中的学生人数**
* **假设MaxStudents(x)已经实现，则只需要通过二分搜索找到最适合的Tutorials的数量即可**
* **输入当前可以分配的最大的Tutorials的数量n**
```
public static int search(int n) {
    begin = 0;
    end = n - 1;
    while begin < end
        mid = begin + (end - begin) / 2;
        if MaxStudents(mid) <= 15
            end = mid;
        else 
            begin = mid + 1;
    return begin;
}
```

### 要点
* **数组必须是有序的**