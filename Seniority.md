## Overview

Seniority allows for the automated management of an activity-based role. User activity that meets certain set conditions is tracked through a point system. Some of the possible conditions include:

* message type (length, emojis, etc.)
* messages in specific channels
* activity over a period of time (this one is really just how you set up your point system)

A server-wide daily cap can also be set so that people do not "farm" points. To allow for role removal and addition, set a lower and upper point threshold respectively. The process can be automatic or manually called. 

User point activity can be viewed by those with administrative roles. Users can also be exempt from role addition/removal by adding them to the blacklist.

## Server Setup and Usage
### Setup
* **Message Eligibility:**
* **Channel Eligibility:**
* **Daily Cap:**

### Managing Users

* **Grant/Remove Role:** If you have the role process automated, you do not need to worry about granting/removing the role from eligible/ineligible users. If you choose the manual route, use `^seniority grant grantnow` and `^seniority grant removenow` to grant/remove the role from the eligible/ineligible users.
* **Blacklist:** If you would like to remove a user from the process (i.e. allow them to always have the role or never get the role permanently/temporarily), add them to the blacklist through `^seniority blacklist userid reasonwhy`. To put them back into the process, use `^seniority unblacklist userid`. You can see all users on the blacklist through `^seniority config`.
* **Users Above/Near/Below Threshold:** You can see a list of users who are above, near, and below the specified point threshold through `^seniority grant listabove`, `^seniority grant listnear`, and `^seniority grant listbelow` respectively.
* **User History:** 

## Installation requirements
```shell script
sudo apt-get install libsqliteodbc
```