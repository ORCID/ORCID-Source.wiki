[ORCID-Source Wiki Home](https://github.com/ORCID/ORCID-Source/wiki) > Full API reference

# Full API Reference

The ORCID API is organized around REST. Our API is designed to have predictable, resource-oriented URLs and to use HTTP response codes to indicate API errors. We use built-in HTTP features, like HTTP authentication and HTTP verbs, which can be understood by off-the-shelf HTTP clients. JSON will be returned in all responses from the API, including errors.

We enable an extended set of API endpoints for ORCID member organizations. This documentation describes the member API set. Documentation for the public API can be found in our Knowledge Base: [Retrieving Data](http://support.orcid.org/knowledgebase/articles/132271-retrieving-data-with-the-public-api), and [Performing Searches](http://support.orcid.org/knowledgebase/articles/132354-searching-with-the-public-api)

To make the ORCID API as explorable as possible, we provide client credentials for our text (Sandbox) environment as well as our live, production enviornment. Sandbox credentials will only work in the Sandbox test environment and will not affect live production data. 

<a id="libraries"></a>
## Libraries

<a id="api_endpoint_summary"></a>
## API Endpoints

*LIVE PRODUCTION*: https://api.orcid.org/    
*TEST SANDBOX*: http://api.sandbox-1.orcid.org

**Summary of Resource URL Patterns**

ORCID RECORD

* /{ORCID iD}/orcid-profile _([READ](#Read_ORCID_Record) an ORCID Record)_
* /orcid-profile _([CREATE](#Create_ORCID_Record) an ORCID Record. NOTE: This endpoint may only be used by research institutions.)_
* _Also see the [ORCID Record Attributes](#orcid_record)_

BIOGRAPHICAL INFORMATION

* /{ORCID iD}/orcid-bio _OR_ /{ORCID iD} _([READ](#Read_Bio_Info) **OR** [UPDATE](#Update_Bio_Info) biographical information)_
* _Also see the [Biographical Info Attributes](#orcid_bio) 

EXTERNAL IDENTIFIER 
* /{ORCID iD}/orcid-bio/external-identifiers _([READ](#Read_Ext_ID) **OR** [UPDATE](#Eupdate_Ext_ID) the list of external identifiers, **OR** [ADD](#Add_Ext_ID) a new external identifier)_
* _Also see the [External Identifier Attributes](#external_id)_


WORKS / PUBLICATION INFO

* /{ORCID iD}/orcid-works _([READ](#Read_Works) **OR** [UPDATE](#Update_Works) the list of works, **OR** [ADD](#Add_Works) a new work)_
* _Also see the [Works / Publication Attributes](@orcid_work)_

For search, please refer to the public API documentation: [Performing Searches](http://support.orcid.org/knowledgebase/articles/132354-searching-with-the-public-api)

<a id="authentication"></a>
## Authentication

Authentication to the API occurs via OAuth 2.0:

1. call /oauth/authorize with the required scope for the call
2. receive back an authorization code at the callback URI specified
3. exchange authorization code for an access token using /oauth/token
4. use the access token in the API call at one of the API endpoints below 

All API requests to the production MEMBER API (api.orcid.org) must be made over HTTPS. Calls made over plain HTTP will fail. You must authenticate for all requests.

_**Step 1: call /oauth/authorize with the required scope for the call**_

``` 
http://sandbox-1.orcid.org/oauth/authorize?client_id=0000-0003-2736-8061
    &response_type=code
    &scope=[SCOPE REQUESTED - see the specific API endpoint]
    &redirect_uri=https://developers.google.com/oauthplayground
```

_**Step 2: receive back an authorization code at the callback URI specified**_

```
https://developers.google.com/oauthplayground/?code=Q70Y3A
```

_**Step 3: exchange authorization code for an access token using /oauth/token**_

``` 
curl -i -L -H 'Accept: application/json' 
    --data 'client_id=0000-0003-2736-8061
            &client_secret=5f63d1c5-3f08-4fa5-b066-fd985ffd0df7
            &grant_type=authorization_code
            &code=Q70Y3A
            &redirect_uri=https://developers.google.com/oauthplayground' 
    'http://api.sandbox-1.orcid.org/oauth/token'
```

_**Step 4: use the access token from the response in one of the API endpoints below**_

``` http
HTTP/1.1 200 OK
...
```
``` json
{"access_token":"f6d49570-c048-45a9-951f-a81ebb1fa543",
 "token_type":"bearer",
 "refresh_token":"0ec23a6d-25b0-49f9-9b19-9629a7b0e50c",
 "expires_in":631138518,
 "scope":"/orcid-profile/read-limited",
 "orcid":"0000-0003-1495-7122"}
```



<a id="errors"></a>
## Errors

<a id="versioning"></a>
## Versioning


<a id="api_endpoints"></a>
# THE API ENDPOINTS

<a id="Read_ORCID_Record"></a>
## READ an ORCID Record

_(Also see the [Attributes - ORCID Record](#orcid_record).)_

_**DEFINITION**_

``` 
GET https://api.orcid.org/0000-0003-3188-6273/orcid-profile
```

_**EXAMPLE REQUEST**_

Before making the request you will need to obtain an **access token** and the user's **ORCID iD** using the [Authentication Process](#authentication) described above, requesting the following scope in your /authorize request: `scope=/orcid-profile/read-limited`

```
curl -L -i -H 'Content-Type: application/vdn.orcid+xml' 
	-H 'Authorization: Bearer f6d49570-c048-45a9-951f-a81ebb1fa543' 
	-X GET 'http://api.sandbox-1.orcid.org/0000-0003-1495-7122/orcid-profile'  	
```


_**EXAMPLE RESPONSE**_

``` http
HTTP/1.1 200 OK
...
<!--?xml version="1.0" encoding="UTF-8" standalone="yes"?-->
<orcid-message xmlns="http://www.orcid.org/ns/orcid">
...
</orcid-message> 
```

The ORCID Message returned will be in the format of the [ORCID Record](#orcid_record)

<a id="Create_ORCID_Record"></a>
## CREATE an ORCID Record

_(Also see the [Attributes - ORCID Record](#orcid_record).)_

*DEFINITION*

*EXAMPLE REQUEST*

Before making the request you will need to obtain an **access token** and the user's **ORCID iD** using the [Authentication Process](#authentication) described above, requesting the following scope in your /authorize request: `scope=/orcid-profile/create`

*EXAMPLE DATA*

*EXAMPLE RESPONSE*

*VERIFICATION RESPONSES*


<a id="Read_Bio_Info"></a>
## READ Biographical Information

_(Also see the [Attributes - ORCID Bio](#orcid_bio).)_

_**DEFINITION**_

_**EXAMPLE REQUEST**_

Before making the request you will need to obtain an **access token** and the user's **ORCID iD** using the [Authentication Process](#authentication) described above, requesting the following scope in your /authorize request: `scope=/orcid-bio/read-limited`

_**EXAMPLE DATA**_

_**EXAMPLE RESPONSE**_

_**VERIFICATION RESPONSES**_


<a id="Update_Bio_Info"></a>
## UPDATE Biographical Information


_(Also see the [Attributes - ORCID Bio](#orcid_bio).)_

_**DEFINITION**_

_**EXAMPLE REQUEST**_

Before making the request you will need to obtain an **access token** and the user's **ORCID iD** using the [Authentication Process](#authentication) described above, requesting the following scope in your /authorize request: `scope=`

_**EXAMPLE DATA**_

_**EXAMPLE RESPONSE**_

_**VERIFICATION RESPONSES**_


<a id="Read_Ext_ID"></a>
## READ the List of External Identifiers


_(Also see the [Attributes - External Identifier](#external_id).)_

_**DEFINITION**_

_**EXAMPLE REQUEST**_

Before making the request you will need to obtain an **access token** and the user's **ORCID iD** using the [Authentication Process](#authentication) described above, requesting the following scope in your /authorize request: `scope=`

_**EXAMPLE DATA**_

_**EXAMPLE RESPONSE**_

_**VERIFICATION RESPONSES**_


<a id="Update_Ext_ID"></a>
##UPDATE the List of External Identifiers


_(Also see the [Attributes - External Identifier](#external_id).)_

_**DEFINITION**_

_**EXAMPLE REQUEST**_

Before making the request you will need to obtain an **access token** and the user's **ORCID iD** using the [Authentication Process](#authentication) described above, requesting the following scope in your /authorize request: `scope=`

_**EXAMPLE DATA**_

_**EXAMPLE RESPONSE**_

_**VERIFICATION RESPONSES**_


<a id="Add_Ext_ID"></a>
## ADD a New External Identifier

_(Also see the [Attributes - External Identifier](#external_id).)_

_**DEFINITION**_

_**EXAMPLE REQUEST**_

Before making the request you will need to obtain an **access token** and the user's **ORCID iD** using the [Authentication Process](#authentication) described above, requesting the following scope in your /authorize request: `scope=`

_**EXAMPLE DATA**_

_**EXAMPLE RESPONSE**_

_**VERIFICATION RESPONSES**_


<a id="Read_Works"></a>
## READ the List of Works 

_(Also see the [Attributes - Works](#orcid_work).)_

_**DEFINITION**_

_**EXAMPLE REQUEST**_

Before making the request you will need to obtain an **access token** and the user's **ORCID iD** using the [Authentication Process](#authentication) described above, requesting the following scope in your /authorize request: `scope=`

_**EXAMPLE DATA**_

_**EXAMPLE RESPONSE**_

_**VERIFICATION RESPONSES**_


<a id="Update_Works"></a>
## UPDATE the List of Works

_(Also see the [Attributes - Works](#orcid_work).)_

_**DEFINITION**_

_**EXAMPLE REQUEST**_

Before making the request you will need to obtain an **access token** and the user's **ORCID iD** using the [Authentication Process](#authentication) described above, requesting the following scope in your /authorize request: `scope=`

_**EXAMPLE DATA**_

_**EXAMPLE RESPONSE**_

_**VERIFICATION RESPONSES**_


<a id="Add_Works"></a>
## ADD a New Work

_(Also see the [Attributes - Works](#orcid_work).)_

_**DEFINITION**_

_**EXAMPLE REQUEST**_

Before making the request you will need to obtain an **access token** and the user's **ORCID iD** using the [Authentication Process](#authentication) described above, requesting the following scope in your /authorize request: `scope=`

_**EXAMPLE DATA**_

_**EXAMPLE RESPONSE**_

_**VERIFICATION RESPONSES**_





<a id="data_attributes"></a>
# DATA ATTRIBUTES



## ORCID Records

ORCID records are generally contain all of the information stored within the ORCID registry for the individuals. ORCID Records are identified by an ORCID iD which is expressed as a URI. (See the [Knowledge Base Article](http://support.orcid.org/knowledgebase/articles/116780-structure-of-the-orcid-identifier) for more information about ORCID iDs)

**The ORCID Record Object** <a id="orcid_record"></a>

*Attributes - ORCID Record*

| Element Name | Description |
|--------------|-------------|
| orcid : **text** | [being deprecated - do not use] |
| orcid-id : **URI** | ORCID iD in URI format |
| orcid-history | See the [orcid history element](#orcid_history) below |
| orcid-bio | See the [orcid bio SECTION](#orcid_bio) below |
| orcid-activities | Contains the `<orcid-works>` element which is an array of ORCID Works. See the [orcid work SECTION](#orcid_work) below |


*Attributes - ORCID History* <a id="orcid_history"></a>

| Element Name | Description |
|--------------|-------------|
| creation-method | the way that the ORCID record was created. This value is automatically populated based on the record creation method, and is only included in the data passed when one is reading the record. The possible values include `website`, `api`. More values will be added |
| completion-date | the date and timestamp when the researcher completed the registration process. This value may be NULL, particularly if the `<claimed>` field is `FALSE` |
| submission-date | the date and timestamp when the registration process was initiated, either by a researcher, or by an affiliated research institution |
| last-modified-date | the date that the record was last modified |
| claimed | an indication if the researcher is actively engaged with this ORCID record. a value of `TRUE` means that the researcher is involved. a value of `FALSE` means that the record was created by someone else (usually their related research institution), though has not yet been claimed by the researcher. |


**EXAMPLE RECORD (XML) - ORCID Record**

```xml
<orcid-profile type="user">
    <orcid>0000-0001-5109-3700</orcid>
    <orcid-id>http://orcid.org/0000-0001-5109-3700</orcid-id>
	<orcid-history>
	    <creation-method>website</creation-method>
	    <completion-date>2012-09-28T18:19:16.615Z</completion-date>
	    <submission-date>2012-09-28T17:19:08.336Z</submission-date>
	    <last-modified-date>2013-04-10T14:43:50.672Z</last-modified-date>
	    <claimed>true</claimed>
	</orcid-history>
	<orcid-bio>
		<personal-details>
		    <given-names>Laurel</given-names>
		    <family-name>Haak</family-name>
		    <credit-name>Laurel L Haak</credit-name>
		    <other-names>
		        <other-name> L. L. Haak</other-name>
		        <other-name> Laure Haak</other-name>
		        <other-name>L Haak</other-name>
		    </other-names>
		</personal-details>
	    <contact-details>
	        <address>
	            <country>US</country>
	        </address>
	    </contact-details>
	    <keywords>
	        <keyword>science policy, science workforce, program evaluation, neuroscience, calcium imaging, oligodendrocytes, circadian rhythms</keyword>
	    </keywords>
	    <external-identifiers>
			<external-identifier>
			    <orcid>0000-0001-5109-3700</orcid>
			    <external-id-orcid>0000-0002-5982-8983</external-id-orcid>
			    <external-id-common-name>Scopus Author ID</external-id-common-name>
			    <external-id-reference>6602258586</external-id-reference>
			    <external-id-url>http://www.scopus.com/inward/authorDetails.url?authorID=6602258586&amp;partnerID=MN8TOARS</external-id-url>
			</external-identifier>
	    </external-identifiers>
	    <affiliations/>
	</orcid-bio>
    <orcid-activities>
    	<orcid-works>
    		<orcid-work>
    			... [orcid work SECTION](#orcid_work) below ...
    		</orcid-work>
    	</orcid-works>
    </orcid-activities>
</orcid-profile>
```

---
 <a id="orcid_bio"></a>
## ORCID Bio

*Attributes = ORCID Bio*

| Element Name | Description |
|--------------|-------------|
|| personal-details : **array** | name information about the person. See [personal details element](#personal_details) below |
| contact-details : **array** | contains one element, the `<address>` field, which contains one element, the `<country>` field. The value of the `<country>` field must be present in the list of two-letter country codes present in the [ISO 3166 standard](http://www.iso.org/iso/country_codes) |
| keywords : **list** | a list of `<keyword>` elements (text elements describing the ORCID Record holder's work). NOTE: in the user interface, these keywords are separated by a semicolon |
| external-identifiers | **array** | names, numbers and links to other systems that contain related information about the ORCID Record holder. See [external identifiers](#external_id) below |

*Attributes - Personal Details* <a id="personal_details"></a>

| Element Name | Description |
|--------------|-------------|
| given-names | The first or given name for the ORCID Record holder |
| family-name | The last or family name for the ORCID Record holder |
| credit-name | The name under which the ORCID Record holder normally publishes |
| other-names | a list of `<other-names>` elements, which are other names by which the ORCID Record holder goes by |

*EXAMPLE RCORD (XML) - ORCID Bio*

```xml
<orcid-bio>
	<personal-details>
	    <given-names>Laurel</given-names>
	    <family-name>Haak</family-name>
	    <credit-name>Laurel L Haak</credit-name>
	    <other-names>
	        <other-name> L. L. Haak</other-name>
	        <other-name> Laure Haak</other-name>
	        <other-name>L Haak</other-name>
	    </other-names>
	</personal-details>
    <contact-details>
        <address>
            <country>US</country>
        </address>
    </contact-details>
    <keywords>
        <keyword>science policy, science workforce, program evaluation, neuroscience, calcium imaging, oligodendrocytes, circadian rhythms</keyword>
    </keywords>
    <external-identifiers>
		<external-identifier>
		    <orcid>0000-0001-5109-3700</orcid>
		    <external-id-orcid>0000-0002-5982-8983</external-id-orcid>
		    <external-id-common-name>Scopus Author ID</external-id-common-name>
		    <external-id-reference>6602258586</external-id-reference>
		    <external-id-url>http://www.scopus.com/inward/authorDetails.url?authorID=6602258586&amp;partnerID=MN8TOARS</external-id-url>
		</external-identifier>
    </external-identifiers>
    <affiliations/>
</orcid-bio>
```

---
 <a id="external_id"></a>
## External Identifier

*Attributes - External Identifiers*

| Element Name | Description |
|--------------|-------------|
| orcid : **to be deprecated** | ignore this field. It will be deprecated at some point. Note that this is the iD of the ORCID Record holder. This field is redundant and will eventually be removed. Please do not use. |
| external-id-orcid : **ORCID iD** | The client iD of the organization providing the external ID |
| external-id-common-name : **string** | The human-readable name of the organization or system providing the external identifier |
| external-id-reference : **string** | the number or other identifier that is used by the external system to identify the ORCID Record holder |
| external-id-url : **any URI** | the resolvable URI for the ORCID Record holder in the external system. Usually this URI will resolve to 

*EXAMPLE RESPONSE (XML) - External Identifier*

```xml
<external-identifier>
    <orcid>0000-0001-5109-3700</orcid>
    <external-id-orcid>0000-0002-5982-8983</external-id-orcid>
    <external-id-common-name>Scopus Author ID</external-id-common-name>
    <external-id-reference>6602258586</external-id-reference>
    <external-id-url>http://www.scopus.com/inward/authorDetails.url?authorID=6602258586&amp;partnerID=MN8TOARS</external-id-url>
</external-identifier>
```

---
 <a id="orcid_work"></a>
## ORCID Work

*Attributes - ORCID Work*

| Element Name | Description |
|--------------|-------------|
| work-title | the title and subtitle of the work. See [work title](#work_title) below. This field is required if an `<orcid-work>` is used |
| work-citation | a bibliographic citation for the work. BibTeX citations highly recommended. See [work citation](#work_citation) below |
| publication-date | While this element is optional, this date of is highly recommended, at least for a month and year of publication. See [publication date](#publication_date) below |
| work-external-identifiers : **array** | array of `<work-external-identifier>` for the work. While optional, we highly recommend that as many external identifiers as is known be included in a work when creating or updating the work. These external identifiers are essential in connecting related information. See [work external identifiers](#work_external_id) |
| url | an external URL for the work. Usually this URL will go to the actual work resource - for example, the abstract page for a work, or a download page for a data set. |
| work-source | the source of the work metadata. This value is defined by the ORCID system when new works are created based on the `<client-id>` used to create the work, and is expressed in a format similar to the numerical portion of an ORCID iD. If an individual created the work, the numerical value of his/her ORCID Record will be used. NOTE: This element is used only when reading ORCID Works. You should not include a value for this element when creating a work |

*Attributes - Work Title* <a id="work_title"></a>

| Element Name | Description |
|--------------|-------------|
| title : **string** | the title of the publication or work |
| subtitle : **string** | the subtitle of the work OR the name of the journal|

*Attributes - Work Citation <a id="work_citation"></a>

| Element Name | Description |
|--------------|-------------|
| work-citation-type : **string** | the format of the citation provided. This element is required if the `<work-citation>` is present. **The preferred value is `bibtex`. The other possible values include, `formatted-unspecified`,`formatted-apa`, `formatted-harvard`, `formatted-ieee`,`formatted-mla`, `formatted-vancouver`, and `formatted-chicago` |
| subtitle : **string** | the subtitle of the work OR the name of the journal|

*Attributes - Publication Date <a id="publication_date"></a>

| Element Name | Description |
|--------------|-------------|
| day | |
| month | |
| year | |

*Attributes - Work External Identifiers <a id="work_external_id"></a>

| Element Name | Description |
|--------------|-------------|
| work-external-identifier-type | the type of external identifier that is being referenced. We support many types of external identifiers. for the full list, please see the [related knowledge base article](http://support.orcid.org/knowledgebase/articles/118807) |
| work-external-identifier-id | the id that is referenced. Please only include the number; for items that resolve to a DOI|

*EXAMPLE RESPONSE (XML) - ORCID Work*

```xml
<orcid-work put-code="8289807">
    <work-title>
        <title>Mitochondria in myelinating cells: Calcium signaling in oligodendrocyte precursor cells</title>
        <subtitle>Cell Calcium</subtitle>
    </work-title>
    <work-citation>
        <work-citation-type>bibtex</work-citation-type>
        <citation>@article { haak2000,&#xD;
			title = {Mitochondria in myelinating cells: Calcium signaling in oligodendrocyte precursor cells},&#xD;
			journal = {Cell Calcium},&#xD;
			year = {2000},&#xD;
			volume = {28},&#xD;
			number = {5-6},&#xD;
			pages = {297-306},&#xD;
			author = {Haak, L.L. and Grimaldi, M. and Russell, J.T.}&#xD;
			}&#xD;
			&#xD;
		</citation>
    </work-citation>
    <publication-date>
        <year>2000</year>
    </publication-date>
    <work-external-identifiers>
        <work-external-identifier>
            <work-external-identifier-type>doi</work-external-identifier-type>
            <work-external-identifier-id>10.1054/ceca.2000.0176</work-external-identifier-id>
        </work-external-identifier>
    </work-external-identifiers>
    <url>http://www.scopus.com/inward/record.url?eid=2-s2.0-0034524014&amp;partnerID=MN8TOARS</url>
    <work-source>0000-0002-5982-8983</work-source>
</orcid-work>
```
