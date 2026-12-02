---
title: Royal Mail sign-off
excerpt: >-
  _Sign-off_ is a process used by the carrier that all necessary steps have been
  completed before using it for creating the shipments.
deprecated: false
hidden: false
icon: fad fa-truck-fast
metadata:
  robots: index
---
This article explains the Sandbox testing and Royal Mail sign-off requirements for customers integrating Royal Mail services with SAPIENT.

The requirements depend on your Royal Mail account type and the services you are using.

Are you a Royal Mail Importer?

Royal Mail Importers have a separate Sandbox testing and sign-off process.

Please follow the Royal Mail Importers Sandbox Test Pack guide for the relevant requirements.

<br />

1. Sandbox Sign-off

Tracked High Volume (THV) Customers

If you are using Royal Mail Tracked High Volume (THV) services, you must complete the Sandbox Test Pack before proceeding to Production.

Your Test Pack must include the following:

🔵 Important: API Rate Limits

Before submitting your Test Pack, please ensure that your integration has been developed in accordance with API Rate Limiting and that these requirements have been taken into account as part of your implementation.

Step 1: Create Test Labels

Create at least 3 test labels in SAPIENT using your Sandbox Shipping Account.

Each label must have different destination details and weights.

Use the Royal Mail service you are testing.

Step 2: Produce a Manifest / Sales Order Summary

Manifest your test shipments using the Manifest Shipments API.

Include the Royal Mail Sales Order Summary in your Test Pack.

Step 3: Gather API Request and Response Examples

Provide an example API request and response for each of the following:

Create Shipment

Manifest Shipments

Step 4: Print Test Labels

Print your test labels using your production printer.

Include an image or scan of the printed labels in your Test Pack for initial approval.

Step 5: Submit Your Test Pack

Once you have completed all the requirements, email your Test Pack to [onboarding@intersoft.co.uk](mailto:onboarding@intersoft.co.uk) for review.

Other Royal Mail Customers

If you are using Royal Mail services other than Tracked High Volume (THV) or Royal Mail Import, a Sandbox Test Pack is not required.

However, if you would like us to check your integration before you start using Production, you can send us examples of your test labels and manifest.

Please email these to [onboarding@intersoft.co.uk](mailto:onboarding@intersoft.co.uk) for review.

<br />

2. Royal Mail Sign-off

Once your Sandbox Test Pack has been reviewed and approved, you can proceed with the relevant Royal Mail sign-off process.

Some Royal Mail services require additional sign-off directly from Royal Mail.

Tracked High Volume (THV) Customers

Physical label sign-off by Royal Mail is required for THV services.

Once your Sandbox Test Pack has been approved by Intersoft, please contact your Royal Mail Account Manager to confirm the physical label sign-off process and the requirements you need to complete.

This is separate from the Sandbox Test Pack submitted to Intersoft.

Royal Mail Importers

Once your Sandbox Test Pack has been approved, you must complete the relevant Royal Mail sign-off requirements.

For more information, please refer to Step 5 of the Switching the Account to Production guide.

Other Royal Mail Customers

If you are unsure whether your Royal Mail service requires additional sign-off, please contact your Royal Mail Account Manager for confirmation.

<br />

Need Assistance?

If you have any questions about Sandbox testing or need assistance preparing your Test Pack, please contact our Onboarding team at [onboarding@intersoft.co.uk](mailto:onboarding@intersoft.co.uk).

For questions about Royal Mail's own sign-off requirements, please contact your Royal Mail Account Manager.
