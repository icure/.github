# iCure

## About iCure
iCure is a Swiss and Belgian company building secure infrastructure for digital health. We help healthcare innovators, from MedTech IoT teams and EHR providers to AI and patient-doctor app developers, deliver compliant, interoperable and end-to-end encrypted solutions without reinventing the wheel.

## Find a repository
Open a section below, or see the [full catalog](https://github.com/icure/.github/blob/main/profile/CATALOG.md) with all repositories and their tags.

<details>
<summary><b>Freehealth Connector (FHC)</b> (2)</summary>

- [fhc-api](https://github.com/icure/fhc-api): TypeScript API client for the FHC.
- [freehealth-connector](https://github.com/icure/freehealth-connector): The FHC server: multi-user REST/JSON middleware for the Belgian eHealth platform and MyCareNet.

</details>

<details>
<summary><b>SDKs and APIs</b> (3)</summary>

- [cardinal-bridge](https://github.com/icure/cardinal-bridge): Kotlin server that reads and decrypts Cardinal data. Safe for reading only.
- [cardinal-sdk](https://github.com/icure/cardinal-sdk): The Cardinal SDK: Kotlin Multiplatform code base with Python and Dart wrappers and an MCP server.
- [cardinal-sdk-dart-support-lib-pod](https://github.com/icure/cardinal-sdk-dart-support-lib-pod): CocoaPod with the iOS support library of the Cardinal Dart SDK. Not for direct use.

</details>

<details>
<summary><b>Backends</b> (6)</summary>

- [custom-views-medispring](https://github.com/icure/custom-views-medispring): Signed external CouchDB views (design documents) for Medispring, for use with Kraken Cloud and Lite.
- [kmehr-module](https://github.com/icure/kmehr-module): Belgian eHealth backend module: KMEHR import/export and the SAM medication database. Runs standalone or inside Kraken Lite.
- [kraken-builtin-views](https://github.com/icure/kraken-builtin-views): Built-in CouchDB views used by the Kraken, organised by entity.
- [kraken-common](https://github.com/icure/kraken-common): Shared core of the Kraken (Cardinal backend): domain, DAO, logic, services. Used as a submodule by the cloud and open-source versions; does not compile alone.
- [kraken-lite](https://github.com/icure/kraken-lite): Open-source, locally installable version of the Kraken, the Cardinal SDK backend. Syncs through CouchDB replication.
- [kraken-websocket-common](https://github.com/icure/kraken-websocket-common): Shared WebSocket operation classes for Kraken services.

</details>

<details>
<summary><b>UI components and apps</b> (6)</summary>

- [cardinal-prescription-angular](https://github.com/icure/cardinal-prescription-angular): Angular component for Belgian electronic prescriptions with SAM.
- [cardinal-prescription-react](https://github.com/icure/cardinal-prescription-react): React library for Belgian electronic prescriptions (SAM), plus Swiss medication search (medINDEX).
- [cardinal-prescription-svelte](https://github.com/icure/cardinal-prescription-svelte): Belgian e-prescription module in Svelte: SAM medication search, posology, sending through Recip-e.
- [icure-editor](https://github.com/icure/icure-editor): @icure/editor: paginated, template-aware document editor for React, built on ProseMirror.
- [icure-ehr-lite-doctor-app](https://github.com/icure/icure-ehr-lite-doctor-app): PetraCare: sample web app for doctors, with patients, consultations and prescriptions, on the Cardinal SDK.
- [icure-form](https://github.com/icure/icure-form): @icure/form: web framework, built on Lit, to create, fill in and display medical forms.

</details>

<details>
<summary><b>Templates</b> (6)</summary>

- [cardinal-sdk-compose-multiplatform-boilerplate](https://github.com/icure/cardinal-sdk-compose-multiplatform-boilerplate): Compose Multiplatform starter (Android, iOS, desktop) for the Cardinal SDK.
- [cardinal-sdk-expo-boilerplate](https://github.com/icure/cardinal-sdk-expo-boilerplate): React Native (Expo) starter for the Cardinal SDK.
- [cardinal-sdk-flutter-boilerplate](https://github.com/icure/cardinal-sdk-flutter-boilerplate): Starter Flutter app showing basic Cardinal SDK usage.
- [cardinal-sdk-react-js-template](https://github.com/icure/cardinal-sdk-react-js-template): Vite + React + TypeScript starter for the Cardinal SDK, with login flow included.
- [icure-sdk-python-boilerplate-app-template](https://github.com/icure/icure-sdk-python-boilerplate-app-template): Python back-end starter for Cardinal.
- [speciality-forms](https://github.com/icure/speciality-forms): Sample medical forms in the @icure/form format, organised by speciality (mostly French and Dutch).

</details>

<details>
<summary><b>Tutorials</b> (4)</summary>

- [cardinal-dart-introductory-tutorial](https://github.com/icure/cardinal-dart-introductory-tutorial): Dart/Flutter code for the Cardinal SDK introductory tutorial.
- [cardinal-dart-real-time-analysis-tutorial](https://github.com/icure/cardinal-dart-real-time-analysis-tutorial): Dart/Flutter code for the Cardinal real-time communication tutorial.
- [cardinal-introductory-tutorial](https://github.com/icure/cardinal-introductory-tutorial): Kotlin, Python and TypeScript code for the Cardinal SDK introductory tutorial.
- [cardinal-real-time-analysis-tutorial](https://github.com/icure/cardinal-real-time-analysis-tutorial): Kotlin, Python and TypeScript code for the Cardinal real-time communication tutorial.

</details>

<details>
<summary><b>Libraries</b> (12)</summary>

- [async-jackson-http-client](https://github.com/icure/async-jackson-http-client): Asynchronous reactive HTTP client for Kotlin, with Netty and Jackson.
- [charix](https://github.com/icure/charix): Serializable representation of KSP models, used by the code generation tools.
- [expo-kerberus](https://github.com/icure/expo-kerberus): Expo (React Native) wrapper for the Kerberus captcha.
- [expo-kryptom](https://github.com/icure/expo-kryptom): Expo native bridge for the Kryptom cryptography library.
- [hyperion-probes-dsl](https://github.com/icure/hyperion-probes-dsl): Kotlin DSL for monitoring probes: metrics, thresholds, and actions such as log or Jira.
- [Kerberus](https://github.com/icure/Kerberus): Kotlin Multiplatform proof-of-work captcha library, built on Kryptom.
- [kerberus-dart](https://github.com/icure/kerberus-dart): Dart port of the Kerberus proof-of-work captcha.
- [kerberus-swift](https://github.com/icure/kerberus-swift): Swift package for the Kerberus captcha.
- [krouch](https://github.com/icure/krouch): Reactive CouchDB client for Kotlin.
- [kryptom](https://github.com/icure/kryptom): Kotlin Multiplatform cryptography library: AES, RSA, HMAC, digests, secure random.
- [lzma-wasm](https://github.com/icure/lzma-wasm): LZMA2/XZ compression for browsers and Node.js (liblzma compiled to WebAssembly).
- [nitro-kryptom](https://github.com/icure/nitro-kryptom): React Native (Nitro module) cryptography library compatible with Kryptom.

</details>

<details>
<summary><b>Tools</b> (7)</summary>

- [icure-cli](https://github.com/icure/icure-cli): Kotlin command-line tool and interactive shell for iCure infrastructure maintenance.
- [icure-cli-public](https://github.com/icure/icure-cli-public): Command library behind the iCure CLI: deploy codes and insurances, manage users and healthcare parties.
- [icure-pre-commit](https://github.com/icure/icure-pre-commit): Shared pre-commit hooks and secret-detection scripts for iCure projects.
- [icure-reporting](https://github.com/icure/icure-reporting): @icure/reporting: interactive CLI with its own query language to query iCure data and export JSON/XLSX.
- [kmap](https://github.com/icure/kmap): KSP mapper generator for Kotlin, inspired by MapStruct.
- [kotlin-fhir-model-generator](https://github.com/icure/kotlin-fhir-model-generator): Generates a FHIR data model in Kotlin. Based on smart-on-fhir/fhir-parser.
- [ksp-json-processor](https://github.com/icure/ksp-json-processor): KSP processor that exports Kotlin declarations as JSON, used for SDK code generation.

</details>

<details>
<summary><b>Documentation</b> (3)</summary>

- [icure-legal-hub](https://github.com/icure/icure-legal-hub): All versions of iCure's legal documents: GTC, DPA, privacy, security policy, terms of use.
- [medtech-docs](https://github.com/icure/medtech-docs): Source of the iCure documentation site (Cardinal SDK, Cockpit, DXM), built with Docusaurus.
- [presentations](https://github.com/icure/presentations): Material for iCure talks and conferences.

</details>

<details>
<summary><b>Specific to Belgium</b> (8)</summary>

- [cardinal-prescription-angular](https://github.com/icure/cardinal-prescription-angular): Angular component for Belgian electronic prescriptions with SAM.
- [cardinal-prescription-react](https://github.com/icure/cardinal-prescription-react): React library for Belgian electronic prescriptions (SAM), plus Swiss medication search (medINDEX).
- [cardinal-prescription-svelte](https://github.com/icure/cardinal-prescription-svelte): Belgian e-prescription module in Svelte: SAM medication search, posology, sending through Recip-e.
- [custom-views-medispring](https://github.com/icure/custom-views-medispring): Signed external CouchDB views (design documents) for Medispring, for use with Kraken Cloud and Lite.
- [fhc-api](https://github.com/icure/fhc-api): TypeScript API client for the FHC.
- [freehealth-connector](https://github.com/icure/freehealth-connector): The FHC server: multi-user REST/JSON middleware for the Belgian eHealth platform and MyCareNet.
- [kmehr-module](https://github.com/icure/kmehr-module): Belgian eHealth backend module: KMEHR import/export and the SAM medication database. Runs standalone or inside Kraken Lite.
- [speciality-forms](https://github.com/icure/speciality-forms): Sample medical forms in the @icure/form format, organised by speciality (mostly French and Dutch).

</details>

## Cardinal
[Cardinal](https://cardinalsdk.com/) is our secure backend-as-a-service for health-tech. Whether you are building medical AI, medical devices, electronic health records (EHR), patient-doctor apps or interoperability solutions, Cardinal takes care of your data security, scalability and compliance, so you can focus on your business logic, AI and user interface.

Cardinal is:
* **Secure by design**: end-to-end encryption and zero-trust architecture, so that you and your users keep full control of the data.
* **Compliant**: ISO 27001:2022, HDS and ISO 13485 certified, ready for GDPR, MDR and NIS-2.
* **Interoperable**: built-in FHIR support and a Data Exchange Module (DXM) covering FHIR, OMOP and IHE standards.
* **Multiplatform**: SDKs for TypeScript, React Native, Python, Android Kotlin, Java, Swift, Flutter/Dart, Kotlin Multiplatform and Embedded C.
* **Deployable anywhere**: cloud, on-premises or hybrid, with data residency to meet local regulations.
* **Open source friendly**: most of our code is open and available right here.

Today, **3K+ doctors and 4M+ patients** medical data are already managed and secured on Cardinal Backend.

### Getting started with Cardinal
You can start using Cardinal by creating a free account on the [Cockpit](https://cockpit.icure.dev/), or jump straight into the [technical documentation](https://docs.icure.com/) to explore the SDKs, modules, quickstarts and boilerplate apps.

### Cardinal repositories
Most of the Cardinal projects powering Cardinal are open source and available here. The stack is mainly composed of:

1. **The Cardinal Backend**, the core of the platform, also known as the Kraken (Kotlin Reactive Backend). It is composed of several modules:
   * [Kraken Lite](https://github.com/icure/kraken-lite/): the open source version of the Kraken.
   * [Kraken Kmehr module](https://github.com/icure/kmehr-module/): a module that handles import and export of Kmehr formats for the Belgian market, as well as the SAM medication database.

2. **The Cardinal SDK**, a single multiplatform SDK designed for web, mobile, server and desktop developers:
   * [Cardinal SDK](https://github.com/icure/cardinal-sdk), distributed on:
     * [Maven Central](https://mvnrepository.com/artifact/com.icure/cardinal-sdk) for Kotlin and Java developers.
     * [npm](https://www.npmjs.com/package/@icure/cardinal-sdk) for JavaScript, TypeScript, React and React Native developers.
     * [pub.dev](https://pub.dev/packages/cardinal_sdk) for Dart and Flutter developers.
     * [PyPi](https://pypi.org/project/cardinal-sdk) for Python developers.
    
## Freehealth Connector (FHC)
The [Freehealth Connector](https://icure.com/en/products/cardinal-free-health-connector/) (FHC) is our open-source connector to the Belgian eHealth platform and MyCareNet. Your software calls a simple REST/JSON API, and the FHC builds, signs, encrypts and sends the messages for you.

It covers, among others:
* **Prescriptions**: Recip-e.
* **Insurance and billing**: insurability, eFact, eAttest, Chapter IV and eAgreement through MyCareNet.
* **Data exchange**: eHealthBox, hubs, Vaccinnet, patient consent and therapeutic links.

Repositories and documentation:
* [Freehealth Connector](https://github.com/icure/freehealth-connector): the server.
* [fhc-api](https://github.com/icure/fhc-api): the TypeScript client.
* [Documentation](https://github.com/icure/freehealth-connector/blob/HEAD/docs/README.md): installation guide and API reference.

## Other open-source project
   * [Kryptom](https://github.com/icure/kryptom/): a simple and efficient Kotlin multiplatform encryption library integrated with the system preferred encryption libraries.
   * [Kerberus](https://github.com/icure/kerberus/): a Kotlin Multiplatform proof-of-work captcha library, inspired by mCaptcha and built on top of Kryptom. Available on [Maven Central](https://central.sonatype.com/artifact/com.icure/kerberus), with wrappers for [Swift](https://github.com/icure/kerberus-swift), [Expo](https://github.com/icure/expo-kerberus) and [Dart](https://github.com/icure/kerberus-dart).
   * [Krouch](https://github.com/icure/krouch/): a reactive CouchDB client in Kotlin.
