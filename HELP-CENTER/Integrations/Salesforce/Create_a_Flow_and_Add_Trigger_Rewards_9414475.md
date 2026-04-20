---
title: "Create a Flow and Add Trigger Rewards"
id: 9414475
state: published
url: https://help.plum.xoxoday.com/en/articles/9414475-create-a-flow-and-add-trigger-rewards
collection: Integrations/Salesforce
---

# Create a Flow and Add Trigger Rewards

*Learn how to create a flow in Salesforce.*

# Creating a Flow in Salesforce for Xoxoday Plum Reward Automation
Before you get into creating your flows, you need to Create a Campaign and automation in Xoxoday Plum, Add the Xoxoday Refresh widget, and refresh it, to have all your old and new automation synced in.

**​Step 0:** Once you have added the widget, click **"Refresh".**

**​Step 1:** On the homepage, Go to **Navbar->Select Setup** and Click **"Setup"**

**​Step 2:** On the Setup Dashboard, Search for **"Flows"** under Process Automation and Click **"New Flow".**

**​Step 3:** Now select the template type and Configure the Start Trigger Settings, Under Object: Select Lead/Contact and Click **"done".****​

![](https://downloads.intercomcdn.com/i/o/1069848020/c1262d58407ae4e7a47f5e06/spaces_-MOeXh7erUO5h_LVpN85_uploads_wTWpcH3RuhFjzPdPUPee_Screenshot+2022-08-09+at+3.jpg?expires=1776816000&signature=209098df4a36b255ed2bb5d188e09da2df3ccf8f69bde0979f80508323bc5826&req=dSAhH8F6lYFdWfMW3nq%2BgWwS92ZsC5%2FuWqBPNOnS8jaB%2BEMYqjAHICF%2FYeq2%0AaM8g0AYB1W7vcy%2FeKuZDKRO5Huc%3D%0A)

Step 4:** Now next step would be to add a new element: from options select **"Create records".****​

![](https://downloads.intercomcdn.com/i/o/1069848449/1f10ef757db3fb66ef24e6d9/Screenshot+2022-08-09+at+6_11_04+PM.png?expires=1776816000&signature=faae1afb9cb6db69b77a01256df93ff5a476c71217b2e1235fd4a9d98ce2ce56&req=dSAhH8F6lYVbUPMW3nq%2BgePAL9j3X7Flm7X3EQ1g3WQSMT81ADbWyDXPPDht%0AOXLg7csC%2FjIFS19cZDuoCq1R6nI%3D%0A)
​Step 5:** Edit the Create Records settings and under object look for "**XoxodayRewardFlowAutomations" **and then Click "**Done". **(refer to above image)

**​Step 6:** Now add another element and Select "**Get Records".**

**​Step 7:** Edit the Get Records settings and under object look for "XoxodayRewardFlowAutomations" Once done, "Filter XoxodayRewardFlowAutomations Records" has to be updated. - In fields select "id" - In Values look for "Record (single) variables" ->Select your Xoxoday automation->Select "ID".**​

![](https://downloads.intercomcdn.com/i/o/1069849081/31a9d6fb895d48d7bd33d42f/Screenshot+2022-08-09+at+6_39_55+PM.png?expires=1776816000&signature=9f1b3657c5cffb2a20a4080331e9a84ece5797f2f498d5d6bf0b35672012e7ef&req=dSAhH8F6lIFXWPMW3nq%2BgaGvAtCwtm9%2BjcEweR1qGIjM1orteEpr3gRFavai%0AsXglM460LvokRIrgNXfLVv2WHX4%3D%0A)

Step 8:** Now the element that has to be added is "Action": **Add element->Select Action->Uncategorised-> Action name: Xoxoday Plum Reward API.**

![](https://downloads.intercomcdn.com/i/o/1069849548/b03d587ff8279690f787c6e4/Screenshot+2022-08-09+at+6_29_29+PM.png?expires=1776816000&signature=2e03fd98634c3f6590cde9c07080102f25ba80af1d9d5991b0a3122b1fddaa03&req=dSAhH8F6lIRbUfMW3nq%2Bga0DwegktkDliwtCSeygSqNcpkNqx8vkapHNfOfy%0AqXZs%2BkVDFkkyZE6MNexOLnXRyZY%3D%0A)

**Step 9:** Update Input fields as per your flow (refer below image)

![](https://downloads.intercomcdn.com/i/o/1069850120/69a46ae44689a404ff2c5f91/Screenshot+2022-08-09+at+6_32_39+PM.png?expires=1776816000&signature=bdb5f6a3e5fed904a43c3d52c6a03af8378b9e47d642573292f178f82a9fe69d&req=dSAhH8F7nYBdWfMW3nq%2BgWvsymprtwTsSiZRDUZ8FO7L2acPNh10vf%2FSMUUE%0A2ATHBc3KSC2ejzAmD2Cs4W4fHrU%3D%0A)

![](https://downloads.intercomcdn.com/i/o/1069850385/038d18ca8460116bd79563b7/Screenshot+2022-08-09+at+6_36_39+PM.png?expires=1776816000&signature=38b46460cf6ae610e967bcddd33ae4d7b448df325567f3ebf9290bd36d31520a&req=dSAhH8F7nYJXXPMW3nq%2Bga30v7eTO5HG12SVS0plzujRPmsPfzb3jw32MfCw%0AXdY3iTyyp4vVlXU7VrgMRwUktwA%3D%0A)

**Step 10:** Now **"Save"** your flow and **Activate** it.
