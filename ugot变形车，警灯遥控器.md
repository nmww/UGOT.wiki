
# 变形车，警灯遥控器


```python3
# coding=utf-8
import time
import random

from ugot import ugot

from uexplore_interfaces import Event
from uexplore_interfaces import Joypad

_E6_88_91_E7_9A_84_E5_8F_98_E9_87_8F = 0
_E7_9B_AE_E6_A0_87 = 0
x_E5_9D_90_E6_A0_871 = 0
x_E5_9D_90_E6_A0_872 = 0
_E6_80_BB_E9_A2_9C_E8_89_B2 = []
_E9_A2_9C_E8_89_B21 = []
_E9_A2_9C_E8_89_B22 = []

Event.register_joypad_wheel(Joypad.ModelType.transform, Joypad.Joystick.LEFT)


def on_start_event():
  pass

Event.register_start(on_start_event)


got = ugot.UGOT()

# 初始化
got.initialize('10.10.6.109')

while True:
    a = random.randint(1,10)
    if a%2 == 0:
        got.show_light_rgb_effect(255,0,0,3)
        # got.show_light_rgb([])
        time.sleep(0.02)
        got.turn_off_lights()
    else:
        time.sleep(0.02)
        got.show_light_rgb_effect(0, 0, 255, 3)
        # got.show_light_rgb([])
        time.sleep(0.02)
        got.turn_off_lights()


```
