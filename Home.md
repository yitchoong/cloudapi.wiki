## Change History
| Date    | Author    | Version    | Description                         |
|---------|-----------|------------|-------------------------------------|
| Mar 13 2017 | eBao - PBU Life  | 0.0.1     | Initial version
| Mar 22 2017 | eBao - PBU Life  | 0.0.2     | Separate in separate wiki pages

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

### <a name="assumptions">2.0 Assumptions & Constraints</a>

It is assumed that tied agents or brokers will use the applications built. In addition, these applications are targeted at the desktop browsers as well as mobile web applications or mobile applications.


### <a name="prospects">3.0 Domains</a>

The eBaoTech Cloud services are organized by domains. The domains are:

* Prospect
* Product
* Quotation
* Proposal
* Financial Needs Analysis

Please refer to the [specification](http://swagger.ebaocloud.li) for the available services under each of the domains.

The purpose of this document is to supplement the API specification, so as to make it easier to understand how the API services can be used to build front end applications that are targeted at the life insurance sales process.

To aid in the understanding of the available APIs, we will discuss example use cases on how the APIs can be useful to the front end developers. For each of the domains, we will discuss one or more use cases. For each of the use case, we will highlight how the eBaoTech Cloud APIs are used to accomplish the required task. Sequence diagrams serve as a useful tool to demonstrate the calls to the APIs. Where appropriate, sample mock up screens as also used to help provide context for the discussions.

The follow the following links for the discussion on the various use cases.

* [Prospects](https://github.com/yitchoong/cloudapi/wiki/prospects.md)
* [Products](https://github.com/yitchoong/cloudapi/wiki/products.md)
* [Quotation](https://github.com/yitchoong/cloudapi/wiki/quotations.md)
* [Proposals](https://github.com/yitchoong/cloudapi/wiki/proposals.md)
* [Needs Analysis](https://github.com/yitchoong/cloudapi/wiki/fna.md)
