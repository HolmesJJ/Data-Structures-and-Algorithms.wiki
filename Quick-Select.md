### 找到n个未排序的数中第k大的数

### 传统方法1
1. 排序
2. 返回第k大的数
* 时间复杂度为O(nlogn + k)

### 传统方法2
<img width="350" alt="bubble_sort" src="https://user-images.githubusercontent.com/62185825/109105183-5ae20c80-7768-11eb-9290-82b1b671f88e.png">

1. 遍历数组，储存在遍历过程中遇到的前k大的数
2. 返回第k大的数
* 时间复杂度为O(nk)
