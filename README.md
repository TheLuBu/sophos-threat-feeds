# Sophos Firewall threat feeds

[![Feed history](https://img.shields.io/badge/feed-history-blue)](https://github.com/TheLuBu/sophos-threat-feeds/commits/main/)
[![Report a false positive](https://img.shields.io/badge/report-false_positive-blue)](https://github.com/TheLuBu/sophos-threat-feeds/issues/new)

Use these three plain-text feeds to monitor or block network traffic on Sophos Firewall. They started with the December 2026 SophosLabs NemesIIS indicators of compromise (IoCs). The lists are maintained manually. A firewall polling the URLs below picks up changes committed to `main`.

## Feed URLs

Copy the full URL from the last column into **External URL**. Each file contains one indicator per line. Counts are from [feed revision 721facc](https://github.com/TheLuBu/sophos-threat-feeds/tree/721facc4e3885e34f6bf585931c4da564e4af24c).

| Indicator type in Sophos | Entries at that revision | External URL |
| --- | ---: | --- |
| IPv4 address | 123 | `https://raw.githubusercontent.com/TheLuBu/sophos-threat-feeds/main/nemesiis-ipv4.txt` |
| Domain | 20 | `https://raw.githubusercontent.com/TheLuBu/sophos-threat-feeds/main/nemesiis-domains.txt` |
| URL | 272 | `https://raw.githubusercontent.com/TheLuBu/sophos-threat-feeds/main/nemesiis-urls.txt` |

## Configure Sophos Firewall

Third-party threat feeds on SFOS 22 require the **Xstream Protection** bundle. [Sophos licensing](https://docs.sophos.com/nsg/sophos-firewall/22.0/Help/en-us/webhelp/onlinehelp/AdministratorHelp/Administration/Licensing/AdministrationLicensing/index.html)

1. Open **Active threat response → Third-party threat feeds → Add**. Create one feed for each row above.
2. Select the matching **Indicator type** and paste its **External URL**. Choose **Block** to drop and log matches, or **Monitor** to log matches while evaluating the feed.
3. Choose **No authentication**, enable **Validate server certificate**, and select a polling interval.
4. Click **Test connection**, then **Save**. Check the feed's synchronization status after the first poll. To see matches, enable **Active threat response** logging under **System services → Log settings**.

For HTTPS indicators that specify a path, the firewall needs TLS decryption on the relevant traffic to see that path. [Feed setup](https://docs.sophos.com/nsg/sophos-firewall/22.0/Help/en-us/webhelp/onlinehelp/AdministratorHelp/ActiveThreatResponse/ConfigureFeeds/ThirdPartyThreatFeeds/ConfigureThirdPartyThreatFeeds/index.html) · [Traffic inspection requirements](https://docs.sophos.com/nsg/sophos-firewall/22.0/Help/en-us/webhelp/onlinehelp/AdministratorHelp/ActiveThreatResponse/Requirements/OtherConfigurations/index.html)

## Where the entries come from

The initial import selected public IPv4 addresses, domain names, and complete HTTP(S) URLs from the SophosLabs CSV. It removed duplicate entries and preserved URL paths and query strings so a listed file on a shared host could be matched individually. File hashes, filenames, and command lines remain available in the original dataset. [SophosLabs source CSV at import](https://github.com/sophoslabs/IoCs/blob/90fa8b34351881764ed3fe5c3557f3a609efd8da/NemesIIS_IOCs_Dec2026.csv)

The initial IPv4 list contained 103 entries. A later repository update added 14. Consult the history when attribution matters or when reviewing a block. [Initial import](https://github.com/TheLuBu/sophos-threat-feeds/commit/6a7bba6) · [IPv4 update](https://github.com/TheLuBu/sophos-threat-feeds/commit/213b4ac0892edbdefcce930523a811d785ad19f6)

The December 15, 2026 refresh added 3 IPv4 addresses and 11 unique HTTP(S) URLs. The import skips paths without a scheme and IP/port pairs to preserve the scope of each indicator. [Updated SophosLabs CSV](https://github.com/sophoslabs/IoCs/blob/1ee04312944bb97be6e991126f1966302471159e/NemesIIS_IOCs_Dec2026.csv)

## Report a correction

Open an issue with the feed filename, the indicator as inline code, and a public reference or a brief explanation of the false positive. Keep internal hostnames, firewall logs, and credentials private. [Report an issue](https://github.com/TheLuBu/sophos-threat-feeds/issues/new)
