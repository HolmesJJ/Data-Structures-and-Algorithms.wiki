

### 详解
[时间复杂度讲解(斐波那契)](https://blog.csdn.net/DR5200/article/details/113787137)
[三种时间复杂度算法求解斐波那契数列](https://zhuanlan.zhihu.com/p/56444434)
[斐波那契时间复杂度和空间复杂度分析](https://blog.csdn.net/liu_zhen_kai/article/details/82630060)

### 标准写法
public static long fibonacci(long number) {
    if ((number == 0) || (number == 1))
        return number;
    else
        return fibonacci(number - 1) + fibonacci(number - 2);
}

### 要点
* **递归版的斐波那契时间复杂度是O(2^n)，空间复杂度（树的高度）是O(n)**