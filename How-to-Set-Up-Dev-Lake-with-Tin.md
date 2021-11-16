[English](https://github.com/merico-dev/lake/wiki/How-to-Set-Up-Dev-Lake-with-Tin) | [中文](https://github.com/merico-dev/lake/wiki/How-to-Set-Up-Dev-Lake-with-Tin-zh-CN) |
| --- | --- |


3. Configuration of data sources<br>
   * 3.1 Go to the 'Config-UI' page
      <div><img src="https://user-images.githubusercontent.com/14050754/141780050-215b698c-4851-4ef2-a41b-f78816681241.png" width="1000px"></div>

   * 3.2 Enter username and password set in Step2
   * 3.3 Add data sources. Currently, 4 DevOps tools are supported：
      * [Collect Github data](https://github.com/merico-dev/lake/blob/main/plugins/github/README.md)
      * [Collect Gitlab data](https://github.com/merico-dev/lake/blob/main/plugins/gitlab/README.md)
      * [Collect Jenkins data](https://github.com/merico-dev/lake/blob/main/plugins/jenkins/README.md)
      * [Collect Jira data](https://github.com/merico-dev/lake/blob/main/plugins/jira/README.md)
4. Data collection
   * 4.1 Click `Triggers` in side nav, enter 'Trigger Collection' page
   * 4.2 Modify the json according to the data to be collected. Configuration method：https://github.com/merico-dev/lake/wiki/How-to-use-the-triggers-page
      <div><img src="https://user-images.githubusercontent.com/14050754/141781758-9b2b667a-0742-4605-b61e-7c3eca61242f.png" width="600px"></div>
   * 4.3 Click `Trigger Collection`, wait for data collection completed.
      <div><img src="https://user-images.githubusercontent.com/14050754/141786411-34360075-07dc-49c6-aafb-239344da5161.png" width="600px"></div>

5. Browse dashboards and charts
   * 5.1 After data collection is completed, click `View Dashboards` button in the top-left corner of the page.
   * 5.2 Enter username `admin` and password `admin`
   * 5.3 Browse Demo Dashboards

# Congratulations! 
Now you've seen the pre-defined dashboards and charts, you can continue:
* share the dashboard to your colleagues
* create your own customized dashboards or charts in Grafana. All data is stored in Mysql. You can check the detailed database schema by Navicat or PgAdmin.
