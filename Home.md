The Stample Wiki is the place to find an overview of all the projects, workshops and other happenings going on with the Stample community.

##Overview

We are building a secure social web platform, that will allow individuals and organisations to:
* regain full control of their information
* co-operate on a global scale without running into organisation boundaries
* end fragmentation of information by linking rather than duplication

It is based on W3C & IETF open standards:
* [Hyper Text Transfer Protocol](http://tools.ietf.org/html/rfc2616) (HTTP)
* X509 and [Transport Layer Security](http://tools.ietf.org/html/rfc5246) (available in all browsers)
* [WebID authentication over TLS](https://dvcs.w3.org/hg/WebID/raw-file/tip/spec/index.html)
* [Web Access Control](http://www.w3.org/wiki/WebAccessControl)
* [Linked Data Platform](https://dvcs.w3.org/hg/ldpwg/raw-file/default/ldp.html)'s (RESTful Semantic Web)

## Organization

* IRC channel: #stample on https://webchat.freenode.net/ ( recommended IRC client XChat on Linux, Pidgin on Windows)
* Mailing list: https://groups.google.com/forum/#!forum/stample

## FAQ

* Tasks list : see on each GitHub project : 
back-end : [rww-play](https://github.com/stample/rww-play/issues) ;
front-end : [react foaf](https://github.com/stample/react-foaf/issues) ; 

* **specifications and objective**s
* **features**
* **roadmap**
* **getting started**
* **architectural overview**
* **economic model**
* **rationale for technical choices**

**Why WebID-TLS ?**

cf Chapter 2 "Identity and authentication on the Web" in Andrei Vlad Sambra's thesis [Data Ownership and Interoperability for a Decentralized Social Semantic Web](http://myprofile-project.org/thesis/manuscript_en.pdf)

**Why Play! framework ?**
 compared to Scalatra and Lift, other Scala web frameworks, it has the largest user base

**Why are there several forks ?**
like stample/rww-play, "forked from read-write-web/rww-play" ? where is the reference version ?


We are part of a growing community implementing these standards. Others are [data.fm](data.fm) and [rww.io](rww.io). 
 
Stample is entirely Open Source. The backend is written in Scala for maximum efficiency. The front end consists of Javascript libraries that can interpret and write to data stores on the web using LinkedData.

A very good overview of the technology used here is Andrei Vlad Sambra's thesis [Data Ownership and Interoperability for a Decentralized Social Semantic Web](http://myprofile-project.org/thesis/manuscript_en.pdf)

##Stample Linked Data Platform
To achieve these goals, Stample is developing a new generation of server application with the implementation of the LDP protocol for the publication and interaction of Linked Data on the Web. Furthermore we include WebID for secure and distributed authenticationd as well as Web Access Control (WAC) for the control of access also distributed, providing secure social web services.

## Repositories 
* [rww-play](/stample/rww-play)  contains an LDP + WebID + WebAccessControl implementation based on Play. This is the core of the stample platform
* [banana-rdf](/stample/banana-rdf) git repo contains a fork of the w3c Scala libraries that wrap efficiently the well known Java RDF libraries
* [rdflib-pg-extension](/stample/rdflib-pg-extension) git repo contains a fork of the RDFlib JS libraries enhanced with a PointedGraph implementation.
* [react-foaf](/stample/react-foaf) is a git repo that shows how one can write a JS client to display FOAF files on the internet. This will also show interactions with rww-play.

##  Workshop - Weave the Web We Want

Our first workshop took place at the Mozilla offices in Paris between 25-29 November 2013.
The following video in French gives a nice overview of what went on there.

[![ScreenShot](https://raw.github.com/wiki/stample/wiki/images/WeaveTheWebWeWant.jpg)](https://www.youtube.com/watch?v=k8yvu462yZ0)

See the [[Weave The Web We Want]] page for more information. 