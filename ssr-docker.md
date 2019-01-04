Welcome to the SSR-manyuser_glzjin_shell wiki!

这样就对接完成了，如果对接不成功，可以查看 log 进行排错（见下方 docker 常见命令）



### 使用 HyperApp 进行配置(仅 IOS)

1. 转到商店页面.找到`Docker Image`然后选择服务器并且保存进入配置界面
2. 请完全按照下图配置进行填写！

| 应用设置名称 |                             内容                             |
| :----------: | :----------------------------------------------------------: |
|    Image     |                    fanvinga/docker-ssrmu                     |
|   Options    | -e 环境变量名称=你需要的值 -e 环境变量名称=你需要的值 --network=host --restart=always |
|   Command    |                                                              |
|     Args     |                                                              |

1. 保存并且进行安装.
2. 现在的ssrmu镜像完全复刻出`userapiconfig.py`和`user-config.json`文件里面的所有常见配置选项.只需要使用-e的映射方式.参考相关格式进行填写即可
3. 注意最后两个变量REDIRECT和FAST_OPEN是`user-config.json`里面的.如果不知道应该改成什么值.保持默认就行
4. 注意REDIRECT的可能形式为`*:80#127.0.0.1:2333`.直接填写 -e REDIRECT=`*:80#127.0.0.1:2333`即可



### docker 常用命令

```
docker container ls
#查看所有正在运行的 docker 
docker logs -f dockername
#查看选定 docker 的 log
docker rm -f dockername
#删除指定 docker
docker system df
#查看容器使用的磁盘空间
docker system prune -a
#对 docker 进行全面垃圾回收
```
