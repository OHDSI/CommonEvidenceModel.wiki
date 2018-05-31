To learn more about the WebAPI associated with the CommonEvidenceModel please refer to the OHDSI WebAPI documentation:

[OHDSI WebAPI](http://webapidoc.ohdsi.org/job/broadsea-webtools/ws/target/miredot/index.html)

# WebAPI call examples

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