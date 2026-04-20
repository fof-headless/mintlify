---
title: "Setting up Salesforce Integration"
id: 9414377
state: published
url: https://help.plum.xoxoday.com/en/articles/9414377-setting-up-salesforce-integration
collection: Integrations/Salesforce
---

# Setting up Salesforce Integration

*Learn how to set up Salesforce Integration.*

# Steps to Install Salesforce Integration
**Step 1:** Sign in to Salesforce using your credentials:**​

![](https://downloads.intercomcdn.com/i/o/1069807712/091047c91528621b05be9ef0/spaces_-MOeXh7erUO5h_LVpN85_uploads_53BQK2SZSVbb369AthK3_Screenshot+2022-08-02+at+12.jpg?expires=1776816000&signature=fce594bf42a793b26bb608221de6cf0b54fbf6f9765363067895e23094da6f5b&req=dSAhH8F%2BmoZeW%2FMW3nq%2BgQhVTGkb7oaLl770pFWz%2Fmgzcik17mBG9V%2B1pkk%2F%0AhLdIfddCX8nCA0d0T6%2BoW%2FZQ2Ws%3D%0A)
​Step 2.** Go to **Apps-> AppExchange marketplace-> Search Xoxoday Plum** and Click on **"Get it now!**": This will install plum on your salesforce.

**//App once published, add an image

​

![](https://downloads.intercomcdn.com/i/o/1069811255/afb5554d3ec23412b475158e/Screenshot+2022-08-13+at+6_13_07+PM.png?expires=1776816000&signature=3c942823e8e41e670cd11c1bf83acff7b2a56446cd8c5a879eaa31ba5fa44c8e&req=dSAhH8F%2FnINaXPMW3nq%2BgcF%2Bvp8QvFAMyT6C%2Ff4cSCssd1TsZDvpFOJTrfvm%0AMCT8XJVL9bM%2BLjOx5vQMEO9Rzrk%3D%0A)

There are three options for installing your app:**

- Install for Admins only

- Install for all users

- Install for Specific Users

This helps you in giving this app to required people and restricts everybody else.

**Congrats, you have successfully installed the application.**

# **Steps to Authenticate and Connect
Before you start sending any rewards your connection to Xoxoday Plum AppExchange integration has to be authenticated with your specific callout end-points URL and authentication settings, this helps Salesforce to make callouts to Xoxoday's remote system.

​Step 1: I**n the home section: Go to **Setup->Users->select users->Auth settings** for **external -> Named Credential.**

![](https://downloads.intercomcdn.com/i/o/1069815485/45e8f1cfc0f6cf2d7cb11949/spaces_-MOeXh7erUO5h_LVpN85_uploads_6SOSzV8j0fTbYoMgbGPG_Screenshot+2022-08-09+at+1.jpg?expires=1776816000&signature=4388e1a6164b85cc135e37c1dc1e2d9780516e314c4beac132370272064efaff&req=dSAhH8F%2FmIVXXPMW3nq%2BgQVP1RrCeb4sxjwq32hrCtq8WSAJALjbREGWjf1A%0AMrL6VsJ483caDs0wMdkDtyP10uA%3D%0A)

![](https://downloads.intercomcdn.com/i/o/1069816018/7173079ea745269b06dbe7a7/spaces_-MOeXh7erUO5h_LVpN85_uploads_C1qx4OCClSkRAewQ8cPH_Screenshot+2022-08-09+at+2.jpg?expires=1776816000&signature=cb42a19fdcfedf89777140928a410ff38a9f3fe20e2953f2fec4f8b7e4d4b30b&req=dSAhH8F%2Fm4FeUfMW3nq%2BgWCGHYrJUdved90DBoCA7QKXmZGHEE8ufWppPjlR%0AKu%2FUXSWVJj8%2Fn9cvC%2Feo3e8z%2B8o%3D%0A)**​Step 2:** Under **Authentication-> Select Authenticator Provider->Click Edit->Under Authentication Protocol select Auth2.0.**

![](https://downloads.intercomcdn.com/i/o/1069817112/c02074b627b02d89b56dffb3/spaces_-MOeXh7erUO5h_LVpN85_uploads_ZtiCGQmWkPqBvENhxABz_Screenshot+2022-08-09+at+2.jpg?expires=1776816000&signature=89ee1d5942675adb640431baa63a63bac1c2c0a7c15c5261e78b631edee408bd&req=dSAhH8F%2FmoBeW%2FMW3nq%2BgRJ%2BW1Qwx4jo42%2BBC49gyQ9Iq1B0Ks9KCnJnJmxR%0AXSqv07lGO8I2%2BH3LlZWr2%2FiGsqs%3D%0A)

**Step 3:** Now under **Authentication Provider-> Click **on the search option and look for **"XOXODay_AuthProvider"** and then Click "**Save".**

**​

![](https://downloads.intercomcdn.com/i/o/1069817933/657374cfd098c6e91fb348b5/spaces_-MOeXh7erUO5h_LVpN85_uploads_H7BqeAEK7vBow5XNjQm3_Screenshot+2022-08-09+at+2.jpg?expires=1776816000&signature=309da1cb7a7f2bef374886ed86920b6b9b71c3fc643de2501a337be8cfd401b3&req=dSAhH8F%2FmohcWvMW3nq%2BgSL31TIuoiyxSZyTS58SvJ33DP3fu%2BiUp0lQIfhF%0AVkUaquz9lPi7EOr7vq47Gjhc1yI%3D%0A)
​Step 4:** Once Saved, It will take you to connect Salesforce with Xoxoday Plum. Click **"Allow".** If everything looks good, then you'll be taken back to Salesforce.**​

![](https://downloads.intercomcdn.com/i/o/1069818408/eaab4091bd1653e1aeb36b40/Screenshot+2022-08-09+at+2_17_50+AM.png?expires=1776816000&signature=17a7f14922780696709a92fb8e00b9ec4141a4c00ba79d647f0b9cf7cd44262c&req=dSAhH8F%2FlYVfUfMW3nq%2BgWYDQjlVEhV17SLk%2FNjvsyZKtyioL3sqNneUJW3H%0AJaj0kmPkrV6NrrGoUHgP%2BWgjuis%3D%0A)Congrats, you have successfully authenticated.**

# Adding 1-1 Widget
**Once the installation is done and you have finished the authentication, now you can access widgets by Xoxoday Plum to send your rewards.

​Step 1:** On the Salesforce homepage-> Select either Leads or Contacts-> Select a Lead (to whomsoever you wish to send a reward)

**​Step 2:** From the **Navbar-> Select the Setup icon->Select Edit Page**. Under Components search for **"Xoxoday"-> Drag and drop "Xoxodayreward"** on page

**​

![](https://downloads.intercomcdn.com/i/o/1069819717/44b53c3333eed357d68b5b0e/spaces_-MOeXh7erUO5h_LVpN85_uploads_nEOhUelUzPZAlCMrX4Di_Screenshot+2022-08-14+at+1.jpg?expires=1776816000&signature=838e8044aa73db44e94268e873bbe1851b18cd82be57c0e29f1ad70049c88439&req=dSAhH8F%2FlIZeXvMW3nq%2BgWPHsiwiM%2FdFC5w9euXBkSJTXnYDAM664irpv5kx%0A8DuqVbXdeB8SB4pPNATbe0FAPjI%3D%0A)
​Step 3:** Click **"Save" **and you have successfully added the Xoxoday reward widget.

## 
# Adding Refresh Widget for Automation
Once the installation is done and you have finished the authentication, now you can access widgets by Xoxoday Plum to send your rewards.

**​Step 1:** On the Salesforce homepage

**​Step 2:** From the **Navbar-> Select the Setup icon->Select Edit Page. **Under Components search for "Xoxoday"-> Drag and drop "**XoxodayRefreshAutomations**" on page.**​

![](https://downloads.intercomcdn.com/i/o/1069829758/123fe81363370586633f877f/Screenshot+2022-08-13+at+10_23_33+PM.png?expires=1776816000&signature=825baa16d186f1460386eb990e646e32307dd74a052da30f22ec11e1490f2c17&req=dSAhH8F8lIZaUfMW3nq%2BgZxJyr1rh6em2BxrEV10%2F1NbhBvCQttJE20FIYV1%0Aiw6UOhiIFuU4ewgKXERyXrkYks4%3D%0A)

Step 3:** Click **"Save" **and you have successfully added the XoxodayRefreshAutomation widget.

**​Congrats, On successfully adding both the Xoxoday Widgets.**
