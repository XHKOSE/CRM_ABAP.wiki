## Purpose

[This BAdI implementation](https://github.com/XHKOSE/CRM_ABAP/blob/master/CRM_ABAPzcl_im_zcrm_trg_alert.clas.abap) is used to trigger alerts for specified recipients

## Customizing pre-requisities

* Define alert category using transaction **ALRTCATDEF**
* Define alert content
* Define containers (if needed) for alert content
* Define action profle
* Define parameter with name _'CATEGORY'_ for processing method (in this case, this method is our BAdI)
* Define schedule / start conditions

## About BAdI Implementation

* The containers used in alert content are set via function module **SWC_ELEMENT_SET** (see [SAP Note 821188](https://websmp230.sap-ag.de/sap(bD1lbiZjPTAwMQ==)/bc/bsp/sno/ui_entry/entry.htm?param=69765F6D6F64653D3030312669765F7361706E6F7465735F6E756D6265723D38323131383826) for details)
* Recipient determination may vary according to business requirement. In our case, it's the partner specified with _"AGENT_PARTNER_FCT"_ partner function in the related business transaction.
* For activities, URL for business transaction is generated via custom function module **ZCRM_WEBUI_URL_BUILD**