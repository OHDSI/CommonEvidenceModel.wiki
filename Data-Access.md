### WebAPI

To learn more about the WebAPI associated with the CommonEvidenceModel please refer to the OHDSI WebAPI documentation:

[OHDSI WebAPI](http://webapidoc.ohdsi.org/job/broadsea-webtools/ws/target/miredot/index.html)

Additional documentation can be found at [FAIRsharing.org](https://fairsharing.org/biodbcore-001093/). 

#### WebAPI call examples

== Information on all Laertes evidence services [GET]==

```
http://YOUR SERVER/WebAPI/evidence/<source>/info
```

Example: http://api.ohdsi.org/WebAPI/evidence/CS1/info

 
== Evidence  by drug concept id (any level in the drug hierarcchy) [GET]==

```
http://YOUR SERVER/WebAPI/evidence/<source>/drug/{CONCEPT ID}
```

Example: http://api.ohdsi.org/WebAPI/evidence/CS1/drug/752061


== Evidence by HOI concept id [GET]==

```
http://YOUR SERVER/WebAPI/evidence/<source>/hoi/{CONCEPT ID}
```

Example: http://api.ohdsi.org/WebAPI/evidence/CS1/hoi/320073


== Evidence by concatenated drug and HOI concept id [GET]==

```
http://YOUR SERVER/WebAPI/evidence/<source>/hoi/{DRUG CONCEPT ID}-{HOI CONCEPT ID}
```

Example: http://api.ohdsi.org/WebAPI/evidence/CS1/drughoi/19059744-381591


== Evidence with any OHDSI concept id representing an RxNorm or SNOMED concept==

```
http://api.ohdsi.org/WebAPI/evidence/<source>/{DRUG or HOI CONCEPT ID}
```

Example: http://api.ohdsi.org/WebAPI/evidence/CS1/752061

### Request a Data Cut

Extracts of processed CommonEvidenceModel data can be requested from Erica A. Voss (EVoss3@its.jnj.com) or Lee Evans (levans@ltscomputingllc.com).

### Access to Database

At this time we do not provide access to the production database unless directly part of the [Pharmacovigilance Evidence Investigation Workgroup](http://www.ohdsi.org/web/wiki/doku.php?id=projects:workgroups:kb-wg) or there is an active research need.