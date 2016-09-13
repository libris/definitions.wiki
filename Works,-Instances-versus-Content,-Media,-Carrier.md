# Works, Instances versus Content, Media, Carrier

Dear all,

We(at the National Library of Sweden are currently adapting our nascent cataloguing system to BibFrame 2. In general, we are quite happy with the changes done since BF 1. We do have some questions and a few worries though.

Certain needs seems only partially covered, unnecessarily separated, or arbitrarily restricted. We see clear signs of correlation to fixed fields in MARC, and delegtion to e.g. the RDA lists of terms. We would find it very useful to spell these out explicitly (and perhaps whether they are design choices or compromises). And to establish some intended usage patterns.

## Instance vs Carrier

In BF 2.0 there are five subclasses to Instance:

* bf:Print (Resource that is printed)
* bf:Manuscript (Resource that is written in handwriting or typescript. These are generally unique resources.)
* bf:Archival (Resources organically created, accumulated, and/or used by a person, family, or organization in the course of conduct of affairs and preserved because of their continuing value.)
* Bf:Tactile (Resource that is intended to be perceived by touch.)
* Bf:Electronic (Resource that is intended for manipulation by a computer, accessed either directly or remotely.)

We find these somewhat lacking in coverage. We see a correlation to the enumerated list of Bib Leader/06 in MARC21, but wonder if that is it?

Are the (growing) set of specific carrier formats (eg. video cassette, vinyl record, magnetic audio tape and optic film) supposed to be further expressed using bf:content, bf:media and bf:carrier? If so, is the sole reason for subclassing bf:Instance to be able to fit MARC21 into the "core" set of types?

It makes for some discrepancies in uniformity when data described using BibFrame fails to fit into the existing five sublclasses, and you're left with another relation (bf:carrier) to fill in the gap.

This leads us to wonder how the subclasses of bf:Instance relate to the expected values of bf:media and bf:carrier? We see it as sound and beneficial to allow for specific subclasses of bf:Instance to provide the information currently given with a bf:carrier link to (presumably) an RDA carrier term (from http://www.rdaregistry.info/termList/RDACarrierType/). (And similarly to "fold" bf:content into bf:Work.) When a cataloguer or user is confronted with an instance, its primary substance should be captured as a type, and not immediately be subjected to a fine-grained analysis of various type aspects. Unless there is some logically sound and intuitively explainable reason to do so. Is there?

(Also, same question regarding bf:Work and bf:Content...)

## Content, Media and Carrier as Metaclasses

Are the instances of Content, Media and Carrier supposed to be the specific aspects, or classifications. This makes the types Content, Media and Carrier into a enumerations of a kind (c.f. http://schema.org/BookFormatType).

(Same for Issuance...)

## Correlation of Media And Carrier

It seems to us that when given a value for bf:carrier, the value for bf:media can be inferred. Of course, that hinges on the notion of media being a less specific superset of the notion of carrier. As this is the domain of RDA, I can understand that BibFrame is agnostic about such coordination. Still, given the questions about the possible correlation between bf:Instance and bf:Carrier, this seems to be an area where BibFrame 2 can eliminate a bit of redundancy.

## Pressed or Printed?

There seem to be no appropriate subclass of bf:Instance for LP and CD albums. Unless bf:Print is applicable for more than stuff printed on paper?

## Electronic as The Carried or The Carrier?

We find the description of Electronic difficult to interpret.  Should it only apply to files, on-line or written on disc? Would files on a CD-R or a DVD-RW then be described as bf:Instance without subclassing?

## Example: instances of a drawing

Another problem is how to describe drawings done by hand in comparison to drawings made in a computer program.

    <picture> a bf:StillImage .
    <hand-drawing> a bf:Instance; bf:instanceOf <picture> .
    <computer-image> a bf:Electronic; bf:instanceOf <picture> .

## Multiple Types 

Also, we presume that Bibframe won't generally recommended to use more than one primary type in describing an item? Would we then have to use bf:Instance for a tactile book with printed text instead of using two subclasses – bf:Tactile and bf:Print?

## Issuance, Serials

In BF1, bf1:Serial and bf1:Collection were both defined as subclasses of bf1:Instance. In BF2, bf:Collection is not subclassed to anything, and there is no Serial class defined. It seems that a description of a serial resource should use bf:issuance instead, presumably with one of values of RDA mode of issuance (http://www.rdaregistry.info/termList/ModeIssue/)). Like:

    </some/magazine> a bf:Text;
        bf:issuance rdami:1003 .

## Speculations

For my part, having the task of mapping all of the data we have in MARC21 into descriptions using (ideally existing) RDF vocabularies (and mapping the result back again), I see a practical path forward with BibFrame 2, in part due to the closeness to some prevalent MARC21 idioms. And as far as I have seen, the RDA term lists are also more adjustments and cleanup than a revamped take on the bibliographic description system. I think of this as ardent steps towards using RDF more properly, and that future coordination, simplification and more intuitive patterns need to emerge through continued effort.

The only practical means for paving the path for such work that I can see, is to make certain mappings explicit, so that designs can converge. ...

Best regards,
The Format Group at KB
