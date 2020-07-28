# Introduction

This document specifies requirements for the Sendrato Everywear Wristband Over-The-Air Boot Loader (OTABL) V2. The requirements here build on the OTABL V1 Requirements Specification.

# Functional Requirements

## Communications

## RFID

OTABL V2 shall add support for the RFID interface as a second communications interface in addition to the 900MHz RF interface.

## Protocol

OTABL V2 shall implement the OTABL V1 protocol command set unchanged - commands shall merely be embedded within either the 900MHz radio frames or the RFID frames.

## Interface Selection

Following a reset, OTABL shall listen for discovery packets on both the RF and RFID interface. If discovery is detected on one interface, OTABL V2 shall then proceed with communications only active on that interface.

## 900MHz Frame Structure

OTABL V2 shall swap from a fixed-frame format to a variable-length format. This shall allow smaller paylods to be sent for many commands.

## Discovery Slots

With 900MHz variable-length payloads implemented, OTABL V2 shall implement a shorter slot time than 5ms, allowing for more efficient wristband discovery.

# Security

## Security By Design

OTABL V2 shall offer an improved security mechanism for unique password generation for the Sign On command. Rather relying on "security through obscurity" by keeping the password generation algorithm secret, OTABL V2 shall, at a minimum, move to a secret key model.

## Brute Force Attack

To prevent brute force attacks, OTABL V2 shall immediately exit boot load mode, and run the application, if the Sign On password check fails.

# Non-Functional Requirements

There are no new non-functional requirements for OTABL V2.
 Add a custom footer
 Pages 10

Home
Initial Testing Sequence
OTABL ASCII to Intel (ATOI) Hex Converter
OTABL Base Station Emulator (BSE)
OTABL Functional Specification
