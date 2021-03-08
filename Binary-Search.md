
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