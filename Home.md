# Infinite Logging ∞ BlackBox ⬛

> **`Black box`** is a device recording aircraft flight data and parameters.<br/>
**`@BlackBox`** annotation helps to automatically record the runtime data of Groovy application.

## Purpose

BlackBox solution automatically generates Groovy Semantic logging code and injects it into User code during the Compilation stage resulting in a possibility to produce and review exhaustive application runtime data in a form of text files - by the means of developing and using a Groovy Annotation.

## In short

BlackBox Annotation automatically injects a lot of logging code into user-defined Groovy methods/constructors without affecting the user program logic.

Granularity of injected code can be defined by the user (programmer) up to:
* Method Exceptions logging (exception and causing method arguments are logged)
* Method invocation logging (method arguments and result are logged)
* Statement-level logging
* Expression-level logging

## Introduction

### Foreword

Logging is one of the most important parts of modern applications.

Its significance only increases in case of:
* Financial environments (consider PCI-DSS and sensitive data logging)
* Cloud environments (consider logging to Logstash)
* GDPR

Some scenarios when logging is useful include:
* Network data exchange (TCP, HTTP, SOAP, REST)
* Periphery communication (Bluetooth, serial port, USB, etc)
* IOT (I2C, SPI)
* Automotive communication (Canbus and its implementations)

