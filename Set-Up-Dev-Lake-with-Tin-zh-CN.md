[English](https://github.com/merico-dev/lake/wiki/Set-Up-Dev-Lake-with-Tin) | [中文](https://github.com/merico-dev/lake/wiki/Set-Up-Dev-Lake-with-Tin-zh-CN) |
| --- | --- |

# 目的
Tin通过云端环境自动构建，减少了学习与环境搭建的时间成本。同时，Tin应用支持“一键分发、克隆”，能帮助个人项目快速推广，降低了项目使用门槛，能让开发者快速体验开源项目，缩短了技术选型周期。

# 步骤

1. 登录 Tin clone 项目<br>
   * 1.1 使用邮箱或账号密码注册/登录Tin
     <div><img src="https://user-images.githubusercontent.com/14050754/141819313-1e9e5920-a9d2-42bf-9805-dcf21cbb8b8f.png" width="600px"></div>
   * 1.2 点击“Clone”按钮，将 Tin 克隆到自己的工作空间。
     <div><img src="https://user-images.githubusercontent.com/14050754/141819867-2bb64721-4d21-47b1-bac6-36d33f236250.png" width="600px"></div>
   * 1.3 点击 "立即运行"，启动此容器。
     <div><img src="https://user-images.githubusercontent.com/14050754/141820452-ce3aa795-8772-4d9c-b303-5f8ec3375b30.png" width="600px"></div><br>
   * 1.4 点击 "Endpoint List" 按钮，
     <div><img src="https://user-images.githubusercontent.com/8170159/141803613-f2f3fe95-e939-414a-8e7a-500d7bf92f7d.jpg" width="800px"></div>
     即可访问Endpoint列表查看与配置所有应用的入口。
     <div><img src="https://user-images.githubusercontent.com/8170159/141803966-090dcba5-bf01-428a-898b-0ba977b626f8.jpg" width="800px"></div>

2. **（非常重要）**使用 Tin 给 Endpoint 设置密码
   * 2.1 设置密码（加入安全相关的 Disclaimer）
     点击密码锁按钮。
     ![Lock the endpoint](https://user-images.githubusercontent.com/8170159/141804529-75de9421-1b05-49bd-b130-3941dfa3e236.jpg)
     保持Basic Auth开关开启并点击生成密码。
     ![Generate a password](https://user-images.githubusercontent.com/8170159/141811396-024fcb1d-59df-44fa-b93c-07b7c538beb6.jpg)
     请保存好密码并点击确定。
     ![Save the password](https://user-images.githubusercontent.com/8170159/141813097-295fbb8a-cbd5-42f2-ab3c-cbaf377fdebf.jpg)
   * 2.2 进入 config-UI
     输入用户名与密码。
     ![Basic Auth](https://user-images.githubusercontent.com/8170159/141814530-eee9dfe3-dbe0-4a40-8b47-68cb38b96fce.png)
     即可访问应用。
     ![Config UI's main page](https://user-images.githubusercontent.com/8170159/141814536-20e70f67-c209-4581-b09e-35b76210deb9.png)

3. 通过 config-UI 配置 Dev Lake 数据源<br>
   * 3.1 进入 config-UI
* 1.4 点击右下角 "Primary Endpoint" 按钮，进入 Config-UI，用于配置 Dev Lake。
     <div><img src="https://user-images.githubusercontent.com/14050754/141820812-5f7af7de-9169-41cf-b2fd-d460642f3963.png" width="800px"></div>
      <div><img src="https://user-images.githubusercontent.com/14050754/141780050-215b698c-4851-4ef2-a41b-f78816681241.png" width="1000px"></div>

   * 3.2 输入用户名密码
   * 3.3 添加数据源。目前支持 4 种DevOps工具：
      * [Collect Github data](https://github.com/merico-dev/lake/blob/main/plugins/github/README.md)
      * [Collect Gitlab data](https://github.com/merico-dev/lake/blob/main/plugins/gitlab/README.md)
      * [Collect Jenkins data](https://github.com/merico-dev/lake/blob/main/plugins/jenkins/README.md)
      * [Collect Jira data](https://github.com/merico-dev/lake/blob/main/plugins/jira/README.md)
4. 收集数据
   * 4.1 点击左侧导航里的 `Triggers`，进入数据收集页面
   * 4.2 根据待收集的数据配置 json。配置方法参考：https://github.com/merico-dev/lake/wiki/How-to-use-the-triggers-page
      <div><img src="https://user-images.githubusercontent.com/14050754/141781758-9b2b667a-0742-4605-b61e-7c3eca61242f.png" width="600px"></div>
   * 4.3 点击 `Trigger Collection` 按钮，等待数据收集完成。
      <div><img src="https://user-images.githubusercontent.com/14050754/141786411-34360075-07dc-49c6-aafb-239344da5161.png" width="600px"></div>

5. 查看图表
   * 5.1 数据收集完成后，点击左上角的 `View Dashboards` 按钮
   * 5.2 输入用户名 `admin`, 密码 `admin`
   * 5.3 查看 Demo Dashboards

# 恭喜你！配置完毕。
你已经看到了我们预置的数据面板，你可以：
* 将数据面板链接分享给你的同事们
* 在 Grafana 上通过 SQL 创建自定义图表。所有的数据存在 mysql 里，可以通过 Navicat, PgAdmin 等连接此数据库查看详细 Schema 信息。
