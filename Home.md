[Introduction](#introduction)

[Setup](#setup)

[Policies](#policies)

[Classifications](#classifications)

[Service Groups](#service-groups)

[Other Topics](#other-topics)


# Introduction

* [Overview](#overview)

* [Glossary of Key Concepts](#glossary-of-key-concepts)

* [A Deeper Dive](#a-deeper-dive)

## Overview

AppOmni provides continuous monitoring around who can see and do what with your data, compared to your business intent.

Your data resides in many different SaaS systems, such as Salesforce, Dropbox, Box, and so on. Within these systems, different people have different levels of access to your data. 

Many of these systems have public-facing components, such as customer support portals and partner areas, where external users can access your data. In addition, you may have many different internal use cases, where different people have different levels of internal access. For example, you may have management looking at financials, and contractors and interns looking at other data elements.

AppOmni monitors who has access to your data wherever it resides, to make sure that access to that data is consistent with your intent.

**How does AppOmni do that?**

At a high level, AppOmni takes an in depth look at the complex and inter-related permissions that all of your users have, and compares that information to the business-logic access that you want those users to have.

Having determined the extent to which your business intent is or is not being met, AppOmni tells you how to fix it. This includes specific pointers to configuration settings in whatever SaaS systems you are using.

**Other features**

In addition to monitoring what users have access to what data, AppOmni includes other features such as:

* Compare tool. This lets you select a user role and:

  Compare it by time. For example, compare what this role could do a week ago to what this role can do now.

  Compare this role to another role. For example, compare what Role A can do vs what Role B can do.

* Report library. Reports include:

  Connected apps. What other cloud apps are (or were) connected to your monitored service during a time period you specify.

  Setup changes. View setup changes by type and by user.

  Access reports. Lets you take a look at what any particular user did during a specified time period.


## Glossary of Key Concepts

**Monitored Service**

A monitored service is an external SaaS application (such as Salesforce, Box, or Dropbox) that AppOmni is monitoring to make sure the right people have access to the right data. At a high level, you tell AppOmni which users should see which data, and then AppOmni goes in and inspects the actual data access in the monitored service and reports any discrepancies.	

**Role**

A role is an AppOmni object that represents a group of users in a monitored service.

An AppOmni role follows basic RBAC concepts, where if you have a number of users with the same permissions, you represent all of them by choosing just one of them to act as the backing user that AppOmni uses for its role definition.

How does this work?

Suppose you want AppOmni to monitor a Salesforce instance called Acme. 

Acme has 100 sales reps who all have the same permissions, and these permissions define what data they are allowed to see and manipulate. The reps have names like AcmeUser1, AcmeUser2, and so on.

You decide to use AcmeUser1 as the "backing user" whose permissions will let AppOmni see what's going on with data usage at Acme, and you create a role in AppOmni called AcmeUser1 to summarize this set of permissions.

What happens next?

You use AppOmni to define a policy (Policy1) that says what data access YOU want the people represented by AcmeUser1 to have in your Acme Salesforce instance.

AppOmni then compares what is actually happening with AcmeUser1 in your Acme Salesforce instance with the data access rules you defined in Policy1. 

If what's actually happening does not correspond to what you said you want in your policy, AppOmni raises an issue, so that you can fix the problem in your Acme Salesforce instance.

**Policy**

A policy is a set of rules that you specify to indicate the type of data access that a particular group of users should have. For example, you might specify one set of rules (Policy1) for internal users and a different set of rules (Policy2) for external users.

You create these policies within AppOmni. Then AppOmni goes out and looks at your monitored service (perhaps your Salesforce instance) to see if the rules in your internal and external policies are being carried out the way you want, to regulate the data access that internal and external users actually have.

Policies come in two different flavors or "modes" -- security policies and functional policies:

* Security policies describe the maximum data access that a user can have (whitelist) OR the access that a user is prohibited from having (blacklist).

* Functional policies describe what access a user must have. IT teams use these policies to ensure that updates to SaaS applications do not cause business outages by removing access to data that users need to do their jobs.

Policies also come in two basic "types" -- service-specific and classification-based. These refer to the steps you take to create the policy.

* Service-specific. Here, when you create the policy, you explicitly spell out the rules using the terms and configuration settings that are part of a specific SaaS application such as Salesforce or Dropbox.

* Classification-based. Here, you tell the policy to use the rules that come from an AppOmni "classification" that you already defined.  

  **About classifications.** In a nutshell, classifications are AppOmni's way of taking the details of how you define your rules for who should have access to what in various services (Salesforce, Dropbox, and so on) -- and then abstracting those rules into service-agnostic, generic user-friendly classification names such as "External User," "Internal User," and so on.

  All the "heavy lifting" of translating the data exposure that you want for each service into the specific configuration settings required by each service is taken care of when you do the data mapping that is part of creating a classification.

  Once that is done, when it comes time to create a policy, you simply specify a service-agnostic classification name such as "External User," and AppOmni takes care of implementing the rules for each individual service to which that policy applies.

For more information, see [Policies](#policies) and [Classifications](#classifications).

**Service Group**

A service group is a container that combines AppOmni roles and policies.

In general, roles are who AppOmni is monitoring in the broadest sense and service groups are containers that let you bucket roles and assign them to policies for monitoring. 

A service group includes:

* One or more roles that represent users who exist in a particular monitored service (who has access to what data in that specified monitored service/SaaS application)

  and

* One or more policies (the data access that you told AppOmni you WANT for those types of users)

Now that AppOmni knows what data access you want (specified in a policy or policies), for a specific set of users in a specific monitored service (specified in a role or roles), AppOmni can go in and take a look to see if your business intent is being met in that monitored service.

In general, you bucket roles (and their policies) into into business-logic service groups. For example, you might create a "US Sales" service group that contains all the roles representing US-based salespeople.

For more information, see [Service Groups](#service-groups)

**Coverage and Representation of Monitored Service Users**

Monitored service users are the actual people who have logins at a given service (like a Salesforce instance) that AppOmni is monitoring. 

To use AppOmni effectively, the best practice is to create AppOmni roles that use RBAC principles to represent all of your users' permissions in a succinct and representative manner within AppOmni.

As discussed in the **Roles** definition above, this means that if you have 100 sales reps who all have the same permissions, you can represent all of them by choosing just one of them to act as the backing user that AppOmni uses for its role definition.

But suppose some of your users are not yet represented by an AppOmni role?

You can identify these unrepresented users by going to your monitored service within your AppOmni instance and looking at the user representation bar, which shows you the users that are not yet represented (and therefore not yet monitored) by AppOmni.

Coverage. AppOmni "coverage" refers to a user who is represented by role that is attached (via a service group) to an active policy. 

**AppOmni Scans**

Once you have added your monitored service to AppOmni, and defined your roles, policies, and service groups, AppOmni starts periodically scanning your system and reporting on the health of your data access, compared to your business intent.

You can view the results of these scans using these AppOmni tools:

* Dashboard

* Access Explorer

The AppOmni **dashboard** is a high level way to view the health of your system. It includes a line graph that shows the number of "issues" (data access configurations that do not conform to your intent) present in your monitored service at various points in time. You can display these issues either by either policy or by monitored service. 

You can then drill down through any displayed policy or service to discover the roles that caused the issues.

Having discovered non-compliant roles, you can use **access explorer**, to select a role within a given monitored service, and display exactly what users in that role can see and do. 

How does this work?

Suppose the role you chose to scan is for an external user of a Salesforce instance. The scan shows that this external user has access to (among other things) 264 accounts.

You can then display the names of all 264 accounts, and go through them one by one, to see if you really want this external user to have access to each of them.

If you find an account that this external user should not be able to access, you simply select that account and AppOmni tells you the specific configuration details that you need to adjust in Salesforce (or other monitored service).

Connected apps. In addition to the user data access information described above, Access Explorer can also tell you how many cloud-to-cloud connected applications are going into your monitored service.

## A Deeper Dive

Here is an introductory "deep dive," into how you can integrate your monitored service into AppOmni, and then use AppOmni's roles, policies, service groups, and scans to fix whatever data security leaks you may have.

This example uses Salesforce as the monitored service, but you can also apply these steps and principles to other AppOmni-supported monitored services.

The basic steps are to:

* Integrate your **monitored service** (for example, your Salesforce instance) into AppOmni.

* Add an AppOmni **role** that corresponds to the permissions that belong to a "backing user" in your monitored service. Using RBAC principles, this "backing user" represents many users in the monitored service who share the same permission set. **Example:** You might create an AppOmni role that represents a Salesforce "External User" who has the permission to read an Account object, but but not edit it.

* Create a **policy** that specifies the data access that you want for a specific group of users, for example, the data access that you want external users to have.

* Create a **service group** that tells AppOmni which roles (users that exist in different monitored services) to apply different policies to.

* Once you have put those definitions in place, use AppOmni's  **scan** features to see what data security leaks you may have, and how to fix them.

### Integrate your monitored service into AppOmni

The basic steps to integrate your SaaS system (in this example, your Salesforce instance) into AppOmni are:

1. Install the AppOmni for Salesforce package into your Salesforce instance. (For more information, see [Setup](#setup).]

1. Within Salesforce, create a dedicated "integration user" who will serve as a programmatic link between your Salesforce instance and AppOmni. 

   Grant this user the permissions that are defined in the following permission set, which comes with the AppOmni for Salesforce package:

   AppOmni Service Account - Unlimited Edition

1. Using the integration user, authenticate the monitored service with AppOmni, so that AppOmni can monitor it.

   To do this via the AppOmni web interface:

   **Menu** (3 horizontal lines) > **Monitored Services** > **Add Monitored Service** > choose service type (Salesforce) > **Add**

   At this point, log in to Salesforce using the integration user's credentials.

   Once this is complete, your Salesforce instance is integrated with AppOmni as a monitored service.

> Sample monitored service name: *AcmeSalesforceInstance*

### Add a role

Add a role. A role represents users at a *specific monitored service*.

To add a role that corresponds to the permissions that belong to a "backing user" in your monitored service:

**Menu** > **Monitored Services** > select your monitored service > **Add Role**.

At this point, AppOmni prompts you to login to your Salesforce (or other) instance and select the Salesforce (or other) user that you want AppOmni to use as the "backing user" for the role that AppOmni will monitor. 

Adding roles is how you tell AppOmni who to monitor in your monitored service, to make sure that your data access goals are being met.

> Sample role name: *AcmeExternalUser*

### Create a policy

An AppOmni policy is a set of rules that specifies the type of data access that you want a group of users to have. For example, you might create a policy that says that external users can read accounts, but not edit them.

A policy is not tied to a specific monitored service -- any monitored service of a given type (such as another Salesforce instance) can use any policy of that same type.

> Sample policy name: This example creates a whitelist security policy called *ExternalUserPolicy*.

To create this sample policy:

1. **Menu** > **Policies** > **Add Policy** > **Create New Security Policy**

1. The New Security Policy window appears. For this example:

   **Name** = ExternalUserPolicy

   **Type** = Service

   **Mode** = Whitelist

   **Service** = Salesforce

1. Select **Save & Configure**.

1. For this Salesforce-specific example, set the following permission for the **Account** target object:

   Read

   Do not grant any other permissions. (For example, any users being monitored by this policy can not edit a Salesforce Account object.) 

### Create a service group

A service group binds a role (or roles) to a policy (or policies). This tells AppOmni to apply the given policy (or policies) to the specified role (or roles) when it scans the data access at a monitored service.

> Sample service group name: *AcmeExternalAccess*

Continuing with the example values above: 

Suppose you create a service group called *AcmeExtenalAccess*. You add the role *AcmeExternalUser* and the policy *ExternalUserPolicy* to this service group:

  >    Service group = *AcmeExternalAccess*

  >    Included role = *AcmeExternalUser*

  >    Included policy = *ExternalUserPolicy*

This tells AppOmni to take a look at the data access that the users represented by the *AcmeExternalUser* role have, and then compare that access to the rules in the *ExternalUserPolicy*. If the users have access permissions that do not conform to the policy, AppOmni reports an issue.

To create a service group:

1. **Menu** > **Service Groups** > **Add Service Group** > specify the name of the service group (in this example *AcmeExternalAccess*). The *AcmeExternalAccess* service group appears in the list of service groups.

1. Start by adding a role. Select **AcmeExternalAccess** and click **Add Role**.
   
   For this example, set the following values for this role:

   **Service type** = Salesforce
   
   **Service** = AcmeSalesforceInstance
   
   **Add existing role** = Yes
   
   From the **role drop down list**, select AcmeExternalUser.

1. Now add a policy. From the **AcmeExternalAccess** page, select **Add Policy**.

   From the drop down list, select the policy you want. In this example, select *ExternalUserPolicy*.

### Analyze and fix data leaks

AppOmni automatically uses your role, policy, and service group definitions to scan the data access at your service. Once AppOmni does a scan, you can examine the scan results and see what (if any) issues you have.

Start by taking a look at the dashboard:

**Menu** > **Dashboard**

The dashboard shows a line graph that visually represents how many issues each policy had at any given point in time. A "spike" in the graph means that a policy's issues increased dramatically at the specified time.

The dashboard also lists summary information for all policies.

Continuing with the sample values above:

1. Find the policy you just created -- the *ExternalUserPolicy*. The policy display includes the number of open issues that this policy has. Assume AppOmni reports that this policy has 10 open issues.

1. Click the number 10 to display the scan results for the *ExternalUserPolicy*.

1. In this example, assume that you are interested only in issues that belong to your monitored service, *AcmeSalesforceInstance*. Scroll down the scan results page until you see the **Filters** box, and use the **Filter by Service drop down** to select *AcmeSalesforceInstance*. 

1. For the purposes of this example, assume that the first issue you see states that one role (represented by the number 1 in the Roles column) can edit an Account object. The reason this shows up in the issues page is that users represented by this role are NOT supposed to be able to do this, according to your *ExternalUserPolicy*.

1. To fix this, you first need to find out what role has these incorrect permissions. To do this, click the number in the Roles column (in this example, 1). AppOmni displays the role name, which in this example is *AcmeExternalUser*. 

1. Seeing as you already filtered the scan results page to show just the results for the *AcmeSalesforceInstance* service, you can now go into your Salesforce instance and fix the Account permissions for the Salesforce users represented by AppOmni's *AcmeExternalUser* role.

**But what if you need a more granular look into exactly what Accounts these external Salesforce users can edit?**

There may be times when you need to examine the actual data elements that a user has access to in a specific service, in order to see if the existing permissions are or are not correct.

To do this, you can use the AppOmni **Access Explorer**, which lets you examine a service's exposed data from a specific user's point of view.

1. **Menu** > **Access Explorer** 

1. The top level Access Explorer page appears. For this example, set the following values from the drop down menus:

   **Service type** = Salesforce
   
   **Service** = AcmeSalesforceInstance

   **Role** = AcmeExternalUser
   
   **Select Scan** = Select the most recent scan

   Click **Explore**. 

1. The Access Explorer scan results page appears. Click the **Objects** column header to display the Salesforce objects that a user with the *AcmeExternalUser* role has.

1. In the **Target Object** column, find the **Account** object. Click the integer that appears in the **# of Accessible Records" field for the **Account** object.

   This displays the actual names of the Salesforce objects that this user can (in this example) edit. Taking a look at each object can help you determine whether an external user should or should not have edit permissions, and you can adjust your Salesforce configuration and/or your AppOmni policies accordingly.

   

# Setup

* Preparing for Setup

* Setup Day

# Policies

# Classifications

# Service Groups

TO DO: add service group intro text

Then include this:

Service groups are typically used to represent business groupings of roles. They are many-to-many nexuses for related roles. Service groups are service type-agnostic, meaning that you can add roles of any service type to any service group.

For example, Acme Inc. may have 5 roles representing:

1. US-based Executive

1. US Salesperson

1. US-based Engineer

1. EU Salesperson

1. EU-based Executive

Acme can then create the following service groups, which include the appropriate roles:

* US Employees
   - Contains 1, 2, 3

* EU Employees
    - Contains 4, 5

* Sales
    - Contains 2, 4

* Engineers
    - Contains 3

* Executives
    - Contains 1, 5

# Other Topics



