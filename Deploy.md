# 编译及部署
## 一、数据库
> 安装MySQL和Redis  
> 运行数据库服务  
> 创建数据库并授予用户权限  
## 二、JavaScript程序编译及部署
> 安装npm (6.1.0以上版本)  
> 进入到frontend/  
> npm i  
> npm run build  
> 将编译后目录frontend/dist/ 下的index.html和js文件放到服务器项目路径下
## 三、Python部署
> 安装python (3.5.0以上版本) 虚拟环境  
> 安装依赖到的包 
> > pip install -r requirements  
> 数据库迁移
> 参考 operations/env 配置系统环境  
> 通过uwsgi或直接通过manage.py启动程序  
> operations/autosync.py在本地运行，用于将同步指定目录下的文件同步到服务器（可选），使用时需要修改autosync.py里的同步口令SYNC_TOKEN
## 四、配置Nginx并运行
## 五、完成

