1. 一个世界坐标系下的模型上的一个三角形面片 可以 对应到纹理上的一个面片 
2. 我们想找到一个空间变换矩阵M，左乘这个空间变换矩阵M即可转换到纹理的坐标系上(即以uv为xy轴的，x^y为z轴的坐标系)
3. 因此 M空间变换矩阵的作用是 从 世界坐标系 变换到 纹理的坐标系上
4. 那么世界坐标系下对于一个三角形面片上的一个点，我们通过重心坐标和三角形面片三个顶点的顶点法线 可以插值出 这个点的法线 n
5. 我们想知道 切线空间的坐标系三个基向量TBN在世界坐标系下的表达是怎样的，如果知道了这个 那么M矩阵正是TBN矩阵，因为某个空间的基向量(1,0,0),(0,1,0),(0,0,1) 转变 到另一个空间的基向量TBN,需要左乘一个TBN矩阵，因此TBN本身正式我们所求的空间变换矩阵。
6. 我们有了三角形面片上某一点的法线n，通过TBN矩阵变换到TBN空间里这个n的向量就是我们TBN空间里的N向量，此时法线贴图里的扰动就是相对于这个N的扰动，从而法线给了纹理复杂凹凸不平的表面。
7. 现在我们可以列一个等式 \
p0,p1,p2是三角形面片世界坐标系下的坐标,ABC即分别为TBN三个向量，f1，f2是TBN坐标系的坐标，形如(u,v,0)，0是因为都在纹理的面片上\
![image](https://github.com/Chillstepp/ChillSoftwareRenderer/assets/50701073/24409dbc-cde7-44ee-afdb-6f1be7f95a56)\
推出:\
![image](https://github.com/Chillstepp/ChillSoftwareRenderer/assets/50701073/196a13b6-51f0-4d2c-ba41-f5265c900168)\
ABC即我们的TBN矩阵

Reference: [How to reconstruct a (3D) linear function from three samples](https://github.com/ssloy/tinyrenderer/wiki/Lesson-6bis:-tangent-space-normal-mapping#how-to-reconstruct-a-3d-linear-function-from-three-samples)