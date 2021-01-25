### 入门链接
[Bubble Sort Tutorial 1](https://www.bilibili.com/video/BV1QE411c7cW)<br>
[Bubble Sort Tutorial 2](https://www.bilibili.com/video/BV13J411L72U)

### 详解
[重点](https://blog.csdn.net/guoweimelon/article/details/50902597)<br>

### 标准写法

步骤1: 元素交换
```

public static void bubbleSort(int[] arr) {
    int temp = 0;
    
    temp = arr[j];
    arr[j] = arr[j + 1];
    arr[j + 1] = temp;
}
```

步骤2: 两层循环
* 外层循环：需要比较的轮数，把N个数进行N-1轮排序
* 内层循环：在当前轮中，遍历每一个元素并比较
```
public static void bubbleSort(int[] arr) {
    int temp = 0;

    for (int i = 0; i < len - 1; i++) {
        for (int j = 0; j < len - 1; j++) {
            if (arr[j] > arr[j + 1]) {
	        temp = arr[j];
	        arr[j] = arr[j + 1];
	        arr[j + 1] = temp;
	    }
        }
    }
}
```

步骤3: 优化
```
public static void bubbleSort(int[] arr) {
    int temp = 0;
    boolean change = false;

    for (int i = 0; i < len - 1; i++) {
        // 每一轮都能够确认一个元素（降序是从前往后，升序是从后往前）的位置
        // 因此，每进行一轮，内层循环都能减少一次遍历
        // 若没有进行过交换，证明序列已经有序，不必继续进行下去
        for (int j = 0; j < len - 1 - i && change; j++) {
            change = false;
            if (arr[j] > arr[j + 1]) {
	        temp = arr[j];
	        arr[j] = arr[j + 1];
	        arr[j + 1] = temp;
                change = true;
	    }
        }
    }
}				
```

### 要点
* 把N个数进行N-1轮排序，注意是"轮"
* 既可以升序排序，也可以降序排序，把if中的交换两个数的条件 `a[j] > a[j + 1]` 改为 `a[j] < a[j + 1]` 即可