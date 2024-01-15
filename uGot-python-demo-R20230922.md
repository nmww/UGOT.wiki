
## 蓝牙程序烧录 ssh连接烧录脚本

```bash
# config usb port as ether
##########
#  login as root
#  ssh root@ugotip
#  password: ubt
#  
#  copy command 
#  ./capp.sh name.py
#
##########
echo "----------begin-----------"
echo "${1}"

if [ -f "${1}" ]; then
    # Copy the file to the specified path
    echo "${1}"
    cp "${1}" "/userdata/ucode/python/script"
    # Append the file name to the etc/ucode_python_conf file
    echo "${1}" >> "/userdata/ucode/python/etc/ucode_python.conf"
    echo "File ${1} has been copied and appended to the etc/ucode_python.conf file."
else
    echo "File ${1} not already exists."
    
fi
echo "Process completed. Press Enter to close."
echo "----------end-----------"
read
```


# 蓝牙遥控器，python  方向键， XB上下变形 
```py
from ugot import ugot
import time
got = ugot.UGOT()
got.initialize('192.168.137.177')
chassis = 0
while True:
    blist = got.get_joypad_pressing_buttons()

    if len(blist) > 0:
        if "U" in blist:
            got.transform_move_speed(0, 40)
        if "D" in blist:
            got.transform_move_speed(1, 40)
        if "L" in blist:
            got.transform_turn_speed(2, 40)
        if "R" in blist:
            got.transform_turn_speed(3, 40)
        # transform_set_chassis_height(height: float)
        if "X" in blist:
            chassis += 1
            if(chassis<7 and chassis>2):
                got.transform_set_chassis_height(chassis)
            else:
                chassis = 7
        if "B" in blist:
            chassis -= 1
            if (chassis < 7 and chassis > 2):
                got.transform_set_chassis_height(chassis)
            else:
                chassis = 2
        print (blist)
    else:
        got.transform_stop()



got.transform_stop()
```






## balance.py

```
# 平衡车

from ugot import ugot
import time

got = ugot.UGOT()
# 初始化设备
got.initialize('192.168.8.112')

# 启动小车并保持平衡
got.balance_start_balancing()
time.sleep(1)

# 设置加速度
got.balance_set_acceleration(0.6)
time.sleep(0.5)

# 前进/后退
got.balance_move_speed(0, 10)
time.sleep(2)
got.balance_move_speed(1, 10)
time.sleep(2)

# 左转/右转
got.balance_turn_speed(2, 40)
time.sleep(2)
got.balance_turn_speed(3, 40)
time.sleep(2)

# 按里程前进/后退
got.balance_move_speed_times(0, 20, 40, 1)
got.balance_move_speed_times(1, 20, 40, 1)

# 按里程左转/右转
got.balance_turn_speed_times(2, 40, 200, 2)
got.balance_turn_speed_times(3, 40, 200, 2)

# 运动同时转弯
got.balance_move_turn(0, 20, 2, 40)
time.sleep(2)
got.balance_move_turn(1, 20, 3, 40)
time.sleep(2)

# 停止运动并保持自平衡
got.balance_stop_balancing()

# 重置加速度
got.balance_reset_acceleration()

```

***




## mecanum.py

```
# 麦轮车

from ugot import ugot
import time

got = ugot.UGOT()
# 初始化设备
got.initialize('0.0.0.0')

# 平移
got.mecanum_translate_speed(-45, 10)
time.sleep(2)
got.mecanum_translate_speed(135, 10)
time.sleep(2)

# 按里程平移
got.mecanum_translate_speed_times(45, 10, 2, 0)
got.mecanum_translate_speed_times(-135, 10, 2, 0)

# 前进/后退
got.mecanum_move_speed(0, 10)
time.sleep(2)
got.mecanum_move_speed(1, 10)
time.sleep(2)

# 左转/右转
got.mecanum_turn_speed(2, 40)
time.sleep(2)
got.mecanum_turn_speed(3, 40)
time.sleep(2)

# 按里程前进/后退
got.mecanum_move_speed_times(0, 20, 40, 1)
got.mecanum_move_speed_times(1, 20, 40, 1)

# 按里程左转/右转
got.mecanum_turn_speed_times(2, 40, 200, 2)
got.mecanum_turn_speed_times(3, 40, 200, 2)

# 运动同时转弯
got.mecanum_move_turn(45, 20, 2, 40)
time.sleep(2)
got.mecanum_move_turn(-135, 20, 3, 40)
time.sleep(2)

# x/y/z运动
got.mecanum_move_xyz(0, 11, 30)
time.sleep(2)

# 停止运动
got.mecanum_stop()
time.sleep(1)

# 四个电机运动
got.mecanum_motor_control(15, 15, 15, 15)
time.sleep(2)

# 停止运动
got.mecanum_stop()
```



***



## transform.py 

```
from ugot import ugot
import time

got = ugot.UGOT()
# 初始化设备
got.initialize('192.168.8.112')
# 按里程前进/后退
got.transform_move_speed_times(0, 20, 40, 1)
got.transform_move_speed_times(1, 20, 40, 1)

# 按里程左转/右转
got.transform_turn_speed_times(2, 40, 200, 2)
got.transform_turn_speed_times(3, 40, 200, 2)

# 运动同时转弯
got.transform_move_turn(0, 20, 2, 40)
time.sleep(2)
got.transform_move_turn(1, 20, 3, 40)
time.sleep(2)

# 停止运动
got.transform_stop()
time.sleep(1)

# 四个电机运动
got.transform_motor_control(15, 15, 15, 15)
time.sleep(2)

# 停止运动
got.transform_stop()
```


***





