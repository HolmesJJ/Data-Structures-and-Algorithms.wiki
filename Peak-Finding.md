### 题目
**峰值元素是指其值大于左右相邻值的元素**。给你一个输入数组nums，找到峰值元素并返回其索引。**数组可能包含多个峰值**，在这种情况下，返回**任何一个峰值**所在位置即可。

### 详解
[寻找峰值 -- 力扣](https://leetcode-cn.com/problems/find-peak-element/)<br>

### 标准写法
```
public class Solution {
    public int findPeakElement(int[] nums) {
        for (int i = 0; i < nums.length - 1; i++) {
            if (nums[i] > nums[i + 1])
                return i;
        }
        return nums.length - 1;
    }
}
```

```
public int findPeakElement(int[] arr) {
    return search(arr, 0, arr.length - 1);
}

public int search(int[] arr, int low, int high) {
    // 为什么不是low > high?
    // 因为下面不是mid - 1，肯定会出现low == high的情况
    if (low == high) {
        return low;
    }
    int mid = low + (high - low) / 2;
    // 下坡
    if (arr[mid] > arr[mid + 1]) {
        return search(arr, low, mid);
    }
    // 上坡
    else {
        return search(arr, mid + 1, high);
    }
}
```