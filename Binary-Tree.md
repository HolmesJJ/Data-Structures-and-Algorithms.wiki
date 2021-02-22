### 详解
[树的层次遍历](https://blog.csdn.net/tianjindong0804/article/details/87359564)

### 标准写法

步骤1: 定义Tree的接口，即Tree应该有的功能
```
public interface Tree<T> {

    /**
     * 判空
     * @return
     */
    boolean isEmpty();

    /**
     * 二叉树的结点个数
     * @return
     */
    int size();

    /**
     * 返回二叉树的高度或者深度,即结点的最大层次
     * @return
     */
    int height();

    /**
     * 先序遍历
     */
    String preOrder();

    /**
     * 中序遍历
     */
    String inOrder();

    /**
     * 后序遍历
     */
    String postOrder();

    /**
     * 层次遍历
     */
    String levelOrder();

    /**
     * 将data 插入
     * @return
     */
    void insert(T data);

    /**
     * 删除
     */
    void remove(T data);

    /**
     * 查找最大值
     * @return
     */
    T findMin();

    /**
     * 查找最小值
     * @return
     */
    T findMax();

    /**
     * 根据值找到结点
     * @param data
     * @return
     */
    BinaryNode findNode(T data);

    /**
     * 是否包含某个值
     * @param data
     * @return
     */
    boolean contains(T data) throws Exception;

    /**
     * 清空
     */
    void clear();
}
```

步骤2: 定义Binary Tree的结点Note
```
public class BinaryNode<T> {

    // 左子结点
    public BinaryNode<T> left;

    // 右子结点
    public BinaryNode<T> right;

    public T data;

    // 定义一个结点，包括值和它的左右子结点
    public BinaryNode(T data, BinaryNode<T> left, BinaryNode<T> right) {
        this.data = data;
        this.left = left;
        this.right = right;
    }

    // 定义一个没有左右子结点的结点
    public BinaryNode(T data) {
        this(data, null, null);
    }

    /**
     * 判断是否为叶子结点
     * @return
     */
    public boolean isLeaf() {
        return this.left == null && this.right == null;
    }
}
```

### 要点
* **具有n个节点的完全二叉树的深度为log2(n) + 1**