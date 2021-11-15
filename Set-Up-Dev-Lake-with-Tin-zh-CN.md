[English](https://github.com/merico-dev/lake/wiki/Set-Up-Dev-Lake-with-Tin) | [中文](https://github.com/merico-dev/lake/wiki/Set-Up-Dev-Lake-with-Tin-zh-CN) |
| --- | --- |

# 目的
使用 Tin 可以快速在云端帮助 xxx

# 步骤

1. 登录 Tin clone 项目<br>
   * 1.1 登录Tin
   * 1.2 克隆项目
   * 1.3 ...
   * 1.4 点击 Start

2. （非常重要）使用 Tin 给 endpoint 设置密码
   * 2.1 设置密码（加入安全相关的 Disclaimer）
   * 2.2 进入 config-UI

3. 通过 config-UI 配置数据<br>
   * 3.1 进入 config-UI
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
