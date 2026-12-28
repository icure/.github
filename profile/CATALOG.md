# iCure repository catalog

The public repositories of iCure, grouped by type. Archived repositories are not listed. Repositories tagged `internal` support other projects and are listed here for reference.

[Back to the iCure page](https://github.com/icure)

**By type:** [Backends](#backends) · [SDKs and API clients](#sdks-and-api-clients) · [APIs](#apis) · [UI components](#ui-components) · [Templates](#templates) · [Sample apps](#sample-apps) · [Tutorials](#tutorials) · [Libraries](#libraries) · [Tools](#tools) · [Documentation](#documentation) · [Legacy](#legacy) · [Third-party projects](#third-party-projects)

**By product:** [Freehealth Connector (FHC)](#freehealth-connector-fhc)

**By country:** [Belgium](#belgium) · [Switzerland](#switzerland)

## Backends

| Repository | Description | Tags |
|---|---|---|
| [kraken-lite](https://github.com/icure/kraken-lite) | Open-source, locally installable version of the Kraken, the Cardinal SDK backend. Syncs through CouchDB replication. | `backend` `kraken` `cardinal` `kotlin` |
| [kmehr-module](https://github.com/icure/kmehr-module) | Belgian eHealth backend module: KMEHR import/export and the SAM medication database. Runs standalone or inside Kraken Lite. | `backend` `belgium` `kraken` `cardinal` `kmehr` `sam` `kotlin` |
| [kraken-common](https://github.com/icure/kraken-common) | Shared core of the Kraken (Cardinal backend): domain, DAO, logic, services. Used as a submodule by the cloud and open-source versions; does not compile alone. | `backend` `kraken` `cardinal` `kotlin` |
| [kraken-builtin-views](https://github.com/icure/kraken-builtin-views) | Built-in CouchDB views used by the Kraken, organised by entity. | `backend` `kraken` `couchdb` `javascript` |
| [kraken-websocket-common](https://github.com/icure/kraken-websocket-common) | Shared WebSocket operation classes for Kraken services. | `backend` `kraken` `kotlin` |
| [custom-views-medispring](https://github.com/icure/custom-views-medispring) | Signed external CouchDB views (design documents) for Medispring, for use with Kraken Cloud and Lite. | `backend` `belgium` `kraken` `couchdb` `javascript` `internal` |

## SDKs and API clients

| Repository | Description | Tags |
|---|---|---|
| [cardinal-sdk](https://github.com/icure/cardinal-sdk) | The Cardinal SDK: Kotlin Multiplatform code base with Python and Dart wrappers and an MCP server. | `sdk` `cardinal` `kotlin-multiplatform` `typescript` `python` `dart` |
| [cardinal-sdk-dart-support-lib-pod](https://github.com/icure/cardinal-sdk-dart-support-lib-pod) | CocoaPod with the iOS support library of the Cardinal Dart SDK. Not for direct use. | `sdk` `cardinal` `dart` `ios` `internal` |

## APIs

| Repository | Description | Tags |
|---|---|---|
| [cardinal-bridge](https://github.com/icure/cardinal-bridge) | Kotlin server that reads and decrypts Cardinal data. Safe for reading only. | `api` `cardinal` `kotlin` |

## Freehealth Connector (FHC)

Open-source connector that gives software vendors a simple REST/JSON API to the Belgian eHealth services and MyCareNet.

| Repository | Description | Tags |
|---|---|---|
| [freehealth-connector](https://github.com/icure/freehealth-connector) | The FHC server: multi-user REST/JSON middleware for the Belgian eHealth platform and MyCareNet. | `api` `belgium` `freehealth-connector` `kotlin` `java` |
| [fhc-api](https://github.com/icure/fhc-api) | TypeScript API client for the FHC. | `sdk` `belgium` `freehealth-connector` `typescript` |

Used by: [cardinal-prescription-react](https://github.com/icure/cardinal-prescription-react), [cardinal-prescription-angular](https://github.com/icure/cardinal-prescription-angular), [cardinal-prescription-svelte](https://github.com/icure/cardinal-prescription-svelte).

## UI components

| Repository | Description | Tags |
|---|---|---|
| [cardinal-prescription-react](https://github.com/icure/cardinal-prescription-react) | React library for Belgian electronic prescriptions (SAM), plus Swiss medication search (medINDEX). | `ui-component` `belgium` `switzerland` `cardinal` `e-prescription` `sam` `react` `typescript` |
| [cardinal-prescription-angular](https://github.com/icure/cardinal-prescription-angular) | Angular component for Belgian electronic prescriptions with SAM. | `ui-component` `belgium` `switzerland` `cardinal` `e-prescription` `sam` `angular` `typescript` |
| [cardinal-prescription-svelte](https://github.com/icure/cardinal-prescription-svelte) | Belgian e-prescription module in Svelte: SAM medication search, posology, sending through Recip-e. | `ui-component` `belgium` `switzerland` `cardinal` `e-prescription` `sam` `svelte` `typescript` |
| [icure-form](https://github.com/icure/icure-form) | @icure/form: web framework, built on Lit, to create, fill in and display medical forms. | `ui-component` `medical-forms` `typescript` `lit` |
| [icure-editor](https://github.com/icure/icure-editor) | @icure/editor: paginated, template-aware document editor for React, built on ProseMirror. | `ui-component` `document-editor` `react` `typescript` |

## Templates

| Repository | Description | Tags |
|---|---|---|
| [cardinal-sdk-react-js-template](https://github.com/icure/cardinal-sdk-react-js-template) | Vite + React + TypeScript starter for the Cardinal SDK, with login flow included. | `template` `cardinal` `react` `typescript` |
| [cardinal-sdk-expo-boilerplate](https://github.com/icure/cardinal-sdk-expo-boilerplate) | React Native (Expo) starter for the Cardinal SDK. | `template` `cardinal` `react-native` `expo` `typescript` |
| [cardinal-sdk-flutter-boilerplate](https://github.com/icure/cardinal-sdk-flutter-boilerplate) | Starter Flutter app showing basic Cardinal SDK usage. | `template` `cardinal` `dart` `flutter` |
| [cardinal-sdk-compose-multiplatform-boilerplate](https://github.com/icure/cardinal-sdk-compose-multiplatform-boilerplate) | Compose Multiplatform starter (Android, iOS, desktop) for the Cardinal SDK. | `template` `cardinal` `kotlin-multiplatform` `compose-multiplatform` |
| [icure-sdk-python-boilerplate-app-template](https://github.com/icure/icure-sdk-python-boilerplate-app-template) | Python back-end starter for Cardinal. | `template` `cardinal` `python` |
| [speciality-forms](https://github.com/icure/speciality-forms) | Sample medical forms in the @icure/form format, organised by speciality (mostly French and Dutch). | `template` `belgium` `switzerland` `medical-forms` `json` |

## Sample apps

| Repository | Description | Tags |
|---|---|---|
| [icure-ehr-lite-doctor-app](https://github.com/icure/icure-ehr-lite-doctor-app) | PetraCare: sample web app for doctors, with patients, consultations and prescriptions, on the Cardinal SDK. | `app` `cardinal` `ehr` `typescript` `react` |

## Tutorials

| Repository | Description | Tags |
|---|---|---|
| [cardinal-introductory-tutorial](https://github.com/icure/cardinal-introductory-tutorial) | Kotlin, Python and TypeScript code for the Cardinal SDK introductory tutorial. | `tutorial` `cardinal` `kotlin` `python` `typescript` |
| [cardinal-real-time-analysis-tutorial](https://github.com/icure/cardinal-real-time-analysis-tutorial) | Kotlin, Python and TypeScript code for the Cardinal real-time communication tutorial. | `tutorial` `cardinal` `kotlin` `python` `typescript` |
| [cardinal-dart-introductory-tutorial](https://github.com/icure/cardinal-dart-introductory-tutorial) | Dart/Flutter code for the Cardinal SDK introductory tutorial. | `tutorial` `cardinal` `dart` `flutter` |
| [cardinal-dart-real-time-analysis-tutorial](https://github.com/icure/cardinal-dart-real-time-analysis-tutorial) | Dart/Flutter code for the Cardinal real-time communication tutorial. | `tutorial` `cardinal` `dart` `flutter` |

## Libraries

| Repository | Description | Tags |
|---|---|---|
| [kryptom](https://github.com/icure/kryptom) | Kotlin Multiplatform cryptography library: AES, RSA, HMAC, digests, secure random. | `library` `kryptom` `kotlin-multiplatform` |
| [expo-kryptom](https://github.com/icure/expo-kryptom) | Expo native bridge for the Kryptom cryptography library. | `library` `kryptom` `react-native` `expo` |
| [nitro-kryptom](https://github.com/icure/nitro-kryptom) | React Native (Nitro module) cryptography library compatible with Kryptom. | `library` `kryptom` `react-native` |
| [Kerberus](https://github.com/icure/Kerberus) | Kotlin Multiplatform proof-of-work captcha library, built on Kryptom. | `library` `kerberus` `kotlin-multiplatform` |
| [expo-kerberus](https://github.com/icure/expo-kerberus) | Expo (React Native) wrapper for the Kerberus captcha. | `library` `kerberus` `react-native` `expo` |
| [kerberus-swift](https://github.com/icure/kerberus-swift) | Swift package for the Kerberus captcha. | `library` `kerberus` `swift` |
| [kerberus-dart](https://github.com/icure/kerberus-dart) | Dart port of the Kerberus proof-of-work captcha. | `library` `kerberus` `dart` |
| [krouch](https://github.com/icure/krouch) | Reactive CouchDB client for Kotlin. | `library` `couchdb` `kotlin` |
| [async-jackson-http-client](https://github.com/icure/async-jackson-http-client) | Asynchronous reactive HTTP client for Kotlin, with Netty and Jackson. | `library` `http-client` `kotlin` |
| [lzma-wasm](https://github.com/icure/lzma-wasm) | LZMA2/XZ compression for browsers and Node.js (liblzma compiled to WebAssembly). | `library` `compression` `webassembly` `javascript` |
| [hyperion-probes-dsl](https://github.com/icure/hyperion-probes-dsl) | Kotlin DSL for monitoring probes: metrics, thresholds, and actions such as log or Jira. | `library` `monitoring` `kotlin` |
| [charix](https://github.com/icure/charix) | Serializable representation of KSP models, used by the code generation tools. | `library` `code-generation` `kotlin` |

## Tools

| Repository | Description | Tags |
|---|---|---|
| [icure-cli](https://github.com/icure/icure-cli) | Kotlin command-line tool and interactive shell for iCure infrastructure maintenance. | `tool` `kraken` `cli` `kotlin` |
| [icure-cli-public](https://github.com/icure/icure-cli-public) | Command library behind the iCure CLI: deploy codes and insurances, manage users and healthcare parties. | `tool` `kraken` `cli` `kotlin` |
| [icure-reporting](https://github.com/icure/icure-reporting) | @icure/reporting: interactive CLI with its own query language to query iCure data and export JSON/XLSX. | `tool` `kraken` `cli` `reporting` `typescript` |
| [kotlin-fhir-model-generator](https://github.com/icure/kotlin-fhir-model-generator) | Generates a FHIR data model in Kotlin. Based on smart-on-fhir/fhir-parser. | `tool` `fhir` `code-generation` `kotlin` |
| [ksp-json-processor](https://github.com/icure/ksp-json-processor) | KSP processor that exports Kotlin declarations as JSON, used for SDK code generation. | `tool` `code-generation` `kotlin` |
| [kmap](https://github.com/icure/kmap) | KSP mapper generator for Kotlin, inspired by MapStruct. | `tool` `code-generation` `kotlin` |
| [icure-pre-commit](https://github.com/icure/icure-pre-commit) | Shared pre-commit hooks and secret-detection scripts for iCure projects. | `tool` `security` `python` |

## Documentation

| Repository | Description | Tags |
|---|---|---|
| [medtech-docs](https://github.com/icure/medtech-docs) | Source of the iCure documentation site (Cardinal SDK, Cockpit, DXM), built with Docusaurus. | `docs` `cardinal` `docusaurus` |
| [presentations](https://github.com/icure/presentations) | Material for iCure talks and conferences. | `docs` `cardinal` |
| [icure-legal-hub](https://github.com/icure/icure-legal-hub) | All versions of iCure's legal documents: GTC, DPA, privacy, security policy, terms of use. | `docs` `legal` `internal` |

## Legacy

Replaced or no longer actively developed. Not recommended for new projects.

| Repository | Description | Tags |
|---|---|---|
| [icure-typescript-sdk](https://github.com/icure/icure-typescript-sdk) | Previous TypeScript client for the iCure API. For new projects, use cardinal-sdk. | `sdk` `kraken` `typescript` `legacy` |
| [icure-frontend](https://github.com/icure/icure-frontend) | Previous web reference front end for iCure, built with Polymer. | `app` `kraken` `ehr` `javascript` `polymer` `legacy` |
| [icure-scan](https://github.com/icure/icure-scan) | React Native app to view or import scans in an iCure patient file. | `app` `kraken` `document-scan` `react-native` `javascript` `legacy` |
| [icure-medical-device-react-native-app-tutorial](https://github.com/icure/icure-medical-device-react-native-app-tutorial) | Petra: sample React Native app for patients (menstrual cycle tracking), on the previous MedTech TypeScript SDK. | `tutorial` `medtech` `typescript` `react-native` `legacy` |

## Third-party projects

Copies of projects that come from outside iCure. Please see the original project for its documentation and support.

| Repository | Description | Tags |
|---|---|---|
| [laboResultVisualizationAPI](https://github.com/icure/laboResultVisualizationAPI) | REST API that validates FHIR lab results and renders them as HTML. | `api` `belgium` `fhir` `kotlin` `third-party` |
| [Calendar](https://github.com/icure/Calendar) | Calendar library for Android and Compose Multiplatform. | `ui-component` `calendar` `compose-multiplatform` `kotlin-multiplatform` `third-party` |
| [EasyQRScan](https://github.com/icure/EasyQRScan) | QR code scanner for Compose Multiplatform. | `ui-component` `qr-code` `compose-multiplatform` `kotlin-multiplatform` `third-party` |
| [app-datepicker](https://github.com/icure/app-datepicker) | Material Design datepicker web component, built with Lit. | `ui-component` `calendar` `typescript` `lit` `third-party` |
| [kotlin-json-patch](https://github.com/icure/kotlin-json-patch) | JSON Patch (RFC 6902) in pure Kotlin. | `library` `json-patch` `kotlin-multiplatform` `third-party` |
| [typescriptpoet](https://github.com/icure/typescriptpoet) | Kotlin/Java API that generates TypeScript source files. | `library` `code-generation` `kotlin` `third-party` |
| [swiftpoet](https://github.com/icure/swiftpoet) | Kotlin/Java API that generates Swift source files. | `library` `code-generation` `kotlin` `third-party` |
| [ktor](https://github.com/icure/ktor) | Kotlin framework for web clients and servers, with an iCure change for ES module support. | `library` `http-client` `kotlin-multiplatform` `third-party` |
| [nodemod](https://github.com/icure/nodemod) | Small TypeScript calendar and UTC date modules used by app-datepicker. | `library` `calendar` `typescript` `third-party` |
| [mapstruct](https://github.com/icure/mapstruct) | Annotation processor that generates Java bean mappers. | `library` `code-generation` `java` `third-party` |
| [react-native-aes](https://github.com/icure/react-native-aes) | Native AES encryption for React Native. | `library` `cryptography` `react-native` `third-party` |
| [react-native-rsa-native](https://github.com/icure/react-native-rsa-native) | Native RSA encryption and signing for React Native. | `library` `cryptography` `react-native` `third-party` |
| [shr-grammar](https://github.com/icure/shr-grammar) | ANTLR4 grammar for the Standard Health Record (SHR) text format. | `library` `united-states` `health-records` `antlr` `java` `third-party` |
| [DefinitelyTyped](https://github.com/icure/DefinitelyTyped) | Community TypeScript type definitions. | `library` `typescript` `third-party` |
| [laboResultVisualization](https://github.com/icure/laboResultVisualization) | Java command-line tool that renders Belgian FHIR lab reports as HTML. | `tool` `belgium` `fhir` `cli` `java` `third-party` |
| [couchdb](https://github.com/icure/couchdb) | Apache CouchDB database. | `infrastructure` `couchdb` `erlang` `third-party` |
| [couchdb-helm](https://github.com/icure/couchdb-helm) | Helm chart for Apache CouchDB. | `infrastructure` `couchdb` `helm` `kubernetes` `third-party` |
| [helm-charts](https://github.com/icure/helm-charts) | Helm charts for the Elastic Stack. | `infrastructure` `elastic` `helm` `kubernetes` `third-party` |
| [fake-smtp-server](https://github.com/icure/fake-smtp-server) | Test SMTP server that keeps emails in memory and shows them in a web UI. | `infrastructure` `testing` `java` `third-party` |
| [hugo-theme-learn](https://github.com/icure/hugo-theme-learn) | "Learn" documentation theme for Hugo. | `docs` `hugo` `third-party` |

## Belgium

- [freehealth-connector](https://github.com/icure/freehealth-connector)
- [laboResultVisualizationAPI](https://github.com/icure/laboResultVisualizationAPI)
- [fhc-api](https://github.com/icure/fhc-api)
- [kmehr-module](https://github.com/icure/kmehr-module)
- [custom-views-medispring](https://github.com/icure/custom-views-medispring)
- [cardinal-prescription-react](https://github.com/icure/cardinal-prescription-react)
- [cardinal-prescription-angular](https://github.com/icure/cardinal-prescription-angular)
- [cardinal-prescription-svelte](https://github.com/icure/cardinal-prescription-svelte)
- [speciality-forms](https://github.com/icure/speciality-forms)
- [laboResultVisualization](https://github.com/icure/laboResultVisualization)

## Switzerland

- [cardinal-prescription-react](https://github.com/icure/cardinal-prescription-react)
- [cardinal-prescription-angular](https://github.com/icure/cardinal-prescription-angular)
- [cardinal-prescription-svelte](https://github.com/icure/cardinal-prescription-svelte)
- [speciality-forms](https://github.com/icure/speciality-forms)
