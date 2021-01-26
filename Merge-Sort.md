### 入门链接
[归并排序算法讲解](https://www.bilibili.com/video/BV1et411N7Ac)<br>
[归并排序](https://www.bilibili.com/video/BV1Ax411U7Xx)

### 图解
<img width="788" alt="merge_sort" src="https://user-images.githubusercontent.com/62185825/105728817-86a28480-5f67-11eb-926b-42cb13b9dae9.gif">

### 详解
[图解排序算法（四）之归并排序](https://www.cnblogs.com/chengxiao/p/6194356.html)<br>
[[图解] 归并排序](https://www.jianshu.com/p/33cffa1ce613)<br>
[【算法】排序算法之归并排序](https://zhuanlan.zhihu.com/p/124356219)<br>
[归并排序详解（MergeSort）递归和非递归实现](https://www.imooc.com/article/15477)

### 标准写法（递归版本 自上而下）


步骤1: 归并排序的核心，把一个**前半部分和后半部分都有序的数组**切分成两半
```
public static void merge(int[] arr, int left, int middle, int right) {
    // 例：2, 24, 44, 45, 56, 37, 44, 50, 61, 66
    // leftArr = [2, 24, 44, 45, 56], rightArr = [37, 44, 50, 61, 66]
    // 例：2, 24, 44, 45, 56, 71, 37, 44, 50, 61, 66
    // leftSize = [2, 24, 44, 45, 56, 71], rightSize = [37, 44, 50, 61, 66]
    // fullSize = leftSize + rightSize 
    // = middle - left + 1 + right - middle = right - left + 1
    // 别忘了 + 1
    int leftSize = middle - left + 1;
    int rightSize = right - middle;
    int[] leftArr = new int[leftSize];
    int[] rightArr = new int[rightSize];

    for (int i = 0; i < leftSize; i++) {
        leftArr[i] = arr[i];
    }

    for (int i = 0; i < rightSize; i++) {
        rightArr[i] = arr[leftSize + i];
    }
}
```

