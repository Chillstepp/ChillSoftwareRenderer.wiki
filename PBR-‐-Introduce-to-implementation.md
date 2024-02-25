# PBR(Physically Based Rendering)基础理论到软渲染实现

判断一种PBR光照模型是否是基于物理的，必须满足以下三个条件（不用担心，我们很快就会了解它们的）：

1. 基于微平面(Microfacet)的表面模型。
2. 能量守恒。
3. 应用基于物理的BRDF。

本文实现的是**由迪士尼(Disney)提出探讨并被Epic Games首先应用于实时渲染的PBR方案**

## 微平面(Microfacet)的表面模型

类似微分的思想，微观尺度下各种面都是由很多微平面组成的。

平面上的微平面的排列就越混乱就越是粗糙，我们认为有一个统计学意义上的**粗糙度(Roughness)**概念：

微平面的朝向方向与半程向量的方向越是一致，镜面反射的效果就越是强烈越是锐利。因此粗糙度就是朝向方向沿着半程向量的向量方向的比例

![image-20240225201640483](https://raw.githubusercontent.com/Chillstepp/MyPicBed/master/master/image-20240225201640483.png)

## 能量守恒

看上图得知，**粗糙度越大，镜面反射区域会增加，但是镜面反射的亮度却会下降**。 这从能量守恒角度来看很正确。

​	为了遵守能量守恒定律，我们需要对漫反射光和镜面反射光做出明确的区分。当一束光线碰撞到一个表面的时候，它就会分离成一个折射部分和一个反射部分：

- 反射部分就是会直接反射开而不进入平面的那部分光线，也就是我们所说的镜面光照。
- 折射部分就是余下的会进入表面并被吸收的那部分光线，也就是我们所说的漫反射光照。

![image-20240225202137927](https://raw.githubusercontent.com/Chillstepp/MyPicBed/master/master/image-20240225202137927.png)

​	实际上，光接触物体表面并非全部能量都会被吸收，而光线也会继续沿着（基本上）随机的方向发散，然后再和其他的粒子碰撞直至能量完全耗尽或者再次离开这个表面。而**光线脱离物体表面后将会协同构成该表面的（漫反射）颜色**。**所以我们提出的能量守恒还是少算了光作为粒子再碰撞中转化为热量的一部分。**



不过我们是基于物理，并非是完全遵循真实物理，因此在基于物理的渲染之中我们进行了简化，**假设对平面上的每一点所有的折射光都会被完全吸收而不会散开**。



​	**而有一些被称为次表面散射(Subsurface Scattering)技术的着色器技术将这个问题考虑了进去，它们显著地提升了一些诸如皮肤，大理石或者蜡质这样材质的视觉效果，不过伴随而来的代价是性能的下降。**

​	反射光与折射光之间的这个区别使我们得到了另一条关于能量守恒的经验结论：反射光与折射光它们二者之间是**互斥**的关系。无论何种光线，其被材质表面所反射的能量将无法再被材质吸收。因此，诸如折射光这样的余下的进入表面之中的能量正好就是我们计算完反射之后余下的能量。

我们转化成如下的数学式子：

```c++
float kS = calculateSpecularComponent(...); // 反射/镜面 部分
float kD = 1.0 - ks;                        // 折射/漫反射 部分
```

## 反射率方程

他是渲染方程的特化版本，称为反射率方程(The Reflectance Equation)的渲染方程特化版本
$$
L_o(p,\omega_o) = \int\limits_{\Omega} f_r(p,\omega_i,\omega_o) L_i(p,\omega_i) n \cdot \omega_i  d\omega_i
$$
这个公式设计了一些 辐射度量学的内容，其实大学物理都有学过。

**辐射度量(radiometric quantities)**可以用来测量曲面或者某个方向上的光，但是我们将只会讨论其中和反射率方程有关的一种，也就是 **辐射率((Radiance)**，即上式中的$L$   



**辐射通量**：辐射通量$\phi$表示的是**一个光源所输出的能量**，以**瓦特**为单位。 我们知道光是由不同波长的波组成的，所以一个光源的放出的能量可以认为是对各个波长释放出的能量的和，所以可以认为光源输出的能量是关于各个波长的一个函数。辐射通量将会计算这个由不同波长构成的函数的总面积。如下图，横轴是波长，纵轴是波长对应的能量。

![image-20240225204522155](https://raw.githubusercontent.com/Chillstepp/MyPicBed/master/master/image-20240225204522155.png)

因此我们通常不直接使用波长的强度而是使用三原色编码，也就是**RGB**（或者按通常的称呼：光色）来作为辐射通量表示的简化。这套编码确实会带来一些信息上的损失，粒度不够细，但是这对于视觉效果上的影响基本可以忽略。

**立体角**：立体角用$\omega$表示，它可以为**我们描述投射到单位球体上的一个截面的大小或者面积**。投射到这个单位球体上的截面的面积就被称为立体角(Solid Angle)，你可以把**立体角想象成为一个带有体积的方向**

![image-20240225204739885](https://raw.githubusercontent.com/Chillstepp/MyPicBed/master/master/image-20240225204739885.png)



**辐射强度**：辐射强度(Radiant Intensity)表示的是在单位球面上，一个光源向每单位立体角所投送的辐射通量。
$$
I = \frac{d\Phi}{d\omega}
$$
**辐射率：** 一个拥有辐射通量$\phi$的光源在单位面积$A$，单位立体角$\omega$上的辐射出的总能量：

![image-20240225205243456](https://raw.githubusercontent.com/Chillstepp/MyPicBed/master/master/image-20240225205243456.png)

cos是朗伯余弦定律 (Lambert's cosine law)，即 [光的强度] 和 [光线方向和法线之间夹角]的有关

```c++
float cosTheta = dot(lightDir, N);
```

渲染方程中$L$代表通过某个无限小的立体角$\phi_i$在某个点上的辐射率。



当涉及到辐射率时，我们通常关心的是**所有**投射到点p上的光线的总和，而这个和就称为**辐射照度或者 辐照度(Irradiance)**。在理解了辐射率和辐照度的概念之后，让我们再回过头来看看反射率方程：

​	基于反射率公式是围绕所有入射辐射率的总和，也就是辐照度来计算的， 所以我们需要计算的就不只是是单一的一个方向上的入射光，而是一个以点$p$为球心的半球领域$\Omega$内所有方向上的入射光。

![image-20240225212820411](https://raw.githubusercontent.com/Chillstepp/MyPicBed/master/master/image-20240225212820411.png)

所以**辐照度就是辐射率的半球积分**， 计算机领域中算积分可以通过离散的方法，常用的一种叫做 **黎曼和(Riemann sum)** 。



现在我们只剩下一个符号$f_r$, 他是BRDF，或者双向反射分布函数(Bidirectional Reflective Distribution Function) ，它的作用是基于表面材质属性来对入射辐射率进行缩放或者加权。

## BRDF

BRDF，或者说双向反射分布函数，它接受入射（光）方向$\omega_i$，出射（观察）方向$\omega_o$，平面法线$n$以及一个用来表示微平面粗糙程度的参数$a$作为函数的输入参数。

​	**BRDF可以近似的求出每束光线对一个给定了材质属性的平面上最终反射出来的光线所作出的贡献程度。**

​	BRDF基于我们之前所探讨过的微平面理论来近似的求得材质的反射与折射属性。对于一个BRDF，为了实现物理学上的可信度，它必须遵守能量守恒定律(比如对于Blinn-Phong光照模型也是BRDF，但是其没有遵循物理定律)。 **几乎所有实时渲染管线使用的都是一种被称为Cook-Torrance BRDF模型**。

​	Cook-Torrance BRDF兼有漫反射和镜面反射两个部分：
$$
f_r = k_d f_{lambert} +  k_s f_{cook-torrance}
$$
这里的$k_d$是早先提到过的入射光线中**被折射**部分的能量所占的比率,而$k_s$是**被反射**部分的比率。

### 漫反射

BRDF的左侧表示的是漫反射部分，这里用$f_{lambert}$来表示。它被称为Lambertian漫反射，这和我们之前在漫反射着色中使用的常数因子类似，用如下的公式来表示：
$$
f_{lambert} = \frac{c}{\pi}
$$
$c$表示表面颜色（回想一下漫反射表面纹理）。除以$\pi$是为了对漫反射光进行标准化，因为前面含有BRDF的积分方程是受$\pi$影响的。



> 你也许会感到好奇，这个Lambertian漫反射和我们之前经常使用的漫反射到底有什么关系：之前我们是用表面法向量与光照方向向量进行点乘，然后再将结果与平面颜色相乘得到漫反射参数。点乘依然还在，但是却不在BRDF之内，而是转变成为了$L_0$积分末公式末尾处的$n⋅ω_i$。
>
> Lambertian漫反射
>
> ![image-20240225214933993](https://raw.githubusercontent.com/Chillstepp/MyPicBed/master/master/image-20240225214933993.png)

### 镜面反射

$$
f_{cook-torrance} = \frac{DFG}{4(\omega_o \cdot n)(\omega_i \cdot n)}
$$

包含三个函数，此外分母部分还有一个标准化因子 。字母D，F与G分别代表着一种类型的函数，各个函数分别用来近似的计算出表面反射特性的一个特定部分。三个函数分别为法线分布函数(Normal **D**istribution Function)，菲涅尔方程(**F**resnel Rquation)和几何函数(**G**eometry Function)：

- **法线分布函数**：估算在受到表面粗糙度的影响下，朝向方向与半程向量一致的微平面的数量。这是用来估算微平面的主要函数。
- **几何函数**：描述了微平面自成阴影的属性。当一个平面相对比较粗糙的时候，平面表面上的微平面有可能挡住其他的微平面从而减少表面所反射的光线。
- **菲涅尔方程**：菲涅尔方程描述的是在不同的表面角下表面所反射的光线所占的比率。

我们将会采用Epic Games在Unreal Engine 4中所使用的函数, 其中D使用Trowbridge-Reitz GGX，F使用Fresnel-Schlick近似(Fresnel-Schlick Approximation)，而G使用Smith’s Schlick-GGX。

#### 法线分布函数

$$
NDF_{GGX TR}(n, h, \alpha) = \frac{\alpha^2}{\pi((n \cdot h)^2 (\alpha^2 - 1) + 1)^2}
$$

在这里$h$表示用来与平面上微平面做比较用的半程向量，而$a$表示表面粗糙度。

​	举例来说，假设给定向量$h$，如果我们的微平面中有35%与向量$h$取向一致，则法线分布函数或者说NDF将会返回0.35。

​	如果我们把$h$当成是不同粗糙度参数下，观察方向与光线方向向量之间的中间向量的话，我们可以得到如下图示的效果：

![image-20240225222453644](https://raw.githubusercontent.com/Chillstepp/MyPicBed/master/master/image-20240225222453644.png)

```glsl
//使用GLSL代码编写的Trowbridge-Reitz GGX法线分布函数是下面这个样子的：

float D_GGX_TR(vec3 N, vec3 H, float a)
{
    float a2     = a*a;
    float NdotH  = max(dot(N, H), 0.0);
    float NdotH2 = NdotH*NdotH;

    float nom    = a2;
    float denom  = (NdotH2 * (a2 - 1.0) + 1.0);
    denom        = PI * denom * denom;

    return nom / denom;
}
```

 

#### 几何函数

几何函数从统计学上近似的求得了微平面间相互遮蔽的比率，这种相互遮蔽会损耗光线的能量。几何函数是一个值域为[0.0, 1.0]的乘数，其中白色或者说1.0表示没有微平面阴影，而黑色或者说0.0则表示微平面彻底被遮蔽。
$$
G_{SchlickGGX}(n, v, k) = \frac{n \cdot v}{(n \cdot v)(1 - k) + k }
$$
![image-20240225230052759](https://raw.githubusercontent.com/Chillstepp/MyPicBed/master/master/image-20240225230052759.png)



​	与NDF类似，几何函数采用一个材料的粗糙度参数作为输入参数，粗糙度较高的表面其微平面间相互遮蔽的概率就越高。我们将要使用的几何函数是GGX与Schlick-Beckmann近似的结合体，因此又称为Schlick-GGX：

​	这里的$k$是$\alpha$的重映射(Remapping)，取决于我们要用的是针对直接光照还是针对IBL光照的几何函数:
$$
k_{direct} = \frac{(\alpha + 1)^2}{8}

$$

$$
k_{IBL} = \frac{\alpha^2}{2}
$$

​	为了有效的估算几何部分，需要将观察方向（几何遮蔽(Geometry Obstruction)）和光线方向向量（几何阴影(Geometry Shadowing)）都考虑进去。我们可以使用史密斯法(Smith’s method)来把两者都纳入其中：
$$
G(n, v, l, k) = G_{sub}(n, v, k) G_{sub}(n, l, k)
$$
使用史密斯法与Schlick-GGX作为$G_{sub}$可以得到如下所示不同粗糙度的视觉效果：

![image-20240225231030162](https://raw.githubusercontent.com/Chillstepp/MyPicBed/master/master/image-20240225231030162.png)

使用GLSL编写的几何函数代码如下：

```glsl
float GeometrySchlickGGX(float NdotV, float k)
{
    float nom   = NdotV;
    float denom = NdotV * (1.0 - k) + k;

    return nom / denom;
}

float GeometrySmith(vec3 N, vec3 V, vec3 L, float k)
{
    float NdotV = max(dot(N, V), 0.0);
    float NdotL = max(dot(N, L), 0.0);
    float ggx1 = GeometrySchlickGGX(NdotV, k);
    float ggx2 = GeometrySchlickGGX(NdotL, k);

    return ggx1 * ggx2;
}
```

#### 菲涅尔方程

​	菲涅尔方程描述的是被反射的光线对比光线被折射的部分所占的比率，这个比率会随着我们观察的角度不同而不同。当光线碰撞到一个表面的时候，菲涅尔方程会根据观察角度告诉我们被反射的光线所占的百分比。利用这个反射比率和能量守恒原则，我们可以直接得出光线被折射的部分以及光线剩余的能量。

​	

​	当垂直观察的时候，任何物体或者材质表面都有一个基础反射率(Base Reflectivity)，**但是如果以一定的角度往平面上看的时候[所有](http://filmicgames.com/archives/557)反光都会变得明显起来。**

​	菲涅尔方程是一个相当复杂的方程式，不过幸运的是菲涅尔方程可以用Fresnel-Schlick近似法求得近似解：
$$
F_{Schlick}(h, v, F_0) = F_0 + (1 - F_0) ( 1 - (h \cdot v))^5
$$
$F_0$表示平面的基础反射率，它是利用所谓**折射指数**(Indices of Refraction)或者说IOR计算得出的。然后正如你可以从球体表面看到的那样，我们越是朝球面掠角的方向上看（此时视线和表面法线的夹角接近90度）菲涅尔现象就越明显，反光就越强：

![image-20240226003238991](https://raw.githubusercontent.com/Chillstepp/MyPicBed/master/master/image-20240226003238991.png)



菲涅尔方程还存在一些细微的问题。其中一个问题是**Fresnel-Schlick近似仅仅对电介质或者说非金属表面有定义**。

菲涅尔方程（Fresnel Equation） - 王江荣的文章 - 知乎
https://zhuanlan.zhihu.com/p/375746359

**对于导体(Conductor)表面（金属），使用它们的折射指数计算基础折射率并不能得出正确的结果**，这样我们就需要使用一种不同的菲涅尔方程来对导体表面进行计算。由于这样很不方便，所以我们预计算出平面对于法向入射的结果（$F_0$，处于0度角，直接看向表面一样），然后基于相应观察角的Fresnel-Schlick近似对这个值进行插值，用这种方法来进行进一步的估算。这样我们就能对金属和非金属材质使用同一个公式了。

平面对于法向入射的响应或者说基础反射率可以在一些大型数据库中找到，比如[这个](http://refractiveindex.info/)。下面列举的这一些常见数值就是从Naty Hoffman的课程讲义中所得到的：

![image-20240226004529325](https://raw.githubusercontent.com/Chillstepp/MyPicBed/master/master/image-20240226004529325.png)

- 所有电介质材质表面的基础反射率都不会高于0.17，这其实是例外而非普遍情况。
- 对于导体或者金属表面而言基础反射率一般是带有色彩的，这也是为什么$F_0$要用RGB三原色来表示的原因（法向入射的反射率可随波长不同而不同）。这种现象我们**只能**在金属表面观察的到。



这些金属表面相比于电介质表面所独有的特性引出了所谓的金属工作流的概念。也就是我们需要额外使用一个被称为金属度(Metalness)的参数来参与编写表面材质。金属度用来描述一个材质表面是金属还是非金属的。

> 理论上来说，一个表面的金属度应该是二元的：要么是金属要么不是金属，不能两者皆是。但是，大多数的渲染管线都允许在0.0至1.0之间线性的调配金属度。这主要是由于材质纹理精度不足以描述一个拥有诸如细沙/沙状粒子/刮痕的金属表面。通过对这些小的类非金属粒子/刮痕调整金属度值，我们可以获得非常好看的视觉效果。



```glsl
vec3 R0 = vec3(0.04);
R0 = mix(R0, surfaceColor.rgb, metalness);//根据金属度作插值
```

Fresnel Schlick近似:

```glsl
vec3 fresnelSchlick(float cosTheta, vec3 F0)
{
    return F0 + (1.0 - F0) * pow(1.0 - cosTheta, 5.0);
}
//其中cosTheta是表面法向量n与观察方向v的点乘的结果。
```

## Cook-Torrance反射率方程

$$
L_o(p,\omega_o) = \int\limits_{\Omega} (k_d\frac{c}{\pi} + k_s\frac{DFG}{4(\omega_o \cdot n)(\omega_i \cdot n)})L_i(p,\omega_i) n \cdot \omega_i  d\omega_i
$$

## 美术工作流 - 编写PBR材质

![image-20240226011342404](https://raw.githubusercontent.com/Chillstepp/MyPicBed/master/master/image-20240226011342404.png)

**反照率**：反照率(Albedo)纹理为每一个金属的纹素(Texel)（纹理像素）指定表面颜色或者基础反射率。这和我们之前使用过的漫反射纹理相当类似，不同的是[所有](http://filmicgames.com/archives/557)光照信息都是由一个纹理中提取的。漫反射纹理的图像当中常常包含一些细小的阴影或者深色的裂纹，而反照率纹理中是不会有这些东西的。它应该只包含表面的颜色（或者折射吸收系数）。