---
title: "Salesforce Loyalty Cloud"
id: 10660578
state: published
url: https://help.plum.xoxoday.com/en/articles/10660578-salesforce-loyalty-cloud
collection: Integrations/Salesforce Loyalty Cloud
---

# Salesforce Loyalty Cloud

*Integrate Salesforce Loyalty Cloud with Xoxoday to offer seamless reward redemptions.*

This integration enables loyalty members to redeem loyalty points effortlessly through Xoxoday’s marketplace using SSO or SAML authentication.

# Salesforce Loyalty Cloud Integration
With **Xoxoday’s Salesforce Loyalty Cloud Integration**, you can seamlessly redirect your loyalty members from **member portal (via Salesforce experience cloud or your own mobile app)** to Xoxoday’s **global marketplace (storefront)** for reward redemption. This integration ensures a **frictionless experience** by supporting **SSO (Single Sign-On) or SAML-based authentication**, allowing loyalty members to log in effortlessly to Xoxoday’s hosted storefront.

## 🎯 Why integrate Salesforce Loyalty Cloud with Xoxoday?
✅ **Leverage Salesforce Loyalty Points****Use Salesforce Loyalty Cloud’s** points engine to allocate loyalty points while allowing loyalty members to redeem them seamlessly through **Xoxoday’s reward catalog**.

✅ **Seamless Authentication****Enable SSO or SAML-based authentication**, providing secure and hassle-free access to Xoxoday’s storefront for redemptions.

Once loyalty members enter the storefront, Xoxoday’s system will consume your **Salesforce endpoints** to:

- **Fetch accrued loyalty points** from Salesforce

- **Post back the spent points** after redemption

---
## 📌 Salesforce Loyalty Cloud API Endpoints Consumed by Xoxoday
## **FetchPointsAPI**
Xoxoday consumes this API to fetch an employee’s available **Salesforce Loyalty points** for redemption.

- **Method:** GET

**Query Params**

**Sample Data**

**Required?**

**Description**

userId

jsmth23

✅

Unique **Salesforce Loyalty Cloud user ID**, passed during the SSO session. Xoxoday uses this to fetch loyalty points.

availableAmount

8925.15

✅

Available **loyalty points** accrued by the user, ready for redemption.

---
## 🔒 Security & Authentication
## **Xoxoday requests originate from the following IP addresses:**
## **Staging**
- 50.112.248.135

- 54.184.56.156

- 52.24.158.163

- 34.217.113.26

- 54.185.176.191

## **Production**
- 52.76.120.90

- 52.74.39.101

- 52.221.42.47

- 46.137.196.217

## **Xoxoday requests originate from these domains:**
## **Staging**
- [https://stagingstores.xoxoday.com](https://stagingstores.xoxoday.com/)

- [https://stagingaccount.xoxoday.com](https://stagingaccount.xoxoday.com/)

- [https://staging.plum.gift](https://staging.plum.gift/)

## **Production**
- [https://stores.xoxoday.com](https://stores.xoxoday.com/)

- [https://accounts.xoxoday.com](https://accounts.xoxoday.com/)

- [https://app.xoxoday.com](https://app.xoxoday.com/)

- [https://plum.gift](https://plum.gift/)

---
This integration ensures a **smooth and secure** experience for **Salesforce Loyalty Cloud loyalty members**, enabling them to redeem their **loyalty points effortlessly** via Xoxoday’s **storefront**.
