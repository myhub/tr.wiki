## 常见问题

### Error: import cv2
<pre>
ImportError: libSM.so.6: cannot open shared object file: No such file or directory
ImportError: libXrender.so.1: cannot open shared object file: No such file or directory
ImportError: libXext.so.6: cannot open shared object file: No such file or directory

apt-get install libsm6
apt-get install libxrender1
apt-get install libxext-dev
</pre>

### CPU版本运行速度慢
确保系统安装了MKL-DNN<br>
https://cloud.tencent.com/developer/article/1358226 
