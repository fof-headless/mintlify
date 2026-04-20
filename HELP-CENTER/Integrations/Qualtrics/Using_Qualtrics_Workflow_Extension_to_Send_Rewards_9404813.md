---
title: "Using Qualtrics Workflow Extension to Send Rewards"
id: 9404813
state: published
url: https://help.plum.xoxoday.com/en/articles/9404813-using-qualtrics-workflow-extension-to-send-rewards
collection: Integrations/Qualtrics
---

# Using Qualtrics Workflow Extension to Send Rewards

# Connecting Qualtrics and Xoxoday accounts
First, you'll need to connect Qualtrics and Xoxoday accounts to be able to create a 'Task' inside your Qualtircs Workflow. Follow the steps outlined below:

## **Step 1: Find Xoxoday extension
Find Xoxoday Extension from your Qualtrics account. To do this, go to 'Admin**' and over to the '**Extensions**' tab. Click on the Xoxoday extension (listed) and follow the steps to connect:

- Click '**Connect Account'** to add a Xoxoday Account.

![](https://downloads.intercomcdn.com/i/o/1067518168/3eedd3058b4eb8d92c8bbef9/spaces_-MOeXh7erUO5h_LVpN85_uploads_IdpVE6ZQ1IumYKlVKhAL_Screen+Shot+2022-05-10+at+12.jpg?expires=1776816000&signature=ce7b0892dc1f38491820def899890eb74caa67002725edda082c9abc3829a60a&req=dSAhEcx%2FlYBZUfMW3nq%2BgYtNvx4aoPnsZihT6noY3bd%2BrNcYTRLzGFotuuxf%0Aox9DlyldwhEVXxCiPRRnWwZGgJs%3D%0A) Connect Account

- Now, login to your Xoxoday account and click **'Allow'** access.

![](https://downloads.intercomcdn.com/i/o/1067518977/422896691fa3f476cd909063/spaces_-MOeXh7erUO5h_LVpN85_uploads_11eLPCJ1vBtAW60ex2yp_Screenshot+2022-03-15+at+6.jpg?expires=1776816000&signature=c3496c3fe663566e79aeffd903850e8c1bd205a4e961bfd1cbd704c98932194e&req=dSAhEcx%2FlYhYXvMW3nq%2Bgc52UMuNqUS1mSQmqfJUvPOB3PMkql5xg8g%2FgOjp%0AZFHrMhqhU0hg3Q4YK3G18%2BlakQY%3D%0A)Allow Permissions

# Creating a Qualtrics Workflow
Now, from your Qualtircs account, create a Qualtrics workflow by clicking '**Workflow' **from the main menu (options drop-down):

![](https://downloads.intercomcdn.com/i/o/1067524052/8e3322d54b0ea7311449a295/spaces_-MOeXh7erUO5h_LVpN85_uploads_sqNq777NHWmZby2lPopW_Screenshot+2022-03-15+at+11.jpg?expires=1776816000&signature=702a2ba10f4856acf8d43174476f93b823e0554e1d4ec145f7166f3aa11cde0f&req=dSAhEcx8mYFaW%2FMW3nq%2BgVPHrY5JWRY7k6oyuFrWN%2BPUvEfWoMDsyAXK49Qu%0AspHT59uKTScGs7wTFPMuz2fdL4c%3D%0A)Create a Workflow in Qualtrics

- Select the 'Survey Response' and choose the survey project you want to send reward (upon completion).

- Click Start by an 'Event' for the Workflow.

- Select '**Newly created Resonse**' and '**Response via APIs**'(if applicable). See the below image.

![](https://downloads.intercomcdn.com/i/o/1067526010/13fb241dc2d88e48a6423f7d/spaces_-MOeXh7erUO5h_LVpN85_uploads_s3XWyn0sQ57RSRWY3G0l_Screenshot+2022-03-15+at+11.jpg?expires=1776816000&signature=f1b5ee37c1cc93ba57606a70e672f036161ec16e4c42377337e46d96b685cbdb&req=dSAhEcx8m4FeWfMW3nq%2BgaqBFd19t9XM3NBLwPbT9WmVggAIiX5SccLoNS%2BF%0AZEUbKQNbFmMDdVMuHSXY7D5EB20%3D%0A)Select Response triggers for your survey as applicable

- Now, click  **'+' icon** to add an action '**Task'** (see below)

![](https://downloads.intercomcdn.com/i/o/1067526782/56f6291baac463fca55ac2c4/spaces_-MOeXh7erUO5h_LVpN85_uploads_vzxOwQYL04iCB8uPTZ2Z_Screenshot+2022-03-15+at+11.jpg?expires=1776816000&signature=3ab36b1d866062f6934c0ad5fd949b691f452b8de002fc0c42182ffae189f849&req=dSAhEcx8m4ZXW%2FMW3nq%2BgaoJUnyvsokHilFtI2fGMEcE1dLbeeLY5C7pjv3S%0A7JPdPMOdaQ%2FN2oEd3L%2F5JOsEDmc%3D%0A)Select 'Task' for setting up a Xoxoday Reward action

**Now, select 'Xoxoday' from the available extensions (see below) and select the Xoxoday account.

# Configuring Xoxoday Reward Settings

Here you can configure Xoxoday reward settings for your action task in the workflow. This is a one-time setup and takes just a couple of mins, steps below:

- Select the reward campaign (pulled from your Xoxoday account).

- Approval Required? Select 'Yes**' if you want to manually approve rewards, else, select **'No' **to automatically send rewards out,

- Set the **Reward Expiry period** from the drop-down,

You can setup Additional Settings as follows for your Reward Automation:

- Set date range — the period during which this reward automation should be active.

- Maximum Reward count — Define the maximum number of times a reward can be sent for this survey completion.

- Repeat Rewarding — Turn the toggle ON if you want to enable the same email address to be rewarded multiple times.

That's it. Click **'Save' **button and then proceed to 'Next' by clicking the '**Next'** button.**​

![](https://downloads.intercomcdn.com/i/o/1067533919/a41245a700bab8aa200baf9e/Screenshot+2022-03-15+at+11_37_23+AM.png?expires=1776816000&signature=92c772c5dbe9a4f6f89d28b8dc88e86b43e362a24df380979d7f858e97edaaa2&req=dSAhEcx9noheUPMW3nq%2BgaIyUZ1iQAUmKt6B33QtzbwoWYY1DrDUkPWIvlln%0AuGuvQvEHAQxG%2B4pWPiHQ2hbhnZU%3D%0A)# 
​Map the Survey question corresponding to the Email address**
**Here, map the survey question where you're collecting the email address from the recipient — this email address will be used to deliver their Xoxoday reward.

- Select 'Survey Question**' from the main drop-down.

- Then, select the specific question which collects the email address.

- See below.

![](https://downloads.intercomcdn.com/i/o/1067534861/c9790405acc649c8910d895f/spaces_-MOeXh7erUO5h_LVpN85_uploads_t95zsf2htLQMAsAQJqbP_Screen+Shot+2022-05-10+at+1.jpg?expires=1776816000&signature=f7b21ab4faabc139762ea9fb4d1d9eef02cfecbf3bfd38b1fa0f4029227e5932&req=dSAhEcx9mYlZWPMW3nq%2BgR%2Fo%2FnE0m%2FwAFRVScmukFmJiisiUdKlocYdnPYo%2F%0AbR2bLOgtln1HSKQ6FUye9B7rIWo%3D%0A)
That's it. You've successfully configured Xoxoday Rewards with Qualtircs Extensions.
