<img align="right" width="250" height="47" src="media/Gematik_Logo_Flag.png"/> <br/>

# Release Notes stage-public

## Release 2.11.0
- compatible with DEMIS-Development-Cluster 5.16.1
- upgraded package for disease to version 6.3.1
- upgraded package for pathogen to version 6.3.0

## Release 2.10.0
- compatible with DEMIS-Development-Cluster 5.16.1
- upgraded services:
  - pdf-gen
  - notification-gateway
  - notification-processing-service
  - notification-routing-service
  - fhir-ui-data-model-translation-service
  - lifecycle-validation-service
  - portal-pathogen
- activate FEATURE_FLAG_WITHOUT_DATE_FIELDS_7_3, FEATURE_FLAG_NOTIFICATIONS_7_3, FEATURE_FLAG_FOLLOW_UP_7_3, FEATURE_FLAG_NON_NOMINAL_NOTIFICATION to enable new features for §7.3 notifications
- activate FEATURE_FLAG_PDF_SECOND_PAGE_DEFAULT_VALUE to enables default value for birthdate, postal code and lab order id in pdf second page
- activate FEATURE_FLAG_BED_PDF_ADAPTATION to enable new bedoccupancy pdf layout
- activate FEATURE_FLAG_FILTER_INVALID_XML_CODEPOINTS to enable pre-encryption filtering of invalid XML code points
- activate FEATURE_FLAG_DEFAULT_COUNTRY_FOR_ROUTING, so if no country is specified in the addresses of an affected person, Germany shall be assumed as the default country.
- activate FEATURE_FLAG_FILTERABLE_PATHOGEN to enable the new filterable select from portal-core for previous select- and autocomplete-fields
  
## Release 2.9.2
- compatible with DEMIS-Development-Cluster 5.16.1
- upgraded services:
  - igs-service
  - gateway-igs
  - ars-service
  - surveillance-pseudonymization-service
  - secure-message-gateway
  - bulk-inbound-service
  - waf-service

## Release 2.9.1
- upgraded ARE services
- upgraded report-processing-service

## Release 2.9.0
- compatible with DEMIS-Development-Cluster 5.16.1
- upgraded services:
  - hospital-location-service
  - fhir-storage-service
  - pseudonymization-service
  - destination-lookup-service
  - package-registry
  - certificate-update-service
  - keycloak-user-purger
- activate FEATURE_FLAG_BED_INPUT_TEXTS to make input texts in the bedoccupancy portal accessibility conform
- activate FEATURE_FLAG_IGS_FUTS_STATIC_RESOURCE_URLS to optimize the value set query in the igs portal

## Release 2.8.0
- compatible with DEMIS-Development-Cluster 5.16.1
- upgraded validation-service to version 3.0.0

## Release 2.7.0
- compatible with DEMIS-Development-Cluster 5.16.1
- upgraded package for disease to version 6.2.12
- activated feature flag FEATURE_FLAG_ABSTRACT_PROFILE_VALIDATION to prevent usage of abstract profiles for notifications

## Release 2.6.0
- compatible with DEMIS-Development-Cluster 5.16.1
- update kc-management to individual add specific configurations

## Release 2.5.0
- compatible with DEMIS-Development-Cluster 5.15.3
- upgraded service versions for:
  - portal-disease
  - portal-pathogen
  - portal-igs
  - portal-shell
- activated feature flag FEATURE_FLAG_CORE_SIDENAV for new a11y compliant side navigation to pathogen portal

## Release 2.4.1
- compatible with DEMIS-Development-Cluster 5.15.3
- added environment variable UseBASE64Intrinsics to keycloak to disable the Base64 intrinsic entirely

## Release 2.4.0
- compatible with DEMIS-Development-Cluster 5.14.0
- extended default lifetime of initial notification id in destination-log-service from 30 to 180 days
- removed support of profile versions 5.X.X on disease, pathogen and bedoccupancy services, only profile versions 6.X.X are supported now
  - endpoints /reports/bedoccupancy/v5/fhir/, /notifications/disease/v5/fhir/, /notifications/pathogen/v5/fhir/ are removed

## Release 2.3.0
- compatible with DEMIS-Development-Cluster 5.14.0
- enabled ARS-Sentinels

## Release 2.2.1
- compatible with DEMIS-Development-Cluster 5.14.0
- updated are services

## Release 2.2.0
- compatible with DEMIS-Development-Cluster 5.14.0
- updated service versions:
  - futs
  - portal-bedoccupancy
  - portal-disease
  - portal-igs
  - portal-pathogen
  - portal-shell
  - validation-service
- removed several old feature flags
- activated FEATURE_FLAG_REFERENCE_PROFILE_VALIDATION for validation-service to enable validation of profile reference

## Release 2.1.0
- compatible with DEMIS-Development-Cluster 5.14.0
- updated deployment-strategy from update to rolling for policies and network-rules to avoid downtime during updates
- added ars-profile-snapshot 1.2.0
- added kc-management for keycloak management and configuration

## Release 2.0.0
- compatible with DEMIS-Development-Cluster 5.13.0
- update contributing.md with new information about the versioning of this repository
- upgrade of infrastructure components:
  - kind to version 1.36.4
  - istio to version 1.31.1
  - kiali to version 2.27.0
  - jaeger to version 2.22.0
  - grafana to version 13.0.9
  - prometheus to version 29.33.0
  - kyverno to version 3.9.1
  - kyverno policy reporter to version 3.10.0
- also upgraded
  - postgres
  - pgbouncer
  - redis
  - object-storage-service
  - network-rules
  - istio-policies
- activated otlp endpoint on otlp.ingress.local for otel-collector to receive traces from outside the cluster
#### Breaking:
- helm repository reference has changed to use HELM_REPOSITORY_CONFIG of the system (typically found on ~/.config/helm/repositories.yaml or check by `helm env HELM_REPOSITORY_CONFIG`)
  - please follow the instructions on https://github.com/gematik/DEMIS-Development-Cluster/blob/main/.github/README.md#optional-use-the-helm-repositoriesyaml to set up current system
  - old behavior is supported by setting up module configurations `helm_repository_source = "url`
  - get ensure all credentials in HELM_REPOSITORY_CONFIG are correctly otherwise update of helm repositories will fail

## Release 1.32.0
- compatible with DEMIS-Development-Cluster 5.12.0
- upgraded service versions:
    - notification-gateway
    - notification-routing-service
    - portal-disease
    - portal-pathogen
    - portal-bedoccupancy
    - portal-shell
    - certificate-update-service
- enabled feature flag FEATURE_FLAG_PERMISSION_CHECK_ENABLED for permission check based on routing

## Release 1.31.1
- compatible with DEMIS-Development-Cluster 5.12.0
- fixed version handling for DocumentReference in IGS-Gateway
- removed feature flag FEATURE_FLAG_INDIVIDUAL_PSEUDONYM for surveillance pseudonymization service

## Release 1.31.0
- Article 7 of the Act on the Further Development of Pharmacy Supply (ApoVWG) amends Section 6(1) of the Protection against Infection Act (IfSG) effective July 2, 2026. COVID is no longer subject to mandatory reporting, effective immediately; consequently, the requirement has been removed from the reporting portal.

## Release 1.30.1
- compatible with DEMIS-Development-Cluster 5.12.0
- updated service versions:
  - are-gateway
  - are-notification-processing-service
  - portal-are

## Release 1.30.0
- compatible with DEMIS-Development-Cluster 5.12.0
- enabled ARS and ARS-Bulk
- updated to IGS Profile 5.0.1

## Release 1.29.1
- compatible with DEMIS-Development-Cluster 5.12.0
- updated service versions:
  - validation-services in namespaces demis and are
  - pdfgen-service
  - portal-bedoccupancy
  - portal-disease
  - portal-pathogen
  - portal-igs
  - portal-shell
  - hospital-location-service
  - notification-processing-service
- updated INeK list
- usability and accessibility improvements in portal-services


## Release 1.29.0
- compatible with DEMIS-Development-Cluster 5.12.0
- enabled removal of input placeholder text for portals that are not select or autocomplete fields
- enabled validation for facility input fields (contracted laboratory and workplace) in the disease questionnaire
- enabled deletion of packages from the package registry after the TTL expires
- add dmz namespace

## Release 1.28.0
- compatible with DEMIS-Development-Cluster 5.11.0
- updated services:
    - futs
    - lifecycle-validation-service
    - notification-processing-service
    - notification-routing-service
    - pdfgen-service
    - report-processing-service
- improvements of PDF generation

## Release 1.27.0
- compatible with DEMIS-Development-Cluster 5.11.0
- updated portal versions and notification-gateway
- updated kyverno-policies and kubernetes-network-policies

## Release 1.26.2
- compatible with DEMIS-Development-Cluster 5.11.0
- changed disease package to version 6.2.11

## Release 1.26.1
- compatible with DEMIS-Development-Cluster 5.11.0
- changed pathogen package to version 6.2.10

## Release 1.26.0
- compatible with DEMIS-Development-Cluster 5.11.0
- removed futs and validation-service core from demis
- external routing configuration is required now
- replaced minio by object-storage-service (new S3 on SeaweedFS)

## Release 1.25.0
- compatible with DEMIS-Development-Cluster 5.10.0
- modernized infrastructure
  - upgraded istio to version 1.30.2
  - upgraded kiali to version 2.17.0
  - upgraded jaeger to version 2.19.0
  - upgraded grafana to version 13.0.2
  - upgraded prometheus to version 29.12.0
  - upgraded trivy to version 0.32.0
  - upgraded kyverno to version 3.8.1
  - upgraded kyverno policy reporter to version 3.7.4

## Release 1.24.0
- compatible with DEMIS-Development-Cluster 5.9.0
- fetaures:
  - deactivated sormas notification support

## Release 1.23.0
- compatible with DEMIS-Development-Cluster 5.9.0
- features:
  - activated new indentation for portal disease
  - activated validation of uuids for initial notification ids in portal pathogen

## Release 1.22.0
- compatible with DEMIS-Development-Cluster 5.9.0
- Update ARE Services
- Activated external routing configuration

## Release 1.21.0
- compatible with DEMIS-Development-Cluster 5.9.0
- updated service versions
- features:
    - activated new feature flag FEATURE_FLAG_REMOVABLE_ANALYT for deleting the analyt from the notification on portal pathogen
    - activated new feature flag FEATURE_FLAG_NEW_ERROR_MESSAGE_FOR_FAILED_ROUTING for deliver new error messages from notification-routing-service and notification-processing-service

## Release 1.20.0
- compatible with DEMIS-Development-Cluster 5.9.0
- updated service versions
- add Workaround for are Service-Images from DockerHub

## Release 1.19.1
- compatible with DEMIS-Development-Cluster 5.9.0
- removed double validation for validation-services:
  - validation-service-core
  - validation-service-disease
  - validation-service-pathogen
  - validation-service-bedoccupancy
  - validation-service-ars

## Release 1.19.0
- compatible with DEMIS-Development-Cluster 5.9.0
- updated service versions (including validation-service)
- updated package versions for pathogen, disease and bedoccupancy to 6.2.9
- package has to be defined in profiles section of futs and validation-service of active-versions.yaml

## Release 1.18.0
- compatible with DEMIS-Development-Cluster 5.8.0
- integrated kubernetes-network-policies
- updated kyverno-policies
- enabled feature flags to change behavior of istio peer auhentication and authorization policies
- updated portal versions

## Release 1.17.0
- compatible with DEMIS-Development-Cluster 5.8.0
- split of validation-service-core and futs-core into separate instances for bedoccupancy, disease and pathogen

## Release 1.16.2
- compatible with DEMIS-Development-Cluster 5.7.0
- updated service versions
- upgraded keycloak to 26.5.3 and stage-configuration-data version

## Release 1.16.1
- compatible with DEMIS-Development-Cluster 5.7.0
- updated service versions

## Release 1.16.0
- compatible with DEMIS-Development-Cluster 5.7.0
- updated ARE Versions to first Major Release
- enabled ARE validation and enrichtent Features
- modernized infrastructure
  - upgraded kind to version 1.34.3
  - upgraded istio to version 1.29.2
  - upgraded kiali to version 2.24.0
  - upgraded jaeger to version 2.17.0
  - upgraded grafana to version 12.4.2
  - upgraded prometheus to version 29.1.0
- activated native sidecar usage for istio-proxies
- upgraded istio policies version
- upgraded network rules version
- upgraded keycloak and stage-configuration-data version
- activated new login themes for keycloak
- activated feature flags for ARE-Onboarding
- added network-rules for ARE-Services

## Release 1.15.1
- compatible with DEMIS-Development-Cluster 5.4.0
- updated service versions
- removed feature flags around lifecycle management in lifecycle-validation-service
- optimized RKI excerpt creation in notification-processing-service
- updated main profile snapshot versions to 6.2.6 for validation-service and fhir-ui-data-model-translation-service
- updated double validation profile snapshot fallback version to 5.4.1

## Release 1.15.0
- Compatible with DEMIS-Development-Cluster 5.4.0
- Added are-services
- updated service versions

## Release 1.14.0
- Compatible with DEMIS-Development-Cluster 5.4.0
- updated service versions
- improved accessibility
- enabled mixed follow-up notifications for §7.1 and §6.1 notifications

## Release 1.13.1
- updated test-certificates

## Release 1.13.0
- Compatible with DEMIS-Development-Cluster 5.4.0
- activated §7.1 follow-up notifications for §7.1 notifications
- activated §6.1 follow-up notifications for §6.1 notifications
- allowed external access to dls

## Release 1.12.2
- Compatible with DEMIS-Development-Cluster 5.4.0
- updated service versions

## Release 1.12.1
- Compatible with DEMIS-Development-Cluster 5.4.0
- removed Feature Flag NEW_API_EDNPOINTS
- updating services with new libraries and base images

## Release 1.12.0
- Compatible with DEMIS-Development-Cluster 5.3.1
- activated features:
  - strict check of code membership in valuesets despite a fragmented code system
  - designation uses when outputting code displays from FUTS
  - second page (QR code) for disease PDF
  - new gender handling in pdf generation
  - forwarding of standard code system versions to the gateway

## Release 1.11.2
- Compatible with DEMIS-Development-Cluster 5.2.0
- updated service versions
- activated outline design for inputs on portal-disease

## Release 1.11.1
- Compatible with DEMIS-Development-Cluster 5.2.0
- updated libraries and operating system in some services
- Bugfixes in PDF Generation

## Release 1.11.0
- Compatible with DEMIS-Development-Cluster 5.2.0
- Activated the new service [package-registry](https://github.com/gematik/DEMIS-package-registry)

  - futs and validation services now use the package-registry to retrieve their fhir packages
  - the package-registry loads its fhir packages from the configured source registry in [demis/config_options.tfvars](demis/config_options.tfvars) and needs the respective internet access to do so. If you run the cluster behind a firewall you may need to allow these connections.

## Release 1.10.1
- Compatible with DEMIS-Development-Cluster 5.2.0
- updated service versions
- activated fhir path validation in lifecycle validation service

## Release 1.10.0
- Compatible with DEMIS-Development-Cluster 5.1.0
- Updated Infrastructure- and Service-Versions
- Activated accessibility for startpage
- Activated new header and footer in portal

## Release 1.9.4
- Compatible with DEMIS-Development-Cluster 4.4.1
- Updated Service-Versions

## Release 1.9.3
- Compatible with DEMIS-Development-Cluster 4.4.1
- Updated Service-Versions

## Release 1.9.2
- Compatible with DEMIS-Development-Cluster 4.4.1
- Updated Service-Versions

## Release 1.9.1
- Compatible with DEMIS-Development-Cluster 4.4.0
- Updated Service-Versions
- transfer postgres from bitnami source to postgres source (pvcs are not compatible. pv and pvc recreation is required )

## Release 1.9.0
- Compatible with DEMIS-Development-Cluster 4.4.0
- Activate Token-Exchange/PS-Authentication
- Updated Service-Versions
- Activated new IGS profile Version 4.0.2
- Reduce istio sidecar resource requests and limits

## Release 1.8.0
- Made compatible with DEMIS-Development-Cluster 4.4.0
- Updated Service-Versions
- Activated new profile Version 6.1.7
- Added ARE modul (EKM3)

## Release 1.7.1
- Made compatible with DEMIS-Development-Cluster 4.3.0

## Release 1.7.0
- Updated Service-Versions of postgres, CES and PDFGEN
- Updated ARS-Service and enabled Surveillance-Pseudonym-Service
- Compatible with DEMIS-Development-Cluster 4.2.1

## Release 1.6.2
- Updated Service-Versions
- Compatible with DEMIS-Development-Cluster 4.2.1

## Release 1.6.1
- add .gitattributes
- Updated Service-Versions

## Release 1.6.0
- Updated Service-Versions
- Updated keycloak configuration including realm roles
- Requires DEMIS-Development-Cluster version 4.0.0

## Release 1.5.1
- Add new policies
- Updated Service-Versions
- Compatible with DEMIS-Development-Cluster 3.8.0

## Release 1.5.0
- add ekm-template
- Compatible with DEMIS-Development-Cluster 3.8.0

## Release 1.4.0
- Angular 19 updates for portal frontends
- update InEK list
- Compatible with DEMIS-Development-Cluster 3.7.2 and below

## Release 1.3.0
- Update Postgres
  - remove pseudonymization storage service database from init script
  - remove NCAPI database from init script
  - add surveillance pseudonym database to init script
- Dependency updates for:
  - futs
  - lifecycle-validation-service
  - notification-gateway
  - notification-processing-service
  - notification-routing-service
  - validation-service
- Compatible with DEMIS-Development-Cluster 3.7.2 and below

## Release 1.2.0
- Update Postgres Server Certificates and CA Chain
- Removal of NCAPI, which has been replaced by the FHIR storage service.
- Removal of the pseudonymization storage service, which was responsible for the separate storage of pseudonyms.
- Updating of backend and frontend components for bug fixes, stability improvements, and consistency.
- Compatible with DEMIS-Development-Cluster 3.7.1

## Release 1.1.0
- Update service-versions and configurations to be compatible with DEMIS-Development-Cluster 3.4.3
- Delete keycloak-gematik-idp-public-key secret, add config-options ONLINE_SERVICE_ID JWT_VALIDATION_VERIFICATION_KEY

## Release 1.0.0
- First official GitHub-Release