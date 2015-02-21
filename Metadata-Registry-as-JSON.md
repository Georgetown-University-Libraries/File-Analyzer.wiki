    [  
    {  
      "prefix":"dc",
      "namespace":"http:\/\/dublincore.org\/documents\/dcmi-terms\/",
      "fields":[  
         {  
            "name":"dc.contributor.advisor",
            "element":"contributor",
            "description":"Use primarily for thesis advisor.",
            "qualifier":"advisor"
         },
         {  
            "name":"dc.contributor.author",
            "element":"contributor",
            "qualifier":"author"
         },
         {  
            "name":"dc.contributor.editor",
            "element":"contributor",
            "qualifier":"editor"
         },
         {  
            "name":"dc.contributor.illustrator",
            "element":"contributor",
            "qualifier":"illustrator"
         },
         {  
            "name":"dc.contributor.other",
            "element":"contributor",
            "qualifier":"other"
         },
         {  
            "name":"dc.contributor",
            "element":"contributor",
            "description":"A person, organization, or service responsible for the content of the resource.  Catch-all for unspecified contributors."
         },
         {  
            "name":"dc.coverage.spatial",
            "element":"coverage",
            "description":"Spatial characteristics of content.",
            "qualifier":"spatial"
         },
         {  
            "name":"dc.coverage.temporal",
            "element":"coverage",
            "description":"Temporal characteristics of content.",
            "qualifier":"temporal"
         },
         {  
            "name":"dc.coverage",
            "element":"coverage"
         },
         {  
            "name":"dc.creator",
            "element":"creator",
            "description":"Do not use; only for harvested metadata."
         },
         {  
            "name":"dc.date.accessioned",
            "element":"date",
            "description":"Date DSpace takes possession of item.",
            "qualifier":"accessioned"
         },
         {  
            "name":"dc.date.available",
            "element":"date",
            "description":"Date or date range item became available to the public.",
            "qualifier":"available"
         },
         {  
            "name":"dc.date.copyright",
            "element":"date",
            "description":"Date of copyright.",
            "qualifier":"copyright"
         },
         {  
            "name":"dc.date.created",
            "element":"date",
            "description":"Date of creation or manufacture of intellectual content if different from date.issued.",
            "qualifier":"created"
         },
         {  
            "name":"dc.date.issued",
            "element":"date",
            "description":"Date of publication or distribution.",
            "qualifier":"issued"
         },
         {  
            "name":"dc.date.submitted",
            "element":"date",
            "description":"Recommend for theses\/dissertations.",
            "qualifier":"submitted"
         },
         {  
            "name":"dc.date.updated",
            "element":"date",
            "description":"The last time the item was updated via the SWORD interface",
            "qualifier":"updated"
         },
         {  
            "name":"dc.date",
            "element":"date",
            "description":"Use qualified form if possible."
         },
         {  
            "name":"dc.description.abstract",
            "element":"description",
            "description":"Abstract or summary.",
            "qualifier":"abstract"
         },
         {  
            "name":"dc.description.provenance",
            "element":"description",
            "description":"The history of custody of the item since its creation, including any changes successive custodians made to it.",
            "qualifier":"provenance"
         },
         {  
            "name":"dc.description.sponsorship",
            "element":"description",
            "description":"Information about sponsoring agencies, individuals, or\n    contractual arrangements for the item.",
            "qualifier":"sponsorship"
         },
         {  
            "name":"dc.description.statementofresponsibility",
            "element":"description",
            "description":"To preserve statement of responsibility from MARC records.",
            "qualifier":"statementofresponsibility"
         },
         {  
            "name":"dc.description.tableOfContents",
            "element":"description",
            "description":"A table of contents for a given item.",
            "qualifier":"tableOfContents"
         },
         {  
            "name":"dc.description.uri",
            "element":"description",
            "description":"Uniform Resource Identifier pointing to description of\n    this item.",
            "qualifier":"uri"
         },
         {  
            "name":"dc.description.version",
            "element":"description",
            "description":"The Peer Reviewed status of an item",
            "qualifier":"version"
         },
         {  
            "name":"dc.description",
            "element":"description",
            "description":"Catch-all for any description not defined by qualifiers."
         },
         {  
            "name":"dc.format.extent",
            "element":"format",
            "description":"Size or duration.",
            "qualifier":"extent"
         },
         {  
            "name":"dc.format.medium",
            "element":"format",
            "description":"Physical medium.",
            "qualifier":"medium"
         },
         {  
            "name":"dc.format.mimetype",
            "element":"format",
            "description":"Registered MIME type identifiers.",
            "qualifier":"mimetype"
         },
         {  
            "name":"dc.format",
            "element":"format",
            "description":"Catch-all for any format information not defined by qualifiers."
         },
         {  
            "name":"dc.identifier.bibliographicCitation",
            "element":"identifier",
            "description":"Human-readable, standard bibliographic citation \r\n    of non-DSpace format of this item",
            "qualifier":"bibliographicCitation"
         },
         {  
            "name":"dc.identifier.govdoc",
            "element":"identifier",
            "description":"A government document number",
            "qualifier":"govdoc"
         },
         {  
            "name":"dc.identifier.isbn",
            "element":"identifier",
            "description":"International Standard Book Number",
            "qualifier":"isbn"
         },
         {  
            "name":"dc.identifier.ismn",
            "element":"identifier",
            "description":"International Standard Music Number",
            "qualifier":"ismn"
         },
         {  
            "name":"dc.identifier.issn",
            "element":"identifier",
            "description":"International Standard Serial Number",
            "qualifier":"issn"
         },
         {  
            "name":"dc.identifier.other",
            "element":"identifier",
            "description":"A known identifier type common to a local collection.",
            "qualifier":"other"
         },
         {  
            "name":"dc.identifier.sici",
            "element":"identifier",
            "description":"Serial Item and Contribution Identifier",
            "qualifier":"sici"
         },
         {  
            "name":"dc.identifier.slug",
            "element":"identifier",
            "description":"a uri supplied via the sword slug header, as a suggested uri for the item",
            "qualifier":"slug"
         },
         {  
            "name":"dc.identifier.uri",
            "element":"identifier",
            "description":"Uniform Resource Identifier",
            "qualifier":"uri"
         },
         {  
            "name":"dc.identifier",
            "element":"identifier",
            "description":"Catch-all for unambiguous identifiers not defined by\n    qualified form; use identifier.other for a known identifier common\n    to a local collection instead of unqualified form."
         },
         {  
            "name":"dc.language.iso",
            "element":"language",
            "description":"Current ISO standard for language of intellectual content, including country codes (e.g. \"en_US\").",
            "qualifier":"iso"
         },
         {  
            "name":"dc.language.rfc3066",
            "element":"language",
            "description":"the rfc3066 form of the language for the item",
            "qualifier":"rfc3066"
         },
         {  
            "name":"dc.language",
            "element":"language",
            "description":"Catch-all for non-ISO forms of the language of the\n    item, accommodating harvested values."
         },
         {  
            "name":"dc.provenance",
            "element":"provenance"
         },
         {  
            "name":"dc.publisher",
            "element":"publisher",
            "description":"Entity responsible for publication, distribution, or imprint."
         },
         {  
            "name":"dc.relation.haspart",
            "element":"relation",
            "description":"References physically or logically contained item.",
            "qualifier":"haspart"
         },
         {  
            "name":"dc.relation.hasversion",
            "element":"relation",
            "description":"References later version.",
            "qualifier":"hasversion"
         },
         {  
            "name":"dc.relation.isbasedon",
            "element":"relation",
            "description":"References source.",
            "qualifier":"isbasedon"
         },
         {  
            "name":"dc.relation.isFormatOf",
            "element":"relation",
            "description":"References additional physical form.",
            "qualifier":"isFormatOf"
         },
         {  
            "name":"dc.relation.isPartOf",
            "element":"relation",
            "description":"References physically or logically containing item.",
            "qualifier":"isPartOf"
         },
         {  
            "name":"dc.relation.ispartofseries",
            "element":"relation",
            "description":"Series name and number within that series, if available.",
            "qualifier":"ispartofseries"
         },
         {  
            "name":"dc.relation.isreferencedby",
            "element":"relation",
            "description":"Pointed to by referenced resource.",
            "qualifier":"isreferencedby"
         },
         {  
            "name":"dc.relation.isreplacedby",
            "element":"relation",
            "description":"References succeeding item.",
            "qualifier":"isreplacedby"
         },
         {  
            "name":"dc.relation.isversionof",
            "element":"relation",
            "description":"References earlier version.",
            "qualifier":"isversionof"
         },
         {  
            "name":"dc.relation.replaces",
            "element":"relation",
            "description":"References preceeding item.",
            "qualifier":"replaces"
         },
         {  
            "name":"dc.relation.requires",
            "element":"relation",
            "description":"Referenced resource is required to support function,\n    delivery, or coherence of item.",
            "qualifier":"requires"
         },
         {  
            "name":"dc.relation.uri",
            "element":"relation",
            "description":"References Uniform Resource Identifier for related item.",
            "qualifier":"uri"
         },
         {  
            "name":"dc.relation",
            "element":"relation",
            "description":"Catch-all for references to other related items."
         },
         {  
            "name":"dc.rights.holder",
            "element":"rights",
            "description":"The owner of the copyright",
            "qualifier":"holder"
         },
         {  
            "name":"dc.rights.uri",
            "element":"rights",
            "description":"References terms governing use and reproduction.",
            "qualifier":"uri"
         },
         {  
            "name":"dc.rights",
            "element":"rights",
            "description":"Terms governing use and reproduction."
         },
         {  
            "name":"dc.source.uri",
            "element":"source",
            "description":"Do not use; only for harvested metadata.",
            "qualifier":"uri"
         },
         {  
            "name":"dc.source",
            "element":"source",
            "description":"Do not use; only for harvested metadata."
         },
         {  
            "name":"dc.subject.classification",
            "element":"subject",
            "description":"Catch-all for value from local classification system;\n    global classification systems will receive specific qualifier",
            "qualifier":"classification"
         },
         {  
            "name":"dc.subject.ddc",
            "element":"subject",
            "description":"Dewey Decimal Classification Number",
            "qualifier":"ddc"
         },
         {  
            "name":"dc.subject.lcc",
            "element":"subject",
            "description":"Library of Congress Classification Number",
            "qualifier":"lcc"
         },
         {  
            "name":"dc.subject.lcsh",
            "element":"subject",
            "description":"Library of Congress Subject Headings",
            "qualifier":"lcsh"
         },
         {  
            "name":"dc.subject.mesh",
            "element":"subject",
            "description":"MEdical Subject Headings",
            "qualifier":"mesh"
         },
         {  
            "name":"dc.subject.other",
            "element":"subject",
            "description":"Local controlled vocabulary; global vocabularies will receive specific qualifier.",
            "qualifier":"other"
         },
         {  
            "name":"dc.subject",
            "element":"subject",
            "description":"Uncontrolled index term."
         },
         {  
            "name":"dc.title.alternative",
            "element":"title",
            "description":"Varying (or substitute) form of title proper appearing in item,\n    e.g. abbreviation or translation",
            "qualifier":"alternative"
         },
         {  
            "name":"dc.title",
            "element":"title",
            "description":"Title statement\/title proper."
         },
         {  
            "name":"dc.type",
            "element":"type",
            "description":"Nature or genre of content."
         }
      ]
    },
    {  
      "prefix":"gu",
      "namespace":"http:\/\/library.georgetown.edu\/digital-georgetown\/terms",
      "fields":[  
         {  
            "name":"gu.angelica.artist-comment",
            "element":"angelica",
            "qualifier":"artist-comment"
         },
         {  
            "name":"gu.angelica.folder-set",
            "element":"angelica",
            "description":"folder and set info",
            "qualifier":"folder-set"
         },
         {  
            "name":"gu.angelica.id",
            "element":"angelica",
            "description":"database id from SQL Server",
            "qualifier":"id"
         },
         {  
            "name":"gu.angelica.sitter-comment",
            "element":"angelica",
            "qualifier":"sitter-comment"
         },
         {  
            "name":"gu.angelica.worknum",
            "element":"angelica",
            "description":"The non-unique Angelica field referred to as Record ID in the UI",
            "qualifier":"worknum"
         },
         {  
            "name":"gu.embargo.custom-date",
            "element":"embargo",
            "description":"Custom date in YYYY-MM-DD format. This field is applicable only if dc.embargo.terms is set to \"custom\".",
            "qualifier":"custom-date"
         },
         {  
            "name":"gu.embargo.lift-date",
            "element":"embargo",
            "description":"Date an embargo will be lifted. This value is set by the system and should not be modified manually",
            "qualifier":"lift-date"
         },
         {  
            "name":"gu.embargo.terms",
            "element":"embargo",
            "description":"Terms for embargo. \r\n \r\n Allowable Values: \r\n 6-months|1-year|2-years|custom|forever",
            "qualifier":"terms"
         }
      ]
    }
    ]