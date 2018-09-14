在[simulator_launch](https://github.com/qinyunchuan/autolabor_simulation/tree/master/simulation_launch)目录下，[navigation.launch](https://github.com/qinyunchuan/autolabor_simulation/blob/master/simulation_launch/launch/navigation.launch)是支持虚拟墙的，[navigation_nake.launch](https://github.com/qinyunchuan/autolabor_simulation/blob/master/simulation_launch/launch/navigation_nake.launch)是不支持虚拟墙的。

1、把采用gmapping保存的地图命名为lidar，对应lidar.yaml和lidar.pgm两个文件。

2、拷贝这两个文件，分别命名为varnish.yaml和varnish.pgm。打开varnish.yaml，把其中的lidar.pgm修改为varnish.pgm。

3、将map_server节点的地图文件设置为varnish,即move_base将基于varnish地图做导航

参考如下：

<node pkg="map_server" type="map_server" name="varnish_map" args="$(find titan_launch)/map/varnish.yaml" >
  </node>

4、新建立一个map_server节点提供lidar地图给amcl做定位，将其发布的map话题修改为lidar_map。

参考如下：

<node pkg="map_server" type="map_server" name="real_map" args="$(find titan_launch)/map/lidar.yaml" >

    <remap from="map" to="lidar_map" />

    <remap from="map_metadata" to="lidar_map_metadata" />

</node>

5、在amcl节点的配置里，通过remap把其订阅的话题修改为lidar_map，另外注意将use_map_topic参数设置为true。

参考如下：

<node pkg="amcl" type="amcl" name="amcl" output="screen">

    <remap from="map" to="lidar_map" />

    <param name="use_map_topic"             value="true"/>

    <param name="first_map_only"            value="false"/>

    <param name="odom_model_type"           value="diff"/>

    <param name="gui_publish_rate"          value="10.0"/>

    <param name="laser_max_beams"           value="60"/>

    <param name="laser_min_range"           value="0.2"/>

    <param name="laser_max_range"           value="6.0"/>

    <param name="min_particles"             value="500"/>

    <param name="max_particles"             value="5000"/>

    <param name="kld_err"                   value="0.02"/>

    <param name="kld_z"                     value="0.99"/>

    <param name="odom_alpha1"               value="0.2"/>

    <param name="odom_alpha2"               value="0.2"/>

    <param name="odom_alpha3"               value="0.2"/>

    <param name="odom_alpha4"               value="0.2"/>

    <param name="laser_z_hit"               value="0.95"/>

    <param name="laser_z_short"             value="0.025"/>

    <param name="laser_z_max"               value="0.025"/>

    <param name="laser_z_rand"              value="0.05"/>

    <param name="laser_sigma_hit"           value="0.2"/>

    <param name="laser_lambda_short"        value="0.1"/>

    <param name="laser_model_type"          value="likelihood_field"/>

    <param name="laser_likelihood_max_dist" value="2.0"/>

    <param name="update_min_d"              value="0.25"/>

    <param name="update_min_a"              value="0.2"/>

    <param name="odom_frame_id"             value="odom"/>

    <param name="base_frame_id"             value="base_link"/>

    <param name="global_frame_id"           value="map"/>

    <param name="resample_interval"         value="3"/>

    <param name="transform_tolerance"       value="0.5"/>

    <param name="recovery_alpha_slow"       value="0.0"/>

    <param name="recovery_alpha_fast"       value="0.0"/>

    <param name="initial_cov_xx"            value="0.25"/>

    <param name="initial_cov_yy"            value="0.25"/>

    <param name="initial_cov_aa"            value="10.0"/>

    <param name="tf_broadcast"              value="true"/>

  </node>

注意：除了前面两行外，其它参数不用参考。

5、采用Linux下的gimp软件打开varnish.pgm，在禁止机器人穿越的地方用黑色涂掉。