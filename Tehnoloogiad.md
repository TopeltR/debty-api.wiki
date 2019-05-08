# Tehnoloogiad
## Back-end
* Java 8 
* Spring Boot 2.1.2.RELEASE
* Gradle (Ehitamiseks kasutame gradle wrapperit)
* Lombok v0.25-2019.01
* Postgres 10 (Lokaalseks arenduseks sobib ka H2, vajab konfigureerimist)

## Front-end
* Vue
* BootstrapVue
* FontAwesomeIcons
* Amazon S3 (sisu serveerimine)

## Andmebaas
* Amazon RDS-is asuv PostgreSQL 10 versioon. Snapshot igal öösel.
* Skeemi leiab diagrammidest

## Server
* Ubuntu 18.04 
* Java 8
* Network limitations ainult 8080 pordile. 

## Deploy
* Travis CI (travis-ci.org)
* Backend otsene deploy
* Frontend deploy käib läbi käsurea, sest pole ligipääsu IAM-ile. (AWS CLI credentials)

