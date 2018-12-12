# 未完稿
# 介紹如何運行Gmapping
![](https://s4.aconvert.com/convert/p3r68-cdx67/cbkek-1v7op.png)\
上圖為Gmapping運行架構圖

運行Gmapping需要發佈三項資料，分別是
1. 雷射測距儀的雷射數據scan發佈在/scan
2. laser到baselink的轉換矩陣發佈在/tf
3. baselink到odom的轉換矩陣發佈在/tf

其中
* 運行LMS1xx_node可將雷射數據scan發佈於/scan
* 運行static_transfrom_publisher_base_link_to_laser可將laser到baselink的轉換矩陣發佈於/tf
* 運行laser_scan_matcher_node可透過雷射數據scan與laser到baselink的轉換矩陣，可演算出baselink到odom的轉換矩陣並發佈於/tf

只要運行以上節點再運行gmapping_node，gmapping_node就可以開始正常運作。最後完成建圖時，運行map_saver將已建立完成之地圖儲存起來。

以下是launch檔內容

`<launch>`

`#### publish laser -> base_link transform ###########`

  `<node pkg="tf" type="static_transform_publisher" name="static_transform_publisher_base_link_to_laser"`\
    `args="0.0 0.0 0.0 0.0 0.0 0.0 /base_link /laser 100" />`\
args分別是x y z qx qy qz qw frame_id child_frame_id  period_in_ms

`#### start the LMS1xx_node ##############################`

  `<node pkg="lms1xx" type="LMS1xx_node" name="LMS1xx_node" output="screen">`\
   `<param name="host" value="192.168.1.14"/>`\
  `</node>`\
host用來設定IP位置

`#### start the laser_scan_matcher ##############################`

  `<node pkg="laser_scan_matcher" type="laser_scan_matcher_node"`\
    `name="laser_scan_matcher_node" output="screen">`\
    `<param name="fixed_frame" value = "odom"/>`\
  `</node>`\
因為里程計的frame_id是odom，fixed_frame要設定為odom才會被認為是里程計

`#### start the slam_gmapping ##############################`

  `<node name="gmapping_node" pkg="gmapping" type="slam_gmapping">`\
    `<param name="map_udpate_interval" value="0.5"/>`\
  `</node>`\
map_udpate_interval是地圖更新的速度，單位是秒/次數

`</launch>`

以下是需要透過apt安裝的程式

安裝LMS1xx_node:\
`sudo apt-get install ros-kinetic-lms1xx`\
安裝laser_scan_matcher_node:\
`sudo apt-get install ros-kinetic-laser-scan-matcher`\
安裝gmapping_node:\
`sudo apt-get install ros-kinetic-slam-gmapping`\
安裝map server:\
`sudo apt-get install ros-kinetic-map-server`

# 介紹如何運行Navigation
![](https://s4.aconvert.com/convert/p3r68-cdx67/cb8hu-2ho17.png)\
上圖為Navigation運行架構圖

Navigation主要分為兩個程式在運行，一個是負責處理定位方面的amcl，另一個則是負責處理避障、導航與控制方面的move_base
