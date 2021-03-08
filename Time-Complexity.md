### 入门链接
[小学生也能看懂的时间复杂度（大概吧）](https://www.bilibili.com/video/BV1nE411x7qP)<br>
[时间复杂度和空间复杂度，大O表示法【数据结构和算法入门2】](https://www.bilibili.com/video/BV14j411f7DJ)

### 图解
<img width="518" alt="time-complexity" src="https://user-images.githubusercontent.com/62185825/108964582-9c19e400-76b6-11eb-8110-6b786974c7c9.jpeg">
<img width="270" alt="time-complexity" src="https://user-images.githubusercontent.com/62185825/110247109-75588900-7fa5-11eb-9961-896cd1e95b5b.png">

### 详解
[渐近符号 Asymptotic Notation](https://zhuanlan.zhihu.com/p/40151536)<br>
[算法导论------递归算法的时间复杂度求解](https://blog.csdn.net/so_geili/article/details/53444816)<br>
[何为多项式地大于（小于）](https://bbs.csdn.net/topics/300051223)<br>
[【计算机科学】如何计算时间复杂度(Recursion tree & Master method)](https://www.bilibili.com/video/BV1sE411Z71P)<br>
[巧用公式法快速求解时间复杂度](https://www.bilibili.com/video/BV1fi4y1M7Dv)<br>
[所有的递归算法空间复杂度都是O(n)吗?](https://www.zhihu.com/question/34966480)

### 大O标记法Upper Bound
**定义：若存在一个常数c > 0和n0 > 0，对于任意的n > n0，使得T(n) <= cf(n)，则可得到T(n) = O(f(n))**

<img width="350" alt="time-complexity" src="https://user-images.githubusercontent.com/62185825/110245345-a1700c00-7f9d-11eb-845a-0f817833d70e.png">
<img width="350" alt="time-complexity" src="https://user-images.githubusercontent.com/62185825/110245360-ab920a80-7f9d-11eb-863e-9c61e14c294f.png">

| T(n) | f(n) | big-O |
| :----: | :----: | :----: |
| T(n) = 1000n | f(n) = n | T(n) = O(n) |
| T(n) = 1000n | f(n) = n^2 | T(n) = O(n^2) |
| T(n) = n^2 | f(n) = n | T(n) ≠ O(n) |
| T(n) = 13n^2 + n | f(n) = n^2 | T(n) = O(^2) |

### 大Ω标记法Lower Bound
**定义：若存在一个常数c > 0和n0 > 0，对于任意的n > n0，使得T(n) >= cf(n)，则可得到T(n) = Ω(f(n))**

<img width="350" alt="time-complexity" src="https://user-images.githubusercontent.com/62185825/110245603-ee081700-7f9e-11eb-8987-d11e07bd919d.png">

| T(n) | big-Ω |
| :----: | :----: |
| T(n) = 1000n | T(n) = Ω(1) |
| T(n) = n | T(n) = Ω(n) |
| T(n) = n^2 | T(n) = Ω(n) |
| T(n) = 13n^2 + n | T(n) = Ω(n^2) |

### 大θ标记法
**定义：当且仅当T(n) = O(f(n))和T(n) = Ω(f(n))，可得T(n) = θ(f(n))**

<img width="350" alt="time-complexity" src="https://user-images.githubusercontent.com/62185825/110246912-8d7bd880-7fa4-11eb-92a7-40fb1235426d.png">

| T(n) | big-θ |
| :----: | :----: |
| T(n) = 1000n | T(n) = θ(n) |
| T(n) = n | T(n) ≠ θ(1) |
| T(n) = n^2 | T(n) = θ(n^2) |
| T(n) = 13n^3 | T(n) ≠ Ω(n^2) |

### T(n)递归式
#### 替换法推导
> **T(1) = 1**<br>
> **T(n) = 3T(n/3) + 3n**<br><br>
> **T(n/2) = 3^2 * T(n/3^2) + 3 * 2n = 9T(n/9) + 6n**<br>
> **T(n/2) = 3^3 * T(n/3^3) + 3 * 3n = 27T(n/27) + 9n**<br>
> ...<br>
> **T(n) = 3^k * T(n/3^k) + 3kn**<br><br>
> **设 n = 3^k**<br>
> **得 k = log3n** (3是底数)<br>
> **T(n) = n * T(1) + 3log3n * n**<br>
> **T(n) = n * (1 + 3log3n)**<br><br>
> **T(n) = O(nlogn)**

#### 主定理Master Theorem
[主定理（Master Theorem）与时间复杂度](https://blog.csdn.net/lanchunhui/article/details/52451362)<br>
[主定理 Master Theorem](https://zhuanlan.zhihu.com/p/100531135)<br>
[Master—Theorem 主定理的证明和使用](https://blog.csdn.net/jmh1996/article/details/82827579)

#### 求解递归方程：T(n) = 3T(n/3) + 3n
<img width="350" alt="time-complexity" src="https://user-images.githubusercontent.com/62185825/109027880-36504b00-76fc-11eb-827a-ee97d69740f9.png">

#### 求解递归方程：T(n) = 3T(n/3) + 2n^2
<img width="788" alt="time-complexity" src="https://user-images.githubusercontent.com/62185825/109028121-744d6f00-76fc-11eb-9784-df3c46905c27.png">

#### 求解递归方程：T(n) = 8T(n/2) + 3n^2
<img width="788" alt="time-complexity" src="https://user-images.githubusercontent.com/62185825/109028819-2b49ea80-76fd-11eb-8dbb-d6070a2391bd.png">

#### 求解递归方程：T(n) = 4(T(n/2)) + n^2*logn
<img width="788" alt="time-complexity" src="https://user-images.githubusercontent.com/62185825/109028962-50d6f400-76fd-11eb-9dd0-589a31a563f4.png">

* [解析1](https://wenku.baidu.com/view/a3c5014633687e21af45a989.html)<br>
* [解析2](https://stackoverflow.com/questions/44231116/is-complexity-ologn-logn-2-logn-4-logn-8-log2-olog)

### 不同数据结构搜索和扫描数据的时间复杂度
|| **Array速度最快（理论上没有区别，但是经验所得）** | Linked List | Red-black Tree |
| :----: | :----: | :----: | :----: |
| 扫描全部数据 | O(n) | O(n) | O(n) |
| 搜索 | 二分搜索O(logn) | O(n) | O(logn) |

### 读取有n个字符的文件
传统方法：<br>
<img width="788" alt="time-complexity" src="https://user-images.githubusercontent.com/62185825/109103498-f1f99500-7765-11eb-9fbd-c89d4d99659e.png"><br>
运行`textFile = textFile + c`时
1. 创建一个临时字符串
2. **复制textFile到新的字符串（复制k个字符的字符串要O(k)）**
3. 把c添加到字符串
4. 重新分配textFile的指针指向新的字符串

具体的时间复杂度为：1 + 2 + 3 + 4 + 5 + ... + n = n(n + 2)/2 = **O(n^2)**

改进方法：（用数组装字符）<br>
<img width="788" alt="time-complexity" src="https://user-images.githubusercontent.com/62185825/109103502-f3c35880-7765-11eb-9618-bf3451964aa6.png">

### 要点
* **若T(n)是一个k次多项式，可得T(n) = O(n^k)**
* **若T(n) = O(f(n))和S(n) = O(g(n))，可得T(n) + S(n) = O(f(n) + g(n))**
* **若T(n) = O(f(n))和S(n) = O(g(n))，可得T(n) * S(n) = O(f(n) * g(n))**
* **log(n!) = O(nlogn)**<br>
    <img width="250" alt="time-complexity" src="https://user-images.githubusercontent.com/62185825/110247299-81911600-7fa6-11eb-804c-f5d06ab85cd1.png">
