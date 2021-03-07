### 图解
<img width="350" alt="hash_table" src="https://user-images.githubusercontent.com/62185825/110229948-07ca3f80-7f48-11eb-959a-c9dd38cfebf0.png">
<img width="350" alt="hash_table" src="https://user-images.githubusercontent.com/62185825/110229959-2b8d8580-7f48-11eb-915e-d194e8caddad.png">

### 详解
[平摊分析概念以及知识点](https://blog.csdn.net/yalishadaa/article/details/54926792)<br>
[平摊分析](https://www.cnblogs.com/lwp-nicol/p/14001159.html)<br>
[关于平摊分析、表的扩增、势能分析初步理解](https://www.jianshu.com/p/cfa2d999fc2f)

### 要点
* **定义：若k次操作的总开销<=kT(n)，则平摊开销是T(n)**
    * 注意：**平摊Amortized ≠ 平均Average**，平摊分析时间与传统分析方法的平均情况下时间不同，它是最坏情况下的平均时间