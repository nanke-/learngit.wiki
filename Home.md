Welcome to the learngit wiki!
# Gitlab 使用教程
### gitlab 功能介绍
    gitLab 是一个用于仓库管理系统的开源项目。使用Git作为代码管理工具，并在此基础上搭建起来的web服务.

 * 项目管理
    * issue
            主要针对需求任务、bug等，都可以创建任务或者被指派任务
    * wiki
            使用标准markdown语法或者gitlab markdown语法编辑项目相关语法
    * 权限控制
            不同项目扮演角色具有不同权限登记，相关权限链接
 * 代码托管
    * 使用git托管代码
    
    * Merge Requests code review

### gitlab 使用流程
* 生成ssh 公钥
```cpp
ssh-keygen -t rsa -C "" 
```
* 将生成的id_rsa.pub文件内容拷贝的到个人信息的ssh key中

* clone项目到本地
```c
git clone git@host:namespace/repo.git
```