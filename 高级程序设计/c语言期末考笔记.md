# C语言期末 5 大核心考点笔记整理

> 本文档根据全部 20 张手写笔记图片（去重后共 11 页有效笔记）逐字核对、按考点 1 → 5 顺序整理而成。手写代码中的明显笔误或边缘裁切处均已在对应代码块下方注明，方便复习与上机调试。

## 考点总览与编译提示

| 顺序 | 核心考点 | 对应课堂笔记 | 关键知识点 |
| :--- | :--- | :--- | :--- |
| 1 | 求 $n$ 的阶乘 | 第 8 次 | `static` 静态局部变量的生命周期与数值保留 |
| 2 | 汉诺塔 | 第 12 次后半 | 二重递归、全局变量 `c` 计步、引用形参 `int &k` 计递归次数 |
| 3 | 求 DFS 全排列 | 第 11 次末、第 12/13 次 | 多重递归回溯、`malloc` 动态数组、$n=3$ 的 16 次调用追踪 |
| 4 | 求 $n$ 阶行列式 | 第 13 次末、第 14 次 | 按定义展开、DFS 生成列下标全排列、逆序数判断正负号 |
| 5 | 求矩阵相乘 | 独立手写页 | 二维数组降维指针偏移 `*(p + col * i + j)`、三重循环 |

> **编译环境提示**：考点 2、3、4 中使用了 C++ 引用形参语法 `int &k` 来统计递归调用次数，在 Dev-C++ / Visual Studio 等环境上机调试时请保存为 `.cpp` 后缀编译运行（纯 `.c` 模式下需改用指针 `int *k` 与 `(*k)++`）。

## 1. 求 n 的阶乘

### 静态局部变量实现（第 8 次）

利用 `static int f = 1;` 在函数调用结束后不释放空间的特性：当 `k == 1` 时累乘求 $1! \sim n!$，当 `k == 2` 时累除回退输出 $(n-1)! \sim 0!$。

```c
#include <stdio.h>

int factorial(int k, int n)
{
    static int f = 1;
    if (k == 1)
    {
        f = f * n; // == 判断相等运算符（前面使用过）
    }
    else
    {
        f = f / n; // = 赋值运算符
    }
    return f;
}

int main()
{
    int factorial(int k, int n);
    int n, i;
    scanf("%d", &n);
    printf("0! = 1\n");
    for (i = 1; i <= n; i++)
    {
        printf("%d! = %d\n", i, factorial(1, i));
    }
    for (i = n; i >= 1; i--)
    {
        printf("%d! = %d\n", i - 1, factorial(2, i));
    }
}
```

- **核对说明**：
  1. 原笔记中 `factorial` 定义写在 `#include <stdio.h>` 之前，已调整至头文件之后。
  2. 第二个 `for` 循环中原手写漏了字母 `l`（写作 `factoria(2, i)`），已修正为 `factorial(2, i)`。
  3. 第 9 次课程提纲提及“一重递归函数的执行过程（$n!$）”，但本批 20 张图片中未包含一重递归版 `n!` 的手写代码页；如需复习，其核心递推式为 `if (n == 0 || n == 1) return 1; else return n * fact(n - 1);`。

## 2. 汉诺塔

### 二重递归 + 步数与递归次数统计

使用全局变量 `c` 记录移动总步数（在所有函数中可见，程序开始分配空间、结束释放），使用引用形参 `int &k` 统计 `hanoi` 函数总共被递归调用的次数。

```cpp
#include <stdio.h>

int c = 0;

int main()
{
    void hanoi(int n, char x, char y, char z, int &k);
    int n;
    int k = 0;
    scanf("%d", &n);
    hanoi(n, 'a', 'b', 'c', k);
    printf("总共递归调用hanoi函数%d次\n", k);
    // 当所有函数都执行完，流程回来后，执行完时 k 里面的整数就是 hanoi 这个函数递归调用的次数
}

void hanoi(int n, char x, char y, char z, int &k)
{
    k++;
    void move(char x, int n, char z);
    // 递归出口：只剩 1 个盘子时不再递归，直接把 1 号盘从 x 塔移到 z 塔
    if (n == 1)
    {
        move(x, 1, z);
    }
    else
    {
        // 第一步：把上面 n-1 个盘（以 z 塔为辅助）从 x 塔搬到 y 塔，让最大的 n 号盘单独留在 x 塔
        hanoi(n - 1, x, z, y, k);
        // 第二步：把最大的 n 号盘从 x 塔直接移到 z 塔
        move(x, n, z);
        // 第三步：把暂存在 y 塔的 n-1 个盘（以 x 塔为辅助）搬到 z 塔，完成整体移动
        hanoi(n - 1, y, x, z, k);
    }
}

void move(char x, int n, char z)
{
    // c 是全局变量，在函数里面都可以使用：
    // 生命周期：程序刚开始分配空间，程序结束时释放
    // 作用域：从定义行开始一直到文件末尾都可以使用
    printf("第%d步：将%d号盘，从%c塔移到%c塔上。\n", ++c, n, x, z); // ++c 先自增再输出
}
```

- **核对说明**：
  1. 原笔记在 `main()` 结束括号 `}` 下直接写了 `{ k++; ...`，省略了 `void hanoi(int n, char x, char y, char z, int &k)` 函数头行，已按 `main()` 中的声明补全。
  2. `hanoi` 函数体内函数声明原手写漏了字母 `v`（写作 `void moe(...)`），已修正为 `void move(...)`。

## 3. 求 DFS 全排列

题目：求 $0, 1, 2, \dots, n-1$ 的所有全排列。

### 版本一：基础版（带行号与指针知识点批注）

- **动态数组与指针批注**：
  - `int *a;` 中 `int *` 是一种数据类型（指针类型），`a` 是一个指针变量（不是普通整型变量），里面存放一个整型变量的地址（指针），指向一个整型变量数组。
  - `a = (int *)malloc(n * sizeof(int));` 用于动态分配包含 `n` 个整型变量的数组，并将数组首地址存入指针变量 `a`。

```c
#include <stdio.h>
#include <stdlib.h>
int c = 0;

// (003) a 指向的数组里面存放行对应的列下标排列，v 是 a 数组的下标
void DFS(int *a, int v, int *b, int n)
{
    // (004) 每次调用 DFS，v 都有个下标，在本次调用里面就要对 a[v] 进行赋值，
    // 所以函数执行就是确定下面在 a 数组放的值
    int i;
    int e;
    // v == n 说明 0 到 n-1 这几个位置都填满了，即得到一组完整的排列
    if (v == n)
    {
        // 依次输出 a[0] 到 a[n-1]，组成一种全排列
        for (i = 0; i <= n - 1; i++)
        {
            printf("%d", a[i]);
        }
        printf("\n"); // 打印完一组排列后换行
    }
    else
    {
        // 还有位置没填，把数字 e 从 0 到 n-1 逐个拿来尝试填入 a[v]
        for (e = 0; e <= n - 1; e++)
        {
            // b[e] == 0 表示数字 e 还没有被前面的位置用过，才能填入
            if (b[e] == 0)
            {
                a[v] = e;                    // 把数字 e 填到当前位置 a[v]
                b[e] = 1;                    // 标记数字 e 已使用
                DFS(a, v + 1, b, n);         // 递归去填下一个位置 v+1
                b[e] = 0;                    // 回溯：撤销标记，让数字 e 可以被后面的排列再次使用
            }
        }
    }
}

int main()
{
    int n;
    int *a;
    int *b;
    int i;
    scanf("%d", &n);
    a = (int *)malloc(n * sizeof(int));
    b = (int *)malloc(n * sizeof(int));
    for (i = 0; i <= n - 1; i++)
    {
        b[i] = 0;
    }
    DFS(a, 0, b, n);
}
```

### 递归执行过程追踪（$n = 3$，共 16 次调用）

原笔记对 `DFS(a, 0, b, 3)` 进行了完整手工展开，按调用顺序整理如下：

| 调用序号 | 当前层 `v` | 数组 `a` 状态 | 关键分支与结果 |
| :--- | :--- | :--- | :--- |
| 第 1 次 | `v = 0` | `[_, _, _]` | 依次尝试 `e = 0, 1, 2`，分别进入第 2、7、12 次调用 |
| 第 2 次 | `v = 1` | `[0, _, _]` | `e = 0` 跳过；`e = 1` 进入第 3 次，`e = 2` 进入第 5 次 |
| 第 3 次 | `v = 2` | `[0, 1, _]` | `e = 2` 进入第 4 次 |
| 第 4 次 | `v = 3` | `[0, 1, 2]` | `v == n` 为真，**输出 `012`**，返回第 3 次 |
| 第 5 次 | `v = 2` | `[0, 2, _]` | `e = 1` 进入第 6 次 |
| 第 6 次 | `v = 3` | `[0, 2, 1]` | `v == n` 为真，**输出 `021`**，返回第 5 次 |
| 第 7 次 | `v = 1` | `[1, _, _]` | `e = 0` 进入第 8 次，`e = 2` 进入第 10 次 |
| 第 8 次 | `v = 2` | `[1, 0, _]` | `e = 2` 进入第 9 次 |
| 第 9 次 | `v = 3` | `[1, 0, 2]` | `v == n` 为真，**输出 `102`**，返回第 8 次 |
| 第 10 次 | `v = 2` | `[1, 2, _]` | `e = 0` 进入第 11 次 |
| 第 11 次 | `v = 3` | `[1, 2, 0]` | `v == n` 为真，**输出 `120`**，返回第 10 次 |
| 第 12 次 | `v = 1` | `[2, _, _]` | `e = 0` 进入第 13 次，`e = 1` 进入第 15 次 |
| 第 13 次 | `v = 2` | `[2, 0, _]` | `e = 1` 进入第 14 次 |
| 第 14 次 | `v = 3` | `[2, 0, 1]` | `v == n` 为真，**输出 `201`**，返回第 13 次 |
| 第 15 次 | `v = 2` | `[2, 1, _]` | `e = 0` 进入第 16 次 |
| 第 16 次 | `v = 3` | `[2, 1, 0]` | `v == n` 为真，**输出 `210`**，逐层回溯结束 |

- **规律小结**：当 $n = 3$ 时，共输出 $3! = 6$ 组全排列，总递归调用次数为 $1 + 3 + 6 + 6 = 16$ 次。

### 版本二：加强版——统计全排列组数与递归调用次数（第 13 次，11.13）

```cpp
#include <stdio.h>
#include <stdlib.h> // 原笔记手写重复了 stdio.h，已修正为 stdlib.h

int c = 0; // c 是全局变量，用来统计全排列的组数

int main()
{
    void DFS(int *a, int v, int *b, int n, int &k);
    int n;
    int *a;
    int *b;
    int i;
    int k = 0;
    scanf("%d", &n);
    a = (int *)malloc(n * sizeof(int));
    b = (int *)malloc(n * sizeof(int));
    for (i = 0; i <= n - 1; i++)
    {
        b[i] = 0;
    }
    DFS(a, 0, b, n, k);
    printf("总共递归调用DFS函数%d次\n", k);
    // 所有的 DFS 函数递归调用完后，k 里面的整数就是 DFS 递归调用的次数
}

// k 是引用形参，与主函数里面的 k 变量共享存储空间；
// 在函数里面，k++ 就是对主函数里面的 k 变量加 1，用来统计 DFS 递归调用的次数
void DFS(int *a, int v, int *b, int n, int &k)
{
    k++;
    int i;
    int e;
    if (v == n)
    {
        c++;
        printf("第%d组全排列为", c);
        for (i = 0; i <= n - 1; i++)
        {
            printf("%d", a[i]);
        }
        printf("\n");
    }
    else
    {
        for (e = 0; e <= n - 1; e++)
        {
            if (b[e] == 0)
            {
                a[v] = e;
                b[e] = 1;
                DFS(a, v + 1, b, n, k);
                b[e] = 0;
            }
        }
    }
}
```

## 4. 求 n 阶行列式

核心思路：按行列式定义 $D = \sum (-1)^{\tau(a_0 a_1 \dots a_{n-1})} c_{0, a_0} c_{1, a_1} \cdots c_{n-1, a_{n-1}}$，用 DFS 生成所有列下标全排列存入数组 `a`，计算每组元素乘积 `m` 和排列的逆序数 `t`；若 `t` 为奇数则乘以 `-1`，最后累加到全局变量 `s`。

### 版本一：按定义计算行列式的值（基础版）

```c
#include <stdio.h>
#include <stdlib.h>

int n;
int c[20][20];
int s = 0;

void DFS(int *a, int v, int *b, int n)
{
    int i;
    int j;
    int e;
    int t;
    int m;
    if (v == n)
    {
        m = 1;
        j = 0;
        for (i = 0; i <= n - 1; i++)
        {
            m = m * c[j][a[i]];
            j++;
        }

        // 求 a 数组里面保存的全排列的逆序数，放在变量 t 里面（例：0 1 2 4 3 逆序数为 1）
        t = 0;
        for (i = n - 1; i >= 1; i--)
        {
            for (j = 0; j <= i - 1; j++)
            {
                if (a[j] > a[i])
                {
                    t++;
                }
            }
        }

        // 根据变量 t 里面的逆序数判断奇偶，确定变量 m 里面的元素乘积要不要变号
        if (t % 2 == 1)
        {
            m = (-1) * m;
        }

        // 把变量 m 里面的元素乘积（已经考虑过逆序数）加到变量 s 里面
        s = s + m;
    }
    else
    {
        for (e = 0; e <= n - 1; e++)
        {
            if (b[e] == 0)
            {
                a[v] = e;
                b[e] = 1;
                DFS(a, v + 1, b, n);
                b[e] = 0;
            }
        }
    }
}

int main()
{
    int *a;
    int *b;
    int i;
    int j;
    scanf("%d", &n);
    // 利用二重循环输入行列式的各个元素的值
    for (i = 0; i <= n - 1; i++)
    {
        for (j = 0; j <= n - 1; j++)
        {
            scanf("%d", &c[i][j]);
        }
    }

    a = (int *)malloc(n * sizeof(int));
    b = (int *)malloc(n * sizeof(int));
    for (i = 0; i <= n - 1; i++)
    {
        b[i] = 0;
    }

    DFS(a, 0, b, n); // 所有的 DFS 执行完，全局变量 s 里面的值为行列式元素乘积的和（行列式的值）
    printf("%d\n", s);
}
```

- **核对说明（重要防错点）**：
  1. 原笔记版本一中红笔将逆序数判断误写成了 `if (a[j] < a[i]) t++;`（而第 14 次版本二中已正确写为 `if (a[j] > a[i]) t++;`）。因为 `j < i`，前面元素大于后面元素才构成逆序，整理时已统一修正为 `>`。
  2. 原笔记版本一的 `main()` 中漏写了内层 `for (j = 0; j <= n - 1; j++)` 循环行以及最后的 `printf("%d\n", s);`，已根据注释与版本二补全。

### 版本二：带完整递归与计算过程输出版（第 14 次，11.16）

```cpp
#include <stdio.h>
#include <stdlib.h>

int n;
int c[20][20];
int s = 0;
int d = 0;

void DFS(int *a, int v, int *b, int n, int &k)
{
    k++;
    int g;
    g = k;
    printf("（开始）第%d次调用DFS函数\n", g);

    int i;
    int j;
    int e;
    int t;
    int m;
    if (v == n)
    {
        d++;
        printf("第%d组全排列(列下标)为", d);
        for (i = 0; i <= n - 1; i++)
        {
            printf("%d", a[i]);
        }
        printf("\n");

        j = 0;
        m = 1;
        for (i = 0; i <= n - 1; i++)
        {
            m = m * c[j][a[i]];
            j++;
        }
        printf("元素的乘积为%d\n", m);

        t = 0;
        for (i = n - 1; i >= 1; i--)
        {
            for (j = 0; j <= i - 1; j++)
            {
                if (a[j] > a[i])
                {
                    t++; // 例：0 1 2 4 3
                }
            }
        }
        printf("逆序数为%d，", t);

        if (t % 2 == 1)
        {
            m = (-1) * m;
        }
        printf("考虑逆序数后，元素的乘积为%d，", m);

        s = s + m;
        printf("前%d项的和为%d\n", d, s);
    }
    else
    {
        for (e = 0; e <= n - 1; e++)
        {
            if (b[e] == 0)
            {
                a[v] = e;
                b[e] = 1;
                DFS(a, v + 1, b, n, k);
                b[e] = 0;
            }
        }
    }
    printf("（结束）第%d次调用DFS函数\n", g);
}

int main()
{
    void DFS(int *a, int v, int *b, int n, int &k);
    int *a;
    int *b;
    int i;
    int j;
    int k = 0;
    scanf("%d", &n);
    for (i = 0; i <= n - 1; i++)
    {
        for (j = 0; j <= n - 1; j++)
        {
            scanf("%d", &c[i][j]);
        }
    }

    a = (int *)malloc(n * sizeof(int));
    b = (int *)malloc(n * sizeof(int));
    for (i = 0; i <= n - 1; i++)
    {
        b[i] = 0;
    }

    DFS(a, 0, b, n, k);
    printf("行列式的值为%d\n", s);
}
```

#### 运行示例（原笔记末尾附注）

输入 3 阶行列式：

```text
3
1 -5 3
2 0 1
3 1 -1
```

部分执行日志：
- `（开始）第1次调用DFS函数` → `第2次` → `第3次` → `第4次`
- `第1组全排列(列下标)为012`，元素乘积为 `0`，逆序数为 `0`，考虑逆序数后乘积为 `0`，前 1 项的和为 `0`
- `（结束）第4次调用DFS函数` → `（结束）第3次调用DFS函数`
- `（开始）第5次调用DFS函数` → `（开始）第6次调用DFS函数`
- `第2组全排列(列下标)为021`，元素乘积为 `1`，逆序数为 `1`，考虑逆序数后乘积为 `-1`，前 2 项的和为 `-1`
- ……最终输出：`行列式的值为-20`

## 5. 求矩阵相乘

核心思路：将二维数组首元素地址 `&a[0][0]`、`&b[0][0]`、`&c[0][0]` 及各自的行数、列数传入函数，通过一维指针偏移公式 `*(p + column * row_idx + col_idx)` 访问任意元素，完成 $A_{2 \times 3} \times B_{3 \times 2} = C_{2 \times 2}$ 的计算。

```c
#include <stdio.h>

int main()
{
    void MartrixMultiply(int *ap, int arow, int acolumn,
                         int *bp, int brow, int bcolumn,
                         int *cp, int crow, int ccolumn);
    int i, j, k;
    int a[2][3] = {{1, 2, 3}, {4, 5, 6}};
    int b[3][2] = {{1, 2}, {3, 4}, {5, 6}};
    int c[2][2];

    MartrixMultiply(&a[0][0], 2, 3, &b[0][0], 3, 2, &c[0][0], 2, 2);

    for (i = 0; i <= 1; i++)
    {
        for (k = 0; k <= 1; k++)
        {
            printf("%d", c[i][k]);
        }
        printf("\n");
    }
}

void MartrixMultiply(int *ap, int arow, int acolumn,
                     int *bp, int brow, int bcolumn,
                     int *cp, int crow, int ccolumn)
{
    int i, j, k;
    for (i = 0; i <= arow - 1; i++)
    {
        for (k = 0; k <= bcolumn - 1; k++)
        {
            printf("c[%d][%d]:", i, k);
            *(cp + ccolumn * i + k) = 0;
            printf("%d", *(cp + ccolumn * i + k));
            for (j = 0; j <= acolumn - 1; j++)
            {
                *(cp + ccolumn * i + k) += (*(ap + acolumn * i + j)) * (*(bp + bcolumn * j + k));
                printf("%d", *(cp + ccolumn * i + k));
            }
        }
        printf("\n");
    }
}
```

- **核对说明**：
  1. 函数名在原笔记两页均写作 `MartrixMultiply`（多了一个 `r`），已保持与原笔记一致。
  2. `main()` 中函数声明行末与最后两处 `printf` 原手写漏了分号 `;`，已补全。
  3. 函数体内 `*(ap + acolumn * i + j)` 原手写笔误写作 `accolumn`，紧随其后的 `printf` 中 `*(cp + ccolumn * i + k)` 原手写误写为 `j`（若用 `j` 会导致越界），均已修正为正确的 `acolumn` 和 `i`。

## 附录：同批笔记中的配套基础内容

### 附录 A：变量作用域、生命周期与静态关键字（第 7 次，10.19，P190~208；第 8 次补充）

- **局部变量**：函数里面定义的变量，只能在函数里面使用（作用域）；在函数调用刚开始时分配空间，调用结束时释放（生命周期）。
- **全局变量**：在函数外面定义的变量，从定义行开始一直到文件末尾都可以使用。如果函数里面的局部变量与全局变量同名，在函数里面全局变量会被屏蔽掉（函数内使用的是同名局部变量）。全局变量的存储空间在程序刚开始时分配，整个程序结束时释放，生命周期大于局部变量。
- **静态局部变量**：定义局部变量时前面加上 `static`。静态局部变量在编译时分配空间并初始化；第一次调用函数时已有存储空间且值为初始值；函数调用结束时空间不释放、数值仍然存在；下次调用开始时不用重新分配，其数值为上一次调用结束时的数值。
- **使用 `extern` 扩展全局变量的作用域**：
  - 同文件内：若要在全局变量定义行之前使用该全局变量，可用 `extern 全局变量名;` 扩展作用域。
  - 同工程跨文件：要在同工程的另一个文件里使用全局变量，同样用 `extern 全局变量名;` 扩展作用域。
- **静态全局变量**：定义全局变量时前面加上 `static`，只能在本文件里面扩展作用域，避免与其他文件中的全局变量重名。
- **静态函数与非静态函数**：
  - 静态函数：在函数定义前加上 `static`，只能在本文件里面调用，可避免不同文件里的函数命名冲突。
  - 非静态函数：在其他文件里加上函数声明即可调用。

### 附录 B：第 9 次课程提纲

- 行列式计算的三种方法，讲了 hanoi 塔编程。
- 一重递归函数的执行过程（$n!$）。
- 二重递归的执行过程（hanoi 塔编程）。
- 分析多重递归的执行过程（例：求下标 `0 1 2 3 4` 的所有全排列，行列式计算要用到）。

### 附录 C：最大公约数与最小公倍数（第 10 次，10.25）

短除法示例（5040 与 10584）：最大公约数为 $2 \times 2 \times 2 \times 3 \times 3 \times 7 = 504$，最小公倍数为 $105840$。

```c
int MaxSameFactor(int a, int b)
{
    int i;
    int j = 2;
    int abmaxsamefactor = 1;
    int pri[10000];
    int abpri[10000];
    int k; // 原图右侧边缘折痕处被裁切，已根据下文补全

    for (i = 0; i <= 9999; )
    {
        while (isprime(j) == 0)
        {
            j++;
        }
        pri[i] = j;
        i++;
        j++;
    } // 把前面 10000 个素数放在 pri 数组中

    for (i = 0; i <= 9999; i++)
    {
        abpri[i] = 0;
    }

    k = 0;
    while (pri[k] <= a && pri[k] <= b) // 一定要人脑执行这个 while 循环，看懂每个符号含义
    {
        if (a % pri[k] == 0 && b % pri[k] == 0)
        {
            abpri[k]++;
            a = a / pri[k];
            b = b / pri[k];
        } // 总结整个 while 循环整体作用
        else
        {
            k++;
        }
    }

    for (i = 0; i <= k; i++)
    {
        while (abpri[i] != 0)
        {
            abmaxsamefactor = abmaxsamefactor * pri[i];
            abpri[i]--;
        }
    }
    return abmaxsamefactor;
}

int MinCommonMultiple(int a, int b)
{
    int max;
    int min;
    max = MaxSameFactor(a, b);
    min = a * b / max;
    return min;
}
```

### 附录 D：判断素数与合数质因数分解（第 11 次，11.2）

题目：判断一个大于 2 的正整数是素数还是合数；素数输出相关语句，合数表示成素数的乘积（例：`10584是合数，10584=2*2*2*3*3*3*7*7`）。

```c
#include <stdio.h>
#include <math.h>

int isprime(int n)
{
    int flag;
    int i;
    if (n == 1)
    {
        flag = 0;
    }
    else if (n == 2)
    {
        flag = 1;
    }
    else
    {
        flag = 1;
        for (i = 2; i <= sqrt(n); i++)
        {
            if (n % i == 0)
            {
                flag = 0;
                break;
            }
        }
    }
    return flag;
}

int main()
{
    int isprime(int n);
    int n;
    int nresult;
    int prime[1000];
    int nprime[1000];
    int i;
    int k;
    int a;
    // prime[0]...prime[999] 里面存放从小到大的素数，nprime[0]...nprime[999] 存放出现次数

    scanf("%d", &n);
    nresult = isprime(n);
    if (nresult == 1)
    {
        printf("%d是素数\n", n);
    }
    else
    {
        k = 2;
        i = 0;
        while (i <= 999)
        {
            if (isprime(k) == 1)
            {
                prime[i] = k;
                i++;
            }
            k++;
        } // 把前面 1000 个素数放在 prime[0]...prime[999] 里面

        for (i = 0; i <= 999; i++)
        {
            nprime[i] = 0; // 刚开始时，各个素数在因数中出现次数初始化为 0
        }

        a = n;
        i = 0;
        while (a != 1)
        {
            if (a % prime[i] == 0)
            {
                nprime[i]++;
                a = a / prime[i];
            } // 10584 = 2*2*2*3*3*3*7*7
            else
            {
                i++;
            }
        }

        printf("%d是合数，%d=", n, n);
        k = 0;
        while (nprime[k] == 0)
        {
            k++; // 从左到右找第一个在因数中出现的素数的下标
        }
        printf("%d", prime[k]);
        nprime[k]--; // 输出第一个因数，后面因数输出时，前面要加上 *

        for (; k <= i; )
        {
            if (nprime[k] != 0)
            {
                printf("*%d", prime[k]);
                nprime[k]--;
            }
            else
            {
                k++;
            }
        }
        printf("\n");
    }
}
```

## 新增考点：进制转换与二进制补码

### 1. 十进制转八进制

#### 课堂原版（正整数）
```c
#include <stdio.h>

int main()
{
    int i, a, b;
    int o[12]; // 原笔记为 o[8]；32 位 int 最多 11 位八进制，开 12 位更安全
    int k = 0;

    for (k = 0; k < 12; k++)
    {
        o[k] = 0;
    }

    k = 0;
    scanf("%d", &i);
    a = i;
    while (a != 0)
    {
        b = a % 8; // 10 转 8 进制
        o[k] = b;
        k++;
        a = a / 8;
    }

    printf("%d的八进制为：", i);
    for (k--; k >= 0; k--)
    {
        printf("%d", o[k]);
    }
    return 0;
}
```
#### 支持负数与 0（带负号形式）
```c
#include <stdio.h>

int main()
{
    int i;
    int o[12];
    int k = 0;
    unsigned int a;

    scanf("%d", &i);
    printf("%d的八进制为：", i);

    if (i == 0)
    {
        printf("0\n");
        return 0;
    }

    if (i < 0)
    {
        printf("-");
        a = (unsigned int)(-(long long)i);
    }
    else
    {
        a = (unsigned int)i;
    }

    while (a != 0)
    {
        o[k] = a % 8;
        k++;
        a = a / 8;
    }

    for (k--; k >= 0; k--)
    {
        printf("%d", o[k]);
    }
    printf("\n");
    return 0;
}
```

### 2. 十进制转十六进制

```c
#include <stdio.h>

int main()
{
    int x, a, b;
    int o[8];
    int k = 0;

    for (k = 0; k <= 7; k++)
    {
        o[k] = 0;
    }

    k = 0;
    scanf("%d", &x);
    a = x;
    while (a != 0)
    {
        b = a % 16; // 10 转 16 进制，b 为余数
        o[k] = b;
        k++;
        a = a / 16;
    }

    printf("%d的十六进制为：", x);
    for (k--; k >= 0; k--)
    {
        if (o[k] >= 0 && o[k] <= 9)
        {
            printf("%d", o[k]);
        }
        else
        {
            printf("%c", 'a' + o[k] - 10); // 必须用单引号 'a'（原手写误用双引号 "a"）
        }
    }
    printf("\n");
    return 0;
}
```
### 3. 十进制转二进制（32 位补码，支持负数与 -2147483648）

- 最小负数 `-2147483648`（即 `-2147483647 - 1`）不能直接取 `-n`，32 位补码直接为 `o[31] = 1` 其余全 `0`。
- 一般负数先对 `-n` 求二进制原码存入 `o[0..31]`，再从低位 `j = 0` 找到第一个 `o[j] == 1`，将其左边（`j + 1` 到 `31`）全部取反即得 32 位补码。

```c
#include <stdio.h>

int main()
{
    int n, a, b;
    int o[32]; // 转二进制，数组设 32 位
    int i, k;

    for (i = 0; i <= 31; i++)
    {
        o[i] = 0;
    }

    scanf("%d", &n);

    if (n == -2147483647 - 1)
    {
        o[31] = 1; // -2147483648 的 32 位补码
    }
    else
    {
        if (n < 0)
            a = -n;
        else
            a = n;

        i = 0;
        while (a != 0)
        {
            b = a % 2;
            o[i] = b;
            a = a / 2;
            i++;
        }

        if (n < 0)
        {
            int j = 0;
            while (j <= 31 && o[j] == 0)
                j++;
            for (int m = j + 1; m <= 31; m++)
                o[m] = 1 - o[m];
        }
    }

    for (k = 31; k >= 0; k--)
    {
        printf("%d", o[k]); // 原手写误作 o[i]
        if (k % 8 == 0 && k != 0) // 原手写漏了 == 0
        {
            printf(" ");
        }
    }
    printf("\n");
    return 0;
}
```
### 4. 二进制补码转十进制

#### 方法一：位权展开法（最高位权值为 -2^(L-1)）
```c
#include <stdio.h>
#include <string.h>

long long binComplementToDec(const char *s)
{
    int len = strlen(s);
    long long high = 0;
    long long low = 0;

    if (s[0] == '1')
        high = -(1LL << (len - 1)); // 必须写 1LL 防 32 位溢出

    for (int i = 1; i < len; i++)
    {
        low = low * 2 + (s[i] - '0');
    }

    return high + low;
}

int main()
{
    char s[65];
    scanf("%s", s);
    printf("%lld\n", binComplementToDec(s));
    return 0;
}
```

#### 方法二：按定义还原法（负数从右找第一个 1，左边全取反）
```c
#include <stdio.h>
#include <string.h>

int main()
{
    char s[65];
    scanf("%s", s);
    int len = strlen(s);

    if (s[0] == '0')
    {
        long long ans = 0;
        for (int i = 0; i < len; i++)
            ans = ans * 2 + (s[i] - '0');
        printf("%lld\n", ans);
    }
    else
    {
        int j = len - 1;
        while (j >= 0 && s[j] == '0')
            j--;
        for (int m = j - 1; m >= 0; m--)
            s[m] = (s[m] == '0') ? '1' : '0';

        long long mag = 0;
        for (int i = 0; i < len; i++)
            mag = mag * 2 + (s[i] - '0');
        printf("-%lld\n", mag);
    }
    return 0;
}
```
