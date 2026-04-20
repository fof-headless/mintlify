---
title: "Report Dashboard in HubSpot"
id: 9403757
state: published
url: https://help.plum.xoxoday.com/en/articles/9403757-report-dashboard-in-hubspot
collection: Integrations/HubSpot
---

# Report Dashboard in HubSpot

*All about tracking your Xoxoday Reward Campaigns in Hubspot*

There are a few ways that you can currently track and measure the impact of Xoxoday Rewards campaign efforts and their influence on your deals.

**​At a personal level, for each contact,** you can see the outcome of your Xoxoday campaigns in the activity timeline. 

#For example, below you can see that this person has been sent a gift 'Coffee On Us' campaign and they have claimed it. These are populated as custom events and will update when a status changes:

![](https://downloads.intercomcdn.com/i/o/1067323600/4fb92c7e4e8ba979520fcf28/641b72a-Screen_Shot_2022-03-08_at_2_39_31_PM.png?expires=1776816000&signature=b23c27cc837c5740876e60ec7e3fd3e755bd70b980d680debbe09829c09a753c&req=dSAhEcp8nodfWfMW3nq%2BgaRBQ6y9H97QS09NCkg7Jf2BA2Q2qDeYwXJPsP5Z%0AjwnHZCAkPmi2tyrbaoA5k1pniRI%3D%0A)

You can also use **lists** to group contacts who have responded to a Xoxoday campaign in the same way (example: Sent, Claimed, etc) by using the details within the event to the group i.e. by campaign name, status, etc.

For more **holistic** rewarding activity reporting specifically **relating to deal influence**, there are a few options that you could call upon, using workflows.

# Here’s How to Set Up RoI Reporting
**​Step 1:** Creating custom contact properties for Xoxoday reward activity touch points

- Add Xoxoday campaign/touches to a contact custom field —

This will allow you to see the last Xoxoday campaign associated to a contact, related to deals (open and closed).

## 
- ## **Requirements**

**2 custom fields/properties on a contact:

- 1 single line text field, name this Xoxoday Reward Campaign Status**

- 1 boolean field, name this **Xoxoday Touch**

**Step 2:** Create a workflow to update these fields

**Our recommended workflow would be to update the 2 custom fields set out above when a Xoxoday reward is redeemed. The Xoxoday campaign Status** field should be populated with the campaign **Status** as it exists within Xoxoday. The Xoxoday Touch field will be populated with 'True'.

**These workflows should be set up per campaign, and it would look something like this:

![](https://downloads.intercomcdn.com/i/o/1067338835/00ea75a3697926a8fe4d6bc7/b1214ac-Screen_Shot_2022-03-08_at_2_24_22_PM.png?expires=1776816000&signature=c4a953fd950334ec84753efe237882b42b43413e128f5ace79f40b959e04e8f3&req=dSAhEcp9lYlcXPMW3nq%2BgQHzZL9mqjt96NMQ5jiiTYYEQxtUFzp%2BDlNiXdVT%0AAFC%2Bc5ukVuPVCpkZv%2Fkh%2B8pAKPo%3D%0A)

Once your workflow is switched on, anyone who redeems your particular campaign will have those fields populated as a result.

📘 You can also add additional contact properties and workflows to add more granularity to your Xoxoday reward campaign reporting if you like.**

Now you can build a 'contacts and deals' report to see the influence of Xoxoday campaigns on open and closed deals.

**For open opportunities:**

Select Create Custom Report> cross-object and select contacts and deals.
​

![](https://downloads.intercomcdn.com/i/o/1067341898/b142292650861100b94ffe7e/6f3ead7-Screen_Shot_2022-03-08_at_2_35_09_PM.png?expires=1776816000&signature=537a586a2d41cc212bfedf325f3184b66a1876512dd1102d2119f7c35395a831&req=dSAhEcp6nIlWUfMW3nq%2BgVvo7%2BD6tPSeV5gEp4QmtMsWPaHP1pwK045byUF9%0AsLI7ZlaVEjQeR0fXcy5ELD1XMy0%3D%0A)
Configure Bar Chart

![](https://downloads.intercomcdn.com/i/o/1067342647/349a065e40e65d523074c906/9c024f3-Screen_Shot_2022-03-08_at_2_35_00_PM.png?expires=1776816000&signature=860f08cca4317db4aec6e11a357f2d5284c9b01773fa6340a1640aaab93bd120&req=dSAhEcp6n4dbXvMW3nq%2BgR0%2BX%2BGpp9NemS5fnxDs2RTR1YfogCRC39%2FsdPt0%0AN5S8hkYrzdT4lsGH3vq4hf5Wyoc%3D%0A)
Let us know if you're reporting in other ways by sending us email at [plum.product@giift.com](mailto:plum.product@giift.com).

We will update our documentation once HubSpot release attribution for custom events 🤞

#
