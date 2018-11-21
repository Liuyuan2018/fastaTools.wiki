**用来从fasta文件中提取一部分序列出来**

**使用方法：**

> selectFasta.py -i inputfile -o outputfile -n number [-k keyword]

**依赖：**

> python3.6（如在python2中运行修改print语句即可）

**参数说明**：

> -i:输入文件，必选参数
> -o:输出文件，必选参数
> -n:选取数量，必选参数
> -key：关键字，可选参数

**ps：**
> 1.如果不选参数 -k 则在所有序列中提取，如果选择 -k参数，程序会在包含输入关键字的序列中选择