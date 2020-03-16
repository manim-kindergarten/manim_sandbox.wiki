utils文件夹中含有很多常用的函数
* `space_ops.py`
  ----
  **这个文件中主要处理了和空间坐标计算有关的函数**
  - **`get_norm(vect)`**\
    返回向量vect的模长
  - **`quaternion_mult(q1, q2)`**\
    返回两个 _四元数_ q1,q2相乘的乘积
  - **`quaternion_from_angle_axis(angle, axis)`**\
    根据 _轴-角_ 确定用于旋转的 _四元数_\
    返回`[cos(angle/2), sin(abgle/2)*axis]`
  - **`angle_axis_from_quaternion(quaternion)`**\
    返回从四元数确定旋转的轴和角
  - **`quaternion_conjugate(quaternion)`**\
    返回quaternion的共轭四元数
  - **`rotate_vector(vector, angle, axis=OUT)`**\
    返回将vector以axis为轴，旋转angle角度后的向量\
    - 若vector是二维ndarray，则使用复数运算
    - 若vector是三维ndarray，则使用四元数运算
  - **`thick_diagonal(dim, thickness=2)`**\
    返回一个dim*dim大小，对角线宽度为thickness的方阵
  - **`rotation_matrix(angle, axis)`**\
    返回通过角angle轴axis确定的旋转矩阵
  - **`rotation_about_z(angle)`**\
    返回沿z轴旋转angle的旋转矩阵
  - **`z_to_vector(vector)`**\
    返回可以使z轴方向旋转到vector方向的变换矩阵
  - **`angle_between(v1, v2)`**\
    返回两向量v1,v2的夹角
  - **`angle_of_vector(vector)`**\
    返回vector在xy平面投影的极坐标系下的theta
  - **`angle_between_vectors(v1, v2)`**\
    返回两向量v1,v2的夹角
  - **`normalize(vect, fall_back=None)`**\
    返回vect的单位向量
    - 若vect为零向量，且fall_back=None，返回零向量
    - 若vect为零向量，且fall_back不为None，返回fall_back
  - **`cross(v1, v2)`**\
    返回两向量v1,v2的叉积
  - **`get_unit_normal(v1, v2)`**\
    返回向量v1,v2确定的平面的法向量
  - **`compass_directions(n=4, start_vect=RIGHT)`**\
    将TAU分成n份，从start_vect开始返回沿每个方向的单位向量
  - **`complex_to_R3(complex_num)`**\
    复数转化为坐标（z轴为0）
  - **`R3_to_complex(point)`**\
    取坐标前两轴为复数
  - **`complex_func_to_R3_func(complex_func)`**\
    将针对复数的函数转化为针对坐标的函数
  - **`center_of_mass(points)`**\
    返回点集points的重心
  - **`midpoint(point1, point2)`**\
    返回point1，point2的中点
  - **`line_intersection(line1, line2)`**\
    返回两直线交点
    - **注意：** 需要使用`get_start_and_end()`
  - **`get_winding_number(points)`**\
    返回卷绕数


