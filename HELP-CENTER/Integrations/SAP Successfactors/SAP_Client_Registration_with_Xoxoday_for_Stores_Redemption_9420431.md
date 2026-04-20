---
title: "SAP Client Registration with Xoxoday for Stores Redemption"
id: 9420431
state: published
url: https://help.plum.xoxoday.com/en/articles/9420431-sap-client-registration-with-xoxoday-for-stores-redemption
collection: Integrations/SAP Successfactors
---

# SAP Client Registration with Xoxoday for Stores Redemption

*Learn the technical details of integrating SAP® with Xoxoday Plum.*

# Overview
**Xoxoday Plum acts as a Redemption Partner for SAP SuccessFactors. Points assigned to Employees on SAP SuccessFactors can be redeemed in Plum’s Marketplace via SSO Sign-On.

Employees can choose amongst the options available in the catalog and redeem their points.

The Plum rewards application is now available on the SAP SuccessFactors and is listed in the SAP App Center.

![](https://downloads.intercomcdn.com/i/o/1071289493/03107ea38ccfdd6284ac5871/6fa2184-Untitled_10.png?expires=1776816000&signature=9a54844274567cc76587a6db12036b2ca5019e0e2cdd8cd17325996322feebad&req=dSAgF8t2lIVWWvMW3nq%2BgdxGKF2sbroszQuqmuWZmxXOYNG1o2JQR9nBd3PH%0AvbH8xLwIG%2FBovCx8sXa2L2872Jg%3D%0A)

## Key User journeys
- Point Distribution & Wallet recharge****Your customers' HR Admin user sets up a wallet fund and distributes Points to employees by SAP SuccessFactors Reward Program.

- Point Balance for Employee****Employees of your customers can view their Points directly within your SAP Successfactors Recognition portal.

- Reward Redemption**

Employees can click on a Button enabled inside the SAP app to redeem rewards. Xoxoday

- Plum auto-identifies and authenticates via an OAuth 2.0 SSO and the Employee_user is redirected to the Plum dashboard, where they can explore the catalog and complete their redemption.

📘 📩 Xoxoday Plum sends the voucher details to employees' inbox

- **Balance Update**

The client application can get the Points balance by making an API call to Xoxoday Plum.

# Redemption on Xoxoday for Points-Based Award Programs
In a points-based program, recipients receive points instead of direct compensation. The system converts the points to virtual currency that employees redeem with Xoxoday.

📘 **ℹ️ Connections to Xoxoday must be enabled before a points-based award program becomes active.**

Multiple steps are required for setting up redemption options. Configuration and sign-on to partner sites are only part of the requirement.

**You also create different accounts, or wallets, for the points and how the points are redeemed.

📘 Note**: Award recipients can view their reward balances through the user interface. When converting points, the system rounds amounts to 2 decimal places. For amounts halfway between, the system rounds up.

To set up the program and setup Integration with Xoxoday:

- Enable points-based settings in Manage Award Program Settings

- Establish a connection with **Xoxoday** through whom employees redeem their awards.

- Configure a Single Sign-On connection with **Xoxoday** and configure **API communications**.

- Set up the points-based awards program, designate the redemption partner as Xoxoday, and configure the wallet (account) used to accumulate and then redeem the points.

## Step 1: Enable Point-Based Settings
- Enable points-based setting in the **Manage Award Program Settings**.

- Visit **Reward and Recognition > Manage Award Program Settings **and select the checkbox ‘**Enable Points Based Programs**’

![](https://downloads.intercomcdn.com/i/o/1071916238/48452d9397ed368f3f0caef1/6aef1f8-Untitled_11.png?expires=1776816000&signature=5b4d5a059ca83546e10a019a845cc8e7d821cb7f3d0d9cd9529e7c8268ddc7fe&req=dSAgF8B%2Fm4NcUfMW3nq%2BgWKYnfWnYrwBetRya%2FFf486Qoy4kzzizuAq1Z2aR%0A6K%2FBaBvKwFdzvcEYBXhUIjZIzSc%3D%0A)

![](https://downloads.intercomcdn.com/i/o/1071916383/8502e02a8c776fb578edda81/b276ff4-Untitled_12.png?expires=1776816000&signature=875636309deb04ef123da6af2d135374776091844c36f3ab70ca3d58b7ff4c18&req=dSAgF8B%2Fm4JXWvMW3nq%2BgSG4tqMMUhgpFx6657LZmMk5VbimEZaWbUua2%2BkH%0AzKvajha%2Ba8Gj8%2B%2FC7oi3NGJncw4%3D%0A)## **Step 2: Establishing a Single Sign-On (SSO) Connection with Redemption Partner Xoxoday.
- After enabling the points-based program, you next set up Single Sign-On connections with the partners that will fulfill your employees' requests to redeem their points. Note that part of this process involves contacting SAP SuccessFactors Technical Support.

- To expedite the process for you, please make sure that you are guided by Customer Success Partner from Xoxoday.

Context**

When working with the partner Xoxoday, your company instance is referred to as the Identity Provider (IDP). Xoxoday is referred to as the Service Provider (SP).

**Configuring API Communications with XOXODAY Redemption Partner**

The Reward and Recognition module shares information with redemption partner XOXODAY Web sites through API calls. To enable partners to configure their systems, you need to gather some critical information and add it to the Integration setup screen in Xoxoday: **​

Company ID**, **API Key**, **Private Key**, and **Base API URL**.

**There are a number of steps required to retrieve the Private Key** and **API Key**.

### **Prerequisites**
You have the role-based permission for **Manage OAuth2 Client Applications**.

### **Procedure**
1. Within your SAP SuccessFactors instance, go to **Admin Center** **Manage OAuth2 Client Applications**.**​

2. Select Register Client Application****​

![](https://downloads.intercomcdn.com/i/o/1071920597/a5968158017b142af484c662/55bfac4-Untitled_13.png?expires=1776816000&signature=f0370770a923c36985e536fc3a2ab8c2f4d3afd1722ff3ae1af561b672dada4e&req=dSAgF8B8nYRWXvMW3nq%2BgapUayWC%2B6SR3R6WUKwUU%2BRVo0c0UaxPKw5nM0l6%0AvVGuxM%2BLGrXdNHgCe6RWnBuIkA0%3D%0A)

3. Company will be auto-populated with CompanyID**

4. Add **Application Name** as ‘**Xoxoday Plum**’

5. Add **Description** as: **Rewards by Xoxoday Plum**

6. Set **Application URL** field: **[https://www.xoxoday.com](https://www.xoxoday.com/)**

Now, to **Generate Private Key**,

(i) Select **Generate X.509 Certificate**.**​

A new panel appears.
​
(ii) Enter the same value into Common Name (CN)** that you entered into **Application Name** previously.**​
(iii) Select Generate**.**The system returns you to the previous panel and fills in the X.509 Certificate** field.

**(iv) Select Download**.

**The system allows you to download the X.509 certificate once only.

(v) Open the X.509 Certificate - named certificate.pem** - and search for the string **----BEGIN ENCRYPTED PRIVATE KEY-----**

**The Private key** is between **-----BEGIN ENCRYPTED PRIVATE KEY-----** and **-----END ENCRYPTED PRIVATE KEY-----**

**Copy the Private Key

To get the value for API Key**, proceed as follows:

**From the Manage OAuth2 Client Applications** page, select **View** next to the **Application Name** you created in the previous set of steps.

- Copy the value for **API Key**.

- Note the Company ID for your SAP SuccessFactors instance. Use it for **Company ID**.

To create the **Base API URL**, use the **Endpoint URL Patterns** from the [List of SAP SuccessFactors API Servers](https://help.sap.com/docs/SAP_SUCCESSFACTORS_COMPENSATION/70b6f618048540f0847db586847bc14d/af2b8d5437494b12be88fe374eba75b6.html).

**To Retrieve the Security Assertion Markup Language (SAML) Metadata file** for your company's instance, which you find at:

**​YOUR-INSTANCE-URL/idp/samlmetadata?company=YOUR-COMPANY-ID**

**​YOUR-INSTANCE-URL** depends on the data center where your company instance is located, and

**​YOUR-COMPANY-ID** is the Company ID for your instance.

**Add the extension .xml to the SAML Metadata file.

Now, You have:

- API Key**

- **Private Key**

- **Base API URL**

- **SAML File**

# **Step 3: Setup Account in Xoxoday Plum
Proceed to: **Navigate to **Integrations > SAP SuccessFactors.** Click on the ‘**Configure**’ button.**​

![](https://downloads.intercomcdn.com/i/o/1071922451/63bd8bbdc6319339c1818e0d/5d460d0-Untitled_14.png?expires=1776816000&signature=4d645a701d5d56f6e8e096e29117a1bf47165629c277206c4c07240f076ced18&req=dSAgF8B8n4VaWPMW3nq%2Bgcw54N8P6GIGmMOXcPH4Qw01EXcPonzrGinOsvjC%0A%2BruYOeNBzhv6DFip%2BHTy%2BTssNuU%3D%0A)### 
Step 1: Add API Details
![](https://downloads.intercomcdn.com/i/o/1071922787/1c21991ec1f3c971acb1869f/67696c6-Untitled_15.png?expires=1776816000&signature=dc3f48147513d29cbf0dcd262297b389908175e8f48480af52cfbb939c3dcf9f&req=dSAgF8B8n4ZXXvMW3nq%2BgVDYLfV7J1n7UX1eEV%2BqbxDNjmd7VNiVN0DMti6D%0Al%2Bl5JUXBvaIcSiMjXbf39x9rYkk%3D%0A)Add the asked details and credentials collected from the above steps.

## 
### Step 2: UPLOAD SAML METADATA
### Upload the SAML file generated from the above steps.

![](https://downloads.intercomcdn.com/i/o/1071924129/c91b33be56465080817aca96/c9f37e8-Untitled_16.png?expires=1776816000&signature=9077b0da8443b1f0f343da025cbc2435d5562d0736fc4317cb3ca4cf50d43253&req=dSAgF8B8mYBdUPMW3nq%2Bge3dSNVyARof3fOvONn7dT5XONl%2BReo72%2F4PpRik%0AJoTG8biDIbXkI7hPBaBKZvEnliQ%3D%0A)# 
On Successful upload of SAML file
![](https://downloads.intercomcdn.com/i/o/1071925176/4816ab59c19df67415dfa8a6/edcc1e2-Untitled_17.png?expires=1776816000&signature=0f119877b583abeed4a9705185d421cd4529a39cccf91c9dd58bd30d1fef2f50&req=dSAgF8B8mIBYX%2FMW3nq%2BgV7QjBHsmq0Wb%2B%2FOePE2p22FFem6oDpeVEiZwgpu%0AZomgV9nRXg2M6FIgnyxkvilb3GQ%3D%0A)
​

You will get:

​Assertion Consumer Service URL**

**​Logout URL**

**Open a ticket with SAP SuccessFactors Technical Support with the following code: **LOD-SF-RNR-SCR** and provide Technical Support with the Assertion Consumer Service URL** and **Logout URL** you gathered.

📘 Technical Support adds the Assertion Consumer Service URL - along with the Logout URL - to its list of Authorized Service Provider Assertion Consumer Services.

Once, you have verified that Technical Support has added Assertion Consumer Service URL - and Logout URL.**​

Select Checkbox ‘Please Verify that URLs are added by SAP’**

and proceed to the next step by clicking on the ‘**Save and Proceed**’ button

### **Step 3: Test Login
![](https://downloads.intercomcdn.com/i/o/1071926115/e9efaaa4ea949e40b79e6809/9cdafe2-Untitled_18.png?expires=1776816000&signature=023887e6e03824aa94e68a2aa6207577f9b4c3d7a31cc311da57ba9173c15a99&req=dSAgF8B8m4BeXPMW3nq%2BgUzKxaX9JcLE2uMsanUvkMbv0SrNB9j14C16FTI0%0AfuPTJNHpjAqPGDO9ji5R6XfejLY%3D%0A)

# Redemption Process**
**Xoxoday use the SAP SuccessFactors APIs to request the following information:

- First and last name

- Email address

- Mailing address

- Phone number

- Country/Region

- Award balance

- Currency type

When an award recipient initiates a transaction with a redemption partner i.e. Xoxoday, Xoxoday sends a transaction log to SAP SuccessFactors by means of the Redemption API.
​

The log includes the details of the transaction.
​

For example, transaction ID, order and product details, user initiating the transaction, and so on. The award recipient's balance is adjusted in the Reward and Recognition award wallet.

📘 Note** There may be additional configurations or restrictions required by the redemption partner when using multiple wallets.
