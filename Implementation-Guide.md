## Introduction
This document addresses both the business challenges and the solutions regarding full chain traceability.   This document shows how an Event Based Full Chain Traceability solution solves the business challenges along with industry best practices for implementation.  The key challenge is how to integrate data from thousands of supply chain parties, verify the data and then deliver that data to the buyer.

The approach taken by Trace Register is to implement an FCT solution that is based on common standards (GDST) thereby enabling each supply chain party to freely choose the FCT solution that best meets their needs (GDST standard required).  
Each time something “critical” occurs to the product, then this is recorded as a Critical Tracking Event (CTE).  All CTEs have the following key data elements:
* **Who:** The owner of the product
* **What:** The products involved
* **Where:** Where the event took place
* **When:** When the event took place
* **Why:** The type of the event (Harvest, Transformation, Move, etc.)<br>

These events are exchanged between the trading parties using the GDST standard EPCIS message.   Which events are “critical”, how these events are captures, and how the data is exchanged is explained in detail in this document.

## Determine Necessary CTEs
There are more than 20 different CTEs in a Full Chain Traceability system, however, not all of these are needed to solve the business problems.

![](https://www.traceregister.com/wp-content/uploads/2020/06/tr5-implement_guide-01.png)

Where CTEs commonly take place are shown below

![](https://www.traceregister.com/wp-content/uploads/2020/06/tr5-implement_guide-02.png)

![](https://www.traceregister.com/wp-content/uploads/2020/06/tr5-implement_guide-03.png)

For each identified role that does not provide FCT data in GDST format, the following table must be completed.

![](https://www.traceregister.com/wp-content/uploads/2020/06/tr5-implement_guide-04.png)
### Other System
If company has identified the need to load data from “Other System” then this typically requires integration.   For identified “Other System” the following information must be identified.

![](https://www.traceregister.com/wp-content/uploads/2020/06/tr5-implement_guide-05.png)

![](https://www.traceregister.com/wp-content/uploads/2020/06/tr5-implement_guide-06.png)

## Master Data
Master data is data that is relatively static.  The following are the Master Data required in the FCT system.

* Trading Party
* Product Definition (GS1 Trade Item Definition)
* Supply Chain Entity (Vessel, Farm, Processing plant, etc.)

### Trading Party
TR5 supports two types of Trading Parties:
* A standard trading party
* A private trading party

#### Standard Trading Party
A standard trading party is one that has a GDST compatible traceability system which includes the ability to exchange Party messages.   This type of trading party is managed by sending a “party request” message.   The party which receives the request can then approve the request and return all information about the trading party.

#### Private Trading Party
A private trading party is managed fully by the account.   The account defines:
* Trading Party Name
*Trading Party PGLN
* Trading Party Address
* Trading Party Messages
*Trading Party Protocol (GDST, AS2, FTP, Email, etc)

Note, each protocol requires specific configuration options.
An account can create other master data (Product Definition and Supply Chain Entities) on behalf of the private trading party.  (See section on Supply Chain Entities for more information).

![](https://www.traceregister.com/wp-content/uploads/2020/06/tr5-implement_guide-08.png)

### Product Definition
To enable simple exchange of products and product information TR5 uses the GS1 Trade Item concept.  In-depth information can be found at this GS1-Link.   Each Product Definition is identified by it’s globally unique trade-item number, GTIN.   There are two formats of GTINs used in the system:
* A GDST Compliant GTIN
* A GS1 Compliant GTIN

A Product Definition must be defined for every product referenced by a CTE.  
> If you choose to manage Master Data on behalf of your private trading parties, then you must manage their master data.  The private trading party will be shown as the Owner, but you will be shown as the Data Owner.

Product Definitions can have a hierarchical nature, what is inside the case and the case itself.   Typically, the case has the same GTIN as the inner product, except for the indicator digit.  The indicator digit is typically “0” for the inner product, and 1-8 for the fixed weight case or 9 for a variable weight case.
> Many companies use “Item Codes” to manage their products in their ERP systems.   “Item Codes” are not globally unique and are therefore not exchanged in Full Chain Traceability.  The relationship between an Item Code and the GTIN is managed using the Products Catalog.

Every Product Definition has one owner, referred to as the brand owner.   Given a GTIN, the Brand Owner can be determined by first locating the Company Prefix part of the GTIN and then looking up the owner of the Company Prefix.  

A Product Definition for each CTE must be defined, see example below.

![](https://www.traceregister.com/wp-content/uploads/2020/06/tr5-implement_guide-09.png)

For each identified product definition, the following table must be completed.

![](https://www.traceregister.com/wp-content/uploads/2020/06/tr5-implement_guide-10.png)

#### My Product Definition
My Product Definitions are those products that you are the brand owner and those Product Definitions that you are Data Owner.   There may be internal products (products that are not sold or bought) that are associated with CTEs, these product definitions must be defined.
Product Definitions can be defined several ways:
* Manually record them in the TR5 web app.
* Load them from a CSV file

TR5 supports importing Product Definitions from CSV files.   The following columns are supported:
![](https://www.traceregister.com/wp-content/uploads/2020/06/tr5-implement_guide-11.png)

TR5 also supports the “auto generation” of Product Definitions.   This feature is specifically useful for companies that have a large variation in Product Definitions based on:
* Outer case
* Brand Names
* Size Grade
* Etc.

#### Trading Parties Product Definition
Product Definitions between trading parties can be exchanged using a GS1 GDSN Message.   An account can send one or more product definition to its buyers and sellers (in the case of private label).  The account selects one or more Product Definitions from the Product Catalog and selects which trading parties they want to send the Product Definition to.

#### Product Definition for Private Trading Parties
For Trading Parties that are not using a GDSN compliant FCT system the Product Definitions can be exchanged using other methods.   Typically this is done by the exchange of an EXCEL CSV file as shown above.

### Supply Chain Entities
Supply Chain Entities (SCE) represents the location where the CTE took place.   Every SCE is identified by a Global Location Number (GLN).   GDST compatible FCT systems support two formats of the GLN:
* A GDST Compliant GLN
* A GS1 Compliant GLN

![](https://www.traceregister.com/wp-content/uploads/2020/06/tr5-implement_guide-11.png)

#### Certifications for SCEs
![](https://www.traceregister.com/wp-content/uploads/2020/06/tr5-implement_guide-12.png)

For some CTEs information about actual contact that oversaw the event is required.   GDST recommends that a “generic” term is used in lieu of personal identifiable information.

![](https://www.traceregister.com/wp-content/uploads/2020/06/tr5-implement_guide-13.png)
#### Supply Chain Entities | Manage
If all your suppliers use a GDST compatible FCT system, then you only manage those SCE that you own.  However, it is common that processors manage the traceability data for vessels, landings, and farms.  For these SCE it is important to specify the owners of the SCEs, these owners will then appear as private trading parties within the TR5 system and your account will appear as the data owner for these SCEs.

For vessels TR5 supports the following columns in a CSV file

![](https://www.traceregister.com/wp-content/uploads/2020/06/tr5-implement_guide-14.png)

For a landing TR5 supports the following columns in a CSV file.

![](https://www.traceregister.com/wp-content/uploads/2020/06/tr5-implement_guide-15.png)

For a farm TR5 supports the following columns in a CSV file.

![](https://www.traceregister.com/wp-content/uploads/2020/06/tr5-implement_guide-16.png)

## Processor Implementation
### Step 1 – Define How supplier CTE Data is recorded.
Identify CTE Data that is received from non-GDST compliant suppliers.  

**_Note:  If all suppliers use GDST compliant FCT software then this step is not required._**

There is one method for recording FCT Data from non-GDST suppliers, the supplier provides a TR5 compliant CSV (or Excel) data file.   This file is e-mailed to the person responsible for recording the FCT Data.   The format of the CSV file depends on where in the supply chain account starts. 

#### Recording Wild Harvest at Processor
This involves recording three CTEs:
* The Fishing Events
* The Offload Events
* The Receive Event

There are at a minimum 3 SCEs, the vessel, the dock, and the processing plant.  It involves one or two Product Definitions, typically one.

The supplier will supply 2 SCEs (Vessel and Dock), the processing plant will be provided during the recording process.   The reference to the SCE is done using either a GLN or a SCE moniker.  The processor manages the actual data of the associated SCEs.
* Establish a list of SCE Monikers that the supplier is using to provide the data.
* Create the actual SCE data within the processors account.

The required product definitions will be managed by the processor account, and monikers will be used by the supplier to provide a reference to these.
* Establish a list of Product Definition Monikers that the supplier is using to provide the data.
* Create the actual Product Definition data within the processors account.

The identified Product Definitions and SCEs must be added to list defined in steps 2 and 3.

Example CSV File.

![](https://www.traceregister.com/wp-content/uploads/2020/06/tr5-implement_guide-17.png)

#### Recording Farm Harvest at Processor
This involves recording two CTEs:
* The Farm Harvest Events
* The Receive Event

There are at a minimum 2 SCEs, the farm and the processing plant.  It involves one Product Definitions.
The supplier will supply 1 SCE (Farm), the processing plant will be provided during the recording process.   The reference to the SCE is done using either a GLN or a SCE moniker.  The processor manages the actual data of the associated SCEs.
* Establish a list of SCE Monikers that the supplier is using to provide the data.
* Create the actual SCE data within the processors account.

The required product definitions will be managed by the processor account, and monikers will be used by the supplier to provide a reference to these.
* Establish a list of Product Definition Monikers that the supplier is using to provide the data.
* Create the actual Product Definition data within the processors account.

The identified Product Definitions and SCEs must be added to list defined in steps 2 and 3.
Example CSV File.

![](https://www.traceregister.com/wp-content/uploads/2020/06/tr5-implement_guide-18.png)

After the CTE Data is recorded, the Product Instances (GTIN+Lot Number) will appear in the “Product On-Hand” section of TR5.  The Product Instances are now ready to be used as inputs to internally generated CTEs.

### Step 2 –List of Managed Product Definitions
The following table is a list of Product Definitions managed by account.

![](https://www.traceregister.com/wp-content/uploads/2020/06/tr5-implement_guide-19.png)

### Step 3–List of Managed SCEs
The following table is a list of SCEs managed by account.

### Step 4- Define Internal CTEs
As a minimum a single Processing Event which connects the incoming Product Instance to the outgoing Product Instance.   This can be achieved by:
* Record Processing Event using TR5 Mobile App
* Record Processing Event in the TR5 Web App
* Load CSV file of the Processing Event.

### Step 5- Create Packing List
The packing list is a list of Product Instances that make up a single shipment.   The packing list can be recorded using:
* Scanning of barcodes using the TR5 Mobile App
* Import packing list from ERP system
* Load packing list from CSV file
* Record the packing list in the TR5 Web Application.
