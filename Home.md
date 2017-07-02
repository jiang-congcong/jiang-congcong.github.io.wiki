Welcome to the jiang-congcong.github.io wiki!
创建Catkin程序包步骤：
第一步：$ mkdir -p ~/catkin_ws/src(----catkin_ws是名字，catkin_+名字，例如：catkin_ling,catkin_jiang,catkin_liu)
第二步:$ cd ~/catkin_ws/src
第三步：$ cd ~/catkin_ws/
第四步：$ catkin_make
第五步：$ catkin_create_pkg beginner_tutorials std_msgs rospy roscpp
（----catkin_create_pkg创建一个名叫begining_tutorials的新程序包，begining_tutorials为名字，可以任意取,这个程序包依靠std_msgs、rospy、roscpp    创建一个名为beginner_tutorials的文件夹，这个文件夹里面包含一个package.xml文件和一个CMakeLists.txt文件，这两个文件都已经自动包含了部分你在执行catkin_create_pkg命令时提供的信息。）(catkin_create_pkg用法：# catkin_create_pkg <package_name> [depend1] [depend2] [depend3]，package_name为你要创建的这个包的名称，例如上面的beiging_tutorials,depend1、depend2、depend3是你要依赖的程序包，代码中尖括号<>,[]都不要。)