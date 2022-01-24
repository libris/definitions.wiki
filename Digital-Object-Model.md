## Data Model for Digital Object Specification


This is the description of the data model for digital objects chosen by [National Library of Sweden (KB)](http://www.kb.se/). Its purpose is preservation of and access to our digital objects, part of building a data platform encompassing multiple services and serving as a common ground for future development for projects like "Tidningar" and "Visa".

The model seeks to follow principles of linked data and [PREMIS Data Dictionary](https://www.loc.gov/standards/premis/v3/) for digital preservation and is using the [linked library data of the National Library of Sweden](https://id.kb.se/vocab/) where new terms have been introduced for that purpose.


The model hopes to provide a uniform ground for description and preservation of all kinds of material, from old manuscripts and musical records, to statistical data and tv-programs.

### PREMIS


In order to differentiate, group and structure all of the above mentioned different preservation formats and relations we are using PREMIS semantics. The subject of digital preservation, according to PREMIS, are objects representing units of information. Objects are divided into four subcategories: Intellectual Entity, Representation, File and Bitstream. These four objects stand, in turn, always in relation to one another, as pictured in Figure 1.

<img height="250" src="./images/PREMIS_conceptual_view.png" width="250"/>

Figure 1: Premis Data Dictionary, s 9. (https://www.loc.gov/standards/premis/v3/premis-3-0-final.pdf)


Short definitions of the these categories are as follows:
- Intellectual Entity - intellectual or artistic creation
- Representation - usable form of the Intellectual Entity
- File - a set of bytes known to an operating system
- BitStream - a set of bits within a file.


### Description of a digital object


In order to describe which files constitute a digital object and how they are connected to each other, we use FilePackage and Representation. FilePackage has the purpose of specifying all the files a digital object consists of and their metadata while the Representation aims to describe the structure and order of how the files should be consumed. Every FilePackage and Representation are connected to an Intellectual Entity.

The Intellectual Entity is equated to the digital entity in the Libris catalogue by National Library of Sweden (KB). Unlike the concrete manifestations of the creation presented by FilePackage and Representation, the Intellectual Entity is seen as independent from them. It is referred to from FilePackage with a `relatedTo` property and from Representation with a `representationOf` property and presents the main source of external descriptive information on the creation.

Digital objects' description in our data model **must** consist of a FilePackage, and **must** consist of **one** or more Representations.

If the digital object has more than one Representation, they will be listed under a Representation-type object.

#### FilePackage



We introduce FilePackage in order to fill a need for descriptive metadata about the information package as well as listing and describing the files that are part of the information package and its description.


Each File refers to the FilePackage it is included in with a `describedBy` property. 


FilePackage consist of Files and the metadata describing the file, e.g. encodingFormat, size etc.


Type of relationship that can be expressed on a FilePackage:

- `includes` - an unsorted list of one or more Files

#### Representation

A Representation describes the structural relationships between Representations, Files or Bitstreams necessary for using or consuming an Intellectual Entity.  A Representation is a single preserved instance of an Intellectual Entity.


An Intellectual Entity may consist of *more than one Representation*. 

 - For instance, if we have a digital object in both tiff and jp2 formats, we are dealing with two separate Representations of the same Intellectual Entity. This enables the user to consume the Intellectual Entity with preferred encodingFormat (mimetype). 

 - Another example is Newspapers which consists of both an image (jp2) and the content (alto-xml) for every page. To allow the user to only consume the images (jp2) or the actual content (alto-xml), we have separated them into two different Representations of the same Intellectual Entity. But to also preserve the inherent relationship between these two representations, we create a third representation which is the combination of the two mentioned representations.


When encountering Intellectual Entities with more than one Representation, we have included them in a Representation-type object that does not, in its turn, refer to an Intellectual Entity with a `representationOf` property, but merely groups them, serving as an umbrella term with a `hasPart` relation listing different representations of the creation.


Type of relationship that can be expressed on a Representation:

- `hasPart` - an unsorted list of two or more Representations of an Intellectual Entity, to avoid setting an order or hierarchy between different representations of a creation.


- `includesList` - a sorted list of one or more Files and / or Bitstreams that make out the Representation of an Intellectual Entity. The Files, if more than one, are of the same format and are needed in their entirety for a successful representation. BitStreams are parts of a File, and are pointing to the File they are a part of with an `includedIn` relationship. 


- `hasPartList` - a sorted list of Representations that make out the Representation of an Intellectual Entity.




### Examples


Examples are given below on how we incorporate the data model into our digital objects and serve to clarify the relationships between them.


The categories describing the objects that make out an information entity of our catalogues will be demonstrated using five examples, embodying different types of relationships necessary for understanding the data model.


FilePackage for the available examples can be retrieved by `curl -X 'GET' 'https://data.kb.se/{package id}' -H 'accept: application/json'`)


Represention for the available examples can be retrieved by `curl -X 'GET' 'https://data.kb.se/{package id}.representation' -H 'accept: application/json'`)


##### Lånestatistik från Kungliga biblioteket 1999

Statistic data on library loan data from National Library of Sweden in 1999, available at https://data.kb.se/dark-17709827. 
Package id: dark-17709827.


Digital object consisting of:
- csv-file
- files with descriptive and structural metadata (e.g. METS metadata)


Digital object description consisting of:
- FilePackage with an `includes` relationships consisting of a File in csv-format and the metadata Files
- Representation with a `includesList` relationship consisting of Files in csv-format

##### La donna e mobile

A digitalized phonograph record from 1800s, available at https://data.kb.se/smdb-001451702. 
Package id: smdb-001451702.


Digital object consisting of:
- audio file in mp3-format
- file with descriptive and structural metadata


Digital object description consisting of:
- FilePackage with an `includes` relationship consisting of a File in mp3-format and the metadata Files
- Representation of the record with an `includesList` relationship consisting of a File in mp3-format


##### Aftonbladet 1873-07-11

A digital newspaper edition, available at https://data.kb.se/dark-100474.
Package id: dark-100474.


Digital object consisting of:
- image files in JP2-format
- OCR files in alto-xml format
- files with descriptive and structural metadata


Digital object description consisting of:
- FilePackage with an `includes` relationship consisting of Files in JP2-format, Files in xml-form and the metadata Files
- Representation with a `hasPart` relationship consisting of:
  - Representation of the newspaper edition with an `includesList` relationship consisting of Files in JP2-format
  - Representation of the newspaper edition with an `includesList` relationship consisting of Files in xml-format
  - Representation of the newspaper edition with a `hasPart` relationship consisting of the above two Representations


##### Codex Aureus


A digital edition of a manuscript, available at https://data.kb.se/dark-17756808.
Package id: dark-17756808.


Digital object  consisting of:
- image files in TIFF-format
- image files in JP2-format
- files with descriptive and structural metadata


Digital object description consisting of:
- FilePackage with an `includes` relationship consisting of Files in JP2-format, Files in TIFF-format and the metadata Files
- Representation with a `hasPart` relationship consisting of:
  - Representation of the manuscript with an `includesList` relationship consisting of Files in JP2-format
  - Representation of the manuscript with an `includesList` relationship consisting of Files in TIFF-format


##### TV-schedule for SVT1, 1/1/2001


A digital edition of the tv-schedule broadcast from 00:00 to 23:59.
This is part of a planned web service and therefore not currently available as either data or an existing information package model. However, since our information package model needs to be generic and useful for different types of digital object formats, we have begun preparations for this model.


Digital object consisting of:
- twenty-four video Files in mp4-format, each one hour in duration
- file with descriptive and structural metadata


Digital object description consisting of:
- FilePackage with an `includes` relationship consisting of Files in mp4-format, metadata-files
- Representation of the schedule broadcast with a `hasPartList` relationship consisting of:
- Representations of a tv-program, part of the broadcast, with an `includesList` relationship consisting of one or more BitStreams or Files
... followed by Representations of rest of the tv-programs, part of the broadcast.


An example of a Representation limited to two broadcasted programs of a TV schedule can be seen below with "Nyheter" and "Jurassic Park" as part of the program.


```
{
    "@context": "https://id.kb.se/context.jsonld",
    "@id": "http://data.kb.se/{package id}.representation",
    "@type": "Representation",
    "meta": {"derivedFrom": {"@id": "https://data.kb.se/{package id}"}},
    "representationOf": {"@id": "http://libris.kb.se/{intellectual entity}"},
    "hasPartList": [
        {
            "@id": "{id}",
            "@type": "Representation",
            "representationOf": {"title": "Nyheter"},
      "startDate": "2001-01-01T00:00:00Z",
            "endDate": "2001-01-01T00:15:00Z",
            "includesList": [
                {
                    "@id": {id},
                    "@type": "Bitstream",
                    "startTime": "00:00:00",
                    "endTime": "00:15:00",
                    "includedIn": {
                        "@id": "{File id}"                    },
                }
            ],
        },
        {
            "@id": "{URI}",
            "@type": "Representation",
            "representationOf": {"title": "Jurassic Park"},
            "startDate": "2001-01-01T00:15:00Z",
            "endDate": "2001-01-01T02:05:00Z",
            "includesList": [
                {
                    "@id": {URI}",
                    "@type": "Bitstream",
                    "startTime": "00:15:00",
                    "endTime": "00:59:59",
                    "includedIn": {
                        "@id": "{File id}"
                    },
                },
                {
                    "@id": "{File id}"
                },
                {
                    "@id": "URI",
                    "@type": "Bitstream",
                    "startTime": "00:00:00",
                    "endTime": "00:05:00",
                    "includedIn": {
                        "@id": "{File id}"
                    },
                },
            ],
        },
    ],
}
```


### Further Development


As our data model for information packages and digital objects is part of an ongoing work, it will necessarily undergo tweaking and updating processes in relation to it being used on a broader set of data. The aim is to achieve a model so general that no changes are necessary, but it is early to claim that the goal is reached.


In accordance with PREMIS, we aim in time to be able to describe and trace occurences when the material gets updated with a supplement or a previously unavailable segment, while preserving all of its versions.

**Disclaimer**:

  The newspaper example given above is in process of being remodelled. The `curl`- commands will therefore not return the expected results just yet.