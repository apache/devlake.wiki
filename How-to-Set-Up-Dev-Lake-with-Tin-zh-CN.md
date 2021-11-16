[English](https://github.com/merico-dev/lake/wiki/How-to-Set-Up-Dev-Lake-with-Tin) | [中文](https://github.com/merico-dev/lake/wiki/How-to-Set-Up-Dev-Lake-with-Tin-zh-CN) |
| --- | --- |

# 目的
通过 Tin 在云端环境自动构建 Dev Lake，可以更快速的体验 Dev Lake，并把配置好的数据大盘分享给朋友和同事。

# 安装步骤目录
[1.克隆Dev Lake应用](#1-登录-teamcode-使用-tin-克隆应用)<br/>
[2.设置Endpoint的密码](#2-非常重要使用-tin-分别设置-config-ui-endpoint-和-mysql-endpoint-的密码)<br/>
[3.配置Dev Lake数据源](#3-通过-config-ui-配置-dev-lake-数据源)<br/>
[4.收集数据](#4-收集数据)<br/>
[5.查看图表](#5-查看图表)<br/>

# 步骤

## 1. 登录 TeamCode ，使用 Tin 克隆应用
   * 1.1 获取将要克隆的应用链接，在浏览器中打开。
     
     
     
   * 1.2 未登录用户：需要输入邮箱或手机号，获取并填写验证码，点击“注册/登录”按钮，开始使用 TeamCode 提供的服务。
     <div><img src="https://user-images.githubusercontent.com/14050754/141819313-1e9e5920-a9d2-42bf-9805-dcf21cbb8b8f.png" width="600px"></div><br>
     
     
   * 1.3 已登录用户：可修改 “General” 处基本信息，设置完成后点击 “Clone” 按钮，将 Tin 应用克隆到自己的工作空间。
     <div><img src="https://user-images.githubusercontent.com/14050754/141819867-2bb64721-4d21-47b1-bac6-36d33f236250.png" width="600px"></div><br>

     **提示：** 输入Merico提供的有效许可后，您可以免费体验当前Tin应用。许可会指定免费体验时间，Tin应用运行超过这个时间后，会自动停止运行。
     <div><img src="https://user-images.githubusercontent.com/8170159/141932109-f5557860-edc2-4375-8cce-3e19e43ebfc9.png" width="600px"></div><br>


   * 1.4 点击 "RUN NOW"，启动这个应用。
     <div><img src="https://user-images.githubusercontent.com/8170159/141928920-ca2fd85a-cbdc-41d9-83d8-0b4808907070.png" width="600px"></div><br>

   * 1.5 点击 "Endpoint List" 按钮，进入 Endpoint 列表，下方显示所有应用的入口。
     <div><img src="https://user-images.githubusercontent.com/8170159/141944010-a1993628-31b0-45f2-b6f0-5d3a58f37f78.png" width="600px"></div><br>
     <div><img src="https://user-images.githubusercontent.com/8170159/141952139-7b2c8cfa-aaac-4746-8c3b-a8d386b739bb.png" width="600px"></div><br>

   * 1.6 点击 "Primary Endpoint" 按钮进入config-ui Endpoint。
     <div><img src="https://user-images.githubusercontent.com/8170159/141945081-3737db12-8f39-41cd-a06a-6c0cc22e8505.png" width="600px"></div><br>
     

## 2. （非常重要！！！）使用 Tin 分别设置 config-ui Endpoint 和 mysql Endpoint 的密码
   
   **免责声明：** 您可以通过设置用户名和密码来保护隐私信息，若没有设置用户名和密码引起信息泄露（如token泄露）我们概不负责，亦不承担任何法律责任。
   
   * 2.1 点击 Endpoint 右侧的密码锁按钮
     <div><img src="https://user-images.githubusercontent.com/8170159/141955116-4ae208f5-c964-445b-abc7-5b6afcfbfc1a.png" width="800px"></div><br>
   * 2.2 保持 Basic Auth 开关开启，输入用户名后，点击生成密码
     <div><img src="https://user-images.githubusercontent.com/8170159/141929299-2e640898-f421-41a0-a5ef-6c2a412e3973.png" width="800px"></div><br>
   * 2.3 保存密码，点击确定，点击应用操作栏按钮，启动或重启应用
     <div><img src="https://user-images.githubusercontent.com/8170159/141929346-6fecd175-302e-44b1-82e9-f3e3eb6982ae.png" width="800px"></div><br>
     <div><img src="https://user-images.githubusercontent.com/8170159/141956129-9358b555-f0ad-48b2-b20b-2b1864e50538.png" width="800px"></div><br>

## 3. 通过 config-UI 配置 Dev Lake 数据源<br>
   * 3.1 点击 config-ui 右侧的链接
     <div><img src="https://user-images.githubusercontent.com/14050754/141780050-215b698c-4851-4ef2-a41b-f78816681241.png" width="800px"></div><br>
   * 3.2 输入步骤2中配置的用户名与密码
     <div><img src="https://user-images.githubusercontent.com/14050754/141824150-379152cf-0632-4123-8249-3b6fcd235611.png" width="400px"></div><br>
     <div><img src="https://user-images.githubusercontent.com/14050754/141823909-1a85390a-fc6f-4d46-a7c1-fc7b8ac9d724.png" width="800px"></div><br>
   * 3.3 添加数据源。目前支持 4 种DevOps工具：
      * [Collect Github data](https://github.com/merico-dev/lake/blob/main/plugins/github/README.md)
      * [Collect Gitlab data](https://github.com/merico-dev/lake/blob/main/plugins/gitlab/README.md)
      * [Collect Jenkins data](https://github.com/merico-dev/lake/blob/main/plugins/jenkins/README.md)
      * [Collect Jira data](https://github.com/merico-dev/lake/blob/main/plugins/jira/README.md)
## 4. 收集数据
   * 4.1 点击左侧导航里的 `Triggers`，进入数据收集页面
   * 4.2 根据待收集的数据配置 json。配置方法参考：https://github.com/merico-dev/lake/wiki/How-to-use-the-triggers-page
      <div><img src="https://user-images.githubusercontent.com/14050754/141781758-9b2b667a-0742-4605-b61e-7c3eca61242f.png" width="600px"></div><br>
   * 4.3 点击 `Trigger Collection` 按钮，等待数据收集完成。
      <div><img src="https://user-images.githubusercontent.com/14050754/141786411-34360075-07dc-49c6-aafb-239344da5161.png" width="600px"></div><br>

## 5. 查看图表
   * 5.1 数据收集完成后，点击左上角的 `View Dashboards` 按钮
   * 5.2 输入用户名 `admin`, 密码 `admin`
   * 5.3 查看我们预置的面板：Demo Dashboards
     <div><img src="https://user-images.githubusercontent.com/14050754/141965486-7182f9c4-860e-4799-a665-0863c2eac2fa.png" width="600px"></div><br>

# 恭喜你！配置完毕。
你已经看到了我们预置的数据面板，你可以：
* 将数据面板链接分享给你的同事们
   <div><img src="https://user-images.githubusercontent.com/14050754/141826576-4271c728-8a3e-445c-8c0b-915483a2ac01.png" width="600px"></div><br>
* 在 Grafana 上通过 SQL 创建自定义图表。所有的数据存在 mysql 里，可以通过 Navicat, PgAdmin 等连接此数据库查看详细 Schema 信息
