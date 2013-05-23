[ORCID-Source Wiki Home](https://github.com/ORCID/ORCID-Source/wiki) > Full API reference

# Full API Reference

## Libraries

## API Endpoints

**Summary of Resource URL Patterns**

[ORCID RECORD](#orcid_record)

* /{ORCID iD}/
* /orcid-profile
* /{ORCID iD}/orcid-profile

[BIOGRAPHICAL INFO](#orcid_bio)

* /{ORCID iD}/orcid-bio
* /{ORCID iD}/orcid-bio/external-identifiers

[WORKS / PUBLICATION INFO](#orcid_work)

* /{ORCID iD}/orcid-works


## Authentication

## Errors

## Versioning

---

ORCID Records

ORCID records are generally contain all of the information stored within the ORCID registry for the individuals. ORCID Records are identified by an ORCID iD which is expressed as a URI. (See the [Knowledge Base Article](http://support.orcid.org/knowledgebase/articles/116780-structure-of-the-orcid-identifier) for more information about ORCID iDs)

**The ORCID Record Object**

*Attributes - ORCID Record* <a id="orcid_record"></a>

| Element Name | Description |
|--------------|-------------|
| orcid | [being deprecated - do not use] |
| orcid-id | ORCID iD in URI format |
| orcid-history | See the [orcid history element](#orcid_history) below |
| orcid-bio | See the [orcid bio SECTION](#orcid_bio) below |
| orcid-activities | See the [orcid activities element](#orcid_activities) below |

EXAMPLE RESPONSE (XML)

```xml
<orcid-profile type="user">
    <orcid>0000-0001-5109-3700</orcid>
    <orcid-id>http://orcid.org/0000-0001-5109-3700</orcid-id>
    <orcid-history>
        ... [orcid history element](#orcid_history) below ...
    </orcid-history>
    <orcid-bio>
        ... [orcid bio SECTION](#orcid_bio) below ...
    </orcid-bio>
    <orcid-activities>
    	... [orcid activities element](#orcid_activities) below ...
    </orcid-activities>
</orcid-profile>
```

*Attributes - ORCID History* <a id="orcid_history"></a>

| Element Name | Description |
|--------------|-------------|
| creation-method | TBE |
| completion-date | TBE |
| submission-date | TBE |
| last-modified-date | TBE |
| claimed | TBE |

EXAMPLE RESPONSE (XML)

```xml
<orcid-history>
    <creation-method>website</creation-method>
    <completion-date>2012-09-28T18:19:16.615Z</completion-date>
    <submission-date>2012-09-28T17:19:08.336Z</submission-date>
    <last-modified-date>2013-04-10T14:43:50.672Z</last-modified-date>
    <claimed>true</claimed>
</orcid-history>
```

*Attributes - ORCID Activities* <a id="orcid_activities"></a>

| Element Name | Description |
|--------------|-------------|
|| orcid-works | a list of `<orcid-work>` elements. See [orcid work SECTION](#orcid_work) below |


---

ORCID Bio <a id="orcid_bio"></a>

*Attributes = ORCID Bio*

| Element Name | Description |
|--------------|-------------|
|| personal-details : **hash** | name information about the person. See [personal details element](#personal_details) below |
| contact-details : **hash** | contains one element, the `<address>` field, which contains one element, the `<country>` field. The value of the `<country>` field must be present in the list of two-letter country codes present in the [ISO 3166 standard](http://www.iso.org/iso/country_codes) |
| keywords : **list** | a list of `<keyword>` elements (text elements describing the ORCID Record holder's work). NOTE: in the user interface, these keywords are separated by a semicolon |
| external-identifiers | **hash** | names, numbers and links to other systems that contain related infromation about the ORCID Record holder. See [external identifiers](#external_id) below |

EXAMPLE RESPONSE (XML)

```xml
<orcid-bio>
    <personal-details>
    	... see [personal details element](#personal_details) below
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

*Attributes - Personal Details* <a id="personal_details"></a>

| Element Name | Description |
|--------------|-------------|
|| given-names | The first or given name for the ORCID Record holder |
| family-name | The last or family name for the ORCID Record holder |
| cretid-name | The name under which the ORCID Record holder normally publishes |
| other-names | a list of `<other-names>` elements, which are other names by which the ORCID Record holder goes by |

EXAMPLE RESPONSE (XML)

```xml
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
```

---

External Identifier <a id="external_id"></a>

*Attributes = ORCID Bio*

| Element Name | Description |
|--------------|-------------|
| orcid : **to be deprecated** | ignore this field. It will be deprecated at some point. Note that this is the iD of the ORCID Record holder. This field is redundant and will eventually be removed. Please do not use. |
| external-id-orcid : **ORCID iD** | The client iD of the organization providing the external ID |
| external-id-common-name : **text** | The human-readable name of the organization or system providing the external identifier |
| external-id-reference : **text** | the number or other identifier that is used by the external system to indentify the ORCID Record holder |
| external-id-url : **any URI** | the resolvable URI for the ORCID Record holder in the external system. Usually this URI will resolve to 

EXAMPLE RESPONSE (XML)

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

ORCID Work <a id="orcid_work"></a>