## tr_init
初始化网络模型
#### 参数说明
无
#### 返回值
**int:** 成功返回1，失败返回0<br>

## tr_detect
初始化
#### 参数说明
**float * im:** 图片数组<br>
**int size[]:** 图片尺寸<br>
**int ndim:** 图片维度<br>
**int flag:** 是否支持倾斜文本框<br>
#### 返回值
**int:** 检测到的文本框个数<br>

## tr_recognize
文本行识别
#### 参数说明
**float * im:** 图片数组<br>
**int size[]:** 图片尺寸<br>
**int ndim:** 图片维度<br>
#### 返回值
**int:** 文本长度<br>

## tr_read_float
读取结果
#### 参数说明
**float * buf:** 缓存区<br>
**int flag:** 内容编号<br>
#### 返回值
**int:** 字节数<br>
