# DSU
因为老是忘，所以还是再写写并查集

1.用途：维护若干不相交集合，判断两个元素是否连通/是否在同一集合，以及动态合并集合的问题。

2.基本思想
```cpp
· 把每个集合看成一棵树：

· 每个元素是一个节点；

· 每个节点记录一个 parent，指向父节点；

· 根节点的 parent 指向自己；

· 一棵树代表一个集合，根节点就是集合代表元。
```
例：
```cpp
集合 A：1 -> 2 -> 3，3 是根
集合 B：4 -> 5，5 是根
```
判断 1 和 3 是否同集合：分别找根，得到 3 和 3，相同，所以同集合。

合并集合 A 和 B：让一个根指向另一个根，例如 3 -> 5。

### 朴素算法
```cpp
class DSU
{
private:
    vector<int> parent;
public:
    DSU(int n) : parent(n)
    {
        for (int i = 0; i < n; i++)
            parent[i] = i;
    }

    int find(int x)
    {
        while (parent[x] != x)
            x = parent[x];
        return x;
    }

    void unite(int x, int y)
    {
        int rx = find(x);
        int ry = find(y);
        if (rx != ry)
            parent[rx] = ry;
    }

    bool same(int x, int y)
    {
        return find(x) == find(y);
    }
};
```

### 路径压缩
