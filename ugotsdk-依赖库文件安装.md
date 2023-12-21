



# windows 依赖库文件安装脚本

```bat
@echo off
set PYTHONIOENCODING=utf-8
rem 使用pip安装ugot
pip install ugot -i https://pypi.tuna.tsinghua.edu.cn/simple
rem 使用pip安装requests
pip install requests -i https://pypi.tuna.tsinghua.edu.cn/simple
pip install jupyterlab -i https://pypi.tuna.tsinghua.edu.cn/simple
pip install concurrent-log-handler -i https://pypi.tuna.tsinghua.edu.cn/simple
pip install grpcio -i https://pypi.tuna.tsinghua.edu.cn/simple
pip install protobuf -i https://pypi.tuna.tsinghua.edu.cn/simple
pip install grpcio-tools -i https://pypi.tuna.tsinghua.edu.cn/simple
pip install wheel -i https://pypi.tuna.tsinghua.edu.cn/simple
pip install zeroconf -i https://pypi.tuna.tsinghua.edu.cn/simple
rem 使用pip安装当前路径下的ugot-0.2.9-py3-none-any.whl
set BAT_PATH=%~dp0
echo The current batch file path is: %BAT_PATH%
pip install --no-binary :all: --no-cache-dir --force-reinstall %BAT_PATH%\ugot-0.2.9-py3-none-any.whl -i https://pypi.tuna.tsinghua.edu.cn/simple
echo compled!
pause
```

# mac os  安装 ugot 依赖文件脚本  bash



``` bash
#!/bin/bash
PYTHONIOENCODING=utf-8
# 安装ugot
pip install ugot -i https://pypi.tuna.tsinghua.edu.cn/simple
# 安装requests
pip install requests -i https://pypi.tuna.tsinghua.edu.cn/simple
# 安装jupyterlab
pip install jupyterlab -i https://pypi.tuna.tsinghua.edu.cn/simple
# 安装concurrent-log-handler
pip install concurrent-log-handler -i https://pypi.tuna.tsinghua.edu.cn/simple
# 安装grpcio
pip install grpcio -i https://pypi.tuna.tsinghua.edu.cn/simple
# 安装protobuf
pip install protobuf -i https://pypi.tuna.tsinghua.edu.cn/simple
# 安装grpcio-tools
pip install grpcio-tools -i https://pypi.tuna.tsinghua.edu.cn/simple
# 安装wheel
pip install wheel -i https://pypi.tuna.tsinghua.edu.cn/simple
# 安装zeroconf
pip install zeroconf -i https://pypi.tuna.tsinghua.edu.cn/simple
# 安装当前路径下的ugot-0.2.9-py3-none-any.whl
BAT_PATH=$(dirname "$(realpath "$0")")
echo "The current batch file path is: $BAT_PATH"
pip install --no-binary :all: --no-cache-dir --force-reinstall "$BAT_PATH/ugot-0.2.9-py3-none-any.whl" -i https://pypi.tuna.tsinghua.edu.cn/simple
echo "compled!"
read -n 1 -s -p "Press any key to continue..."

```

  

