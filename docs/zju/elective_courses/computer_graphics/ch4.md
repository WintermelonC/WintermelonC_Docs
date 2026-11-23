# 4 View

!!! info "说明"

    1. 本文档仅涉及部分内容，仅可用于复习重点知识
    2. 本文档由 AI 生成

## 1 Viewing 概览

**观察（viewing）** 的目标是把信息（三维世界、科学计算结果、数学函数）可视化成图像、动画与虚拟漫游，所以它是图形学中最基础的一环

所谓观察，就是把物体从 **世界坐标（world coordinates）** 变换到 **眼坐标（eye coordinates）**，再变换到 **设备 / 屏幕坐标（device coordinates）**，后者通常是二维的

- 二维观察只做 **窗口到视口（window to viewport）** 的映射
- 三维观察多做一步 **投影（projection）**，把三维降到二维
- ==世界是无限的，屏幕是有限的==，观察的全部难点都来自这一对矛盾

### 1.1 Modelling 与 Viewing 的区别

- **建模变换（modelling transformation）** 真正把物体摆到世界中的位置，它改变世界
- **观察变换（viewing transformation）** 只做世界到屏幕的映射，==它不改变世界中的任何东西==

一个物体从"自己的坐标"走到"屏幕上的像素"，要经过这条链：

1. 物体通常先定义在各自的 **局部坐标系（local coordinate system）** 中，这一步叫实例变换（instance transformation）
2. 用建模变换把它们摆进同一个场景，得到 **世界坐标（world coordinates）**
3. 用观察变换把世界搬到 **相机坐标系**，见第 5 节
4. 用投影与视口变换把结果投到屏幕，见第 6、8 节

==同一份世界数据可以用无数种方式观察，这正是相机能自由移动的原因==

## 2 2D Viewing

二维观察是三维观察的特例，但它的全部概念（窗口、视口、宽高比）在三维里都会原样出现一次

### 2.1 Window 与 Viewport

!!! tip "两个名字"

    **窗口（window）** 是二维世界里的一个矩形区域，由中心 $(x_{center}, y_{center})$ 与尺寸 windowSize 指定，它决定"用户想看世界的哪一块"

    **视口（viewport）** 是屏幕上的一个离散像素矩阵，由 screenSize（以像素计）指定，它决定"这一块内容画在屏幕的哪里"

==两者的形状通常不一样==：世界的窗口可以是任意比例，屏幕却是固定的像素网格

### 2.2 Window to Viewport 变换

把窗口里看到的世界映射到视口上，这个映射就叫 **二维观察变换（2D viewing transformation）**，也叫窗口到视口变换

课件把推导分成三步。第一步把窗口中心平移到原点：

$$
x \to x - x_{center}, \qquad y \to y - y_{center}
$$

第二步按比例缩放，比例因子是屏幕与窗口的尺寸之比：

$$
x \to (x - x_{center}) \cdot \text{scaleFactor}, \qquad y \to (y - y_{center}) \cdot \text{scaleFactor},
\qquad \text{scaleFactor} = \frac{\text{screenSize}}{\text{windowSize}}
$$

第三步把原点挪到屏幕中心的像素位置，同时把 $y$ 轴翻转（世界坐标 $y$ 向上，屏幕坐标 $y$ 向下）：

$$
x_s = \frac{\text{screenSize}}{2} + (x - x_{center}) \cdot \text{scaleFactor}, \qquad
y_s = \frac{\text{screenSize}}{2} - (y - y_{center}) \cdot \text{scaleFactor}
$$

写成齐次矩阵，记 $S = \text{screenSize}$、$s = \text{scaleFactor}$：

$$
\begin{pmatrix} x_s \\ y_s \\ 1 \end{pmatrix} =
\begin{pmatrix}
s & 0 & \dfrac{S}{2} - s \cdot x_{center} \\
0 & -s & \dfrac{S}{2} + s \cdot y_{center} \\
0 & 0 & 1
\end{pmatrix}
\begin{pmatrix} x \\ y \\ 1 \end{pmatrix}
$$

==任意一个世界中的点，都被这个矩阵唯一地映射到屏幕上的一个像素==。注意第二行的负号就是那次 $y$ 翻转，它让世界的"上"对应屏幕的"上"

### 2.3 Aspect Ratio

**宽高比（aspect ratio）** 是窗口或视口的宽与高之比

- 缩放是 **等比（uniform）** 的，即 $x$、$y$ 用同一个 scaleFactor 时，==宽高比被保持，图形不会变形==
- 一旦 $x$、$y$ 的比例不同，圆会变成椭圆，正方形会变成长方形

由于窗口与视口的宽高比一般不同，比例因子有两种取法：

$$
\text{scaleFactor} = \frac{\text{screenHeight}}{\text{windowHeight}}
\qquad \text{或} \qquad
\text{scaleFactor} = \frac{\text{screenWidth}}{\text{windowWidth}}
$$

- 按高度对齐：内容高度完整，宽度方向可能留白或溢出
- 按宽度对齐：内容宽度完整，高度方向可能留白或溢出

!!! tip "怎么做到既完整又不变形"

    要么让窗口的宽高比等于视口的宽高比，要么就只显示窗口的一部分。<br>
    OpenGL 的做法是前者：窗口尺寸变化时，==不改变视口，而是改变世界窗口的大小==，把它撑到与视口同比例（见 2.4 的 `myReshape`）

### 2.4 OpenGL 中的 2D 视图

两个函数分工明确：

- `gluOrtho2D(left, right, bottom, top)`：构造一个二维正交投影矩阵，把世界中的这个矩形映射到规范化设备坐标 $[-1, 1]^2$，并右乘到当前矩阵上
- `glViewport(x, y, width, height)`：定义一个像素矩形，最终图像被映射到这里；$(x, y)$ 是视口左下角，$(width, height)$ 是视口大小

课件里处理窗口缩放的回调正是 2.3 的结论：

```c linenums="1"
void myReshape(GLsizei w, GLsizei h)
{
    glViewport(0, 0, w, h);                  // 视口占满整个窗口

    glMatrixMode(GL_PROJECTION);             // 之后操作投影矩阵
    glLoadIdentity();

    if (w <= h)                              // 窗口偏窄：把世界窗口的 y 范围拉宽
        gluOrtho2D(-1.0, 1.5, -1.5, 1.5 * (GLfloat)h / (GLfloat)w);
    else                                     // 窗口偏宽：把世界窗口的 x 范围拉宽
        gluOrtho2D(-1.0, 1.5 * (GLfloat)w / (GLfloat)h, -1.5, 1.5);

    glMatrixMode(GL_MODELVIEW);
}
```

==视口不动，改世界窗口==：这样显示出来的内容比例与视口一致，正方形仍然是正方形，代价是被"拉宽"的那个方向能看到更多内容

绘制部分（`myDisplay`）只是清屏后画一个三角形，三个顶点分别给红、绿、蓝三种颜色，再由 `glShadeModel(GL_SMOOTH)` 做颜色插值，与观察变换无关

### 2.5 用户交互：Panning 与 Zoom

窗口参数一变，看到的画面就变，而窗口到视口的映射公式完全不用改：

- **平移（panning）**：改变窗口中心 $(x_{center}, y_{center})$，相当于把镜头往某个方向挪
- **放大（zoom in）**：减小 windowSize，同样的视口里装下更小的世界区域
- **缩小（zoom out）**：增大 windowSize

==交互式观察在实现上就是"改窗口，重画"==，这也是所有地图、看图软件的基本原理

## 3 3D Viewing

三维观察要把三维世界显示到二维屏幕上，参数比二维多得多，还多了一项降维任务（投影）。==它与用相机拍照的过程几乎一一对应==

### 3.1 针孔相机

相机的原理可以追到 **针孔相机（pinhole camera）**：

- 达 · 芬奇（Leonardo da Vinci）指出，投影一个像只需要一个小孔，==孔越小，像越清晰==
- 基本的针孔相机在 17 世纪早期就已经存在，但科学界花了很久才找到记录影像的感光材料
- 直到 1826 年，法国的涅普斯（Joseph Niepce）发现 **氯化银（silver chloride）** 可以使沥青感光，照片才成为可能

!!! tip "为什么要类比相机"

    相机能成像，靠的是"一个投影中心 + 一个成像平面"。三维观察模型把投影中心叫 **投影参考点（projection reference point，prp）**，把成像平面叫 **观察平面 / 投影平面（view plane）**。==所有相机模型（透视、正交、斜投影）都是这两个元素的不同取法==

### 3.2 变换与相机操作的对应

| 变换 | 对应的相机操作 |
| --- | --- |
| 建模变换（modelling） | 摆放、造型、移动场景中的物体 |
| 观察变换（viewing） | 放置相机并对准场景，选定感兴趣的区域 |
| 投影变换（projection） | 调整眼睛到胶片的距离（等价于换镜头） |
| 视口变换（viewport） | 放大或缩小洗出来的照片 |

==这四步互不干扰==：移动相机不会移动物体（第 1.1 节），换镜头也不会改变相机的朝向

## 4 经典投影

### 4.1 透视投影

**透视投影（perspective projection）** 把点沿着一族汇聚到同一点的直线变换到观察平面上，那个汇聚点就是 **投影参考点 prp**，也叫 **投影中心（center of projection，cop）**

它的特征非常鲜明：

- 近大远小（diminution of size），==物体越远，成像越小==
- **透视缩短（foreshortening）** 的程度取决于观察者的距离
- 平行线不再平行，会相交于 **灭点（vanishing point）**
- 因此 ==透视投影不能用来测量尺寸==

!!! tip "历史"

    乔托（Giotto，1267~1337）的绘画里已经有透视的雏形，但 ==线条并不收敛到同一个灭点==，还不成体系

    布鲁内列斯基（Brunelleschi，1377~1446）在 15 世纪初发明了确定透视投影的系统方法，还做了著名的"西洋镜"（peepshow）演示；拉斐尔的《雅典学院》则是一点透视的经典范例

    达 · 芬奇的评价是："透视是绘画的缰绳和舵"

### 4.2 灭点与一点 / 两点 / 三点透视

物体上有三组互相垂直的主轴方向，投影后每组平行线各自汇聚成一个灭点。按被切割的主轴数目分类：

| 类型 | 被投影线切割的主轴数 | 直观效果 |
| --- | --- | --- |
| 一点透视（1-point） | 1 | 正对物体一面，只有深度方向收敛 |
| 两点透视（2-point） | 2 | 站在建筑一角看，两个水平方向各有一个灭点 |
| 三点透视（3-point） | 3 | 再加上竖直方向，俯视或仰视高楼 |

### 4.3 平行投影

**平行投影（parallel projection）** 把点沿着一族互相平行的直线投影到观察平面上，==等价于把眼睛放到无穷远==

- 投影方向叫 **投影方向（direction of projection，dop）**
- 平行线投影后仍然平行，所以 ==没有灭点，也不会近大远小==
- 同尺寸的物体无论远近，成像尺寸相同，因此 **可以直接测量**，这是工程制图偏爱它的原因

### 4.4 投影的分类

| 大类 | 子类 | 细分 | 关键特点 |
| --- | --- | --- | --- |
| 平行投影 | 正交投影（orthographic） | multiview | dop 垂直于观察平面，且物体的面平行于观察平面，即三视图 |
| 平行投影 | 正交投影（orthographic） | axonometric | dop 垂直于观察平面，但观察平面相对物体倾斜，分 isometric / dimetric / trimetric |
| 平行投影 | 斜投影（oblique） | cavalier / cabinet / general | 投影线与观察平面成任意角，观察平面内的角度被保持 |
| 透视投影 |  | 1-point / 2-point / 3-point | 平行线交于灭点，近大远小 |

### 4.5 正交投影：Multiview

**正交投影（orthographic projection）** 是 dop 垂直于观察平面的平行投影，==所有点的投影方向都相同==

- **多视图（multiview parallel projection）**：让物体的各个面分别平行于观察平面，一次画一个方向，就是工程图里的主视图、俯视图、左视图
- 缺点是 ==一个视图只反映两个方向，读图时需要自己拼三维形状==

### 4.6 轴测投影：Axonometric

**轴测投影（axonometric projection）** 的 dop 仍然垂直于观察平面，但让观察平面与物体成一定角度，于是一个视图里能同时看到三个方向

- 平行线仍然保持平行
- 退行方向的线段按固定因子 **等比例缩短**，视觉上仍然"像"原物体
- 投影类型由投影线与三条主轴的夹角决定：三条都相等是 **isometric**（正等测），有两条相等是 **dimetric**（正二测），三条都不同是 **trimetric**（正三测）
- 机械制图里常用的就是 isometric 与 trimetric 两种画法

### 4.7 Foreshortening

**缩短（foreshortening）** 指线段在正交投影下变短的现象（透视投影里也用它描述"远处比近处短"）：设线段真实长度为 $s$，与观察平面的夹角为 $\theta$，则投影长度为

$$
l = s \cos\theta
$$

- ==只有平行于观察平面的线段才保持原长==（$\theta = 0$）
- 垂直于观察平面的线段被压缩成一个点（$\theta = 90^\circ$）
- 等价地写成向量形式：设线段方向的单位向量为 $u$，观察平面的单位法向为 $n$，则 $\cos\theta = |u \times n|$

!!! tip "等测投影的缩短因子"

    isometric 下三个主轴方向被同等缩短，缩短因子是 $\cos 35.26^\circ = \sqrt{2/3} \approx 0.816$。工程上常直接在三个轴上按原长画，得到的图比真投影大约 22%，但比例关系不变，这就是"等轴测画法"

### 4.8 斜投影：Oblique

**斜投影（oblique projection）** 是最一般的一类平行投影：投影线与观察平面成任意角

- ==平行于观察平面的平面内的角度与长度都被保持==，所以正对的那一面不会变形
- 直观上相当于把相机后背平移（back of view camera），让不平行于观察平面的面"斜着"露出来
- 常用的两种特例：

| 类型 | 投影线与观察平面夹角 | 垂直面的投影比例 |
| --- | --- | --- |
| Cavalier | $45^\circ$ | 100%，按原比例绘制 |
| Cabinet | $63.4^\circ$ | 50% |

## 5 View Specification

### 5.1 世界坐标下的观察参数

要指定一台相机，最少需要三样东西，==它们都在世界坐标中给出==：

- **观察参考点（view reference point，vrp）**：相机的位置，通常取在物体上的某个点
- **观察方向（viewDirection）**：相机看往哪里
- **向上方向（upVector）**：画面里"上"是哪一边

### 5.2 观察参考坐标系

有了这三样，就能构造出 **观察参考坐标系（view reference coordinate system）**：

$$
\mathbf{n} = -\text{viewDirection}, \qquad
\mathbf{u} = \text{upVector} \times \mathbf{n}, \qquad
\mathbf{v} = \mathbf{n} \times \mathbf{u}
$$

- $\mathbf{n}$ 是 **观察平面法向（view plane normal）**，指向观察者一侧，所以取观察方向的反向
- $\mathbf{u}$、$\mathbf{v}$ 是观察平面内的两个方向，分别对应屏幕的水平与竖直方向
- 三者都是单位向量且互相垂直，构成一组 **右手正交基**，原点在 vrp
- ==upVector 只决定画面绕视线转了多少==，它决定观察窗口在观察参考平面上的朝向，不决定看哪里

过 vrp、以 $\mathbf{n}$ 为法向的平面称为 **观察参考平面（view reference plane）**。定义好这套坐标系之后，下一步就是把三维世界投影到与它平行的观察平面上

!!! tip "最简单的相机位置"

    如果让 vrp 与世界原点重合，并且让 $\mathbf{u}, \mathbf{v}, \mathbf{n}$ 恰好等于 $x, y, z$ 轴，那么投影就退化成 ==直接丢掉 $z$ 坐标==。任何复杂的相机位置，都要先变换到这种最简单的状态再投影，这也是下一节矩阵的由来

### 5.3 View Orientation Matrix

**世界到观察坐标的变换（world to viewing coordinate transformation）** 把整个世界搬动一下，使观察参考坐标系与世界坐标系重合。它的矩阵也叫 **观察定向矩阵（view orientation matrix）**：

$$
\mathbf{M}_{view} =
\begin{pmatrix}
u_x & u_y & u_z & -\mathbf{u} \cdot \mathbf{vrp} \\
v_x & v_y & v_z & -\mathbf{v} \cdot \mathbf{vrp} \\
n_x & n_y & n_z & -\mathbf{n} \cdot \mathbf{vrp} \\
0 & 0 & 0 & 1
\end{pmatrix}
$$

它把世界坐标的点变换成观察坐标的点。构造思路分两步（对应矩阵的两个部分）：

1. **旋转**：把基向量 $\mathbf{u}, \mathbf{v}, \mathbf{n}$ 分别对准 $x, y, z$ 轴，即左上角的 $3 \times 3$ 块
2. **平移**：把 vrp 搬到原点，即第四列

==第四列的 $-\mathbf{u}\cdot\mathbf{vrp}$ 不是平移量的原样==，而是"先旋转再平移"复合之后剩下的结果，和第 3 章里复合变换出现的额外项是同一个道理

!!! tip "怎么验证这个矩阵"

    把 vrp 的齐次坐标代进去，第一行得到 $\mathbf{u}\cdot\mathbf{vrp} - \mathbf{u}\cdot\mathbf{vrp} = 0$，三行同时为 $0$，即 ==vrp 被映射到原点==

    再把 $\mathbf{vrp} + \mathbf{u}$ 代进去，第一行得到 $1$，其余为 $0$，说明 $\mathbf{u}$ 落到 $x$ 轴；同理 $\mathbf{v}$、$\mathbf{n}$ 分别落到 $y$、$z$ 轴

    由于左上角是正交矩阵，它的逆就是转置，所以"观察坐标到世界坐标"的反变换只需把旋转块转置、再平移回去

### 5.4 View Window

**观察窗口（view window）** 是观察平面上的一个矩形，用观察坐标给出：

- 中心 $(c_x, c_y)$，加上宽度与高度
- prp 位于过窗口中心、且平行于 $\mathbf{n}$ 轴的直线上（这样透视投影才是"正对"的，不会出现倾斜的视锥）

它对应二维观察中的 window，而屏幕上的像素矩形仍然叫 viewport

### 5.5 完整的观察规格

| 在哪个坐标系给出 | 需要的参数 |
| --- | --- |
| 世界坐标 | 观察位置 $\mathbf{vrp}$、观察方向 $-\mathbf{n}$（即 viewDirection）、向上方向 upVector |
| 观察坐标 | 观察窗口中心 $(c_x, c_y)$ 与宽高、prp 到观察平面的距离、前裁剪面与后裁剪面到观察平面的距离 |

==世界坐标那三个参数决定"站在哪、看哪"，观察坐标那几个参数决定"拍多宽、拍多深"==，两组参数互不影响

## 6 投影矩阵

### 6.1 透视投影矩阵

透视投影把点沿着汇聚到 prp 的直线投到观察平面上。prp 通常用"在观察平面之后 $d$ 处"来指定，此时投影矩阵是

$$
\mathbf{M}_{persp} =
\begin{pmatrix}
1 & 0 & 0 & 0 \\
0 & 1 & 0 & 0 \\
0 & 0 & 0 & 0 \\
0 & 0 & \dfrac{1}{d} & 1
\end{pmatrix}
$$

它的作用是制造齐次坐标下的 $w \neq 1$，从而触发齐次除法：对点 $(x, y, z, 1)$，结果是

$$
(x,\ y,\ 0,\ 1 + \frac{z}{d})
\quad \Longrightarrow \quad
\left( \frac{x}{1 + z/d},\ \frac{y}{1 + z/d},\ 0 \right)
$$

- 观察平面上的点 $z = 0$ 保持原样
- $z$ 越大（离观察者越远），分母越大，==像被缩得越小==，这就是近大远小的矩阵来源
- $z = -d$ 恰好是 prp 所在处，分母为 $0$，==投影到无穷远==，所以 prp 不能在观察体内部

### 6.2 透视观察的完整流程

1. 施加观察定向变换，把世界搬到观察坐标系
2. 平移，使观察窗口的中心与原点重合
3. 施加透视投影矩阵，把三维世界投到观察平面上
4. 施加二维观察变换，把（已经以原点为中心的）观察窗口映射到屏幕上

前三步合成一个矩阵：

$$
\begin{pmatrix}
1 & 0 & 0 & 0 \\
0 & 1 & 0 & 0 \\
0 & 0 & 0 & 0 \\
0 & 0 & \dfrac{1}{d} & 1
\end{pmatrix}
\begin{pmatrix}
1 & 0 & 0 & -c_x \\
0 & 1 & 0 & -c_y \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1
\end{pmatrix}
\begin{pmatrix}
u_x & u_y & u_z & -\mathbf{u}\cdot\mathbf{vrp} \\
v_x & v_y & v_z & -\mathbf{v}\cdot\mathbf{vrp} \\
n_x & n_y & n_z & -\mathbf{n}\cdot\mathbf{vrp} \\
0 & 0 & 0 & 1
\end{pmatrix}
$$

==右边最先作用==，与第 3 章"越靠右越先作用"的规则一致：先搬相机，再对准窗口中心，最后才做透视除法

### 6.3 平行投影的完整流程

平行投影更简单，因为观察方向的投影点都在无穷远，矩阵里不需要透视除法：

$$
\begin{pmatrix}
1 & 0 & 0 & 0 \\
0 & 1 & 0 & 0 \\
0 & 0 & 0 & 0 \\
0 & 0 & 0 & 1
\end{pmatrix}
\begin{pmatrix}
u_x & u_y & u_z & -\mathbf{u}\cdot\mathbf{vrp} \\
v_x & v_y & v_z & -\mathbf{v}\cdot\mathbf{vrp} \\
n_x & n_y & n_z & -\mathbf{n}\cdot\mathbf{vrp} \\
0 & 0 & 0 & 1
\end{pmatrix}
$$

流程只有三步：观察定向变换、投影矩阵、二维观察变换。==投影矩阵做的事就是丢掉 $z$==，与 5.2 中"最简单的相机"完全一致

## 7 View Volume 与 Clipping

**观察体（view volume）** 是世界中"能被看见"的那部分空间，它的形状由投影方式决定：

- **透视投影** 的观察体是一个 **半无限棱锥**，顶点在 prp，四条棱穿过观察窗口的四个角
- **平行投影** 的观察体是一个 **无限平行六面体**，侧面平行于投影方向

为了效率，要用 **前裁剪面（front clipping plane）** 与 **后裁剪面（back clipping plane）** 把它截成有限的：两个平面都用"到观察平面的距离"指定

- 透视投影截出来的是一个 **台体（frustum）**
- 平行投影截出来的是一个长方体

==裁剪（clipping）在三维中完成==：把世界依次对着前裁剪面、后裁剪面以及四个侧面裁剪，共六个平面。二维的 Cohen-Sutherland、Sutherland-Hodgeman 算法在这里原样适用，只是从四个裁剪边界变成了六个

## 8 OpenGL 中的观察

### 8.1 默认的正交观察体

OpenGL 默认的投影是一个正交投影，观察体是

$$
-1 \le x \le 1, \qquad -1 \le y \le 1, \qquad -1 \le z \le 1
$$

也就是 $z = \pm 1$ 两个平面之间的立方体，投影方向沿 $-z$。==任何进入这个立方体的东西都会被画到窗口上，外面的被裁掉==

### 8.2 glOrtho

`glOrtho(left, right, bottom, top, near, far)` 把任意一个轴对齐的长方体映射成上面那个默认立方体，从而把正交投影的内容塞进可显示的范围

### 8.3 glFrustum

`glFrustum(left, right, bottom, top, near, far)` 直接指定一个透视台体：

```c linenums="1"
glMatrixMode(GL_PROJECTION);
glLoadIdentity();
glFrustum(left, right, bottom, top, near, far);
```

- `near` 与 `far` 都是 ==沿 $-z$ 方向的正距离==，所以必须为正数
- 用视锥的六个面来指定，直观性较差，书写时容易算错

### 8.4 gluPerspective

`gluPerspective(fovy, aspect, near, far)` 用更直观的参数描述同一个台体：

- `fovy` 是 **视场角（field of view）**，即上下两个面之间的夹角
- `aspect` 是宽高比，通常取 `width / height`
- `near`、`far` 是前后裁剪面的距离

它的实现就是直接拼出矩阵，关键在于 $\cot(\theta/2)$：

```c linenums="1"
void gluPerspective(fovy, aspect, near, far)          // 节选，省略了参数检查
{
    double radians   = fovy / 2 * __glPi / 180;        // 半角，转弧度
    double sine      = sin(radians);
    double cotangent = COS(radians) / sine;
    double deltaZ    = zFar - zNear;

    m[0][0] = cotangent / aspect;                      // 水平方向按宽高比缩小
    m[1][1] = cotangent;
    m[2][2] = -(zFar + zNear) / deltaZ;
    m[2][3] = -1;                                      // 制造 w' = -z，触发透视除法
    m[3][2] = -2 * zNear * zFar / deltaZ;
}
```

写成矩阵就是

$$
\begin{pmatrix}
\dfrac{\cot(\theta/2)}{aspect} & 0 & 0 & 0 \\
0 & \cot(\theta/2) & 0 & 0 \\
0 & 0 & -\dfrac{f + n}{f - n} & -\dfrac{2fn}{f - n} \\
0 & 0 & -1 & 0
\end{pmatrix}
$$

==两者的"制造透视除法"项都落在 $w$ 所在的第四行==。区别有二：OpenGL 的眼睛就在观察坐标系原点，所以 $w$ 行没有常数项，是纯粹的 $-z$；课件的眼睛位于观察平面之后 $d$ 处，所以 $w = z/d + 1$ 多出一个 $1$。符号相反则是因为 OpenGL 的相机看向 $-z$

### 8.5 gluLookAt

`gluLookAt(eyex, eyey, eyez, atx, aty, atz, upx, upy, upz)` 用 5.1 的三个参数直接摆好相机：

- `eye` 是眼睛位置，==被映射到原点==（对应 vrp）
- `at` 是被注视的点，==被映射到 $-z$ 轴==，渲染在视口中心（于是观察方向就是 $eye \to at$）
- `up` 是相机的向上向量（对应 upVector）

它内部做的事就是 5.3 的观察定向矩阵：先用叉乘构造正交基，再平移

```c linenums="1"
forward = center - eye;          // 观察方向
normalize(forward);
cross(forward, up, side);        // side = forward × up
normalize(side);
cross(side, forward, up);        // 重新正交化：up = side × forward

// 旋转部分：三行分别是 side、up、-forward
m[0][0] = side[0];     m[0][1] = up[0];     m[0][2] = -forward[0];
m[1][0] = side[1];     m[1][1] = up[1];     m[1][2] = -forward[1];
m[2][0] = side[2];     m[2][1] = up[2];     m[2][2] = -forward[2];

glMultMatrixf(&m[0][0]);
glTranslated(-eyex, -eyey, -eyez);   // 平移部分：把眼睛搬到原点
```

对照 5.2 的记号，这里 $\mathbf{u} = side$、$\mathbf{v} = up$、$\mathbf{n} = -forward$，==与课件的公式只差变量名==

!!! tip "为什么 up 要算两次"

    用户给的 up 未必与视线垂直，先转成 side 之后再用 `cross(side, forward, up)` 重算一次，得到的 up 就与 forward、side 严格正交，矩阵才是正交矩阵

### 8.6 练习：正交与透视之间切换

课件最后的例子要完成两件事：

- **在正交相机与透视相机之间切换**：本质是换掉 `GL_PROJECTION` 矩阵（`glOrtho` 或 `gluPerspective`），==场景与相机位置都可以不动==
- **用方向键移动相机**：改变 `gluLookAt` 的 `eye` 与 `at`（两个点一起平移就是平移相机，只改 `at` 就是转动相机）

这两个操作正好对应第 3.2 节表格里的"投影变换"与"观察变换"，也说明 ==观察参数与投影参数是彼此独立的==
