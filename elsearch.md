# 搜索引擎安装文档
## 依赖环境 jdk(本文暂不介绍jdk 环境安装)
## windos 或者 liunx 系统
   1.下载ElasticSearch6.2.4
    [在线下载链接](wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-6.2.4.tar.gz)

   2.解压文件
    将文件下载到自己创建到目录例如：/opt/app/es/elsearch 
    tar -zxvf elasticsearch-6.2.4.tar.gz

   3.创建数据库存放路径和日志路径
    例如 mkdir data 数据库文件     mkdir logs 

   4.创建elsearch并授权用户 （引文es 不能用root用户运行）
    groupadd elsearch  
 
    添加用户
    useradd elsearch -g elsearch

    赋权限
    chown -R elsearch:elsearch /opt/app/es/elasticsearch-6.3.2/

    给文件赋权限 
    chown -R elsearch:elsearch /opt/app/es/data

``
    5.修改配置文件elasticsearch.yml
     `# Path to directory where to store the data (separate multiple locations by comma):`

      `# Path to directory where to store the data (separate multiple locations by comma):`

      `#`
      `path.data: /opt/app/es/data`

      `#`
      `#Path to log files:`

      `#`
      `path.logs: /opt/app/es/logs

     
     `# Lock the memory on startup:`

     `#`
     `bootstrap.memory_lock: false`

    
     `# Make sure that the heap size is set to about half the memory available`

     `# on the system and that the owner of the process is allowed to use this`

     `# limit.`
     `#`
     `# Elasticsearch performs poorly when the system is swapping the memory.`

     `#`
     `# Set the bind address to a specific IP (IPv4 or IPv6):`
     `#`

     `network.host: 0.0.0.0`

     `#`
     `# Set a custom port for HTTP:`

     `#`
     `http.port: 9200`

   6.启动并查看,需要使用非root用户
     切换用户账号 su elsearch (elsearch 用root用户创建的用户)
    [elsearch@imok bin]$ ./elasticsearch 

   7. 查看是否启动成功： curl http://自己配置的IP地址:9200/

   8.启动常见问题
    ElasticSearch启动报错，bootstrap checks failed

    解决方法如下：
    [1]: max file descriptors [65535] for elasticsearch process is too low, increase to at least [65536]

      编辑 /etc/security/limits.conf，追加以下内容；
      * soft nofile 65536
      * hard nofile 65536
      此文件修改后需要重新登录用户，才会生效

    [2]: max virtual memory areas vm.max_map_count [65530] is too low, increase to at least [262144]

       编辑 /etc/sysctl.conf，追加以下内容：
       vm.max_map_count=655360
       保存后，执行：
       sysctl -p

       重新启动，成功。

 
    
