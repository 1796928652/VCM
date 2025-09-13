需要提前修改的文件
AHH\ws_livox\src\livox_ros_driver2\launch_ROS1 目录下的msg.....launch 与rviz....launch 
	"bd_list" default="xxxxxxxxxxxx"     修改为雷达SN码

AHH\ws_livox\src\livox_ros_driver2\config     修改MID360_config 
	host_net_info  关于ip的修改
	"lidar_configs" 关于ip的修改      最后两位为雷达sn最后两位

AHH\MPointLIO\src  CMakeLists需要修改为其内容指向的文件的内容 



AHH目录下

#操作一定要先开一个终端 输入下面两行 继续 因为是驱动
source ws_livox/devel/setup.bash
roslaunch livox_ros_driver2 msg_MID360.launch


source MPointLIO/devel/setup.bash
roslaunch point_lio point_mid360.launch


#采集数据并生成全局点云地图
rosbag record /livox/lidar /livox/imu

#播放rosbag 
rosbag play your_data.bag --clock

#保存地图
rosservice call /lio_sam/save_map "resolution:0.1"



#关于建图 的总流程
#先是需要有提前录制的bag文件
#所以 现需要启动驱动
source ws_livox/devel/setup.bash
roslaunch livox_ros_driver2 msg_MID360.launch

#另开终端 启动pointlio
source MPointLIO/devel/setup.bash
roslaunch point_lio point_mid360.launch

#采集数据并生成全局点云地图
rosbag record /livox/lidar /livox/imu
#想结束就按ctrl c 会有bag文件爱你


#注意在进行以下操作前需要将驱动关闭 不然pointlio会有两个连接他

#然后播放录制好的bag文件
rosbag play your_data.bag --clock

#同时重新启动MPointLIO算法节点 
roslaunch point_lio point_mid360.launch 这个会发布/point_lio/body_cloud


#再启动pointcloud_to_pcd保存点云 
roslaunch save_pcd.launch 只需要等play结束 在pcd这个目录下出现记录的pcd

#合并pcd
pcl_concatenate_points_pcd *.pcd 

pcl_viewer output.pcd







