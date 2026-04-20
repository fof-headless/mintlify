---
title: "Email Whitelisting"
slug: "email-whitelisting"
---

# Email Whitelisting

*Learn how to whitelist your email.*

For emails to not land in spam and properly open images in email services like Microsoft Outlook and Gmail, follow the steps below.

## 
## Microsoft Outlook Email Whitelisting Process
### Option 1: For Individual Email Addresses to be whitelisted from inside email message
In an open message that was sent from a particular email address or domain, right-click on a blocked item.

Do one of the following:

- Click Add Sender to Safe Senders List.

- Click Add the Domain [@domain] to Safe Senders List.

### Option 2: For Email Address to be whitelisted from settings
### Step 1: Click on the File option in the header
![](https://downloads.intercomcdn.com/i/o/1066128619/8bb5aeb825926de0d5d2187a/3.png?expires=1776816000&signature=245d6ba50cd29619eb478d3663a0b392ab8861167b2e96d0c140e43ad727a5e1&req=dSAhEMh8lYdeUPMW3nq%2BgYT7iw%2FEavs8MsD4uahpE8kV0gl1nnc78l2o38Vu%0AosC2K7zWgn0ApfUJOVOGrGccB%2Fk%3D%0A)### 
### Step 2: Select Options on the left side menu
![](https://downloads.intercomcdn.com/i/o/1066128893/d8937e9dcf2b5c40728ec7c1/30-1.png?expires=1776816000&signature=9f94574fb63ce750b6e126a9ad8e65dbe605e61ac02c9485c46d8f60e8ac9e2b&req=dSAhEMh8lYlWWvMW3nq%2BgYRl1iyzjBWOifDphNBl6SKBUkk066%2BdFBFXAcGv%0A%2F2hASZzYY7vlIALOGeqoV4svBsU%3D%0A)

### Step 3: Select Trust Centre again from the left Panel
![](https://downloads.intercomcdn.com/i/o/1066129063/f1d3015dd6de6e586fe6e179/30-2.png?expires=1776816000&signature=dabed75c140040da97c2f898cb340f9c531977e7ca79281eb84dd53910290d5c&req=dSAhEMh8lIFZWvMW3nq%2Bgbtq0bm5hwJPRd6JeMGDqS%2B4XxdyFbSO74WaNgYl%0A3g3JXXM6X4TtOOhJj0cSVur%2BXJo%3D%0A)### **Step 4: Click on the Trust Center Setting
![](https://downloads.intercomcdn.com/i/o/1066129354/4c30c8a6b7030c3715c1d6e7/30-3.png?expires=1776816000&signature=19f554cd778d5276bede61c29caa72409f33f81a13cc59b81de72b5a168189c0&req=dSAhEMh8lIJaXfMW3nq%2BgfRm7o2H829tNOWa01wCxneLzCN7LnkdXn1frJ9j%0An9hjFywkD3bbFpYAofTaYaeDxG8%3D%0A)

### Step 5: Untick the option which says “ Don’t download pictures automatically in HTML email messages or RSS items."

![](https://downloads.intercomcdn.com/i/o/1066129500/fe153470dfb475c5d8d348de/30-4.png?expires=1776816000&signature=b22bbb36064a8f09a9780b87a98967c549b9b77cb8ceab42232ad45aea3ea6d0&req=dSAhEMh8lIRfWfMW3nq%2BgT%2B%2Fxwew33v1cZaaFr3tjY9gzsts4qWuZd855sMe%0AwTh%2B%2BmTllJOniTuIZnG1r1GQWc4%3D%0A)### 
Step 6: Refresh and Restart Outlook Again
![](https://downloads.intercomcdn.com/i/o/1066129668/ff6a56769165d5201399d28e/30-7.png?expires=1776816000&signature=b9511120bc58a7ce4a042311eb685d0b0d6071fdb5d84081188d72d09d6e2060&req=dSAhEMh8lIdZUfMW3nq%2Bgd5i1MWgOGkBeQ07roJDu51MsEXipo5uzRlrYADI%0AYYPnspF8ctSX6HDBJf0MwS%2FTrOM%3D%0A)

### Option 3: For Email Address to be whitelisted from Microsoft Admin
Step by Step Instructions (Admin Side)**

- Login to [https://portal.microsoftonlie.com](https://portal.microsoftonlie.com/)

- Go to **Admin > Exchange > Mail Flow**

Mail Flow enables you to set rules on the server before the email is delivered to Outlook.

- This is similar to setting rules using Outlook’s built in rules.

- New rule details in Office 365. Click to view larger.

- Click the + and select Bypass Spam Filtering

- Apply this rule if… > The sender… > domain is

Enter the domain name (example: rolet.com)

- Under specify domain, be sure to click the + to add the domain to the list.

You can come back to this rule and add domain names for each domain you want to whitelist. There is no need to create additional global rules in Mail Flow for each domain.

- Click ok

- Check Stop processing more rules

- Click save

![](https://downloads.intercomcdn.com/i/o/1066130945/8ab2454592407da86380eaf6/30-8.png?expires=1776816000&signature=f8ad70c028e7b6c82fe1a3c0f946e6e34f6ff191a2f1547ca6ba956dd14d959a&req=dSAhEMh9nYhbXPMW3nq%2BgTJjx6YImPoTPl0eClQ79vOoCpePNqrRWWCqz4of%0Awptb3rzbqzwj4ErbSqy3qaXdT0c%3D%0A)### 
### Google Email Whitelisting Process
- In the Admin console Go to **Apps > G Suite Gmail > Advanced settings.**

- Scroll to the Spam section, hover over the setting, and click **"Configure".**

- Enter a unique name for the setting.

- Check the Bypass spam filters for messages received from addresses or domains within this approved senders lists box.

- Click "**Use existing or Create a new one**", enter a new list name, and click "**Create".**

- Hover over the list name, click **"Edit"**, and then click "**Add".**

- Enter domain name ‘abc.com’

- **Save**

### DMARC Quarantine Issue
Error Message:
​

DMARC Message from domain xoxoday.com, DMARC fail, (SPF aligned False, DKIM aligned False) DMARC policy is quarantine,applied policy is quarantine.

For the above Error, please do the whitelisting process for your respective email services.

Feedback or Questions: Reach out to us cs@xoxoday.com.
