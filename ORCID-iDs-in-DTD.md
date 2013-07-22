[ORCID-Source Wiki Home](https://github.com/ORCID/ORCID-Source/wiki) > ORCID iDs in the DTD

# ORCID iDs in the Cadmus Input Metadata DTD

ORCID iDs have been integrated into the Cadmus DTD.

*Sample XML:*

```xml
  <corrinfo>
    <corresponding-author-salutation>Dr.</corresponding-author-salutation>
    <corresponding-author-firstname>John</corresponding-author-firstname>
    <corresponding-author-middlename>Doe</corresponding-author-middlename>
...
    <person-id type="orcid">http://orcid.org/0000-0001-8025-6379</person-id>
  </corrinfo>
```

The new  person-id element &lt;person-id type="orcid"&gt;0000-0001-8025-6379&lt;/person-id&gt;  can appear &lt;corrinfo&gt;, &lt;first-author&gt; or &lt;other-author&gt; groups.

## JATS Version 1.0 DTD

SOURCE: [http://jats.nlm.nih.gov/publishing/tag-library/1.0/index.html?elem=contrib-id](http://jats.nlm.nih.gov/publishing/tag-library/1.0/index.html?elem=contrib-id)

*Sample XML:*

```xml
<contrib>
	<contrib-id contrib-id-type="orcid">http://orcid.org/1792-3336-9172-961X</contrib-id>
</contrib>
```

## NLM 2.3 and NLM 3.0

*Sample XML:*

```xml
<contrib>
	<contrib-id contrib-id-type="orcid">http://orcid.org/1792-3336-9172-961X</contrib-id>
</contrib>
```

## PubMed E-Utility 2013 DTD

SOURCE: [http://orcid.org/content/orcid-ids-and-nlm-dtd-how-does-it-work](http://orcid.org/content/orcid-ids-and-nlm-dtd-how-does-it-work)

*Sample XML:*

```xml
<author ValidYN="Y">
	<lastName>Smith</lastName>
	<foreName>John</foreName>
	<initials>A</initials>
	<identifier Source=”ORCID”>55555555555555</identifier>
</author>
```