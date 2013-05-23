# ORCID iDs in the Cadmus Input Metadata DTD

## Introduction

ORCID iDs have been integrated into the Cadmus DTD.

## JATS Version 1.0 DTD

SOURCE: [http://jats.nlm.nih.gov/publishing/tag-library/1.0/index.html?elem=contrib-id](http://jats.nlm.nih.gov/publishing/tag-library/1.0/index.html?elem=contrib-id)

*Sample XML:*

	<contrib>
		<contrib-id contrib-id-type="orcid">http://orcid.org/1792-3336-9172-961X</contrib-id>
	</contrib>


## NLM 2.3 and NLM 3.0

	<contrib>
		<contrib-id contrib-id-type="orcid">http://orcid.org/1792-3336-9172-961X</contrib-id>
	</contrib>

## PubMed E-Utility 2013 DTD

SOURCE: [http://orcid.org/content/orcid-ids-and-nlm-dtd-how-does-it-work](http://orcid.org/content/orcid-ids-and-nlm-dtd-how-does-it-work)

*Sample XML:*

	<Author ValidYN="Y">
		<LastName>Smith</LastName>
		<ForeName>John</ForeName>
		<Initials>A</Initials>
		<Identifier Source=”ORCID”>55555555555555</Identifier>
	</Author>

