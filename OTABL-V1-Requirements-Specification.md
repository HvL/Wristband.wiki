# Introduction

This document specifies requirements for the Sendrato Everywear Wristband Over-The-Air Boot Loader (OTABL) V1.

The goal of the OTABL is to provide a means of uploading application software onto an Everywear Wristband. This includes both the upload of initial application software during manufacture, as well as potential field updates of application software.

Software uploads shall be from a Sendrato Base Station and to a Sendrato Wristband or Wristbands, by means of a wireless over-the-air protocol. The OTABL shall be resident in the Sendrato Wristband Flash memory, and shall manage and control the uploading process. The OTABL shall be the first software injected into the wristbands during manufacture, and shall be injected via a wristband's 3-wire programming port.

The OTABL shall perform its functions in such a manner as to minimise the risk of bricking a wristband. Additionally, the OTABL shall aim to minimise the time required to update a wristband, thereby maximising the possibility of large-scale field upgrades should the need arise.

# Functional Requirements

# Independence

The OTABL shall not depend on the presence or good working order of an application.

# Communications

Interface

The OTABL shall communicate via the 900MHz radio interface.

# Protocol

The OTABL protocol shall be a custom command set built on top of the link layer functionality provided by the EZRadio Pro software stack.

# Wristband ID

The OTABL shall use the Wristband Unique ID contained in the Product Information in Flash memory to address wristbands.

Discovery

The Base Station shall need to be able to identify wristbands available for boot loading. The OTABL shall support a wristband discovery mechanism.

Addressing

The OTABL shall support both P2P and P2MP addressing modes, allowing for both single and multiple wristband upload modes.

OTABL Invocation

The OTABL shall be invoked every time the wristband undergoes a hardware reset. Hardware resets are caused by:

power-on following application of power during manufacture
power-on following battery replacement in the field
the application triggering a reset in response to a command from the base station
a watchdog reset due to an application bug or corruption
Application Invocation

The OTABL shall terminate itself by invoking the application software.

Invocation Sequence

The OTABL shall attempt to invoke the application if it fails to be contacted by the Base Station within a fixed time period (to be specified) of the OTABL being invoked.

Integrity Check

Prior to attempting to invoke the application, the OTABL shall first perform an integrity check on the application resident in the MCU's Flash memory. This integrity check shall involve some form of application signature or hash. The application shall only be invoked if the application passes the integrity check. Otherwise, the OTABL remains in control.

Application Uploading

Update Time

The OTABL shall be capable of loading or replacing an application up to 24 kB in size in under 6s, given zero communication failures or retries.

Parallel Uploading

The OTABL shall allow for the possibility that up to 10 wristbands can be simultaneously uploaded to by means of broadcast or multicast packets.

Power Management

The MCU supports a deep sleep mode as part of its power management.

Sleep

The OTABL shall invoke MCU sleep mode if there is no valid application to invoke, and the OTABL has not received a OTABL command packet from the Base Station for a to-be-specified time period.

Resume

Once asleep, the OTABL shall only resume due to an interrupt caused by activity on the RFID device or the button

Error Handling

Communications Error

In the event of a single P2P communications error, such as a CRC error or lost packet, the OTABL shall not immediately cancel the uploading process. Instead it shall retry the last transaction.

Communications Failure

In the event of an unrecoverable communications failure during application upload, the OTABL shall cancel the upload sequence. Its application integrity check shall be capable of detecting a partially uploaded application as invalid.

Power Loss or Flash Write/Erase Failure

In the event of a loss of power or Flash operation error during application upload, the OTABL's application integrity check shall be capable of detecting a partially uploaded application software as invalid.

Diagnostics

System Information

The OTABL protocol shall include a command that the Base Station can use to force the OTABL to report its software version.

LEDs

The OTABL shall use the wristband LEDs to output unique colour-coded flashing sequences to indicate states such as no valid application.

Upload Diagnostics

The OTABL protocol shall include commands allowing the Base Station to read application flash sectors and the application integrity signature.

Security

Sign On

The OTABL protocol shall support a simple sign-on command. Flash read, write or erase shall not be possible until the Base Station has successfully completed sign-on, thus enabling uploads.

Corruption or Erasure

The OTABL shall take measures to reduce the risk of it being erased or corrupted by itself, or by the application. Specifically:

the flash sectors in which it resides shall be write protected during manufacture
it shall reject any flash erase or write commands that are outside the application range of flash addresses
OTABL Upgrades

The OTABL shall be not able to be field upgraded. OTABL replacement shall only be possible through the 3-wire programming port, and this shall not normally be accessible post-manufacture.

Interrupt Vectors

The OTABL shall own the MCU interrupt vectors, and hence shall re-direct interrupts to the application as appropriate.

Non-Functional Requirements

Memory Requirements

Code Size

The OTABL firmware image, including the EZRadio Pro stack, shall not exceed 8 kB out of the 32 kB Flash memory available in the wristband's MCU.

Data Size

The OTABL data requirements shall not exceed the available RAM.

Source Code

Programming Language

The OTABL shall be developed in the C programming language. The tool chain shall be the Keil C51 tool chain. As this does not fully support C99, the OTABL source code shall use only those C99 features that are supported, otherwise it shall be C90 compliant. It shall use implementation-specific extensions only if necessary.

Coding Standard & Style

In the absence of a Sostark C-language coding standard or style guide, the OTABL source code shall be written in a style broadly consistent with the Sendrato Wristband application software. Specifically, it shall use:

lowerCamelCase for names of functions and data objects
UPPER_SNAKE_CASE for names of macros
Allman brace layout
An indentation size of 4
Additionally, the source code shall:

produce zero compiler warnings
contain no commented-out code
contain Doxygen-compatible comments
Metrics

Source files shall not exceed 1000 lines.
Functions shall not exceed 100 lines.
Line length shall not exceed 120 characters.
The cyclomatic complexity of functions shall not exceed 20.