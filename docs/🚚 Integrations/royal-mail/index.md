---
title: Royal Mail
excerpt: >-
  _Royal Mail_ is a leading British postal service and courier company. It
  provides a wide range of services, including standard and express mail
  delivery, parcel distribution, logistics, and international shipping.
deprecated: false
hidden: false
icon: fad fa-truck-fast
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
  pages:
    - slug: shipping-account-requirements
      title: Royal Mail shipping account setup
      type: basic
---

<Image src="https://files.readme.io/d4120789d0d537740a4ace3f889bb8e909087028391ef94204830c884cc243f9-RM_white_banner.png" align="center" width="900px" />


***

The Royal Mail-SAPIENT integration aims to enhance operational efficiency and provide users with tailored shipping options. By leveraging Royal Mail's extensive capabilities, businesses can ensure a streamlined shipping process that meets diverse logistical needs.

This integration represents a significant step towards optimising shipping functions within SAPIENT, offering comprehensive coverage from Great Britain to Europe and the Rest of the World.

## Overview

<Tabs>
  <Tab title="Key Features">
    <Cards columns="2">
      <Card title="Shipping Origins" icon="fa-solid fa-map-marker-alt">
        The integration supports shipping from locations in Great Britain (GB) only.
      </Card>

      <Card title="Shipping Destinations" icon="fa-solid fa-globe">
        Users can send <Glossary>shipments</Glossary> to Europe and the Rest of the World (<Glossary>ROW</Glossary>).
      </Card>

      <Card title="Service Type" icon="fa-solid fa-shipping-fast">
        The integration is focused on inbound and outbound shipping.
      </Card>

      <Card title="Incoterms Support" icon="fa-solid fa-file-contract">
        The integration supports <Glossary>DDU</Glossary>, <Glossary>DDP</Glossary>, <Glossary>DAP</Glossary>, and <Glossary>DAT</Glossary>.
      </Card>

      <Card title="Label Formats" icon="fa-solid fa-tag">
        <Glossary>PDF</Glossary>, <Glossary>PNG</Glossary>, <Glossary>ZPL203DPI</Glossary>, <Glossary>ZPL300DPI</Glossary>, and <Glossary>data stream</Glossary>.<br />
      </Card>
    </Cards>
  </Tab>

  <Tab title="Additional Features">
    <Cards>
      <Card title="Single Piece shipments" icon="fa-solid fa-box">
        Support for single shipments is included in the integration, allowing users to send single shipment. However, users can create multiple single shipments via a single API call.
      </Card>

      <Card title="Multipiece shipments" icon="fad fa-boxes-stacked">
        Support for multipiece shipments is also included in the integration via the Royal Mail ParcelForce services.
      </Card>

      <Card title="Package Types" icon="fad fa-boxes-packing">
        Royal Mail offers its own distinct <Glossary>package type</Glossary>s, such as Letter, Large letter, Parcel, and Printed papers. You can look up package types by calling the [Get Carrier Service Package Types](https://docs.intersoftsapient.net/reference/get_v4-carriers-carriercode-services-servicecode-packagetypes#/) endpoint.
      </Card>
    </Cards>
  </Tab>

  <Tab title="Service Enhancements">
    <Accordion title="Consequential Loss Coverage">
      Royal Mail offers multiple tiers of consequential loss coverage to protect your shipments:

      - **CL1** - Consequential Loss £1000: Coverage for losses up to £1000.
      - **CL2** - Consequential Loss £2500: Coverage for losses up to £2500.
      - **CL3** - Consequential Loss £5000: Coverage for losses up to £5000.
      - **CL4** - Consequential Loss £7500: Coverage for losses up to £7500.
      - **CL5** - Consequential Loss £10000: Coverage for losses up to £10000
    </Accordion>

    <Accordion title="Delivery Options & Notifications">
      Enhanced delivery and notification services:

      - **Signed**: A signature is required upon delivery, applicable to 24, 48, 1st Class, and 2nd Class services.
      - **SMS**: Provides delivery updates via SMS for Special Delivery Guaranteed, Tracked, and Tracked High Volume services.
      - **Email**: Sends delivery updates via email for eligible services, such as Special Delivery Guaranteed, Tracked and Tracked High Volume, International Tracked and International Tracked and Signed services.
      - **Safeplace**: The shipment will be left in a specified safe place location; details must be provided in the SafeplaceLocation field. Can be used with Tracked, Tracked High Volume and 24/48 services.
      - **LocalCollect**: The shipment will be delivered to a Post Office for collection by the receiver. Can be used with Special Delivery Guaranteed, Tracked and Tracked High Volume services.
    </Accordion>

    <Accordion title="International Services">
      Additional enhancements for international shipments:

      - **CustomsEmail**: The receiver's email address will be included in eCustoms data. This enhancement code can be used with international services.
      - **CustomsPhone**: The receiver's phone number will be included in eCustoms data. This enhancement code can be used with international services.
    </Accordion>
  </Tab>

  <Tab title="Carrier Services">
    The following key services are provided by the Royal Mail integration.

    | Service Name         | Description                                                                                                                                                                               |
    | :------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
    | **Tracked 24**       | This service provides next-working-day delivery within the UK with full end-to-end tracking, delivery notifications, and proof of delivery for faster, time-sensitive shipments.          |
    | **Tracked 48**       | This service provides UK delivery within 2–3 working days with full tracking, delivery notifications, and proof of delivery for non-urgent shipments.                                     |
    | **Untracked 24**     | This service provides next-working-day delivery within the UK without full tracking, offering a cost-effective option for standard parcels with delivery confirmation.                    |
    | **Untracked 48**     | This service provides UK delivery within 2–3 working days without full tracking, offering a low-cost option for less time-sensitive shipments                                             |
    | **1st Class**        | This service provides fast, untracked delivery within the UK, typically with a next-working-day delivery aim for letters and parcels.                                                     |
    | **2nd Class**        | This service provides cost-effective UK delivery within 2–3 working days for letters and parcels, offering reliable but slower transit compared to 1st Class.                             |
    | **Special Delivery** | This service provides guaranteed next-working-day delivery within the UK, with time-definite options, full tracking, signature on delivery, and enhanced compensation for valuable items. |
    | **International**    | This service provides delivery of letters and parcels worldwide, offering a range of tracked and untracked options with varying delivery speeds and customs support.                      |
    | **Returns**          | This service provides convenient parcel return solutions, allowing customers to send items back to retailers using tracked or standard services with flexible drop-off options.           |

    <br />

    <Callout icon="💡" theme="default">
      ### _Tip_

      _For the most up-to-date carrier services, use the&#x20;_[_Get Carrier Services_](https://docs.intersoftsapient.net/reference/get_v4-carriers-carriercode-services)_&#x20;endpoint._
    </Callout>
  </Tab>
</Tabs>

***

## API Services

<Tabs>
  <Tab title="Core Services">
    <Accordion title="Create Shipment">
      The integration for creating shipments to reflect Royal Mail as a primary carrier and allowing users to <Anchor target="_blank" href="https://docs.intersoftsapient.net/reference/post_v4-shipments-rm">create shipments</Anchor> using the **Create Shipment** endpoint.
    </Accordion>

    <br />

    <Accordion title="Print My Label QR Code">
      <Anchor target="_blank" href="https://docs.intersoftsapient.net/reference/get_v4-shipments-printmylabelqrcode-rm-shipmentid">Generate an easy-to-scan QR code</Anchor> for the associated label specified in the **PrintLabel** API endpoint. This endpoint can only be used for Royal Mail Tracked Return services.
    </Accordion>

    <br />

    <Accordion title="Trackings">
      Register up to 1000 tracking numbers in a single [API request](https://docs.intersoftsapient.net/reference/post_v4-trackings) and get real-time updates on your Royal Mail shipments.
    </Accordion>

    <br />

    <Accordion title="Manifest Webhook">
      Enables customers to retrieve information about shipment manifests created by the system and track when shipments have been successfully manifested with the carrier. For customers who need real‑time updates, we strongly recommend using the INTERSOFT [Manifest Webhook](https://docs.intersoftsapient.net/v4.04/docs/manifest-webhook), which provides updates on manifest requests, allowing you to track the progress and status of shipments prepared for carrier collection and delivery.

      <Callout icon="🚧" theme="warn">
        ### _Important_

        _You can&#x20;_<Glossary>manifest</Glossary>_&#x20;the Royal Mail shipments via the&#x20;_[_Manifest Shipments Async_](https://docs.intersoftsapient.net/reference/post_v4-manifests-async-carriercode)_&#x20;endpoint using any of the following parameters:_

        - _Shipping location_
        - _Shipping account_
        - _Shipment status (Picked)_
        - _Service code_
        - _Container_

        _Additionally, any created shipments that have not been manifested, it is advised to cancel them to avoid any unwanted labels._
      </Callout>
    </Accordion>
  </Tab>

  <Tab title="Other Services">
    <Accordion title="Print Label">
      [Generate and return the label](https://docs.intersoftsapient.net/reference/get_v4-shipments-printlabel-rm-shipmentid) for the Royal Mail shipment. This endpoint must be utilised when the label is not generated in the Royal Mail Create Shipment request.

      <Callout icon="📘" theme="info">
        ### _Note_

        _This endpoint changes the status of the shipment to label printed. This endpoint should be called at the time of actual printing or label creation, depending on how your business operates. Shipments must be updated to label printed status prior to manifesting._
      </Callout>
    </Accordion>

    <br />

    <Accordion title="Pre Allocate Tracking Number">
      Receive a Royal Mail Tracking Number that will be pre-allocated to the service and destination supplied in the request. No shipment or label will be produced using this endpoint. This <Anchor target="_blank" href="https://docs.intersoftsapient.net/reference/post_v4-shipments-preallocatetrackingnumber-rm">endpoint</Anchor> can only be used for services that are assigned a tracking number.
    </Accordion>

    <br />

    <Accordion title="Offline Barcoding">
      <Anchor target="_blank" href="https://docs.intersoftsapient.net/reference/post_v4-offlinebarcodenumberrange-rm">Request a specific range of barcodes</Anchor> for use in your shipping processes. Offline Barcoding is only available if it has been activated on your customer account in the GUI.
    </Accordion>

    <br />

    <Accordion title="PUDO Locations">
      Retrieves a list of Pick-Up and Drop-Off (PUDO) locations associated with a specified carriers that are within a set radius of the postcode provided in the request. That radius is set to 10 Miles / 16.09 Kilometres.

      <Callout icon="🚧" theme="warn">
        ### _Important_

        _This&#x20;_<Anchor target="_blank" href="https://docs.intersoftsapient.net/reference/get_v4-pudolocations-carriercode-countrycode-postcode">_endpoint_</Anchor>_&#x20;must be called before the&#x20;_**_Create Shipment_**_&#x20;endpoint so that the desired PUDO location is selected in the create shipment request._
      </Callout>
    </Accordion>

    <br />

    <Accordion title="International Arrivals Containers">
      <Anchor target="_blank" href="https://docs.intersoftsapient.net/reference/post_v4-internationalarrivalscontainers-rm">Create and name (with and ID or alias) a new international arrivals container </Anchor>to be used for manifesting a specific group of shipments. Define which carrier and shipping location the container should be linked to.

      Unlike the common [Containers](https://docs.intersoftsapient.net/reference/get_v4-containers#/) API, the **International Arrivals Containers** endpoint is used for Royal Mail shipments that are being imported into GB only. For shipments in these containers, a <Glossary>data solution</Glossary> file is generated and sent to Royal Mail, which allows them to associate the shipments in the container with its associated ID, for better tracking and visibility purposes.
    </Accordion>
  </Tab>
</Tabs>

<Callout icon="📘" theme="info">
  ### _Note_

  _For more information on the API services, refer to the&#x20;_<Anchor target="_blank" href="https://docs.intersoftsapient.net/v4.04/reference/post_v4-shipments-rm">_Royal Mail_</Anchor>_&#x20;API endpoints._
</Callout>

***

## Getting Started

<Tabs>
  <Tab title="Account Setup">
    <Cards>
      <Card title="Set up Royal Mail OBA" href="https://docs.intersoftsapient.net/docs/oba-email-validation" icon="fa-solid fa-user-plus" target="_blank">
        Access the step-by-step guide on how to set up Royal Mail Online Business Account (OBA).
      </Card>

      <Card title="Add Shipping Account" href="https://docs.intersoftsapient.net/docs/shipping-account-requirements" icon="fa-solid fa-truck" target="_blank">
        Access the step-by-step guide on how to set up Royal Mail shipping account on SAPIENT.
      </Card>

      <Card title="Add Tracking Account" href="https://docs.intersoftsapient.net/docs/royal-mail-tracking-account-setup" icon="fa-solid fa-search-location" target="_blank">
        Access the step-by-step guide on how to set up Royal Mail tracking account on SAPIENT.
      </Card>
    </Cards>
  </Tab>

  <Tab title="Shipment Services">
    <Cards>
      <Card title="BFPO Shipments" href="https://docs.intersoftsapient.net/docs/bfpo-shipments" icon="fa-solid fa-person-military-rifle" target="_blank">
        Create BFPO shipments and send them to British military personnel, their families, and official organisations stationed abroad or in remote locations.
      </Card>

      <Card title="Return Shipments" href="https://docs.intersoftsapient.net/docs/royal-mail-returns" icon="fa-solid fa-undo" target="_blank">
        Send your items back with the Royal Mail hassle-free returns service.
      </Card>

      <Card title="Pre-allocated Tracking" href="https://docs.intersoftsapient.net/docs/use-the-royal-mail-pre-allocated-tracking-number" icon="fa-solid fa-input-numeric" target="_blank">
        Get the pre-allocated tracking number in advance for a shipment or order before despaching.
      </Card>
    </Cards>
  </Tab>

  <Tab title="Advanced Features">
    <Cards columns="2">
      <Card title="Collection Service" href="https://docs.intersoftsapient.net/docs/royal-mail-parcel-collect" icon="fa-solid fa-hand-holding-box" target="_blank">
        Use the collection service to have your returns collected from your homes.
      </Card>

      <Card title="PUDO Service" href="https://docs.intersoftsapient.net/docs/use-local-collect-shipment-service#/" icon="fa-solid fa-store" target="_blank">
        Use the Royal Mail pick up and drop-off services for a conveninent out-of-home collection or return of your items.
      </Card>

      <Card title="International Containers" href="https://docs.intersoftsapient.net/docs/add-barcode-range-for-international-arrival-containers" icon="fa-solid fa-globe-americas" target="_blank">
        Generate a barcode range for your international arrivals containers to track the containers arriving in the UK.
      </Card>

      <Card title="Royal Mail Importer Services" href="https://docs.intersoftsapient.net/v4.04/docs/rm-importers" icon="fa-solid fa-arrow-down-to-arc">
        Use the Royal Mail import services to facilitate the importation of goods into the UK from overseas.
      </Card>
    </Cards>
  </Tab>

  <Tab title="API References">
    <Cards columns="2">
      <Card title="Royal Mail API " href="https://docs.intersoftsapient.net/reference/get_v4-shippingaccounts-rm" icon="fa-solid fa-code" target="_blank">
        Explore the Royal Mail API endpoints for a seamless shipping experience.
      </Card>
    </Cards>
  </Tab>

  <Tab title="Sign-off">
    <Cards columns="2">
      <Card title="Royal Mail Sign-off Process" href="https://docs.intersoftsapient.net/docs/dx-freight-sign-off-copy" icon="fa-solid fa-file-signature" target="_blank">
        Complete all the necessary steps before using Royal Mail for creating shipments on SAPIENT.
      </Card>
    </Cards>
  </Tab>
</Tabs>

<Banner isInline={true} message="Ready to integrate?" color="#ffb600" textColor="#ffffff" fontSize="20px" fontWeight="bold" width="120px" />

<Cards>
  <Card title="Activate this integration" href="https://docs.intersoftsapient.net/docs/integration-activation#/" icon="fa-solid fa-circle-play fa-beat" target="_blank">
    Seamlessly connect with Royal Mail and manage your shipping operations from a single platform.
  </Card>
</Cards>

<br />

<br />