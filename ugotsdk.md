Welcome to the UGOT wiki!



# [pip install ugot](https://pypi.org/project/ugot/)



![pre install](https://github.com/nmww/UGOT/assets/6917516/1bdb60ea-3fa6-4280-ab25-dfcafbec8c7f)


## [ugot  依赖文件安装脚本](https://github.com/nmww/UGOT/wiki/ugotsdk-%E4%BE%9D%E8%B5%96%E5%BA%93%E6%96%87%E4%BB%B6%E5%AE%89%E8%A3%85)








# ugot module


### _class_ ugot.UGOT()
基类：`object`


#### scan_device()
搜索扫描设备

搜索获取同一局域网内的UGOT设备并打印.


* **参数**

    **无** – 



* **返回**

    格式：{“设备名称1”:”IP地址1”,”设备名称2”:”IP地址2”,…}



* **返回类型**

    name_list (dict)



#### initialize(device_ip)
初始化设备

通过IP地址初始化相关设备.


* **参数**

    **device_ip** (*str*) – 设备的IP地址字符串



* **返回**

    无



#### transform_set_chassis_height(height: float)
设置变形车底盘高度


* **参数**

    **height** (*int*) – [1-7] 单位厘米



* **返回**

    无



#### transform_move_speed(direction, speed)
变形工程车前进/后退运动


* **参数**

    
    * **direction** (*int*) – 方向（0：前进；1：后退）


    * **speed** (*int*) – [5-80] 速度，单位 厘米/秒



* **返回**

    无



#### transform_turn_speed(turn: int, speed: int)
变形工程车左转/右转运动


* **参数**

    
    * **turn** (*int*) – 方向（2：左转；3：右转）


    * **speed** (*int*) – [5-280] 速度，单位 度/秒



* **返回**

    无



#### transform_move_speed_times(direction, speed, times, unit)
控制变形车前后运动x秒/cm后停止


* **参数**

    
    * **direction** (*int*) – 方向（0：前进；1：后退）


    * **speed** (*int*) – [5-80] 速度，单位 厘米/秒


    * **times** (*int*) – [0-200] 持续范围


    * **unit** (*int*) – 单位类型（0：表示按秒运动；1：表示按厘米运动）



* **返回**

    无



#### transform_turn_speed_times(turn, speed, times, unit)
控制变形车左右运动x秒/度后停止


* **参数**

    
    * **turn** (*int*) – 方向（2：左转；3：右转）


    * **speed** (*int*) – [5-280] 速度，单位 度/秒


    * **times** (*int*) – [0-200] 持续范围


    * **unit** (*int*) – 单位类型（0：表示按秒运动；2：表示按度运动）



* **返回**

    无



#### transform_move_turn(direction, speed, turn, turn_speed)
控制变形车向指定方向运动同时做旋转运动


* **参数**

    
    * **direction** (*int*) – 方向（0：前进；1：后退）


    * **speed** (*int*) – [5-80] 前进/后退速度，单位 厘米/秒


    * **turn** (*int*) – 方向（2：左转；3：右转）


    * **turn_speed** (*int*) – [5-280] 旋转速度，单位 度/秒



* **返回**

    无



#### transform_motor_control(lf, rf, lb, rb)
控制变形车四个电机转动


* **参数**

    
    * **lf** (*int*) – 左前轮速度，[-360, 360] 单位 转/分


    * **rf** (*int*) – 右前轮速度，[-360, 360] 单位 转/分


    * **lb** (*int*) – 左后轮速度，[-360, 360] 单位 转/分


    * **rb** (*int*) – 右后轮速度，[-360, 360] 单位 转/分



* **返回**

    无



#### transform_stop()
变形车停止运动


* **返回**

    无



#### transform_arm_control(joint, position, time)
设置变形车四个臂角度


* **参数**

    
    * **joint** (*int*) – 臂(1:左前臂；2:左后臂；3:右后臂；4:右前臂)


    * **position** (*int*) – 角度，单位 度


    * **time** (*int*) – 时长，单位 ms



* **返回**

    无



#### transform_adaption_control(option)
开启/关闭自适应，变形车可以根据不同地形调整姿态


* **参数**

    **option** (*bool*) – 开关状态 True表示开，False表示关



* **返回**

    无



#### mecanum_translate_speed(angle, speed)
麦轮车向指定方向做平移运动


* **参数**

    
    * **angle** (*int*) – [-180, 180] 角度 单位:度(以XY为平面，Y轴为0度方向，左[0, -180] 右[0, 180])


    * **speed** (*int*) – [5-80] 前进/后退速度，单位 厘米/秒



* **返回**

    无



#### mecanum_translate_speed_times(angle, speed, times, unit)
麦轮车向指定方向做平移运动x秒/cm后停止


* **参数**

    
    * **angle** (*int*) – [-180, 180] 角度 单位:度(以XY为平面，Y轴为0度方向，左[0, -180] 右[0, 180])


    * **speed** (*int*) – [5-80] 速度，单位 度/秒


    * **times** (*int*) – [0-200] 持续范围


    * **unit** (*int*) – 单位类型（0：表示按秒运动；1：表示按厘米运动）


Returns:


#### mecanum_move_xyz(x_speed, y_speed, z_speed)
控制麦轮车以指定速度沿指定方向持续运动


* **参数**

    
    * **x_speed** (*int*) – x轴方向速度 [-80, 80]


    * **y_speed** (*int*) – y轴方向速度 [-80, 80]


    * **z_speed** (*int*) – z轴方向速度 [-280, 280]


Returns:


#### mecanum_move_speed(direction, speed)
麦轮车前进/后退运动


* **参数**

    
    * **direction** (*int*) – 方向（0：前进；1：后退）


    * **speed** (*int*) – [5-80] 速度，单位 厘米/秒



* **返回**

    无



#### mecanum_turn_speed(turn, speed)
麦轮车左转/右转运动


* **参数**

    
    * **turn** (*int*) – 方向（2：左转；3：右转）


    * **speed** (*int*) – [5-280] 速度，单位 度/秒



* **返回**

    无



#### mecanum_move_speed_times(direction, speed, times, unit)
控制麦轮车前后运动x秒/cm后停止


* **参数**

    
    * **direction** (*int*) – 方向（0：前进；1：后退）


    * **speed** (*int*) – [5-80] 速度，单位 厘米/秒


    * **times** (*int*) – [0-200] 持续范围


    * **unit** (*int*) – 单位类型（0：表示按秒运动；1：表示按厘米运动）



* **返回**

    无



#### mecanum_turn_speed_times(turn, speed, times, unit)
控制麦轮车左右运动x秒/度后停止


* **参数**

    
    * **turn** (*int*) – 方向（2：左转；3：右转）


    * **speed** (*int*) – [5-280] 速度，单位 度/秒


    * **times** (*int*) – [0-200] 持续范围


    * **unit** (*int*) – 单位类型（0：表示按秒运动；2：表示按度运动）



* **返回**

    无



#### mecanum_move_turn(angle, speed, turn, turn_speed)
控制麦轮车向指定方向运动同时做旋转运动


* **参数**

    
    * **angle** (*int*) – [-180, 180] 角度 单位:度(以XY为平面，Y轴为0度方向，左[0, -180] 右[0, 180])


    * **speed** (*int*) – [5-80] 前进/后退速度，单位 厘米/秒


    * **turn** (*int*) – 方向（2：左转；3：右转）


    * **turn_speed** (*int*) – [5-280] 旋转速度，单位 度/秒



* **返回**

    无



#### mecanum_motor_control(lf, rf, lb, rb)
控制麦轮车四个电机转动


* **参数**

    
    * **lf** (*int*) – 左前轮速度，[-360, 360] 单位 转/分


    * **rf** (*int*) – 右前轮速度，[-360, 360] 单位 转/分


    * **lb** (*int*) – 左后轮速度，[-360, 360] 单位 转/分


    * **rb** (*int*) – 右后轮速度，[-360, 360] 单位 转/分



* **返回**

    无



#### mecanum_stop()
麦轮车停止运动


* **返回**

    无



#### balance_start_balancing()
启动小车并保持自平衡


* **返回**

    无



#### balance_stop_balancing()
停止小车并保持自平衡


* **返回**

    无



#### balance_set_acceleration(acceleration)
设置平衡车加速度


* **参数**

    **acceleration** (*float*) – 加速度



* **返回**

    无



#### balance_reset_acceleration()
重置平衡车加速度


* **返回**

    无



#### balance_move_speed(direction, speed)
平衡车前进/后退运动


* **参数**

    
    * **direction** (*int*) – 方向（0：前进；1：后退）


    * **speed** (*int*) – [5-80] 速度，单位 厘米/秒



* **返回**

    无



#### balance_turn_speed(turn, speed)
平衡车左转/右转运动


* **参数**

    
    * **turn** (*int*) – 方向（2：左转；3：右转）


    * **speed** (*int*) – [5-360] 速度，单位 度/秒



* **返回**

    无



#### balance_move_speed_times(direction, speed, times, unit)
控制平衡车前后运动x秒/cm后停止


* **参数**

    
    * **direction** (*int*) – 方向（0：前进；1：后退）


    * **speed** (*int*) – [5-80] 速度，单位 厘米/秒


    * **times** (*int*) – [0-200] 持续范围


    * **unit** (*int*) – 单位类型（0：表示按秒运动；1：表示按厘米运动）



* **返回**

    无



#### balance_turn_speed_times(turn, speed, times, unit)
控制平衡左右运动x秒/度后停止


* **参数**

    
    * **turn** (*int*) – 方向（2：左转；3：右转）


    * **speed** (*int*) – [5-360] 速度，单位 度/秒


    * **times** (*int*) – [0-200] 持续范围


    * **unit** (*int*) – 单位类型（0：表示按秒运动；2：表示按度运动）



* **返回**

    无



#### balance_move_turn(direction, speed, turn, turn_speed)
控制平衡车指定方向运动同时做旋转


* **参数**

    
    * **direction** (*int*) – 方向（0：前进；1：后退）


    * **speed** (*int*) – [5-80] 前进/后退速度，单位 厘米/秒


    * **turn** (*int*) – 方向（2：左转；3：右转）


    * **turn_speed** (*int*) – [5-360] 旋转速度，单位 度/秒



* **返回**

    无



#### mechanical_clamp_release()
打开夹手


* **返回**

    无



#### mechanical_clamp_close()
闭合夹手


* **返回**

    无



#### mechanical_get_clamp_status()
获取夹手状态


* **返回**

    0 打开，1，闭合



* **返回类型**

    状态 (int)



#### mechanical_arms_restory()
机械臂复位


* **返回**

    无



#### mechanical_joint_control(angle1, angle2, angle3, duration)
机械臂关节角度控制


* **参数**

    
    * **angle1** (*int*) – 关节1角度 [-90, 90] 单位：度


    * **angle2** (*int*) – 关节2角度 [-80, 110] 单位：度


    * **angle3** (*int*) – 关节3角度 [-90, 90] 单位：度


    * **duration** (*int*) – 运行时长 [20, 5000] 单位：毫秒


Returns:


#### mechanical_single_joint_control(joint, angle, duration)
机械臂单个关节角度控制


* **参数**

    
    * **joint** (*int*) – 关节序号(1: 关节1, 2: 关节2, 3: 关节3)


    * **angle** (*int*) – 关节角度(关节1：[-90, 90], 关节2：[-80, 110], 关节3：[-90, 90], )


    * **duration** (*int*) – 运行时长 [20, 5000] 单位：毫秒



* **返回**

    无



#### mechanical_move_axis(x, y, z, duration)
以小车为坐标系，逆解算机械臂，移动到位置x,y,z


* **参数**

    
    * **x** (*float/int*) – x坐标 [-5, 25] 单位cm


    * **y** (*float/int*) – y坐标 [-25, 25] 单位cm


    * **z** (*float/int*) – z坐标 [-16, 16] 单位cm


    * **duration** (*int*) – 运行时长 [20, 5000] 单位：毫秒


Returns:


#### load_models(models)
加载模型，可选多个


* **参数**

    **models** (*list*) – 要加载的模型列表，对应关系为： knn: ‘custom_knn’, 人体姿态: ‘human_pose’, 文字识别: ‘word_recognition’,
    颜色识别: ‘color_recognition’, ArpilTag/二维码: ‘apriltag_qrcode’,
    表情识别/人脸特征: ‘face_attribute’, 车牌识别: ‘lpd_recognition’, 手势识别: ‘gesture’,
    交通识别标识: ‘traffic_sign’, 人脸识别: ‘face_recognition’, 单轨/双轨: ‘line_recognition’



* **返回**

    是否加载成功 True or False



#### release_models(models=None)
卸载模型


* **参数**

    **models** (*list*) – 要卸载的模型列表，参数同load_models的参数。默认为None，如果不传，则卸载所有模型



* **返回**

    是否卸载成功 True or False



#### get_qrcode_apriltag_total_info()
获取二维码&AprilTag信息


* **参数**

    **无** – 



* **返回**

    [qrcode, id, center_x, center_y, height, width, area, distance5, distance7, distance10, x, y, z]


        * **qrcode(str)**

            二维码内容



        * **id(int)**

            AprilTag id



        * **center_x(float)**

            AprilTag 中心点x



        * **center_y(float)**

            AprilTag 中心点y



        * **height(float)**

            AprilTag 高度



        * **width(float)**

            AprilTag 宽度



        * **area(float)**

            AprilTag 面积



        * **distance5(float)**

            AprilTag(5x5cm)距离



        * **distance7(float)**

            AprilTag(7x7cm)距离



        * **distance10(float)**

            AprilTag(10x10cm)距离



        * **x(float)**

            AprilTag卡片姿态角度 x



        * **y(float)**

            AprilTag卡片姿态角度 y



        * **z(float)**

            AprilTag卡片姿态角度 z





* **返回类型**

    二维码&AprilTag识别结果 (list)



#### get_license_plate_total_info()
获取车牌信息


* **参数**

    **无** – 



* **返回**

    [number, type, center_x, center_y, height, width, area]


        * **number(str)**

            车牌号



        * **type(str)**

            车牌类型（蓝牌/绿牌）



        * **center_x(float)**

            中心点x



        * **center_y(float)**

            中心点y



        * **height(float)**

            高度



        * **width(float)**

            宽度



        * **area(float)**

            面积





* **返回类型**

    车牌识别结果 (list)



#### get_pose_total_info()
返回识别到的人体关键点坐标


* **参数**

    **无** – 



* **返回**

    姿势识别结果(list) [右耳x, y, 右眼x, y, 鼻子x, y, 左眼x, y, 左耳x, y, 右手x, y, 右肘x, y, 右肩x, y, 左肩x, y, 左肘x, y, 左手x, y, 右胯x, y, 左胯x, y, 右膝x, y, 左膝x, y, 右脚x, y, 左脚x, y, ]



#### get_traffic_total_info()
获取交通标志识别结果


* **参数**

    **无** – 



* **返回**

    [sign, center_x, center_y, height, width, area]


        * **sign(str)**

            交通标志(绿灯, 鸣笛, 左转, 右转, 斑马线, 红灯, 注意儿童, 禁止长时间停车, 进入隧道, 黄灯)



        * **center_x(float)**

            中心点x



        * **center_y(float)**

            中心点y



        * **height(float)**

            高度



        * **width(float)**

            宽度



        * **area(float)**

            面积





* **返回类型**

    交通标志识别结果 (list)



#### get_face_recognition_total_info()
人脸识别结果


* **返回**

    [name, count, center_x, center_y, height, width, area]


        * **name(str)**

            姓名（不认识的话则为陌生人）



        * **count(int)**

            识别到的人脸数量



        * **center_x(float)**

            中心点x



        * **center_y(float)**

            中心点y



        * **height(float)**

            高度



        * **width(float)**

            宽度



        * **area(float)**

            面积





* **返回类型**

    人脸识别结果(list)



#### get_face_characteristic_total_info()
获取人脸特征识别结果


* **参数**

    **无** – 



* **返回**

    [gender, mask_info, emotion, male_count, female_count, mask_count, notwell_mask_count, unmask_count, center_x, center_y, height, width, area]


        * **gender(str)**

            性别



        * **mask_info(str)**

            口罩情况



        * **emotion(str)**

            表情



        * **male_count(int)**

            男性数量



        * **female_count(int)**

            女性数量



        * **mask_count(int)**

            佩戴口罩数量



        * **notwell_mask_count(int)**

            未佩戴好口罩数量



        * **unmask_count(int)**

            未佩戴口罩数量



        * **center_x(float)**

            中心点x



        * **center_y(float)**

            中心点y



        * **height(float)**

            高度



        * **width(float)**

            宽度



        * **area(float)**

            面积





* **返回类型**

    人脸特征识别结果 (list)



#### set_track_recognition_line(line_type)
设置当前识别的车道线类型


* **参数**

    **line_type** (*int*) – 0: 单轨, 1: 双轨



* **返回**

    无



#### get_single_track_total_info()
获取单轨识别结果


* **参数**

    **无** – 



* **返回**

    [offset, type, x, y]


        * **offset(int)**

            单轨偏移量



        * **type(int)**

            单轨线类型(1 直线, 2 y字路口, 3 十字路口, 0 无线)



        * **x(float)**

            路口坐标x



        * **y(float)**

            路口坐标y





* **返回类型**

    单轨识别结果(list)



#### get_double_track_total_info()
获取双轨识别结果


* **参数**

    **无** – 



* **返回**

    [offset, type, x, y]


        * **offset(int)**

            双轨偏移量



        * **type(int)**

            双轨线类型(1 直线, 2 路口, 0 无线)



        * **x(float)**

            路口坐标x



        * **y(float)**

            路口坐标y





* **返回类型**

    双轨识别结果(list)



#### get_color_total_info()
获取颜色识别结果


* **参数**

    **无** – 



* **返回**

    [color, shape, center_x, center_y, height, width, area]


        * **color(str)**

            颜色



        * **shape(str)**

            形状(小球/方块)



        * **center_x(float)**

            中心点x



        * **center_y(float)**

            中心点y



        * **height(float)**

            高度



        * **width(float)**

            宽度



        * **area(float)**

            面积





* **返回类型**

    颜色识别结果 (list)



#### get_words_result()
获取文字识别结果


* **参数**

    **无** – 



* **返回类型**

    文字识别结果 (str)



#### get_gesture_result()
获取手势识别结果


* **参数**

    **无** – 



* **返回**

    (石头/剪刀/布/ok/点赞)



* **返回类型**

    手势识别结果 (str)



#### play_sound(data, wait=False)
播放内置音效


* **参数**

    
    * **data** (*str*) – 待播放内容
    动物分类: bear 熊, bird 鸟, chicken 鸡, cow 牛, dog 狗, elephant 大象, giraffe 长颈鹿, horse 马, lion 狮子, monkey 猴子, pig 猪, rhinoceros 犀牛, sealions 海狮, tiger 老虎, walrus 海象
    命令分类: complete 完成, cover 掩护, move 移动, received 收到, support 支援, transfiguration 变身, yes 遵命
    情绪分类: happy 高兴, yawn 哈欠, snoring 呼噜, surprise 惊讶, actingcute 热泪盈眶, angry 生气, fail 失败, lose 失落, doubt 疑问, nonsense 呓语, cheerful 愉快, come_and_play 歌曲1, flexin 歌曲2, london_bridge 歌曲3, yankee_doodle 歌曲4
    机器分类: ambulance 救护车, busy_tone 忙音, carhorn 汽车喇叭, carhorn1 汽车喇叭1, doorbell 门铃, engine 引擎, laser 激光, meebot 小黄人, police_car_1 警车1, police_car_2 警车2, ringtones 来电铃声, robot 机器人, telephone_call 电话呼叫, touch_tone 按键音, wave 电波


    * **wait** (*bool**, **optional*) – 是否阻塞, 默认False, 不阻塞



* **返回**

    无



#### play_sound_upload(data, wait=False)
播放上传的音频


* **参数**

    
    * **data** (*str*) – 待播放内容，需要加上文件类型后缀


    * **wait** (*bool**, **optional*) – 是否阻塞, 默认False, 不阻塞



* **返回**

    无



#### play_record(data, wait=False)
播放录音


* **参数**

    
    * **data** (*string*) – 待播放的录音


    * **wait** (*bool**, **optional*) – 是否阻塞, 默认False, 不阻塞



* **返回**

    无



#### play_tone(tone, beat, wait=False)
播放音调


* **参数**

    
    * **tone** (*str*) – 音调 (C5, D5, E5, F5, G5, A5, B5, C6)


    * **beat** (*int*) – 节拍 (0: 1/8拍, 1: 1/4拍, 2: 1/2拍, 3: 1拍, 4: 2拍)



* **返回**

    无



#### start_audio_asr()
启动监听


* **返回**

    听到的语音内容 (str)



#### start_audio_nlp(data, wait=False)
监听语音并进行回答NLP


* **参数**

    
    * **data** (*string*) – 问题


    * **wait** (*bool**, **optional*) – True阻塞等待, 默认False, 不阻塞



* **返回**

    无



#### play_audio_tts(data, voice_type=0, wait=False)
播放TTS语音


* **参数**

    
    * **data** (*string*) – 待播放内容


    * **voice_type** (*int*) – 音色(0: 女声, 1: 男声) 默认为0女声


    * **wait** (*bool**, **optional*) – 是否阻塞, 默认False, 不阻塞



* **返回**

    无



#### set_volume(volume)
设置音量


* **参数**

    **volume** (*int*) – 音量 (0-100)



* **返回**

    无



#### get_volume()
获取音量


* **返回**

    [volume, isMute]

        :volume(int) 音量值 0-100
        :isMute(bool) 是否静音




* **返回类型**

    音量情况 (list)



#### stop_audio()
停止播放声音


* **返回**

    无



#### enable_audio_direction()
开启声源定位


* **返回**

    无



#### disable_audio_direction()
关闭声源定位


* **返回**

    无



#### get_audio_direction()
获取声源定位方向


* **返回**

    (左方/右方/前方/后方)



* **返回类型**

    声源方向 (str)



#### screen_display_background(color)
主控显示屏显示背景色


* **参数**

    **color** (*int*) – [0-8] 0 黑色;1 白色;2 紫色;3 红色;4 橙色;5 黄色;6 绿色;7 青色;8 蓝色



* **返回**

    无



#### screen_print_text(text, color)
主控显示屏打印文字


* **参数**

    
    * **text** (*string*) – 要打印的文字内容


    * **color** (*int*) – [0-8] 0 黑色;1 白色;2 紫色;3 红色;4 橙色;5 黄色;6 绿色;7 青色;8 蓝色



* **返回**

    无



#### screen_print_text_newline(text, color)
主控显示屏打印文字并换行


* **参数**

    
    * **text** (*string*) – 要打印的文字内容


    * **color** (*int*) – [0-8] 0 黑色;1 白色;2 紫色;3 红色;4 橙色;5 黄色;6 绿色;7 青色;8 蓝色



* **返回**

    无



#### screen_clear()
清空主控显示屏


* **返回**

    无



#### show_light_rgb(lights, red, green, blue)
主控灯条按照RGB颜色显示


* **参数**

    
    * **lights****[****list****]** – 灯条数组 [0 - 3] 0:上灯条 1:左灯条 2:右灯条 3:下灯条


    * **red** (*int*) – [0-255] R值


    * **green** (*int*) – [0-255] G值


    * **blue** (*int*) – [0-255] B值



* **返回**

    无



#### show_light_hsv(lights, hue_percent, saturation, value)
主控灯条按照颜色、饱和度、亮度显示


* **参数**

    
    * **lights****[****list****]** – 灯条数组 [0 - 3] 0:上灯条 1:左灯条 2:右灯条 3:下灯条


    * **hue_percent** (*int*) – [0-100] 颜色


    * **saturation** (*int*) – [0-100] 饱和度


    * **value** (*int*) – [0-100] 亮度



* **返回**

    无



#### show_light_rgb_effect(red, green, blue, effect)
主控灯条显示等效（按照RGB）


* **参数**

    
    * **red** (*int*) – [0-255] R值


    * **green** (*int*) – [0-255] G值


    * **blue** (*int*) – [0-255] B值


    * **effect** (*int*) – [0-3] 灯效类型 0:常亮 1:关闭 2:呼吸 3:闪烁



* **返回**

    无



#### show_light_hsv_effect(hue_percent, saturation, value, effect)
主控灯条显示等效（按照颜色、饱和度、亮度）


* **参数**

    
    * **hue_percent** (*int*) – [0-100] 颜色


    * **saturation** (*int*) – [0-100] 饱和度


    * **value** (*int*) – [0-100] 亮度


    * **effect** (*int*) – [0-3] 灯效类型 0:常亮 1:关闭 2:呼吸 3:闪烁



* **返回**

    无



#### turn_off_lights()
关闭所有灯光


* **返回**

    无



#### read_distance_data(id)
读取传感器数据


* **参数**

    **id** (*int*) – 传感器ID



* **返回**

    距离 (int) 单位是cm, 如果为-1，表示未获取到



#### read_gyro_data()
读取陀螺仪数据


* **返回**

    [pitch, roll, yaw, gyro_x, gyro_y, gyro_z, accel_x, accel_y, accel_z]


        * **pitch(float)**

            俯仰角



        * **roll(float)**

            横滚角



        * **yaw(float)**

            偏航角



        * **gyro_x(float)**

            角速度x



        * **gyro_y(float)**

            角速度y



        * **gyro_z(float)**

            角速度z



        * **accel_x(float)**

            加速度x



        * **accel_y(float)**

            加速度y



        * **accel_z(float)**

            加速度z





* **返回类型**

    陀螺仪数据 (list)



#### get_attitude()
获取主控姿态


* **返回**

    [is_lean_forward, is_lean_backward, is_lean_left, is_lean_right, is_screen_up, is_screen_down, is_shake]


        * **is_lean_forward(bool)**

            是否向前倾斜



        * **is_lean_backward(bool)**

            是否向后倾斜



        * **is_lean_left(bool)**

            是否左倾斜



        * **is_lean_right(bool)**

            是否右倾斜



        * **is_screen_up(bool)**

            是否屏幕朝上



        * **is_screen_down(bool)**

            是否屏幕朝下



        * **is_shake(bool)**

            是否震动





* **返回类型**

    陀螺仪数据 (list)



#### enable_broadcast()
开启局域网广播


* **返回**

    无



#### disable_broadcast()
关闭局域网广播


* **返回**

    无



#### send_broadcast_message(message)
发送局域网广播消息


* **参数**

    **message** (*str*) – 要发送的消息


Returns:


#### set_broadcast_channel(channel)
设置域网广播频道


* **参数**

    **channel** (*int*) – 频道，取值范围[0-99]



* **返回**

    无



#### get_broadcast_message()
获取接收到的局域网广播消息内容


* **返回**

    消息内容(str)



#### get_wifi_status()
获取当前连接的Wi-Fi信息


* **返回**

    [ssid, ip_address, mac, rssi, key_mgmt]


        * **ssid (str)**

            ssid



        * **ip_address (str)**

            ip地址



        * **mac (str)**

            mac地址



        * **rssi (str)**

            信号强度



        * **key_mgmt (str)**

            加密方式





* **返回类型**

    Wi-Fi信息(list)



#### get_power_status()
获取电池状态


* **返回**

    [scale, power_plug, status]


        * **scale (int)**

            电量百分比



        * **power_plug (bool)**

            是否插入电源线



        * **status (int)**

            状态 (0 正常, 1 低电, 2 充电中, 3 充满电, 4 异常)





* **返回类型**

    状态 (list)



#### get_bluetooth_status()
获取当前蓝牙信息


* **返回**

    [poweron, connected, remote_device_name, remote_device_address]


        * **poweron(bool)**

            是否打开蓝牙



        * **connected(bool)**

            是否连接蓝牙外设



        * **remote_device_name(str)**

            外设名称



        * **remote_device_address(str)**

            外设名称 mac address





* **返回类型**

    蓝牙状态信息 (list)



#### get_joypad_pressing_buttons()
获取当前按下的按钮


* **返回**

    当前按下的按钮列表[]，对应值为：

        L1: 按钮L1, L2: 按钮L2, LS: 左滚轮按下按钮
        R1: 按钮R1, R2: 按钮R2, RS: 右滚轮按下按钮
        U: 方向键上, D: 方向键下, L: 方向键左, R: 方向键右
        X: 按钮X, Y: 按钮Y, A: 按钮A, B: 按钮B




* **返回类型**

    列表 (list)



#### get_joypad_coordinate()
获取手柄滚轮坐标


* **返回**

    [LX, LY, RX, RY]


        * **LX(int)**

            左滚轮X坐标 取值范围 [-255, 255]



        * **LY(int)**

            左滚轮Y坐标 取值范围 [-255, 255]



        * **RX(int)**

            右滚轮X坐标 取值范围 [-255, 255]



        * **RY(int)**

            右滚轮Y坐标 取值范围 [-255, 255]





* **返回类型**

    滚轮坐标 (list)



#### get_mac_address()
获取主控mac地址


* **返回**

    mac地址(str)



#### get_device_name()
获取主控名称


* **返回**

    UGOT_XXXX



* **返回类型**

    主控名称(str)



#### get_peripheral_devices_list()
获取所有外接设备列表


* **返回**

    [ {‘type’: ‘’, ‘deviceId’: ‘’, ‘firmware’: ‘’, ‘serial’: ‘’, ……]


        * **type (str)**

            设备类型 motor: 电机, servo: 舵机, power: 电池, Clamp: 抓手, Infrared: 测距传感器



        * **deviceId (str)**

            设备ID



        * **firmware (str)**

            设备版本



        * **serial (str)**

            设备序列号





* **返回类型**

    设备列表 (list)



#### set_pin_level(pin, level)
设置引脚电平


* **参数**

    
    * **pin** (*int*) – 引脚序号，可设置的引脚为4/5/6


    * **level** (*bool*) – True高电平，False低电平



* **返回**

    无



#### read_pin_level(pin)
读取引脚电平


* **参数**

    **pin** (*int*) – 引脚序号，可设置的引脚为4/5/6



* **返回**

    1高电平 0低电平



* **返回类型**

    电平 (int)



#### set_pin_pwm(pin, duty_cycle)
将一个模拟数值写进引脚


* **参数**

    
    * **pin** (*int*) – 引脚序号，可设置的引脚为1/2


    * **duty_cycle** (*int*) – 数值 取值范围[0, 255]



* **返回**

    无



#### set_serial_serbaud(baudrate)
设置串口波特率


* **参数**

    **baudrate** (*int*) – 波特率，可选值: 1200, 2400, 4800, 9600, 19200, 38400, 57600, 115200


Returns:


#### write_serial_string(newline, text)
向串口写入字符


* **参数**

    
    * **newline** (*bool*) – 是否换行 True换行，False不换行


    * **text** (*str*) – 要写入的字符



* **返回**

    无



#### write_serial_number(number)
向串口写入数字


* **参数**

    **number** (*int*) – 要写入的数字



* **返回**

    无



#### read_serial_byte()
读取串口字节


* **返回**

    字节



* **返回类型**

    字节 (str)



#### read_serial_string()
读取串口字符串


* **返回**

    字符串



* **返回类型**

    字符串 (str)



#### read_serial_string_until(char)
读取串口字符串直到


* **参数**

    **char** (*str*) – 字符串



* **返回**

    字符串



* **返回类型**

    字符串 (str)



#### clear_gpio_serial()
释放串口资源


* **返回**

    无
