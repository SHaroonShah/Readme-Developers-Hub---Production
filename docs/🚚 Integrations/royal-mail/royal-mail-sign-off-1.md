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
Complete the <Glossary>Sandbox</Glossary> testing and Royal Mail sign-off required to use your Royal Mail services in <Glossary>Production</Glossary> with SAPIENT. Follow the requirements for your Royal Mail account type and the services you use.

<Tabs>
  <Tab title="Sandbox sign-off">
    # Sandbox sign-off

    Use the Sandbox to test your Royal Mail integration before you start shipping in Production. If your service requires a Sandbox Test Pack, Intersoft reviews your test results before you move on to Royal Mail sign-off. Use this section to check for your service whether you need to submit a Test Pack or can request an optional review.

    ## Tracked High Volume (THV) customers

    If you use Royal Mail Tracked High Volume (THV) services, complete the Sandbox Test Pack before moving to Production. Use your Royal Mail Sandbox <Glossary>shipping account</Glossary> and perform the following steps to complete your Sandbox Test Pack requirements.&#x20;

    <Callout icon="🚧" theme="warn">
      ### _Important_

      _Before you submit your Test Pack, make sure your integration complies with our&#x20;_[_API rate limits_](https://docs.intersoftsapient.net/docs/api-rate-limiting)_._
    </Callout>

    <ToggleList>
      <ToggleListItem title="1. Create test labels"> 
    <br />

        Create at least three test <Glossary>labels</Glossary> in SAPIENT using your Sandbox Shipping Account and the Royal Mail service you are testing. Use different destination details and a different weight for each label.

        ***
      </ToggleListItem>

      <br />

      <ToggleListItem title="2. Manifest test shipments"> 
    <br/>

        Use the Manifest Shipments API to <Glossary>manifest</Glossary> your test shipments and include the Royal Mail Sales Order Summary in your Test Pack.

        ***
      </ToggleListItem>

      <br />

      <ToggleListItem title="3. Gather API request and response examples"> 
    <br />

        Include one example request and one example response for each of the following operations:

        - Create Shipment
        - Manifest Shipments

        ***
      </ToggleListItem>

      <br />

      <ToggleListItem title="4. Print test labels"> 
    <br />

        Print your test labels using your production printer. Include an image or scan of the printed labels in your Test Pack for initial approval.

        ***
      </ToggleListItem>

      <br />

      <ToggleListItem title="5. Submit Test Pack"> 
    <br />

        Once you have completed all the steps and requirements, email your Test Pack to [onboarding@intersoft.co.uk](mailto:onboarding@intersoft.co.uk) for review.
      </ToggleListItem>
    </ToggleList>

    ## Royal Mail Importers

    If you use the Royal Mail Import service, refer to the  [Sandbox Test Pack for Royal Mail import service](https://docs.intersoftsapient.net/v4.04/docs/royal-mail-importers-sandbox-test-pack) section for more details on the Test Pack requirements.

    ## Request review for other Royal Mail services (optional)

    If you use a Royal Mail service other than THV or Royal Mail Import, you do not need to submit a Sandbox Test Pack. If you would like Intersoft to review your integration before you move to Production, email examples of your test labels and manifest to the Intersoft Onboarding team.
  </Tab>

  <Tab title="Royal Mail sign-off">
    # Royal Mail sign-off

    Some services require separate sign-off from Royal Mail. If you had to submit a Sandbox Test Pack, wait for Intersoft to approve it before you proceed with the requirements for your service.

    <Callout icon="far fa-circle-info" theme="info">
      ### _Note_

      _If Intersoft does not approve your Sandbox Test Pack, the Intersoft Onboarding team will provide feedback and request the necessary changes. Your Test Pack will only be approved once all requirements have been met. Do not proceed with Royal Mail sign-off until Intersoft has approved your Test Pack._
    </Callout>

    <Accordion title="Tracked High Volume (THV) customers">
      <Callout icon="🚧" theme="warn">
        ### _Important_

        _Physical labels for Tracked High Volume (THV) services must be approved by Royal Mail. Intersoft’s approval of your Sandbox Test Pack does not replace Royal Mail’s physical label sign-off._
      </Callout>

      After Intersoft approves your Sandbox Test Pack, contact your Royal Mail Account Manager to confirm the physical label sign-off process and requirements.
    </Accordion>
<br />

    <Accordion title="Royal Mail Importers">
      Once Intersoft approves your Sandbox Test Pack, follow the sign-off requirements for your Royal Mail Import service. For more information, refer to step 5—**label sign-off**, in the <Anchor target="_blank" href="https://docs.intersoftsapient.net/v4.04/docs/switching-the-account-to-production#how-to-set-up-your-production-shipping-account">Set up your Production Shipping Account</Anchor> section.
    </Accordion>
<br />

    <Accordion title="Other Royal Mail customers">
      If you are unsure whether your service requires additional sign-off, please contact  your Royal Mail Account Manager to confirm the requirements.
    </Accordion>
  </Tab>
</Tabs>

### Further assistance

For help with Sandbox testing or preparing your Test Pack, email the Intersoft Onboarding team at [onboarding@intersoft.co.uk](mailto:onboarding@intersoft.co.uk). For any questions about Royal Mail’s sign-off requirements, contact your Royal Mail Account Manager.

***

#### See also

<Cards columns="2">
  <Card title="Royal Mail import service" href="https://docs.intersoftsapient.net/v4.04/docs/rm-importers" icon="fad fa-file-import" target="_blank">
    Set up the Royal Mail Import service and create shipments for goods you import into the UK.
  </Card>
</Cards>