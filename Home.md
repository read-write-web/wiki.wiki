The Read-Write-Web Wiki is the place to find an overview of all the projects, workshops and other happenings going on here. 

##Overview

We are building a secure social web platform, that will allow individuals and organisations to:
* regain full control of their information
* co-operate on a global scale without running into organisation boundaries
* end fragmentation of information by linking to information with duplication taken care by a caching
  framework

It is based on W3C & IETF open standards:
* [Hyper Text Transfer Protocol](http://tools.ietf.org/html/rfc2616) (HTTP)
* X509 and [Transport Layer Security](http://tools.ietf.org/html/rfc5246) (available in all desktop browsers)
* A set of draft standards developed by the [WebId Incubator Group at the W3C](http://www.w3.org/2005/Incubator/webid/spec/identity/) 
 * [WebID distributed identity and discovery](http://www.w3.org/2005/Incubator/webid/spec/identity/)
 * [authentication over TLS](http://www.w3.org/2005/Incubator/webid/spec/tls/)
 * [Web Access Control](http://www.w3.org/wiki/WebAccessControl)
* [Linked Data Platform](http://www.w3.org/2012/ldp/wiki/Main_Page) adding the Read/Write dimension to the web

The aim is to build a working and user friendly implementation in [Scala](http://scala-lang.org) and [Scala-JS](http://scala-js.org) - i.e. server and client side - so that we have the basic building blocks
for co-operating systems . 

The following presentation given at Scala eXchange in December 2014, gives a good overview of the whole project, through the use case of how this can be applied to building a distributed social web ( you need to create an account on the skillsmatter web site to see this)

[![skillsmatter video: building a secure social web using scala and scala-js](https://cloud.githubusercontent.com/assets/124506/5917678/facf06b0-a61f-11e4-97fd-2457f26a46b2.png)](https://skillsmatter.com/skillscasts/5960-building-a-secure-distributed-social-web-using-scala-scala-js)

Alexandre Bertails goes in much greater detail into the architecture of banana-rdf at Scala Days, which is key to understanding the code on this server.

[![Interacting with the Web of data in Scala ](http://bblfish.net/tmp/2015/06/23/scaladaysSF2015.png)](https://www.parleys.com/tutorial/banana-rdf-interacting-web-data-scala)

## Participate

* chat about the projects here on [![Gitter](https://badges.gitter.im/Join%20Chat.svg)](https://gitter.im/read-write-web/chat?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge)
* Kanban board: [![Stories in Ready](https://badge.waffle.io/read-write-web/rww-play.png?label=ready&title=Ready)](http://waffle.io/read-write-web/rww-play)
* Mailing list: [co-operating-systems mailing list on google groups](https://groups.google.com/forum/?fromgroups#!forum/co-operating-systems)

## FAQ

* **Tasks list** : see on each GitHub project : 
back-end : [rww-play](https://github.com/read-write-web/rww-play/issues) ;
front-end : [react foaf](https://github.com/read-write-web/react-foaf/issues) ; 
* **specifications and objectives** : Check the [rww-play RoadMap](/read-write-web/rww-play/wiki/RoadMap)
* **features**
* **roadmap**
* **getting started**
* **architectural overview**
* **economic model**
* **rationale for technical choices**

**Why WebID-TLS ?**

cf Chapter 2 "Identity and authentication on the Web" in Andrei Vlad Sambra's thesis [Data Ownership and Interoperability for a Decentralized Social Semantic Web](http://myprofile-project.org/thesis/manuscript_en.pdf)

**Why Play! framework ?**
 compared to Scalatra and Lift, other Scala web frameworks, it has the largest user base, is built on Akka an actor framework, and has all the tools needed for a Web2.0 application


We are part of a growing community implementing these standards. Others are [data.fm](data.fm) and [rww.io](rww.io). 
 
Read-Write-Web is entirely Open Source. The backend is written in Scala for maximum efficiency. The front end consists of Javascript libraries that can interpret and write to data stores on the web using LinkedData.

A very good overview of the technology used here is Andrei Vlad Sambra's thesis [Data Ownership and Interoperability for a Decentralized Social Semantic Web](http://myprofile-project.org/thesis/manuscript_en.pdf)

##Linked Data Platform
To achieve these goals, we are developing a new generation of server application with the implementation of the LDP protocol for the publication and interaction of Linked Data on the Web. Furthermore we include WebID for secure and distributed authentication as well as Web Access Control (WAC) for the control of access also distributed, providing secure social web services.

## Repositories 
* [rww-play](/read-write-web/rww-play)  contains an LDP + WebID + WebAccessControl implementation based on Play. This is the core of the stample platform
* [banana-rdf](/read-write-web/banana-rdf) git repo contains a fork of the w3c Scala libraries that wrap efficiently the well known Java RDF libraries
* [rdflib-pg-extension](/read-write-web/rdflib-pg-extension) git repo contains a fork of the RDFlib JS libraries enhanced with a PointedGraph implementation.
* [react-foaf](/read-write-web/react-foaf) is a git repo that shows how one can write a JS client to display FOAF files on the internet. This will also show interactions with rww-play.

# Events

##  Workshop - Weave the Web We Want

Our first workshop took place at the Mozilla offices in Paris between 25-29 November 2013.
The following video in French gives a nice overview of what went on there.

[![ScreenShot](https://raw.githubusercontent.com/wiki/read-write-web/wiki/images/WeaveTheWebWeWant.jpg)](https://www.youtube.com/watch?v=k8yvu462yZ0)

See the [[Weave The Web We Want]] page for more information. 

## French Ministry of Culture: Reestablishing trust in the Web

Le 21 Mai au Ministere de la Culture dans le cadre du projet "Silicon Vallois a eu lieu une journée « les enjeux du Web 3.0 dans le secteur culturel – Rétablir la confiance dans le Web ». [Les enregistrements videos de la seance](http://cblog.culture.fr/en-video-les-enjeux-du-web-3-0-dans-le-secteur-culturel-retablir-la-confiance-dans-le-web/) devraient permettre a tout un chaqun de se retrouver dans le projet. En particulier la présentation ["Evolution de la structure et de la confiance dans le web"](http://www.dailymotion.com/video/kDZT4znnt2ms0S8e299) donne peut-etre la base la plus technique pour expliquer ce projet ci.