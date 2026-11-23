# 3 XForm

!!! info "说明"

    1. 本文档仅涉及部分内容，仅可用于复习重点知识
    2. 本文档由 AI 生成

## 1 Transformations

**变换（transformation）** 是计算物体新位置的运算过程，用途有两类：

- 修改物体的位置、朝向、大小（建模）
- 把物体从一个坐标系 **映射** 到另一个坐标系（观察）

==所有物体最终都由点表示，所以只需知道如何变换点==；顶点变换之后，由它连成的边与面自然跟着变换（这正是 ch1 中仿射变换保直线的结论）

### 1.1 Translation

平移是 **刚体变换（rigid body transformation）**：

$$
x \to x + T_x, \qquad y \to y + T_y, \qquad z \to z + T_z
$$

$(T_x, T_y, T_z)$ 称为 **平移向量（translation vector）** 或位移向量（shift vector）。它只改变位置，不改变大小、朝向与形状

### 1.2 Scaling

缩放改变物体的尺寸：

$$
x \to x \cdot S_x, \qquad y \to y \cdot S_y, \qquad z \to z \cdot S_z
$$

- $(S_x, S_y, S_z)$ 称为 **缩放因子（scale factor）**
- $S_x = S_y = S_z$ 时称为 **等比缩放（uniform scaling）**
- ==缩放总是相对原点进行的，原点本身不动==
- 缩放因子为负时包含 **镜像（reflection）**；某个方向为 $0$ 时会把物体压扁成平面
- 想让物体"原地放大"（相对某个参考点缩放）需要复合变换，见 3.3

### 1.3 Rotation

二维旋转（绕 $z$ 轴）同样是刚体变换：

$$
x \to x\cos\theta - y\sin\theta, \qquad y \to x\sin\theta + y\cos\theta, \qquad z \to z
$$

- $\theta$ 逆时针为正（右手系下从 $+z$ 轴看向原点）
- 旋转必须指定 **参考**：2D 中是 **参考点**，3D 中是 **参考轴（reference line）**。上面的公式默认参考是原点 / 坐标轴
- 绕任意点、任意轴的旋转都要用复合变换，见 3.2 与 3.5

### 1.4 Shearing

切变产生 **形变（distortion）**，把矩形变成平行四边形。沿 $x$ 方向的一般切变为

$$
x \to x + a y + b z, \qquad y \to y, \qquad z \to z
$$

其中 $a$ 由 $y$ 引起错切，$b$ 由 $z$ 引起错切。==切变保持直线、平行性和体积（行列式为 1），但会改变长度与角度==

### 1.5 General Linear Transformation

一般线性变换写成 $3\times3$ 矩阵：

$$
\begin{pmatrix} x' \\ y' \\ z' \end{pmatrix} =
\begin{pmatrix} a & b & c \\ d & e & f \\ g & h & i \end{pmatrix}
\begin{pmatrix} x \\ y \\ z \end{pmatrix}
$$

课件提了一个问题：平移、缩放、旋转中，哪些能写成这种形式？

- 缩放、旋转（以及切变）都可以
- ==平移不行==，它不是线性变换（会把原点搬走），必须借助齐次坐标，见 ch1 的 2.1 与 2.2

## 2 Homogeneous Coordinates and Matrices

### 2.1 齐次坐标回顾

笛卡尔坐标下的点 $(x, y, z)$ 在齐次坐标中写成

$$
(x \cdot w,\ y \cdot w,\ z \cdot w,\ w), \qquad w \neq 0
$$

反过来，$(x, y, z, w)$ 在 $w \neq 0$ 时表示笛卡尔坐标 $\left(\dfrac{x}{w}, \dfrac{y}{w}, \dfrac{z}{w}\right)$

!!! tip "w = 0 意味着什么"

    $w = 0$ 时无法做除法，它表示 **无穷远点（point at infinity）**，也就是一个 **方向**：$(x, y, z, 0)$ 与第 1 章中的方向向量一致

    这样做的好处是：平移只作用于 $w = 1$ 的点，不影响 $w = 0$ 的方向；而透视投影恰好利用 $w \neq 1$ 触发齐次除法。细节见 ch1 的 2.2.1

### 2.2 矩阵表示与变换的执行

- 点 $P(x, y, z)$ 写成列向量 $P_h = (x, y, z, 1)^T$
- 一个变换由一个 $4\times4$ 矩阵 $\mathbf{M}$ 表示
- 变换通过矩阵乘法完成：$Q_h = \mathbf{M} \cdot P_h$

==齐次坐标把平移、缩放、旋转、切变统一成同一种运算==，于是多个变换的复合就是矩阵连乘，仍然是一个 $4\times4$ 矩阵

### 2.3 各种变换的 4×4 矩阵

**平移：**

$$
\begin{pmatrix} x' \\ y' \\ z' \\ 1 \end{pmatrix} =
\begin{pmatrix} 1 & 0 & 0 & T_x \\ 0 & 1 & 0 & T_y \\ 0 & 0 & 1 & T_z \\ 0 & 0 & 0 & 1 \end{pmatrix}
\begin{pmatrix} x \\ y \\ z \\ 1 \end{pmatrix}
$$

**缩放：**

$$
\begin{pmatrix} x' \\ y' \\ z' \\ 1 \end{pmatrix} =
\begin{pmatrix} S_x & 0 & 0 & 0 \\ 0 & S_y & 0 & 0 \\ 0 & 0 & S_z & 0 \\ 0 & 0 & 0 & 1 \end{pmatrix}
\begin{pmatrix} x \\ y \\ z \\ 1 \end{pmatrix}
$$

**绕 $z$ 轴旋转：**

$$
\mathbf{R}_z(\theta) =
\begin{pmatrix} \cos\theta & -\sin\theta & 0 & 0 \\ \sin\theta & \cos\theta & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 \end{pmatrix}
$$

另外两个基本旋转（右手系，逆时针为正）：

$$
\mathbf{R}_x(\alpha) =
\begin{pmatrix} 1 & 0 & 0 & 0 \\ 0 & \cos\alpha & -\sin\alpha & 0 \\ 0 & \sin\alpha & \cos\alpha & 0 \\ 0 & 0 & 0 & 1 \end{pmatrix},
\qquad
\mathbf{R}_y(\beta) =
\begin{pmatrix} \cos\beta & 0 & \sin\beta & 0 \\ 0 & 1 & 0 & 0 \\ -\sin\beta & 0 & \cos\beta & 0 \\ 0 & 0 & 0 & 1 \end{pmatrix}
$$

**沿 $x$ 方向切变：**

$$
\begin{pmatrix} 1 & a & b & 0 \\ 0 & 1 & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 \end{pmatrix}
$$

### 2.4 两种理解方式

同一个矩阵可以有两种读法：

- **变换物体：** 坐标系不动，点动，$p' = \mathbf{M}p$
- **变换坐标系：** 物体不动，换一个参考系来看它，此时新坐标是 $p' = \mathbf{M}^{-1}p$（$\mathbf{M}$ 把新坐标系的基映射到旧坐标系）

==两种说法互为逆变换，看到矩阵时应先明确是哪一种==。OpenGL 的 model-view 矩阵正好两种角色都有：它既可以把模型摆进世界，也可以理解为把世界搬到相机坐标系（即相机位姿的逆）

## 3 Composite Transformations

### 3.1 组合顺序

对一个点先施加 $\mathbf{A}$、再施加 $\mathbf{B}$：

$$
q = (\mathbf{B}\mathbf{A})p = \mathbf{B}(\mathbf{A}p)
$$

==越靠右的矩阵越先作用==。把一串变换合成一个矩阵：

$$
Q_h = \mathbf{M}_n \cdots \mathbf{M}_2\mathbf{M}_1 P_h = \mathbf{M}P_h
$$

这样每个顶点只需乘一个矩阵，而不用逐个变换相乘

### 3.2 Rotation About a Point

动机：把猫的头绕它的鼻子旋转。做法是三步：

1. 把参考点 $P$ 平移到原点
2. 绕原点旋转
3. 平移回去

以 2D 为例，$\mathbf{M}_4 = \mathbf{T}(P)\mathbf{R}(\theta)\mathbf{T}(-P)$：

$$
\mathbf{M}_1 =
\begin{pmatrix} 1 & 0 & -T_x \\ 0 & 1 & -T_y \\ 0 & 0 & 1 \end{pmatrix},
\quad
\mathbf{M}_2 =
\begin{pmatrix} \cos\theta & -\sin\theta & 0 \\ \sin\theta & \cos\theta & 0 \\ 0 & 0 & 1 \end{pmatrix},
\quad
\mathbf{M}_3 =
\begin{pmatrix} 1 & 0 & T_x \\ 0 & 1 & T_y \\ 0 & 0 & 1 \end{pmatrix}
$$

乘开后

$$
\mathbf{M}_4 =
\begin{pmatrix}
\cos\theta & -\sin\theta & -\cos\theta \cdot T_x + \sin\theta \cdot T_y + T_x \\
\sin\theta & \cos\theta & -\sin\theta \cdot T_x - \cos\theta \cdot T_y + T_y \\
0 & 0 & 1
\end{pmatrix}
$$

==平移量不是原来的 $(T_x, T_y)$ 了==：旋转把参考点相对原点的位置也转了一下，这正是复合矩阵里"多出来"的那部分

### 3.3 Scaling About a Point

缩放同理，$\mathbf{M}_4 = \mathbf{T}(P)\mathbf{S}\mathbf{T}(-P)$：

$$
\mathbf{M}_4 =
\begin{pmatrix} 1 & 0 & T_x \\ 0 & 1 & T_y \\ 0 & 0 & 1 \end{pmatrix}
\begin{pmatrix} S_x & 0 & 0 \\ 0 & S_y & 0 \\ 0 & 0 & 1 \end{pmatrix}
\begin{pmatrix} 1 & 0 & -T_x \\ 0 & 1 & -T_y \\ 0 & 0 & 1 \end{pmatrix}
=
\begin{pmatrix}
S_x & 0 & -S_xT_x + T_x \\
0 & S_y & -S_yT_y + T_y \\
0 & 0 & 1
\end{pmatrix}
$$

当 $S_x = S_y = S$ 时，第三列是 $(1 - S)T_x$ 与 $(1 - S)T_y$：==参考点 $P$ 是不动点==，物体绕它放大

### 3.4 矩阵乘法不可交换

矩阵乘法不满足交换律，所以 **"先旋转再平移"** 与 **"先平移再旋转"** 的结果完全不同。以 2D 为例：

$$
\mathbf{T}\mathbf{R} =
\begin{pmatrix}
\cos\theta & -\sin\theta & T_x \\
\sin\theta & \cos\theta & T_y \\
0 & 0 & 1
\end{pmatrix},
\qquad
\mathbf{R}\mathbf{T} =
\begin{pmatrix}
\cos\theta & -\sin\theta & \cos\theta \cdot T_x - \sin\theta \cdot T_y \\
\sin\theta & \cos\theta & \sin\theta \cdot T_x + \cos\theta \cdot T_y \\
0 & 0 & 1
\end{pmatrix}
$$

区别只在平移部分：$\mathbf{R}\mathbf{T}$ 里的平移向量也被旋转了。==先旋转后平移，物体绕坐标原点转完再平移；先平移后旋转，物体是绕世界原点公转==

绝大多数变换都能分解为 **平移、缩放、旋转** 三种基本变换的复合，但 ==顺序必须与设计意图一致==

### 3.5 Rotation About an Arbitrary Axis

给定轴的两个端点 $p_1(x_1, y_1, z_1)$、$p_2(x_2, y_2, z_2)$ 与转角 $\theta$，思路仍是"把复杂情况化成标准情况"：

1. 平移，使轴过原点
2. 绕 $x$ 轴转，使轴落进 $ZX$ 平面
3. 绕 $y$ 轴转，使轴与 $z$ 轴重合
4. 绕 $z$ 轴旋转 $\theta$
5. 依次施加前面各步的逆变换

设 $d = p_2 - p_1 = (a, b, c)$，$L = |d|$。第 2、3 步所需的角度由分量直接给出：

$$
\cos\alpha = \dfrac{c}{\sqrt{b^2 + c^2}}, \qquad \sin\alpha = \dfrac{b}{\sqrt{b^2 + c^2}}
$$

$$
\cos\beta = \dfrac{\sqrt{b^2 + c^2}}{L}, \qquad \sin\beta = -\dfrac{a}{L}
$$

复合矩阵为

$$
\mathbf{M} = \mathbf{T}(p_1)\,\mathbf{R}_x(-\alpha)\,\mathbf{R}_y(-\beta)\,\mathbf{R}_z(\theta)\,\mathbf{R}_y(\beta)\,\mathbf{R}_x(\alpha)\,\mathbf{T}(-p_1)
$$

!!! tip "为什么这两步能把轴对到 z 轴"

    先看 $\mathbf{R}_x(\alpha)$ 作用在 $d$ 上：$y$ 分量变成 $b\cos\alpha - c\sin\alpha = 0$，$z$ 分量变成 $\sqrt{b^2 + c^2}$，于是轴落在 $ZX$ 平面内

    再用 $\mathbf{R}_y(\beta)$：$x$ 分量变成 $a\cos\beta + \sqrt{b^2+c^2}\sin\beta = 0$，$z$ 分量变成 $\dfrac{a^2 + b^2 + c^2}{L} = L$，轴与 $+z$ 轴重合

    顺带一个边界情况：若 $b = c = 0$（轴平行于 $x$ 轴），$\alpha$ 无定义，此时轴本来就在 $ZX$ 平面内，跳过 $\mathbf{R}_x$ 即可

## 4 Classification of Transformations

按"保什么"可以把变换分成四类：

| 类型 | 定义 | 保长度 | 保角度 | 保平行 | 保直线 |
| --- | --- | --- | --- | --- | --- |
| 刚体变换（rigid body） | 旋转 + 平移 | 是 | 是 | 是 | 是 |
| 线性变换（linear） | 一般 $3\times3$ 矩阵 | 否 | 否 | 是 | 是 |
| 仿射变换（affine） | 线性 + 平移 | 否 | 否 | 是 | 是 |
| 投影变换（projective） | $4\times4$ 矩阵，最后一行不是 $(0, 0, 0, 1)$ | 否 | 否 | 否 | 是 |

- **刚体变换** 最"硬"：只挪动和转动，形状完全不变
- **线性变换** 包含缩放与切变，所以长度、角度都不可靠，但直线仍是直线、平行仍是平行
- **仿射变换** 在线性变换上再加平移，保平行这一条仍然成立，==这是它和投影变换的分水岭==
- **投影变换** 连平行都不保，平行线会交于灭点，但直线依然是直线

!!! tip "介于刚体与仿射之间的相似变换"

    等比缩放 + 旋转 + 平移称为 **相似变换（similarity transformation）**：它 ==保角度、不保长度==，是刚体变换把"长度尺度"放开后的结果（照片缩放就是这种变换）

## 5 Transformations in OpenGL

### 5.1 三类矩阵

OpenGL 维护三类变换矩阵，各有用途：

- **模型视图矩阵（model-view matrix）：** 把模型坐标变换到相机坐标，建模与观察都用它
- **投影矩阵（projection matrix）：** 把相机坐标投影到裁剪空间（正交或透视）
- **纹理矩阵（texture matrix）：** 作用在纹理坐标上，用于纹理动画等效果

### 5.2 Current Transformation Matrix

**当前变换矩阵（current transformation matrix，CTM）** 是一个 $4\times4$ 矩阵，==它作用于此后定义的所有顶点==。改变 CTM 就等于改变系统状态，所以矩阵的设置必须写在顶点定义之前

每个变换函数实际上都是"用新矩阵右乘 CTM"，结果成为新的 CTM，因此 CTM 里累积的是一串变换的乘积：

$$
C \leftarrow \mathbf{M};\quad C \leftarrow C\mathbf{T};\quad C \leftarrow C\mathbf{R};\quad C \leftarrow C\mathbf{S}
\qquad \Longrightarrow \qquad
C = \mathbf{M}\mathbf{T}\mathbf{R}\mathbf{S}
$$

### 5.3 操作函数

```c linenums="1"
glMatrixMode(GL_MODELVIEW);      // 选择要操作的矩阵栈
glLoadIdentity();                // 把 CTM 置为单位矩阵
glLoadMatrixf(m);                // 用 16 个元素（按列排列）直接载入
glMultMatrixf(m);                // CTM 右乘给定矩阵
glTranslatef(x, y, z);           // CTM 右乘平移矩阵
glScalef(x, y, z);               // CTM 右乘缩放矩阵
glRotatef(angle, x, y, z);       // 绕 (0,0,0) 到 (x,y,z) 的射线逆时针旋转
```

`glMatrixMode` 的取值是 `GL_MODELVIEW`、`GL_PROJECTION` 或 `GL_TEXTURE`；`glLoadMatrix{fd}` 接收的 16 个元素 ==按列排列（column-major）==，与数学教材里按行书写的矩阵顺序不同

### 5.4 变换顺序

!!! tip "矩阵顺序与实际作用顺序相反"

    在 OpenGL 中，==最后指定的变换最先作用在顶点上==。原因就是 CTM 不断右乘：最后写入的矩阵位于乘积的最右侧

    例如绕直线旋转 45°，该直线过点 $(4, 5, 6)$、方向为 $(1, 2, 3)$：

    ```c linenums="1"
    glMatrixMode(GL_MODELVIEW);
    glLoadIdentity();
    glTranslatef(4.0f, 5.0f, 6.0f);       // 3. 平移回去
    glRotatef(45.0f, 1.0f, 2.0f, 3.0f);   // 2. 绕方向 (1,2,3) 旋转
    glTranslatef(-4.0f, -5.0f, -6.0f);    // 1. 把轴上一点移到原点
    ```

    代码的书写顺序与 3.2 中的 $\mathbf{T}(P)\mathbf{R}\mathbf{T}(-P)$ 一致，而顶点实际经历的顺序正好相反

### 5.5 Matrix Stacks

OpenGL 为每一类矩阵都提供了 **矩阵栈（matrix stack）**，用 `glPushMatrix()` 与 `glPopMatrix()` 保存和恢复状态，专门用来处理建模的层次结构：

```c linenums="1"
glPushMatrix();          // 保存父级 CTM
    // 应用当前物体的变换，绘制它
    glPushMatrix();      // 保存父级 CTM
        // 应用子物体的变换，绘制它
    glPopMatrix();       // 恢复父级 CTM
glPopMatrix();           // 再上一层
```

==栈的意义在于"局部坐标"==：子物体只需相对父物体的坐标，父级的世界变换由 CTM 自动继承，用完再弹栈，兄弟物体互不影响

### 5.6 层次建模实例

课件的例子是一张桌子，可分解成一棵树：

- **Table** 由 **Table Top** 与 **Base Frame** 组成
- **Base Frame** 由 4 条 **leg** 与 **stiffener** 组成
- **stiffener** 由 **NSbars** 与 **EWbars** 组成
- **NSbars** 再分出 **N**、**S**；**EWbars** 分出 **E**、**W**

于是绘制时按树的深度优先顺序，每进入一个节点就 `glPushMatrix` 并右乘该节点相对父节点的变换，绘制完再 `glPopMatrix`。桌面、桌腿、支撑条的局部坐标都可以各自独立定义，==改动父节点的变换会自动带动整棵子树==

