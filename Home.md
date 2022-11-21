# Developer Documentation

Looking for the [User Doucmentation](https://terraframe-inc.gitbook.io/geoprism-registry-documentation/)?

## Overview
Geoprism Registy is an integrated platform for data management and visualization for use as an App layer on top of [GeoPrism](https://github.com/terraframe/geoprism) and [RunwaySDK](https://github.com/terraframe/Runway-SDK).

## An Ontological Approach to Software Development
By utilizing an ontological approach to software development Geoprism Registy enables the utilization of almost any data set even if no geometries exist for data points. This is one of the great strengths of GeoPrism Registry as it allows for analyzing and visualizing data in a geographic context even when geometry information is lacking. Additionally, ontologies and geo-ontologies allow for navigating relationship hierarchies (including spatial) where such relationships would typically be computationally derived from geometric relationships or manually assigned by an individual.

## General Software Requirements
Java [Open JDK](https://openjdk.org/) 1.8 or greater
PostgreSQL 9.0 or greater
PostGIS 2.0 or greater
Orient DB 

## Development Environment Recommendations
* Eclipse IDE for Java EE developers. You may not be able to use the latest version of Eclipse because there may not be AspectJ support yet. Check the [Eclipse AJDT website](https://www.eclipse.org/ajdt/) first to find out what version of Eclipse you want to download.
* AspectJ Development Tools Eclipse plugin (Must be the correct version for your Eclipse. For example with Eclipse Neon, use version 2.2.4).
* These should come standard with Eclipse: Maven, m2e

