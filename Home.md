## Change History
| Date    | Author    | Version    | Description                         |
|---------|-----------|------------|-------------------------------------|
| Mar 13 2017 | eBao - PBU Life  | 0.0.1     | Initial version

### <a name="intro">1.0 Introduction   </a>

The proposed eBao Cloud services for life insurance have been documented using the OpenApi Specification (aka Swagger). However, the listing of the available services by themselves can be hard to understand by itself, as it does not have the context on how the services should be used. Hence, a more practical approach would be to demonstrate how the services could be used when building front-end client applications.  

Given the above, the objective of this document is to explore the various scenarios in which the services can be leveraged to build front-end client applications quicker. The currently available services are targeted at the sales cycle for life insurance products.

There are a number of activities in the insurance product sales cycle and the services are organized along the same lines.   
 * Contact / Prospect  
 * Fact Find (Financial Needs Analysis aka FNA
 * Quotation
 * Proposal
 * Submission

To support these activities, there are a number of primary business objects, namely:
 * Prospects
 * Insurers
 * Packages
 * Products
 * FNAs
 * Quotes
 * Proposals
 * Submissions

At the present time, we are excluding Activity Tracking as it is deemed that this is not insurance specific and the application developers can use other solutions.  

This document covers the use cases for the Prospects domain.

### <a name="assumptions">2.0 Assumptions & Constraints</a>

It is assumed that tied agents or brokers will use the applications built. In addition, these applications are targeted at the desktop browsers as well as mobile web applications or mobile applications.


### <a name="prospects">3.0 Prospects domain</a>

#### 3.1 Use Cases

For the sales activities around the prospect domain, we expect that there is not much difference between how the brokers and agents work. So, how do we create and update prospects and how much information do we have about the prospect? Possibilities include:

* Prospects are manually created
* The contact details are copied from the mobile phone or third-party application
* In the case of agents, the prospect could be “pushed” from the insurer (e.g. there was a road show and some people left their business card for follow up)

The secondary question is how much information does the agent/broker have about the prospect and how much information does the agent/broker want to save?

* The agent/broker starts with minimal information and they progressively get more information with each subsequent interaction
* The agent/broker are able to get very detailed information from the prospect, as the prospect is ready for a quotation or proposal.

On the question of how much information should we keep, at this point in time, our expectation is that the sales intermediary (agent/broker) would keep information that would ease the downstream activities, i.e. FNA, Quotation & Proposal. There could be other information that would be useful to managing the relationship with the prospect, and these can be accommodated using the extension fields, i.e. these would be considered as part of local customizations. There is also the consideration about how much information the intermediary is willing to share, i.e. the expectation is that they would **not** be willing to enter in information that does not help them in the downstream activities.

Based on the above, we anticipate the front-end application would have the following capabilities:

* Manual creation of prospect record

  * We expect that the front-end application will have UIs built to allow for the maintenance of the prospect information.

  * Defaulting values to reduce data entry and errors
    * On mobile devices, a possible option is to import the prospect data from the device contacts. This is under the control of the front-end application to default the relevant fields to the prospect maintenance screen. With the imported information, the prospect record can be created using the cloud API.
    * Yet another possibility is the front-end application is part of a larger suite of applications (e.g. CRM) and the information about the prospect can be “copied” from third-party services. This function is also under the control of the front-end application, and in a similar fashion, the prospect record can then be created using the eBao Cloud services.

  * The availability of the prospect information
    * We expect that there will be cases where the prospect may be prepared to provide more information, as they would like to get a quotation or submit a proposal. In other cases, only minimal information may be available as the intermediary has only a business card. Additional information is added with each interaction that the intermediary has with the prospect. As such the cloud service must allow for creation of prospects with only minimal information, probably name, mobile number, and gender.
    * However, such a prospect record would not be useful for the downstream insurance activities, e.g. quotation or proposal entry. As a result, there is a need to provide a cloud service to do “lazy” validation on the prospect record when the prospect record is used for the downstream insurance processes, e.g. to check on the eligibility of the prospect for a quotation. (Please refer to the quotation domain for the usage of this service)
    * Due to the progressive nature of the prospect information, we expect the front-end application to organize the prospect information into various sections e.g. basic information, address information, personal information and family information. Basic information would include information required for a quote, whereas personal information and address information is used for proposals and FNAs. Family information is useful for third party quotation / proposals. The relevant sections of the prospect record are updated as the information become available.

* Prospect records are assigned by the insurer
  * One possible manifestation of this functionality is that upon login to the front-end app, the user (agent in this case) is notified via a dashboard or popup that there are prospects to be assigned to him/her.
  * The user acknowledges and the front-end app will download the list of prospect assignments for previewing. The user may accept in bulk or selectively (as there are usually obligations that the agent needs to fulfill before the prospect is assigned to them).
  * The front-end app will then trigger the cloud API for bulk creation of the selected prospects under the agent.
  * If we look at this transaction from a different perspective, i.e. that of the insurer, then we would need to provide a cloud service to upload the list of prospects into the platform. This would be a bulk transaction for the assignment of prospects. These assignments will have an expiry date i.e. the intermediaries must take up with assignment before the expiry date.
  * A separate cloud service would also be required to get a list of the prospects “not taken up” at the end of the assignment period, so that they could be re-assigned.

#### 3.2 Sequence Diagrams

Based on the above, let us look at how the eBao Cloud services can be leveraged by a front-end application to allow for the maintenance of prospect information.

##### 3.2.1 Manual creation of prospects
  The intermediary wants to create a new prospects and starts by checking to see if the prospect (e.g. Albert) already exists. The search prospects UI is used to search the prospects database. Upon finding that the prospect record does not exist, the intermediary decides to add a new prospect. The basic information panel is presented by the front-end application. The user then enters the minimum information required to create a new prospect i.e. Name, Gender, Mobile Number.  The user then taps on the save button in the front-end application.  A message is presented to notify that the prospect record has been successfully created.



![](https://github.com/yitchoong/cloudapi/tree/master/assets/images/14a74c04e7ac28ce7e93d6159d9d843299c515a628d490a42fda962ae371e49538d363577fef15f6dcea0f31581fc30b0.png?0.882195367093541)  
  If the client application provided insufficient data to create the prospect record, the cloud API would return an error response instead e.g. if the mobile number if not provided in the request to create a new prospect
![](https://github.com/yitchoong/cloudapi/tree/master/assets/images/14a74c04e7ac28ce7e93d6159d9d843299c515a628d490a42fda962ae371e49538d363577fef15f6dcea0f31581fc30b2.png?0.3649002199562601)  
  Please note that the response HTTP status code is 400 which means that this is a user data error.

  A slight variation to the scenario is where the the prospect data is imported from the mobile device or from a third party service (e.g. CRM). In such a scenario, the front-end client application will need to implement additional functionality for the import. However, there is no impact to the eBao cloud service. The sequence diagram may look like the following:

![](https://github.com/yitchoong/cloudapi/tree/master/assets/images/14a74c04e7ac28ce7e93d6159d9d843299c515a628d490a42fda962ae371e49538d363577fef15f6dcea0f31581fc30b4.png?0.4507959031012576)  

##### 3.2.2 Update of prospect information

  Continuing with the prospect, the intermediary has met up with Albert and he has agreed to a provide additional information about himself so that the intermediary can prepare a quotation for him. Since it is only for a quotation, only the basic information is required. The smoker status, occupation and birth date information was provided. The intermediary uses the front-end application to retrieve the prospect document for Albert Tan, so that the additional information can be updated into the prospect record.

![](https://github.com/yitchoong/cloudapi/tree/master/assets/images/14a74c04e7ac28ce7e93d6159d9d843299c515a628d490a42fda962ae371e49538d363577fef15f6dcea0f31581fc30b1.png?0.014425422960117507)  

If Albert had been interested in a proposal, he would have needed to provide additional information, e.g. his nationality, religion, residential addresses, marital status, employment status etc, i.e. his personal data. The sequence diagram to show how the information is stored is still the same as the one above, i.e. we retrieve the record, enter the new information and tap on save.

##### 3.2.3 Deletion of prospect document

An alternate outcome could be that Albert is totally not interested in buying any insurance, and thus the intermediary decides to remove the prospect record in the system. The will be some controls for the removal of prospect data, e.g. if there exists quotations for the prospect, the deletion would not be allowed. In this case, there is no activity for Albert and his prospect record can be deleted.

![](https://github.com/yitchoong/cloudapi/tree/master/assets/images/14a74c04e7ac28ce7e93d6159d9d843299c515a628d490a42fda962ae371e49538d363577fef15f6dcea0f31581fc30b6.png?0.7469870824730065)  

In the use cases described above, the conversation between the front-end application and the eBao Cloud service is as follows :

* fetch a list of prospect records
* select one prospect record to fetch full information
* save changes / delete the selected prospect record

If it is considered that there is a need to reduce the "chattiness" of the conversation with the eBao Cloud services, an alternate implementation could be as follows:

* fetch a list of detailed prospect records (but limit to only 10 rows)
* save changes / delete the selected prospect record

The idea is to fetch full information about each prospect up-front instead of just the selected prospect. However, we limit the number of rows to reduce the payload size.

In such a case, the sequence diagram for the deletion of the Albert Tan prospect record would be as follows:

![](https://github.com/yitchoong/cloudapi/tree/master/assets/images/14a74c04e7ac28ce7e93d6159d9d843299c515a628d490a42fda962ae371e49538d363577fef15f6dcea0f31581fc30b3.png?0.6733687031188453)  

##### 3.2.4 Bulk creation of prospects

Thus far, we have been looking at creating and maintenance of the prospect record individually, i.e. one at a time. As discussed earlier, there may be cases where the prospect data is assigned by the insurer and for the purpose of efficiency and performance, it may be better to allow for the bulk creation of the prospect record.

In such a scenario, we start from the insurer's perspective, i.e. they have a list of prospect records which they have assigned to their agents. For the purpose of this discussion, we will assume that the insurer has an application that can communicate with the eBao Cloud service.

![](https://github.com/yitchoong/cloudapi/tree/master/assets/images/14a74c04e7ac28ce7e93d6159d9d843299c515a628d490a42fda962ae371e49538d363577fef15f6dcea0f31581fc30b7.png?0.6445948826346195)  

With this operation, the assignments are stored on the platform. As an example, imagine that the front-end application has a dashboard that is displayed upon login and it includes information about the assignment of prospects to the user. In such a scenario, the user (agent007), can choose to preview the assignments before accepting the assignments.

![](https://github.com/yitchoong/cloudapi/tree/master/assets/images/14a74c04e7ac28ce7e93d6159d9d843299c515a628d490a42fda962ae371e49538d363577fef15f6dcea0f31581fc30b8.png?0.897451392907638)  

To complete the loop, there may be cases of assignments which are not accepted by the intermediary. In such cases, after the expiry date of the assignments, the insurer may wish to retrieve the assignments that were "not taken up" (expired) and re-assign them.

![](https://github.com/yitchoong/cloudapi/tree/master/assets/images/14a74c04e7ac28ce7e93d6159d9d843299c515a628d490a42fda962ae371e49538d363577fef15f6dcea0f31581fc30b5.png?0.17881070700104829)  