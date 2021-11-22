[English](https://github.com/merico-dev/lake/wiki/How-to-Set-Up-Dev-Lake-with-Tin) | [中文](https://github.com/merico-dev/lake/wiki/How-to-Set-Up-Dev-Lake-with-Tin-zh-CN) |
| --- | --- |

# Overview
Dev Lake can be totally self hosted, however you can also set up a cloud instance for free. Partnering with TeamCode, Tin is offered as a plug and play solution to set up a cloud environment to run Dev Lake more easily, and to enable the sharing of your Dev Lake dashboard. 

Tin auto-builds the necessary environment without requiring you to install dependencies yourself. 

This guide will walk you through this process, and a few important steps to ensure a totally secure deployment.  

# Table of Installation steps
[1. Clone Dev Lake](#1-Login-to-Tin-and-clone-the-Dev-Lake-app)<br/>
[2. Set passwords for `config-UI` and `MySQL`](#2-Very-important-Set-the-password-for-config-ui-and-mysql)<br/>
[3. Configure data sources for Dev Lake](#3-Configure-data-sources-for-Dev-Lake)<br/>
[4. Trigger Data collection](#4-Trigger-Data-collection)<br/>
[5. Browse dashboards and charts](#5-Browse-dashboards-and-charts)<br/>

# Installation Steps

## 1. Login to Tin and clone the Dev Lake app
   * 1.1 Navigate to [TeamCode](https://www.teamcode.com/tin/clone?applicationId=259777118600769536) in a new tab.
     
   * 1.2 Log in to Tin with your email, Github account, or phone number.
     <div><img src="https://user-images.githubusercontent.com/14050754/141819313-1e9e5920-a9d2-42bf-9805-dcf21cbb8b8f.png" width="600px"></div><br>

   * 1.3 (Optional) After logging in, you can change the “Application Name” or “Tag”。
     <br>

   * 1.4 Click "Clone" button to clone the Tin app to your workspace.
     > **Note:** Tin will give new users a free trial for a certain length of time, which is determined by the instance size. After the free trial time, the Tin app will automatically stop working. You will not be charged for the whole process. If you want to continue using Tin to run your application, you can approach us on <a href="https://discord.com/invite/83rDG6ydVZ" target="_blank">Discord</a> to get a Tin license, which will give you a certain amount of time to use it.

   <div><img src="https://user-images.githubusercontent.com/14050754/141819867-2bb64721-4d21-47b1-bac6-36d33f236250.png" width="600px"></div><br>


   * 1.5 Click "RUN NOW" to initiate the application.
     <div><img src="https://user-images.githubusercontent.com/8170159/141928920-ca2fd85a-cbdc-41d9-83d8-0b4808907070.png" width="600px"></div><br>

   * 1.6 Click the "Endpoint List" button to go to the Endpoint list, with the entry points for all apps displayed.
     <div><img src="https://user-images.githubusercontent.com/8170159/141944010-a1993628-31b0-45f2-b6f0-5d3a58f37f78.png" width="600px"></div><br>
     <div><img src="https://user-images.githubusercontent.com/8170159/141952139-7b2c8cfa-aaac-4746-8c3b-a8d386b739bb.png" width="600px"></div><br>
     

## 2. (Critical) Set the password for `config-ui` and `mysql`

   > **Disclaimer:** For users using Tin to host Dev Lake in the cloud, it is critical to set passwords to secure the data and configuration information under the instance. We built Dev Lake as a self-hosted product, in part to ensure users have total protection and ownership of their data, while the same remains true for the Tin hosting, this risk point can only be eliminated by the end-user.

   * 2.1 Click the password lock button on the right side of the Endpoint
     <div><img src="https://user-images.githubusercontent.com/8170159/141955116-4ae208f5-c964-445b-abc7-5b6afcfbfc1a.png" width="800px"></div><br>
   * 2.2 Keep the Basic Auth switch on, enter the username and click Generate Password
     <div><img src="https://user-images.githubusercontent.com/8170159/141929299-2e640898-f421-41a0-a5ef-6c2a412e3973.png" width="800px"></div><br>
   * 2.3 Save the password, click OK, click the App Action Bar button to start or restart the app
     <div><img src="https://user-images.githubusercontent.com/8170159/141929346-6fecd175-302e-44b1-82e9-f3e3eb6982ae.png" width="800px"></div><br>
     <div><img src="https://user-images.githubusercontent.com/8170159/141956129-9358b555-f0ad-48b2-b20b-2b1864e50538.png" width="800px"></div><br>

## 3. Configure data sources for Dev Lake<br>
   * 3.1 Navigate to 'Config-UI' page using the link at the right
     <div><img src="https://user-images.githubusercontent.com/14050754/141780050-215b698c-4851-4ef2-a41b-f78816681241.png" width="800px"></div><br>
   * 3.2 Enter username and password that you set in Step2. You can now see the config-UI page
     <div><img src="https://user-images.githubusercontent.com/14050754/141823909-1a85390a-fc6f-4d46-a7c1-fc7b8ac9d724.png" width="800px"></div><br>
   * 3.3 Add data sources. 4 DevOps tools are currently supported：
      * [Collect Github data](https://github.com/merico-dev/lake/blob/main/plugins/github/README.md)
      * [Collect Gitlab data](https://github.com/merico-dev/lake/blob/main/plugins/gitlab/README.md)
      * [Collect Jenkins data](https://github.com/merico-dev/lake/blob/main/plugins/jenkins/README.md)
      * [Collect Jira data](https://github.com/merico-dev/lake/blob/main/plugins/jira/README.md)


## 4. Trigger Data collection
   * 4.1 Click `Triggers` in side nav, enter 'Trigger Collection' page
   * 4.2 Modify the JSON according to the data to be collected. Configuration method can be found here：[How to use the triggers page](https://github.com/merico-dev/lake/wiki/How-to-use-the-triggers-page)
      <div><img src="https://user-images.githubusercontent.com/14050754/141781758-9b2b667a-0742-4605-b61e-7c3eca61242f.png" width="600px"></div>
   * 4.3 Click `Trigger Collection`, wait for the data collection to complete.
      <div><img src="https://user-images.githubusercontent.com/14050754/141786411-34360075-07dc-49c6-aafb-239344da5161.png" width="600px"></div>

## 5. Browse dashboards and charts
   * 5.1 After the data collection has completed, click `View Dashboards` button in the top-left corner of the page.
   * 5.2 Enter username `admin` and password `admin`
   * 5.3 Browse Demo Dashboards
     <div><img src="https://user-images.githubusercontent.com/14050754/141965486-7182f9c4-860e-4799-a665-0863c2eac2fa.png" width="600px"></div><br>


# Need help?
Message us on <a href="https://discord.com/invite/83rDG6ydVZ" target="_blank">Discord</a>
<div><img src="https://user-images.githubusercontent.com/14050754/142797357-7a057882-8e2b-4cfa-960e-4a30ec7660ea.png" width="800px"></div>
<br>

# Congratulations! 
Now that you're oriented with the pre-defined dashboards and charts, you can get started with more customized setup and on sharing the dashboard with colleagues and teams using the 'public' URL.
   <div><img src="https://user-images.githubusercontent.com/14050754/141826576-4271c728-8a3e-445c-8c0b-915483a2ac01.png" width="600px"></div><br>
* create your own customized dashboards or charts in Grafana. All data is stored in Mysql. You can check the detailed database schema by Navicat or PgAdmin.
