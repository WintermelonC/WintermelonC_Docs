# 02 Review of Linear Algebra

## 1 Cross Product

### 1.1 定义

叉乘（cross product，又称向量积、外积）**只在三维空间中定义**，输入两个三维向量，输出一个 **新的三维向量**

$$
\vec{a} \times \vec{b} =
\begin{pmatrix}
    y_a z_b - y_b z_a \\
    z_a x_b - x_a z_b \\
    x_a y_b - x_b y_a
\end{pmatrix}
$$

可以借助行列式来记忆，将 $\vec{i},\ \vec{j},\ \vec{k}$ 视为三个方向上的单位向量

$$
\vec{a} \times \vec{b} =
\begin{vmatrix}
    \vec{i} & \vec{j} & \vec{k} \\
    x_a & y_a & z_a \\
    x_b & y_b & z_b
\end{vmatrix}
$$

注意：叉乘的结果是 **向量**，而点乘（dot product）的结果是 **标量**，两者不要混淆

### 1.2 方向与模长

**方向**：由右手螺旋定则（右手定则）确定。四指从 $\vec{a}$ 弯向 $\vec{b}$，拇指指向即为 $\vec{a} \times \vec{b}$ 的方向；换言之，结果向量同时垂直于 $\vec{a}$ 和 $\vec{b}$，即 $\vec{a} \times \vec{b} \perp \vec{a}$，$\vec{a} \times \vec{b} \perp \vec{b}$

**模长**：

$$
|\vec{a} \times \vec{b}| = |\vec{a}|\,|\vec{b}|\sin\theta
$$

其中 $\theta$ 为两向量的夹角。模长的几何意义是：以 $\vec{a}$、$\vec{b}$ 为邻边的 **平行四边形的面积**

由此可推出：

- 当 $\vec{a} \parallel \vec{b}$（共线，包括有一个为零向量）时，$\sin\theta = 0$，$\vec{a} \times \vec{b} = \vec{0}$
- 当 $\vec{a} \perp \vec{b}$ 时，$|\vec{a} \times \vec{b}| = |\vec{a}|\,|\vec{b}|$，模长取到最大值

### 1.3 运算性质

1. 反交换律：$\vec{a} \times \vec{b} = -\vec{b} \times \vec{a}$，交换顺序会得到方向相反的结果
2. 自身叉乘为零：$\vec{a} \times \vec{a} = \vec{0}$
3. 分配律：$\vec{a} \times (\vec{b} + \vec{c}) = \vec{a} \times \vec{b} + \vec{a} \times \vec{c}$
4. 与标量乘法相容：$(k\vec{a}) \times \vec{b} = k(\vec{a} \times \vec{b}) = \vec{a} \times (k\vec{b})$
5. **不满足** 结合律：$(\vec{a} \times \vec{b}) \times \vec{c} \neq \vec{a} \times (\vec{b} \times \vec{c})$，前者是向量三重积，展开为 $\vec{b}(\vec{a} \cdot \vec{c}) - \vec{c}(\vec{a} \cdot \vec{b})$
6. 坐标轴关系（右手坐标系）：$\vec{x} \times \vec{y} = \vec{z}$，$\vec{y} \times \vec{x} = -\vec{z}$，其余轮换同理

叉乘还可以写成“斜对称矩阵”乘向量的形式，在需要把叉乘当作线性变换时很有用：

$$
\vec{a} \times \vec{b} =
\begin{pmatrix}
    0 & -z_a & y_a \\
    z_a & 0 & -x_a \\
    -y_a & x_a & 0
\end{pmatrix}
\begin{pmatrix}
    x_b \\ y_b \\ z_b
\end{pmatrix}
$$

### 1.4 几何意义

- **求法向量**：$\vec{a} \times \vec{b}$ 给出同时垂直于 $\vec{a}$、$\vec{b}$ 的法向量，归一化后即可用于光照计算、面朝向判断
- **求面积**：以 $\vec{a}$、$\vec{b}$ 为邻边的三角形面积为

$$
S_{\triangle} = \frac{1}{2}|\vec{a} \times \vec{b}|
$$

对三角形 $ABC$，即为

$$
S_{\triangle ABC} = \frac{1}{2}\left|(\vec{b} - \vec{a}) \times (\vec{c} - \vec{a})\right|
$$

- **求夹角/判断平行**：$|\vec{a} \times \vec{b}|$ 越接近 0，两向量越平行，可用它做共线检测

### 1.5 图形学中的典型用途

#### 1.5.1 判断左右（left / right）

在二维平面（$z = 0$）中，令 $\vec{a} = (x_a, y_a, 0)$，$\vec{b} = (x_b, y_b, 0)$，则

$$
\vec{a} \times \vec{b} =
\begin{pmatrix}
    0 \\
    0 \\
    x_a y_b - x_b y_a
\end{pmatrix}
$$

只看 $z$ 分量的符号：

- $z > 0$：$\vec{b}$ 在 $\vec{a}$ 的 **左侧**（逆时针方向）
- $z < 0$：$\vec{b}$ 在 $\vec{a}$ 的 **右侧**（顺时针方向）
- $z = 0$：两向量共线

这就是“二维叉乘的伪标量”形式，是图形学里判断左右关系最常用的写法

#### 1.5.2 判断点是否在三角形内部

设三角形顶点为 $A,\ B,\ C$，待判断点为 $P$，分别计算三组叉乘的 $z$ 分量

$$
\vec{AB} \times \vec{AP},\quad \vec{BC} \times \vec{BP},\quad \vec{CA} \times \vec{CP}
$$

若三者的 $z$ 分量 **符号全部相同**（同正或同负），则 $P$ 在三角形 **内部**；否则在外部。这也是光栅化判断像素是否被三角形覆盖、以及三角形背面剔除的基础

#### 1.5.3 构建局部坐标系

给定一个法向量 $\vec{n}$，只需再取一个与之不平行的向量，两次叉乘即可得到三个互相垂直的单位向量，构成局部坐标系（如切线空间、相机坐标系）

$$
\vec{t} = \vec{n} \times \vec{u},\qquad \vec{b} = \vec{n} \times \vec{t}
$$

其中 $\vec{u}$ 为任意辅助向量

#### 1.5.4 计算面法向量与朝向

由三个顶点构成的三角形，其法向量为

$$
\vec{n} = (\vec{v_1} - \vec{v_0}) \times (\vec{v_2} - \vec{v_0})
$$

若顶点按逆时针顺序（右手系约定）排列，则该法向量由三角形正面指向外侧，可用于背面剔除、光照和碰撞检测

### 1.6 与点乘的对比

| 对比项 | 点乘 $\vec{a} \cdot \vec{b}$ | 叉乘 $\vec{a} \times \vec{b}$ |
| --- | --- | --- |
| 结果类型 | 标量 | 三维向量 |
| 涉及的三角函数 | $\cos\theta$，衡量“有多平行” | $\sin\theta$，衡量“有多垂直” |
| 求解问题 | 夹角、投影、前后方向 | 面积、法向量、左右与内外 |
| 为零的条件 | 两向量垂直 | 两向量平行 |

两者满足拉格朗日恒等式

$$
|\vec{a} \times \vec{b}|^2 + (\vec{a} \cdot \vec{b})^2 = |\vec{a}|^2 |\vec{b}|^2
$$

### 1.7 使用时的注意事项

- 叉乘只存在于三维（七维）；其余维度没有叉乘，二维的“叉乘”实际上是取 $z$ 分量得到的伪标量
- 结果方向依赖于 **坐标系的手性**。右手系与左手系（例如部分引擎、Direct3D 默认约定）下同一个式子的符号含义相反，移植代码时要特别小心
- 用叉乘符号做判断时，结果可能因浮点误差而接近 0，应引入一个小的 epsilon 而不是直接与 0 比较
- 程序实现中尽量使用单位向量计算法向量，并注意退化三角形（面积为 0）时叉乘结果为零向量的情况