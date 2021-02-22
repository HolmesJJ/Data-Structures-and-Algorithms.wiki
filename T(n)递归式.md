### 替换法推导
> **T(1) = 1**<br>
> **T(n) = 3T(n/3) + 3n**<br><br>
> **T(n/2) = 3^2 * T(n/3^2) + 3 * 2n = 9T(n/9) + 6n**<br>
> **T(n/2) = 3^3 * T(n/3^3) + 3 * 3n = 27T(n/27) + 9n**<br>
> ...<br>
> **T(n) = 3^k * T(n/3^k) + 3kn**<br><br>
> **设 n = 3^k**<br>
> **得 k = log3n**<br>
> **T(n) = n * T(1) + 3log3n * n**<br>
> **T(n) = n * (1 + 3log3n)**<br><br>
> **T(n) = O(nlogn)**

**求解递归方程：T(n) = 4(T(n/2)) + n^2*logn**

[解析1](https://wenku.baidu.com/view/a3c5014633687e21af45a989.html)<br>
[解析2](https://stackoverflow.com/questions/44231116/is-complexity-ologn-logn-2-logn-4-logn-8-log2-olog)