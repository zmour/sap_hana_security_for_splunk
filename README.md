# SAP HANA Security for Splunk

**Download:** [sap_hana_security_for_splunk-1.0.0.tgz](https://github.com/zmour/sap_hana_security_for_splunk/raw/main/dist/sap_hana_security_for_splunk-1.0.0.tgz)

![Overview, with demo data](.github/overview.png)

Audit of the SAP HANA database: logons, rights, users, audit policies, access to sensitive tables, and state of the processes. 5 alerts.

- Version: 1.0.0
- Author: Ali Zemour (ali.zemour@gmail.com)
- Needs: SAP HANA Audit Add-on for Splunk

## Install

Install the app on your search heads. No setup.

## What it writes

Nothing: the app only reads. The alerts are disabled.

## Limits

- Only what your audit policies record is visible
- The access to data is recorded only for the tables that you choose
- SAP is a trademark of SAP SE, which has no link with this app

## Indexes

The searches look in these indexes. Change the macro in Settings, Advanced search, Search macros, if your data is elsewhere.

- sap_index: index IN (main, sap)

## License

Apache-2.0. Bundled libraries keep their own license.
