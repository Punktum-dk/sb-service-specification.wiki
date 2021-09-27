These are the release notes for the DK Hostmaster Self-service Portal (SB), they are added here to support the service specification to which they are related.

Historic releases will not be added at this time.

# Release 5.0.2 of the Self-service Portal (SB)

- Default text for empty descriptions in invoice payment, this is due to legacy data being migrated
- Corrected minor issue in customer creation for waiting list acquisition
- Removal of obsolete e-mail addresses from UI

# Release 5.0.1 of the Self-service Portal (SB)

This is a bug fix release.

It addresses an issue where changing the proxy/admin role on a domain name it would fail

# Release 5.0.0 of the Self-service Portal (SB)

This major release primarily introduces support for registrar/registrant management model. The article "[New basis for collaboration between registrars and DK Hostmaster](https://www.dk-hostmaster.dk/en/new-basis-collaboration-between-registrars-and-dk-hostmaster)" outlines the overall concept.

Secondarily the release introduces a new process for changing name servers for a domain name registered with the DK Hostmaster registry.

More specific details are listed below.

- New feature to generate an authorization code to authorize a change of registrar, meaning that the registrant and domain name and potential nameservers are transferred to the registrar provided with the authorization information, see the [SB service specification](https://github.com/DK-Hostmaster/sb-service-specification#authorise-change-registrar)

- New feature to generate an authorization code to authorize a change of name servers, meaning that the registrant, proxy and existing name server administrators can authorize a change of name servers, to be completed by another name server administrator via use of the authorization, see the [SB service specification](https://github.com/DK-Hostmaster/sb-service-specification#authorise-change-name-servers)

- New feature to change the choice of administrative model from registrar managed to registrant managed

- Support for removal of DSRECORD ownership, providing a more flexible and transparent model for enabling and disabling DNSSEC and handling DSRECORDs

- Removal of the DNSSEC switch to enable and disable DNSSEC. This is now handled implicitly by the precence of DSRECORDs, see above

- Manual renewal is introduced as a feature, it can be used to extend the period of the domain name manually with an interval of 1 year from 1 to 10 years

- For automatic renewal the period can also be extended with the same values as for manual renewal, so the period for a given domain name can be set with a period of 1 to 10 years

- The release also introduces automatic payment via credit card, which supplements the existing automatic payment option of BetalingsService (BS)

- The process for changing period for a domain name as billing contact, no longer requires the acknowledgement of the proxy or registrant

- The ID-control requirement has been cemented in more business procesess, so for a domain name where the registrant has not met ID-control requirements, it is not possible to:

  - Change registrar
  - Change billing
  - Change admin/proxy
  - Restore domain
  - Change registrant (owner change)
