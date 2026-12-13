# CloudInlet connector directory

The signed catalog lists each official connector independently. Select a connector to see its complete release history. The original 1.0.0 downloads remain available here. [Historical releases](https://github.com/TahsinFaiyaz30/CloudInlet-Connectors/releases)

| Connector | Version | Platform | Connector SDK | Package | Release notes |
| --- | --- | --- | --- | --- | --- |
| [Backblaze B2](https://github.com/TahsinFaiyaz30/CloudInlet-Connector-B2) | 1.0.11 | Windows x64 | ≥ 1.4.1, < 2.0.0 | [b2-1.0.11.cipack](https://github.com/TahsinFaiyaz30/CloudInlet-Connector-B2/releases/download/v1.0.11/b2-1.0.11.cipack) | [Release notes](https://github.com/TahsinFaiyaz30/CloudInlet-Connector-B2/releases/tag/v1.0.11) |
| [OneDrive](https://github.com/TahsinFaiyaz30/CloudInlet-Connector-OneDrive) | 1.0.4 | Windows x64 | ≥ 1.3.0, < 2.0.0 | [onedrive-1.0.4.cipack](https://github.com/TahsinFaiyaz30/CloudInlet-Connector-OneDrive/releases/download/v1.0.4/onedrive-1.0.4.cipack) | [Release notes](https://github.com/TahsinFaiyaz30/CloudInlet-Connector-OneDrive/releases/tag/v1.0.4) |

## Install and update

Open **Cloud services** (**Connectors** in 1.2.5), select the provider, review the publisher and download, and choose **Install**. Open **Settings → Updates and about** to update an installed connector. [Connector guide](https://github.com/TahsinFaiyaz30/CloudInlet/blob/0978bad6215a9ce578b8750dd8db96712bfe75c8/docs/CONNECTORS.md)

CloudInlet verifies the signed catalog and package. The official publisher fingerprint is `D3E879A5EA4B3F3316472C9A9CFAC000DFDE296E7980D71AB0AD4C358741388A`. [Central directory](https://github.com/TahsinFaiyaz30/CloudInlet-Connectors) · [Signed catalog](https://raw.githubusercontent.com/TahsinFaiyaz30/CloudInlet-Connectors/main/catalog.json) · [Connector development guide](https://github.com/TahsinFaiyaz30/CloudInlet/blob/0978bad6215a9ce578b8750dd8db96712bfe75c8/docs/CONNECTORS.md)

## Maintainers

Register providers in `providers.json`. Map an approved Microsoft Store download to its exact connector SHA-256 in `store-packages.json`. The protected workflow signs location changes in the catalog. Compatible connectors and download locations can change independently of CloudInlet.

Dispatch **Publish a signed connector** with one provider and its reviewed source commit. The protected central workflow signs the package, verifies its public download and updates this directory from the complete signed catalog. [Release procedure](https://github.com/TahsinFaiyaz30/CloudInlet/blob/0978bad6215a9ce578b8750dd8db96712bfe75c8/docs/CONNECTOR_RELEASES.md) · [Host package measurements](https://github.com/TahsinFaiyaz30/CloudInlet/blob/0978bad6215a9ce578b8750dd8db96712bfe75c8/docs/CONNECTOR_VERIFICATION.md)

<!-- Generated from the verified official catalog by CloudInlet.ConnectorTool release-readme. -->
