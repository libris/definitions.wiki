# Works, Instances versus Content, Media, Carrier

Dear all,

At the National Library of Sweden (KB), we are currently adapting our nascent cataloguing system to BibFrame 2 (BF). In general, we are quite happy with the changes done since BibFrame 1. We do have some assumptions, questions and a few worries, which we'd like to address.

## Our Context

We have the sometimes dubious task of mapping (most of) the data we have in MARC21 into RDF descriptions. While this is only the beginning of a more efficient form for bibliographic descriptions, we believe in a combination of iconoclastic and diligent steps forward. We want to avoid inventing more vocabulary, and ensure our mappings works both ways (we have a fairly isomorphic two-way MARC/BF2 conversion in place). For this, BF2 is the best fit so far. That is to say, best from a conversion perspective, and *probably* for supporting the mindset set by cataloguing rules (not the least of which is RDA). From a usability perspective and a theoretical modeling perspective, we cannot say the resulting forms are optimal. But we do believe that there is possibility of consolidation if we do this, and that the worst shackles of MARC21 can be broken.

From this we can start to fill in blanks (bnode pun intended) and improve descriptions of new forms of material. Thus we have a practical path forward with BF right now. This is in part due to the closeness to some prevalent MARC21 idioms. No matter how convoluted they might be (title entities, provision entities and such), at least getting rid of string codes in favour of links to defined terms, and enabling the linking of entities over shuffling intricate bundles of strings around is a major improvement for systems design, discovery and comprehensibility.

## Our Issues

- Basic issue: how to describe stuff not covered by the W/I sublasses
- Extended issue: how to coordinate the subclasses with RDA, and how we can complete the picture (normalize/extend BF to make sense for us).

In exploring the state of BF, we find that certain needs seem only partially covered, unnecessarily separated, or arbitrarily restricted. We see clear signs of correlation to fixed fields in MARC, and implicit delegation to the RDA lists of terms (http://www.rdaregistry.info/termList/) where BF falls short (e.g. "completing" bib 007/01 with rdamedia).

We would find it very useful to spell these out explicitly, and to outline eventual compromises in design. To clarify this, intended usage patterns need to be established (simple examples would do well here).

We can appreciate not deviating from notions and categorizations for which there is no viable conceptual alternative (and that have been carried forth from MARC21 into RDA). But the combination of existing bf:Work and bf:Instance subclasses with the closed lists in RDA for e.g. content and carrier forms (which appear at arbitrary levels of abstraction for many experts), does not sit quite right with us.

(As far as we have seen, the RDA term lists are more like adjustments and cleanup of the outdated MARC21 lists than a structured and extensible forage into the richness that controlled terms in RDF enables (either using the SKOS pattern or the richly typed enum pattern of e.g. schema.org (http://schema.org/Enumeration)). We have obvious needs to align with these for the sake of interoperability, but we do think that BF has the opportunity to overcome the obvious limitations that they represent.)

## Instance vs Carrier

In BF 2.0 there are five subclasses to Instance:

* bf:Print (Resource that is printed)
* bf:Manuscript (Resource that is written in handwriting or typescript. These are generally unique resources.)
* bf:Archival (Resources organically created, accumulated, and/or used by a person, family, or organization in the course of conduct of affairs and preserved because of their continuing value.)
* Bf:Tactile (Resource that is intended to be perceived by touch.)
* Bf:Electronic (Resource that is intended for manipulation by a computer, accessed either directly or remotely.)

We find these somewhat lacking in coverage. We see a correlation to the enumerated list of Bib Leader/06 in MARC21, but wonder if that is it?

Are the (growing) set of specific carrier formats (eg. video cassette, vinyl record, magnetic audio tape and optic film) supposed to be further expressed using bf:content, bf:media and bf:carrier? If so, is the sole reason for subclassing bf:Instance to be able to fit MARC21 into the "core" set of types?

It makes for some discrepancies in uniformity when data described using BF fails to fit into the existing five sublclasses, and you're left with another relation (bf:carrier) to fill in the gap.

This leads us to wonder how the subclasses of bf:Instance relate to the expected values of bf:media and bf:carrier? We see it as sound and beneficial to allow for specific subclasses of bf:Instance to provide the information currently given with a bf:carrier link to (presumably) an RDA carrier term (from http://www.rdaregistry.info/termList/RDACarrierType/). (And similarly to "fold" bf:content into bf:Work.) When a cataloguer or user is confronted with an instance, its primary substance should be captured as a type, and not immediately be subjected to a fine-grained analysis of various type aspects. Unless there is some logically sound and intuitively explainable reason to do so. Is there?

(Note that the same questioning applies to the correlation of bf:Work and bf:Content...)

## Correlation of Media And Carrier

It seems to us that when given a value for bf:carrier, the value for bf:media can be inferred. Of course, that hinges on the notion of media being a less specific superset of the notion of carrier. As this is the domain of RDA, we can understand that BF is agnostic about such coordination. Still, given the questions about the possible correlation between bf:Instance and bf:Carrier, this seems to be an area where BF can eliminate a bit of redundancy.

## Case: Pressed or Printed?

There seem to be no appropriate subclass of bf:Instance for LP and CD albums. Unless bf:Print is applicable for more than stuff printed on paper?

## Electronic as The Carried or The Carrier?

We find the description of Electronic difficult to interpret.  Should it only apply to files, on-line or written on disc? Would files on a CD-R or a DVD-RW then be described as bf:Instance without subclassing?

## Case: Instances of a drawing

Another problem is how to describe drawings done by hand in comparison to drawings made in a computer program.

    <picture> a bf:StillImage .
    <hand-drawing> a bf:Instance; bf:instanceOf <picture> .
    <computer-image> a bf:Electronic; bf:instanceOf <picture> .

## Case: Issuance, Serials

In BF1, bf1:Serial and bf1:Collection were both defined as subclasses of bf1:Instance. In BF2, bf:Collection is not subclassed to anything, and there is no Serial class defined. It seems that a description of a serial resource should use bf:issuance instead, presumably with one of values of RDA mode of issuance (http://www.rdaregistry.info/termList/ModeIssue/)). Like:

```turtle
</some/magazine> a bf:Text;
    bf:issuance rdami:1003; # "serial"
    bf:frequency [ a bf:Frequency; rdfs:label "2 times per year"@en ] .
```

## Multiple Types 

Also, we presume that Bibframe won't generally recommended to use more than one primary type in describing an item? Would we then have to use bf:Instance for a tactile book with printed text instead of using two subclasses – bf:Tactile and bf:Print?

## Class-subclasses and Type-subproperties

Are the instances of Content, Media and Carrier supposed to be the specific aspects, or classifications? This makes the types Content, Media and Carrier into a enumerations of a kind (c.f. http://schema.org/BookFormatType).

We see the same kind of pattern applied for bf:Issuance... (Search for "Categorization reflecting" in the BF vocabulary...)

- How many "subproperties of type" are there? What's the rule of thumb here?
    - bf:content, bf:media and bf:carrier
    - bf:issuance?
    - bf:bookFormat, bf:musicFormat
    - bf:genreForm / bf:classification?

There seems to be a division here of the "type" of a thing (usually a rather wide definition) into specific subclasses of owl:Class, linked to with specific subproperties of rdf:type. When the abstraction breaks down further, a new distinct entity is conceived, with a unique identity. Whether this is a detailed description local to the resource, or a distinct aspect for which we can use predefined (enumerated) resources in many or all cases need to be explored and a practise established (based on existing ones where possible).

```turtle
prefix : <http://id.loc.gov/ontologies/bibframe/>
prefix ext: <http://id.example.org/terms/>
base <http://library.example.org/>

</product/tfotr> a ext:Paperback; # :Print
    #(:carrier|:bookFormat) ext:Paperback;
    :provisionActivity [ a :Publication; :date "1956" ];
    :instanceOf </novel/tfotr> .

</novel/tfotr> a ext:Novel; # :Text
    :name "Fellowship of the Ring"@en;
    :content ext:Fiction, ext:Fantasy;
    :author <http://dbpedia.org/resource/J._R._R._Tolkien> .

<http://dbpedia.org/resource/J._R._R._Tolkien> a :Person;
    :name "J. R. R. Tolkien", "Tolkien" .
```

## Model Unification and Legacy Mappings

We see the direction of BF as a gradual step towards utilizing RDF more effectively in the library industry. RDF is merely a tool (which at worst just exposes disconnectedness and arbitrary divisions hidden in isolated structures and patterns). It must be emphasised that future coordination, simplification and establishing of simpler patterns of expression has to happen, in order for this path to yield value both for usage, user experience and service, and for efficiency in cataloguing (in the widest sense).

The only practical means for paving the path for such work that we can see, is to make certain mappings explicit, so that designs can converge. Depending on the discussions we have here, we can elaborate more on the list. Right now, interested parties should feel free to explore the raw thoughts that have been poured (as OWL-and-then-some) into our mix-and-match vocabulary at:

    https://github.com/libris/definitions/tree/develop/source/vocab

Best regards,
The Format Group at KB
