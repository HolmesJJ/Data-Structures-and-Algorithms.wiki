### 入门链接
[5分钟搞定插入排序法](https://www.bilibili.com/video/BV1Mz411B7bb)<br>
[演算法 -- 六種排序法之二：插入排序法（insertion sort）](https://youtu.be/DfloPvgptJA)

### 图解
<img width="788" alt="insertion_sort" src="https://user-images.githubusercontent.com/62185825/105727976-9a012000-5f66-11eb-831c-6f0bfa88a858.gif">

### 详解
[插入排序--直接插入排序](https://www.jianshu.com/p/7cf0656e76dd)<br>
[插入排序（图解）](https://blog.csdn.net/qq_33289077/article/details/90370899)<br>
[插入排序及时间复杂度分析](https://blog.csdn.net/sky_jiangcheng/article/details/81104310)

### 标准写法
步骤1: 两层循环
* 外层循环：需要比较的轮数，从第二个数开始，把N个数进行N-1轮排序，当前轮的元素记作n
* 内层循环：在当前轮中，遍历该轮元素n前的每一个元素并比较
```
public static void insertionSort(int[] arr) {

    for (int i = 1; i < arr.length; i++) {
        for (int j = i; j >= 0; j--) {

        }
    }
}
```

步骤2: 移动元素并交换
```
public static void insertionSort(int[] arr) {

    int temp = 0;

    for (int i = 1; i < arr.length; i++) {
        // 记录当前轮的元素
        temp = arr[i];
        for (int j = i; j >= 0; j--) {
            if (j > 0 && arr[j - 1] > temp) {
                // 把元素往后移动一个位置
                arr[j] = arr[j - 1];
            } else {
                // 移动结束后，或到第一个元素后，前面记录的值覆盖到移动结束后的位置
                arr[j] = temp;
                break;
            }
        }
    }
}
```

### 要点
* 把N个数进行N-1轮排序，注意是"轮"
* 既可以升序排序，也可以降序排序，把if中的交换两个数的条件 `arr[j - 1] > temp` 改为 `arr[j - 1] < temp` 即可
* **最好时间复杂度是O(n)：已排好序；平均时间复杂度是O(n^2)；最坏时间复杂度是O(n^2)：倒序**
* **空间复杂度O(1)**