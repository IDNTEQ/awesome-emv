# Awesome EMV [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Specifications, libraries, tools and research for EMV chip-card payments and the standards around them: ISO 7816, ISO 8583, PIN handling and key management.

EMV is the card-to-terminal protocol behind chip and contactless card payments. This list covers what an engineer needs to build, test or study it: the free specifications, open-source code, test tools and the published security research.

The list is maintained by [IDNTEQ](https://idnteq.net). Entries for IDNTEQ's own tools are marked *(maintainer's project)*. They meet the same inclusion criteria as every other entry, and pull requests that add other projects are welcome (see [contributing](contributing.md)).

## Contents

- [Specifications and standards](#specifications-and-standards)
  - [EMVCo](#emvco)
  - [ISO](#iso)
  - [PCI Security Standards Council](#pci-security-standards-council)
- [Libraries](#libraries)
  - [C](#c)
  - [Go](#go)
  - [Java and Kotlin](#java-and-kotlin)
  - [JavaScript and TypeScript](#javascript-and-typescript)
  - [.NET](#net)
  - [Python](#python)
  - [Rust](#rust)
- [Smart card and APDU tools](#smart-card-and-apdu-tools)
- [Online tools](#online-tools)
- [Test and simulation](#test-and-simulation)
- [Security research](#security-research)
- [Books and learning](#books-and-learning)
- [Communities](#communities)

## Specifications and standards

### EMVCo

EMVCo publishes its specifications free of charge. Each link goes to the official EMVCo page for the current version.

- [EMV Book 1](https://www.emvco.com/specifications/book-1-application-independent-icc-to-terminal-interface-requirements-2/) - Application-independent card-to-terminal requirements: files, commands and application selection.
- [EMV Book 2](https://www.emvco.com/specifications/book-2-security-and-key-management-2/) - Security and key management: offline data authentication (SDA, DDA, CDA), application cryptograms, secure messaging and the certificate authority key scheme.
- [EMV Book 3](https://www.emvco.com/specifications/book-3-application-specification-2/) - Application specification: the transaction flow, data elements and card commands such as GET PROCESSING OPTIONS and GENERATE AC.
- [EMV Book 4](https://www.emvco.com/specifications/book-4-cardholder-attendant-and-acquirer-interface-requirements-2/) - Cardholder, attendant and acquirer interface requirements for terminals.
- [EMV Contactless Chip](https://www.emvco.com/emv-technologies/emv-contactless-chip/) - Index of the contactless specifications: Book A (architecture), Book B (Entry Point) and the kernel books of the C series.
- [EMV Contactless Book C-8](https://www.emvco.com/specifications/book-c-8-kernel-specification-2/) - Kernel 8, EMVCo's contactless kernel for use by any payment system, with elliptic-curve card authentication and a secure channel that also mitigates relay attacks.
- [EMV 3-D Secure Protocol and Core Functions Specification](https://www.emvco.com/specifications/emv-3-d-secure-protocol-and-core-functions-specification-6/) - Message flows and data elements for card-not-present cardholder authentication between the 3DS Server, Directory Server and issuer ACS.
- [EMV Secure Remote Commerce Specifications - API](https://www.emvco.com/specifications/emv-secure-remote-commerce-specifications-api-4/) - Interfaces behind Click to Pay checkout.
- [EMV Payment Tokenisation Specification - Technical Framework](https://www.emvco.com/specifications/emv-payment-tokenisation-specification-technical-framework-2/) - Roles, data elements and flows for replacing the PAN with a payment token.
- [EMV QR Code Specification - Merchant-Presented Mode](https://www.emvco.com/specifications/emv-qr-code-specification-for-payment-systems-emv-qrcps-merchant-presented-mode/) - TLV payload format for merchant-presented payment QR codes, the base of several national QR schemes.

### ISO

ISO standards are sold by ISO and national bodies. These are the catalogue pages, with the abstract and the current edition.

- [ISO/IEC 7816-3](https://www.iso.org/standard/38770.html) - Electrical interface and the T=0 and T=1 transmission protocols for contact cards.
- [ISO/IEC 7816-4](https://www.iso.org/standard/77180.html) - Command and response APDU structure, file selection, security architecture and status words.
- [ISO/IEC 14443-4](https://www.iso.org/standard/73599.html) - Transmission protocol for contactless proximity cards, the layer (ISO-DEP) that carries APDUs in contactless EMV.
- [ISO 8583](https://www.iso.org/standard/79451.html) - Card-originated messages between acquirers and issuers; the 2023 edition replaces ISO 8583-1:2003, while many networks still run dialects of the 1987 and 1993 versions.
- [ISO 9564-1](https://www.iso.org/standard/68669.html) - PIN management and security, including PIN block formats 0 to 4.
- [ISO 13491-1](https://www.iso.org/standard/81967.html) - Requirements for secure cryptographic devices in retail payments, such as PIN pads and HSMs.

### PCI Security Standards Council

PCI SSC documents are free to download after accepting a licence agreement.

- [Document Library](https://www.pcisecuritystandards.org/document_library/) - Every current PCI SSC standard, guidance document and supporting form.
- [PCI DSS](https://www.pcisecuritystandards.org/standards/pci-dss/) - Data security requirements for any entity that stores, processes or transmits cardholder data.
- [PCI PIN Security](https://www.pcisecuritystandards.org/standards/pin-security/) - Requirements for the secure management, processing and transmission of PIN data, including key management.
- [PCI PTS POI](https://www.pcisecuritystandards.org/standards/pts-point-of-interaction-poi/) - Security requirements for PIN entry devices and payment terminals.
- [PCI PTS HSM](https://www.pcisecuritystandards.org/standards/pts-hardware-security-module-hsm/) - Security requirements for hardware security modules used in payments.
- [PCI MPoC](https://www.pcisecuritystandards.org/standards/mobile-payments-on-cots-mpoc/) - Requirements for accepting contactless payments and PIN entry on commercial off-the-shelf phones and tablets.

## Libraries

### C

- [emv-utils](https://github.com/openemv/emv-utils) - Libraries and command-line tools (emv-decode, emv-tool) for decoding EMV data and running transactions against a card over PC/SC; a partial terminal implementation meant for validation and debugging (LGPL-2.1).
- [tr31](https://github.com/openemv/tr31) - Library and command-line tool for ASC X9 TR-31, ANSI X9.143 and ISO 20038 key blocks, versions A to E (LGPL-2.1).
- [dukpt](https://github.com/openemv/dukpt) - ANSI X9.24 TDES and AES DUKPT library and command-line tool (LGPL-2.1).
- [libnfc](https://github.com/nfc-tools/libnfc) - Low-level NFC library for PN53x-based readers that are not driven through PC/SC (LGPL-3.0).

### Go

- [moov-io/iso8583](https://github.com/moov-io/iso8583) - ISO 8583 message packing and unpacking, with message specifications defined in Go and mapping to structs (Apache-2.0).
- [moov-io/iso8583-connection](https://github.com/moov-io/iso8583-connection) - TCP connection handling for ISO 8583: length-header framing, request and response matching, connection pools and reconnects (Apache-2.0).
- [moov-io/bertlv](https://github.com/moov-io/bertlv) - BER-TLV encoder and decoder (Apache-2.0).
- [moov-io/pinblock](https://github.com/moov-io/pinblock) - ISO 9564 PIN block formats (Apache-2.0).
- [moov-io/dukpt](https://github.com/moov-io/dukpt) - ANSI X9.24 DUKPT key derivation for TDES and AES (Apache-2.0).
- [moov-io/tr31](https://github.com/moov-io/tr31) - TR-31 (ANSI X9.143) key block wrapping and unwrapping (Apache-2.0).
- [scard](https://github.com/ebfe/scard) - Go bindings to the PC/SC API (BSD-2-Clause).
- [dongri/emv-qrcode](https://github.com/dongri/emv-qrcode) - EMV QR code generator and parser for merchant-presented and consumer-presented modes (MIT).

### Java and Kotlin

- [jPOS](https://github.com/jpos/jPOS) - ISO 8583 framework with packagers, channels, a transaction manager and security module interfaces (AGPL-3.0, commercial licence available).
- [j8583](https://github.com/thibaudledent/j8583) - ISO 8583 library configured by XML or code; maintained fork of the original j8583 by Enrique Zamudio (LGPL-3.0).
- [jreactive-8583](https://github.com/kpavlov/jreactive-8583) - ISO 8583 client and server on Netty, using j8583 for encoding (Kotlin and Java, Apache-2.0).
- [emv-bertlv](https://github.com/binaryfoo/emv-bertlv) - Decodes EMV TLV data and APDU traces with tag names and bit-level breakdowns of fields such as the TVR and CVM Results (Kotlin, MIT).
- [EMV-NFC-Paycard-Enrollment](https://github.com/devnied/EMV-NFC-Paycard-Enrollment) - Reads the public data of an EMV card (application, PAN, expiry, transaction log) over NFC on Android or PC/SC (Apache-2.0).
- [apdu4j](https://github.com/martinpaljak/apdu4j) - APDU-level smart card access for Java on top of javax.smartcardio and PC/SC, with APDU logging (MIT).
- [mvallim/emv-qrcode](https://github.com/mvallim/emv-qrcode) - EMV QR code generator and parser for merchant-presented and consumer-presented modes (Apache-2.0).

### JavaScript and TypeScript

- [emv](https://github.com/tomkp/emv) - TypeScript library and terminal UI that selects EMV applications, reads records and decodes tags on a card in a PC/SC reader (MIT).
- [smartcard](https://github.com/tomkp/smartcard) - PC/SC smart card reader library for Node.js (MIT).
- [nfc-pcsc](https://github.com/pokusew/nfc-pcsc) - Reads and writes NFC tags and contactless cards from Node.js through PC/SC readers (MIT).
- [iso_8583](https://github.com/zemuldo/iso_8583) - ISO 8583 message packing, unpacking and field validation for Node.js (MIT).

### .NET

- [NetCore8583](https://github.com/Tochemey/NetCore8583) - ISO 8583 message parsing and building for .NET, with support for EMV field 55 TLV data (MIT).
- [pcsc-sharp](https://github.com/danm-de/pcsc-sharp) - PC/SC wrapper classes for .NET on Windows, Linux and macOS (BSD-2-Clause).

### Python

- [pyscard](https://github.com/LudovicRousseau/pyscard) - PC/SC smart card library for Python (LGPL-2.1).
- [pyiso8583](https://github.com/knovichikhin/pyiso8583) - ISO 8583 encoder and decoder that maps messages to Python dictionaries using a configurable specification (MIT).
- [pyemv](https://github.com/knovichikhin/pyemv) - EMV cryptography: ICC master and session key derivation, ARQC, TC, AAC and ARPC, secure messaging and dynamic CVV, plus a TLV codec (MIT).
- [psec](https://github.com/knovichikhin/psec) - Payment security helpers: TR-31 key blocks, PIN blocks, PIN generation, CVV and MAC (MIT).
- [cardutil](https://github.com/adelosa/cardutil) - ISO 8583 parser and command-line tools for Mastercard IPM clearing files (MIT).

### Rust

- [emvpt](https://github.com/mrautio/emvpt) - Minimal EMV payment terminal library and terminal simulator for contact and contactless transactions (Zlib).
- [pcsc](https://github.com/bluetech/pcsc-rust) - Rust bindings to PC/SC (MIT).
- [iso7816-tlv](https://github.com/jkowalsk/iso7816-tlv) - BER-TLV and SIMPLE-TLV parsing and serialisation as defined in ISO/IEC 7816-4 (ISC).

## Smart card and APDU tools

- [pcsc-lite](https://pcsclite.apdu.fr/) - PC/SC middleware for Linux and BSD; includes pcsc-spy, which traces every PC/SC call and APDU.
- [CCID driver](https://ccid.apdu.fr/) - Driver for USB CCID smart card readers used with pcsc-lite, with a list of supported readers.
- [pcsc-tools](https://github.com/LudovicRousseau/pcsc-tools) - Command-line tools (pcsc_scan, ATR_analysis, scriptor) for listing readers, identifying cards by ATR and sending APDU scripts (GPL-2.0).
- [OpenSC](https://github.com/OpenSC/OpenSC) - Smart card tools and PKCS#11 middleware; opensc-tool and opensc-explorer send raw APDUs (LGPL-2.1).
- [GlobalPlatformPro](https://github.com/martinpaljak/GlobalPlatformPro) - Loads and manages Java Card applets and card manager keys through GlobalPlatform (LGPL-3.0).
- [Cardpeek](https://github.com/L1L1/cardpeek) - Desktop tool that reads and displays the contents of EMV and other smart cards, with Lua scripts per card type; last updated in 2023 (GPL-3.0).
- [Card Spy](https://github.com/tomkp/card-spy) - Desktop smart card workbench with an APDU console and trace, an EMV card explorer, scripting and recorded virtual cards (MIT).
- [EMV Card Browser](https://github.com/nicbedford/CardBrowser) - Windows application that reads the records, certificates and transaction log of an EMV card over PC/SC.
- [Smart Card Shell 3](https://www.openscdp.org/scsh3/) - Java tool for working with smart cards at APDU and file level, scripted in JavaScript, with GlobalPlatform support (GPL-2.0, commercial licence available).
- [JustTags](https://github.com/kaphacius/just-tags) - macOS app that decodes BER-TLV EMV data from hex or Base64 and breaks down tags such as the TVR and terminal capabilities (GPL-3.0).

## Online tools

- [EMVLab](https://emvlab.org/) - TLV decoder, EMV tag search, application cryptogram and DES calculators, PIN block translation and key share tools.
- [Payment Card Tools](https://paymentcardtools.com/) - Client-side calculators for EMV tag bitmaps, TLV, CVV and dCVV, CAVV, PIN blocks and PIN verification values, and key blocks.
- [EMV TLV parser](https://idnteq.net/tools/tlv-parser/) - Decodes and builds BER-TLV data such as FCI templates, GPO responses, records and DOLs, and expands the common EMV bitmaps; runs in the browser (maintainer's project).
- [EMV tag dictionary](https://idnteq.net/tools/emv-tags/) - Searchable EMV tag reference with formats, sources and a value decoder on each tag page (maintainer's project).
- [EMV APDU decoder](https://idnteq.net/tools/apdu-decoder/) - Decodes command and response APDUs or a pasted tracer log, including status words and TLV in the response data (maintainer's project).
- [ISO 8583 decoder](https://idnteq.net/tools/iso8583/) - Decodes ISO 8583:1987 messages in ASCII or BCD dialects, parses DE 55 chip data as TLV and compares two messages field by field (maintainer's project).
- [ARQC verifier](https://idnteq.net/tools/arqc-verifier/) - Verifies or generates application cryptograms and ARPCs and shows each key derivation step with its KCV (maintainer's project).
- [EMV CA public keys](https://idnteq.net/tools/ca-keys/) - Certification authority public keys by payment system, RID and index, with modulus, exponent, checksum, test or live status and expiry (maintainer's project).

## Test and simulation

- [jCardSim](https://github.com/licel/jcardsim) - Java Card runtime simulator for running and unit-testing applets without a physical card (Apache-2.0).
- [emv-card-simulator](https://github.com/mrautio/emv-card-simulator) - Java Card implementation of an EMV payment card for terminal functional testing, with configurable fault injection (Zlib).
- [Virtual Smart Card](https://github.com/frankmorgner/vsmartcard) - Emulated smart cards and readers that appear to the host as PC/SC devices, for testing without hardware (GPL-3.0).
- [jmeter-iso8583](https://github.com/tilln/jmeter-iso8583) - Apache JMeter plugin for load testing payment switches over ISO 8583, with PIN block, MAC and ARQC helpers (MIT).
- [SoftHSM](https://github.com/softhsm/SoftHSMv2) - Software PKCS#11 token for testing key management code; it does not implement payment HSM command sets (BSD-2-Clause).
- [Adyen test card numbers](https://docs.adyen.com/development-resources/test-cards-and-credentials/test-card-numbers) - Published test PANs per card brand, 3-D Secure 2 test cards and physical test cards for Adyen's test terminals.
- [Stripe testing](https://docs.stripe.com/testing) - Published test card numbers and 3-D Secure test cards for card-not-present integrations.

## Security research

- [Decimalisation Table Attacks for PIN Cracking](https://www.cl.cam.ac.uk/techreports/UCAM-CL-TR-560.html) - Recovers PINs through the decimalisation table of the IBM 3624 PIN verification command in HSMs (Bond and Zieliński, Cambridge technical report, 2003).
- [Keep Your Enemies Close: Distance Bounding Against Smartcard Relay Attacks](https://www.cl.cam.ac.uk/research/security/banking/relay/) - Demonstrates a relay attack on Chip and PIN terminals and proposes distance bounding as the defence (Drimer and Murdoch, USENIX Security 2007).
- [Chip and PIN is Broken](https://www.cl.cam.ac.uk/research/security/banking/nopin/) - A man-in-the-middle device makes the terminal accept a wrong PIN, because the card's response to VERIFY is not authenticated (Murdoch, Drimer, Anderson and Bond, IEEE S&P 2010).
- [Verified by Visa and MasterCard SecureCode: or, How Not to Design Authentication](https://www.cl.cam.ac.uk/archive/rja14/Papers/fc10vbvsecurecode.pdf) - Analysis of the design of 3-D Secure 1.0 (Murdoch and Anderson, Financial Cryptography 2010).
- [Formal Analysis of the EMV Protocol Suite](https://link.springer.com/chapter/10.1007/978-3-642-27375-9_7) - A formal model of EMV transactions written in F# and analysed with ProVerif (de Ruiter and Poll, TOSCA 2011).
- [Cloning Credit Cards: A Combined Pre-play and Downgrade Attack on EMV Contactless](https://www.usenix.org/conference/woot13/workshop-program/presentation/roland) - Clones of a contactless card carry pre-played authorisation codes for a limited number of EMV Mag-Stripe transactions (Roland and Langer, USENIX WOOT 2013).
- [Chip and Skim: Cloning EMV Cards with the Pre-play Attack](https://murdoch.is/research/oakland14chipandskim.pdf) - Predictable unpredictable numbers in terminals let an attacker collect valid cryptograms in advance (Bond, Choudary, Murdoch, Skorobogatov and Anderson, IEEE S&P 2014).
- [Relay Cost Bounding for Contactless EMV Payments](https://tomchothia.gitlab.io/Relay/) - A timing-based relay countermeasure for contactless EMV (Chothia, Garcia, de Ruiter, van den Breekel and Thompson, Financial Cryptography 2015).
- [The EMV Standard: Break, Fix, Verify](https://emvrace.github.io/) - A Tamarin model of EMV that found a PIN bypass for Visa contactless, with verified fixes (Basin, Sasse and Toro-Pozo, IEEE S&P 2021).
- [Card Brand Mixup Attack](https://www.usenix.org/conference/usenixsecurity21/presentation/basin) - Makes the terminal process a Mastercard card as a Visa card to bypass the PIN (Basin, Sasse and Toro-Pozo, USENIX Security 2021).
- [Practical EMV Relay Protection](https://practical_emv.gitlab.io/) - Relay attacks on Apple Pay with Visa in transit mode, and a relay-resistant protocol verified in Tamarin (Radu, Chothia, Newton, Boureanu and Chen, IEEE S&P 2022).
- [Inducing Authentication Failures to Bypass Credit Card PINs](https://www.usenix.org/conference/usenixsecurity23/presentation/basin) - Modifies unprotected card data to bypass PIN verification for high-value Mastercard contactless transactions on terminals that do not decline when offline data authentication fails (Basin, Schaller and Toro-Pozo, USENIX Security 2023).

## Books and learning

- [Implementing Electronic Card Payment Systems](https://books.google.com/books?vid=ISBN9781580533058) - Cristian Radu, Artech House 2003. EMV data, certificates, debit and credit flows and remote card payments.
- [Smart Card Handbook](https://books.google.com/books?vid=ISBN9780470660898) - Rankl and Effing, 4th edition, Wiley 2010. Reference on card hardware, operating systems, protocols and applications including payment.
- [Smart Cards, Tokens, Security and Applications](https://link.springer.com/book/10.1007/978-3-319-50500-8) - Mayes and Markantonakis (eds.), 2nd edition, Springer 2017. Textbook with chapters on smart cards for banking and finance, mobile security, attacks and countermeasures.
- [Security Engineering](https://www.cl.cam.ac.uk/archive/rja14/book.html) - Ross Anderson, 3rd edition, free online. Chapter 12 covers banking and payment card security.
- [jPOS Programmer's Guide](https://jpos.org/doc/proguide-draft.pdf) - Draft guide to ISO 8583 and the jPOS framework, free PDF.
- [Complete list of EMV & NFC tags](https://www.eftlab.com/knowledge-base/complete-list-of-emv-nfc-tags) - EFTlab's table of EMV and contactless tags with source, format, template and length.
- [List of EMV CA public keys](https://www.eftlab.com/knowledge-base/list-of-ca-public-keys) - EFTlab's table of certification authority public keys by RID and index, with modulus, exponent, SHA-1 and expiry.
- [An EMV card payment, step by step](https://idnteq.net/training/emv-transaction/) - Walkthrough of a chip and PIN purchase from amount entry to settlement, with every APDU, cryptogram, PIN block and ISO 8583 message computed in the browser (maintainer's project).
- [A contactless card payment, step by step](https://idnteq.net/training/emv-contactless/) - Walkthrough of a Visa Kernel 3 contactless purchase: reader limits and TTQ, PPSE, GPO with the cryptogram, fDDA and online authorisation (maintainer's project).

## Communities

- [Payment Village](https://www.paymentvillage.org/) - Community space at DEF CON with talks and hands-on activities on the security of payment systems, card readers and ATMs.
- [jPOS Users](https://groups.google.com/g/jpos-users) - Mailing list for jPOS and ISO 8583 questions.
- [Moov Community Slack](https://slack.moov.io/) - Slack workspace of the Moov open-source payment projects, with an #iso8583 channel.
