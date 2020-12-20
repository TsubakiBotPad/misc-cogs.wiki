## Overview

Seniority allows for the automated management of an activity-based role. User activity that meets certain set conditions is tracked through a point system. Some of the possible conditions include:

* message type (length, emojis, etc.)
* messages in specific channels
* activity over a period of time (this one is really just how you set up your point system)

A server-wide daily cap can also be set so that people do not "farm" points. To allow for role removal and addition, set a lower and upper point threshold respectively. The process can be automatic or manually called. 

User point activity can be viewed by those with administrative roles. Users can also be exempt from role addition/removal by adding them to the blacklist.

## Server Setup and Usage
### Setup
* **Message Eligibility:** Through `^seniority acceptable`, you can find the settings to set up the filter parameters for eligible messages counting toward points. These include `minlength`, `minwords`, `togglecommands`, `toggleemoji`, `togglementions`, and `toggleroomcodes`. The purpose of these filters is to prevent point farming by excluding "spam" or meaningless messages from counting towards activity points. Finally, set the number of messages required to reach the maximum points for a channel through `^seniority config messagecap <cap_amount>`. Further details on eligibility and point cap are below.

* **Channel Eligibility:** To have a channel count activity, include it with `^seniority config channel <channel> <max_points_per_day>`. The max_points_per_day parameter will be the maximum amount of points a user can gain in that channel through messages.

* **Daily Cap:** Set up your server's maximum point gain per day for a user through `^seniority config serverpointcap <cap_amount>`.

* To view your server's seniority configurations, use `^seniority printconfig`.

### Managing Users

* **Grant/Remove Role:** If you have the role process automated, you do not need to worry about granting/removing the role from eligible/ineligible users. If you choose the manual route, use `^seniority grant grantnow` and `^seniority grant removenow` to grant/remove the role from the eligible/ineligible users.
* **Blacklist:** If you would like to remove a user from the process (i.e. allow them to always have the role or never get the role permanently/temporarily), add them to the blacklist through `^seniority blacklist userid reasonwhy`. To put them back into the process, use `^seniority unblacklist userid`. You can see all users on the blacklist through `^seniority printconfig`.
* **View Users Above/Near/Below Threshold:** You can see a list of users who are above, near, and below the specified point threshold through `^seniority grant listabove`, `^seniority grant listnear`, and `^seniority grant listbelow` respectively.
* **User History:** 

## Installation requirements
```shell script
sudo apt-get install libsqliteodbc
```