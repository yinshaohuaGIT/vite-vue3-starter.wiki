* # 下载：https://docs.microsoft.com/en-us/windows/package-manager/winget/
* # 安装git：next ->修改安装目录（或默认安装在C:\Program Files\Git）->接下来一直next 直至安装完毕
* # 配置git:
* ![image](https://user-images.githubusercontent.com/112628282/188273237-444f3b0c-d1f1-45ff-90ce-95b3ff91d2a6.png)
* ![image](https://user-images.githubusercontent.com/112628282/188273247-2ee910c1-8a16-42cd-8983-a0d1d1672405.png)
* git config -l  //查看所有配置

* git config --system --list //查看系统配置

* git config --global --list //查看用户（全局）配置

* 配置用户名和邮箱（用于git识别你的身份）

* git config --global user.name  "自己的用户名"

* git config --global user.emal  "自己的邮箱"
* git修改默认编辑器指令：git config –global core.editor vim （编辑器名）

* # git连接

* 生成ssh公钥: 打开Git Bash 输入命令 ssh-keygen -t rsa 随后一直空格即可
* ![image](https://user-images.githubusercontent.com/112628282/188273302-913eedd3-ac63-4190-ade0-02eac1693a63.png)

* 找到图中地址目录 用记事本打开该文件
* ![image](https://user-images.githubusercontent.com/112628282/188273323-bf427559-9ecb-4246-a0b3-6cdbb6b01335.png)
* ![image](https://user-images.githubusercontent.com/112628282/188273330-8a1f0db1-2a50-4587-8a85-810a17ffe1d4.png)

* # 登录git
* ![image](https://user-images.githubusercontent.com/112628282/188273362-073b9286-40ff-4c58-aec3-af972e056306.png)
* ![image](https://user-images.githubusercontent.com/112628282/188273369-8de38bf9-345c-4a84-a590-61dc68836272.png)
* ![image](https://user-images.githubusercontent.com/112628282/188273376-0111c1a0-c993-497b-9891-8bb65ce491d9.png)

* # git基本使用流程

* 先搭建好远程仓库

* 在本地文件先进行git初始化 使用指令git init

* 添加文件到work tree 使用指令 git add .（符号 “点"代表全部添加）

* 提交文件到本地仓库  使用指令 git commit -m "要提交的信息"

* 查看状态 使用指令 git status

* 提交到远程仓库  使用指令 git push -u origin master

* 在本地文件先进行git初始化 使用指令git init

* 从仓库拉区文件 使用指令 git clone 要克隆的仓库ssh链接

* 拉取更新的代码 使用指令git fetch origin （取回服务器端最新代码）

* 更新代码到本地仓库 使用指令 git pull origin master
* ![image](https://user-images.githubusercontent.com/112628282/188273405-2b48848e-fcd7-40ba-8fea-d2648efdb5a2.png)






