## 实验介绍
&emsp; 本文以高中作文生成为例，介绍GPT2-Chinese的pytorch-lightning版本的实现方法。  

### 项目文件说明：
* config文件夹: GPT-2的模型参数文件(下面的三个文件可根据需要选用其中一个, config参数在后文中介绍) 
* sample文件夹: 一些已有模型的生成效果示例
* scripts文件夹: train.sh 训练脚本 generate.sh 生成脚本
* vocab文件夹: 模型使用的字典
* generate.py: 模型的生成文件
* train.py: 模型的训练文件
* requirements.txt: 环境依赖

### 环境配置：
新建一个环境  
`conda create --name YOUR_ENV_NAME python=3.6`      

依赖文件中pytorch为1.8.0版本，需要cuda版本在10.2以上。  
如果你的cuda版本较低，可以更新cuda或根据[pytorch官网安装指南](https://pytorch.org/get-started/previous-versions/)进行调整  
`pip install -r requirements.txt`


## 训练
### 数据集
选用一下作文网站爬虫，共获得**数据。
[高考作文-聚培训网](https://zuowen.jupeixun.cn/list/c386/?p=2)  
### 数据预处理
train.json每一行为一篇文章，并用双引号括起
> 例："还uhsdfjdfhlkfjhglkhehs后来看风景和管理考核还是………………" 
> 其他情况使用下，train.json每一行的数据长度应结合模型config的大小考虑。作文生成使用的模型长度(n_ctx)为1024，
> 如果需要生成的文本长度大于模型长度(n_ctx)则需要引入滑窗机制







 
