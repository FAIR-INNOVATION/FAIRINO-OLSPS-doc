相机采集指导
========================================================

测量精度
--------------------------------------------------------

.. figure:: camera_capture/camera_planar_measurement_error.png
   :align: center
   :width: 6in

   相机在 X、Y、Z 方向的平面测量误差

适用材质与拍摄方式
--------------------------------------------------------

普通工件（未打磨）
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

可使用结构光或线扫拍摄，采用默认推荐参数。推荐曝光时间为 40～50，增益为 1.0～2.5。

.. list-table:: 工件类型及推荐参数
   :header-rows: 1
   :class: full-grid-table camera-example-table
   :widths: 16 21 30 33

   * - 工件类型
     - 工件实物
     - 点云结果
     - 拍摄参数

   * - 碳钢
     -
       .. image:: camera_capture/structured_light_example_1_workpiece.png
          :alt: 工件实物
     -
       .. image:: camera_capture/structured_light_example_1_point_cloud.png
          :alt: 点云结果
     - | 结构光模式
       | 曝光时间：40
       | 增益：1.0

   * - 碳钢
     -
       .. image:: camera_capture/structured_light_example_2_workpiece.jpeg
          :alt: 工件实物
     -
       .. image:: camera_capture/structured_light_example_2_point_cloud.png
          :alt: 点云结果
     - | 结构光模式
       | 曝光时间：40
       | 增益：1.0

   * - 碳钢
     -
       .. image:: camera_capture/structured_light_example_3_workpiece.jpeg
          :alt: 工件实物
     -
       .. image:: camera_capture/structured_light_example_3_point_cloud.png
          :alt: 点云结果
     - | 结构光模式
       | 曝光时间：40
       | 增益：1.0

   * - 碳钢
     -
       .. image:: camera_capture/line_scan_example_1_workpiece.png
          :alt: 工件实物
     -
       .. image:: camera_capture/line_scan_example_1_point_cloud.png
          :alt: 点云结果
     - | 线扫模式
       | 曝光时间：30
       | 增益：1.0

抛光或高反光工件
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

镜面反射可能使相机接收不到激光或投影图案，造成点云缺失。建议使用线扫，并尝试倾斜扫描以避开主要反射方向。如因反光出现大面积点云空洞，可尝试降低曝光时间。推荐曝光时间为 30，增益为 1.0。

.. list-table:: 工件类型及推荐参数
   :header-rows: 1
   :class: full-grid-table camera-example-table
   :widths: 16 21 30 33

   * - 工件类型
     - 工件实物
     - 点云结果
     - 拍摄参数

   * - 铝板
     -
       .. image:: camera_capture/line_scan_example_2_workpiece.jpeg
          :alt: 工件实物
     -
       .. image:: camera_capture/line_scan_example_2_point_cloud.png
          :alt: 点云结果
     - | 线扫模式
       | 曝光时间：30
       | 增益：1.0

       说明：拍摄此高反光铝板工件时，使相机光轴与工件表面呈约 20° 夹角，或尽量保持平行。

   * - 高抛光碳钢表面
     -
       .. image:: camera_capture/line_scan_example_3_workpiece.jpeg
          :alt: 工件实物
     -
       .. image:: camera_capture/line_scan_example_3_point_cloud.png
          :alt: 点云结果
     - | 线扫模式
       | 曝光时间：30
       | 增益：1.0

       说明：拍摄此高反光铝板工件时，使相机光轴与工件表面呈约 20° 夹角，或尽量保持平行。

   * - 高抛光碳钢表面
     -
       .. image:: camera_capture/line_scan_example_4_workpiece.jpeg
          :alt: 工件实物
     -
       .. image:: camera_capture/line_scan_example_4_point_cloud.png
          :alt: 点云结果
     - | 线扫模式
       | 曝光时间：30
       | 增益：1.0

       说明：拍摄此高反光铝板工件时，使相机光轴与工件表面呈约 20° 夹角，或尽量保持平行。

   * - 不锈钢
     -
       .. image:: camera_capture/line_scan_example_5_workpiece.jpeg
          :alt: 工件实物
     -
       .. image:: camera_capture/line_scan_example_5_point_cloud.png
          :alt: 点云结果
     - | 线扫模式
       | 曝光时间：30
       | 增益：1.0

       说明：拍摄此高反光铝板工件时，使相机光轴与工件表面呈约 20° 夹角，或尽量保持平行。

   * - 不锈钢
     -
       .. image:: camera_capture/structured_light_example_4_workpiece.jpeg
          :alt: 工件实物
     -
       .. image:: camera_capture/structured_light_example_4_point_cloud.png
          :alt: 点云结果
     - | 结构光模式
       | 曝光时间：40
       | 增益：1.0

.. note::

   如果工件为黑色或抛光材质，且生产节拍不允许增加喷粉、扫描和清洗环节，优先使用线扫。对于表面哑光或粗糙的黑色工件，也可使用结构光。

可调参数
--------------------------------------------------------

线扫模式
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table:: 线扫模式的曝光时间与增益
   :header-rows: 1
   :widths: 19 16 17 48

   * - 参数
     - 默认值
     - 设置范围
     - 说明
   * - 曝光时间
     - 30
     - 10～40
     - 曝光时间越长，相机接收到的光线越多，图像越亮。
   * - 增益
     - 2.5
     - 1.0～2.5
     - 提高增益可使图像变亮，降低增益可使图像变暗。

结构光模式
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table:: 结构光模式的曝光时间与增益
   :header-rows: 1
   :widths: 19 16 17 48

   * - 参数
     - 默认值
     - 设置范围
     - 说明
   * - 曝光时间
     - 30
     - 10～40
     - 曝光时间越长，相机接收到的光线越多，图像越亮。
   * - 增益
     - 2.5
     - 1.0～2.5
     - 提高增益可使图像变亮，降低增益可使图像变暗。
