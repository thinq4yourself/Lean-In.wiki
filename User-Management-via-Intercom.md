## Overview
> This wiki assumes you already have an [Intercom](https://app.intercom.io/) account. If you don't have an account, contact the nearest growth hacker for help.

Intercom gives us tons of insight into our Users (and Leads!). It not only grants us direct access to our Users through our mobile and web app, it also allows us to manage those users through the Intercom interface. We have the ability to delete, update, and even invite users using Intercom. Below are instructions on how to do just that.

# Inviting Users with Intercom
Let's start at the beginning: inviting Leads to become Users. A User will start their journey as a Lead in Intercom, then once they accept their invitation (sign up) they will be converted to a User in Intercom and in our system. Below are the steps to inviting a new User to use [App Name] with Intercom.

### 1. Create Leads CSV
Start by creating or re-using a CSV file with the following columns of information:

| Email | First Name | Cohort | Admin | Designer | Community |
|:--|:--|:--|:--|:--|:--|
| email address | user's first name | cohort name | True/False | True/False | True/False |
 
<a href="https://docs.google.com/spreadsheets/d/1GE8nZoc8XKD3PH0QtUy3ybVKxw-O_oRojZbNDREjExQ/edit?usp=sharing" target="_blank">
![](http://g.recordit.co/4BtuAipGuq.gif)
</a>

---
> #### 📦  <a href="https://docs.google.com/spreadsheets/d/1GE8nZoc8XKD3PH0QtUy3ybVKxw-O_oRojZbNDREjExQ/edit?usp=sharing" target="_blank">Download Google Sheets template</a>

### 2. Export to a CSV format.
<a href="https://docs.google.com/spreadsheets/d/1GE8nZoc8XKD3PH0QtUy3ybVKxw-O_oRojZbNDREjExQ/edit?usp=sharing" target="_blank">
![](http://g.recordit.co/e1KKoZgJLk.gif)
</a>

### 3. Import Leads into Intercom
Save / Export CSV. Then follow this tutorial for importing a CSV into Intercom: [How to import Leads from a CSV](https://docs.intercom.com/configure-intercom-for-your-product-or-site/customize-intercom-to-be-about-your-users/import-your-user-data-into-intercom#how-to-import-users-from-a-csv).

Be careful to import Leads not Users (step 2), map the custom columns (Cohort, Admin, etc.) to the correct Intercom attribute (step 5), and create a tag for the import that is the same as the Cohort name (step 6).

**Note: The import process is not instant. If you have successfully imported new Leads, be sure to give Intercom enough time to process your import. New Leads may not show up in Intercom or the invite campaign immediately.**

[![](http://g.recordit.co/s2t1XyKG4g.gif)](http://recordit.co/s2t1XyKG4g)

### 4. Send invite to Leads (automatic)
When a Lead is imported into Intercom, two things will happen:  
  1. Firebase will begin tracking each Lead, and 
  2. Each Lead will be added to an Intercom campaign that is filled with an invitation journey. 

This campaign should already be setup and can be updated at any time by finding the campaign named **"Invite new leads"** in your [Intercom Engage dashboard](https://app.intercom.io/a/apps/quiuuukc/engage/messages/auto/campaigns/137785).

![](http://g.recordit.co/I6sAvoENpN.gif)

You also have the ability to update the design, template, content, as well as test A/B/C/etc versions of the initial invite message setup for invites. Here is a sample from the development environment from the [Invite Message: Welcome to [App Name]](https://app.intercom.io/) auto-message in the [Invite New Leads](https://app.intercom.io/#) campaign in Intercom:

### 5. Convert Lead to User (automatic)
All emails inside the *[Invite new leads](https://app.intercom.io/)* campaign will direct a Lead to download the [App name] App from the iTunes store and sign up. 

![](http://g.recordit.co/toGLYW6o1Q.gif)

When the user downloads the app and starts the Create New User flow in the mobile app, their initial `Lead` will be converted to a `User` both in Firebase and in Intercom. Intercom will convert the `Lead` into a `User`, remove them from the [Invite Leads campaign](https://app.intercom.io/), and update their Intercom profile with all relevant information.

Now, each new user has original cohort and invite information available for further reporting and analysis.

# Updating A User with Intercom
_More to come..._

# Deleting A User with Intercom
_More to come..._