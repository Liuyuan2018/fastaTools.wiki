**用来从bed文件中随机挑选出来一部分出来**

**使用方法：**

> selectBed.py -b bedfile -o outputfile -key keyword -n number

**依赖：**

> python3.6（如在python2中运行修改print语句即可）

**参数说明：**

> -b:bed文件，必选参数

> -o:输出文件，必选参数

> -key：关键字，必选参数

> -n:选取数量，可选参数

**ps：**
> 1.程序用来根据提供的关键字从bed文件中提取相应的序列，如果提供 -n 参数则会选择相应的数量出来

> 2.不要在pycharm中运行此程序，在pycharm中运行时不知道为什么不能把所有选取得行完全写到输出文件，应该是pycharm内存原因之类的