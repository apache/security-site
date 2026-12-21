---
title: Apache StormCrawler security advisories
description: Security information for Apache StormCrawler
layout: single
---

# Reporting

Do you want to disclose a potential security issue for Apache StormCrawler? Send your report to the [Apache Security Team](mailto:security@apache.org?subject=StormCrawler).

You can read more about the security policy on:

- [Apache StormCrawler security model](https://stormcrawler.apache.org/security/)


# Advisories

This section is experimental: it provides advisories since 2023 and may lag behind the official CVE publications. It may also lack details found on the project security page linked above. If you have any feedback on how you would like this data to be provided, you are welcome to reach out on our public [mailinglist](/mailinglist) or privately on [security@apache.org](mailto:security@apache.org)
{.bg-warning}

## Server-Side Request Forgery and Cross-Origin Credential Disclosure via robots.txt Redirect Handling ## { #CVE-2026-82446 }

CVE-2026-82446 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-82446) [\[CVE json\]](./CVE-2026-82446.cve.json) [\[OSV json\]](./CVE-2026-82446.osv.json)



_Last updated: 2026-11-24T10:40:43.267Z_

### Affected

* Apache StormCrawler from 3.0.0 before 4.0.0


### Description

<b>Description</b><br><br>When StormCrawler fetches a host's `/robots.txt` and receives a redirect, `HttpRobotRulesParser`<br>resolves the `Location` header and re-fetches the target for up to five hops. The loop checks neither<br>the scheme, the host nor the port of the resolved target, and it is not governed by<br>`http.allow.redirects`, which only affects the page fetch. A crawled site can therefore point the<br>robots.txt fetch at any address reachable from the fetcher worker, including loopback interfaces,<br>private ranges and cloud metadata endpoints. Every crawled URL triggers a robots.txt fetch on a cache<br>miss, so no unusual configuration is required to reach the loop.<br><br>The fetched body is only parsed as robots rules and is not returned to the caller, so the read itself<br>is blind. The more direct impact is on credentials: the okhttp protocol applies its configured request<br>headers, including the `Authorization` header built from `http.basicauth.user` and<br>`http.basicauth.password` and anything in `http.custom.headers`, to every request it makes. Because<br>StormCrawler follows the redirect itself and issues a new request, okhttp's own removal of the<br>`Authorization` header across a host change does not apply, and the operator's crawl credentials are<br>delivered to the host the redirect names.<br><br>The connection-time IP filter, `http.filter.ipaddress.include` and `http.filter.ipaddress.exclude`, is<br>installed as an okhttp network interceptor on the same client and does apply to these hops when it is<br>configured. It ships with no rules, which is why the path is reachable in a default configuration. URL<br>filtering never applies, because the robots.txt fetch does not pass through the outlink filter chain.<br><br><b>Mitigation</b><br><br>Upgrade to 4.0.0, where a robots.txt redirect is followed only when the target uses http or https and<br>shares scheme, host and port with the URL it was reached from. Deployments that legitimately serve<br>robots.txt through a cross-host redirect can restore the previous behaviour with<br>`http.robots.redirect.crosshost.allow`.<br><br>Users who cannot upgrade immediately should set `http.filter.ipaddress.exclude` to cover loopback,<br>private, link-local and CGNAT ranges, which is enforced after DNS resolution and therefore also on<br>redirect hops. Operators who configure `http.basicauth.*` or `http.custom.headers` for a crawl should<br>assume those credentials may have been sent to third-party hosts and rotate them, and should scope<br>credentials by running a separate topology per origin.<br><br><b>Credit</b><br><br>Independently reported to the Apache StormCrawler PMC by n0mi1k, with a proof of concept.<br><br>Also found by the ASF -- using Claude agents to study the security of open-source projects, validated<br>and reported by Apache StormCrawler.<br>

### References
* https://lists.apache.org/thread/mzwkqcr85tvvobvs51hdxlvmcvrrwr7d


### Credits
* n0mi1k (finder)
* The ASF using Claude Agents (finder)


## Crawled Content Injects Crawler Control Metadata via the SQL Status Store ## { #CVE-2026-82445 }

CVE-2026-82445 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-82445) [\[CVE json\]](./CVE-2026-82445.cve.json) [\[OSV json\]](./CVE-2026-82445.osv.json)



_Last updated: 2026-11-24T10:39:15.979Z_

### Affected

* Apache StormCrawler from 3.0.0 before 4.0.0


### Description

&nbsp;<b>Description</b><br><br>The SQL status backend serialises per-URL metadata into a single column by concatenating a tabulation,<br>the key, an equals sign and the value, with no escaping. On read-back the string is split on the same<br>two characters, so the round trip is not injective: a value that contains a tabulation returns as one<br>or more additional keys that were never written.<br><br>Values on that path are supplied by crawled servers. `FetcherBolt` records the raw `Location` header of<br>a redirect as `_redirTo`, and `_redirTo` is part of the default `metadata.persist` set, so a redirect<br>whose `Location` contains a tabulation followed by `key=value` pairs introduces those keys into the<br>crawler's own control metadata on the next scheduling cycle. Several control keys are read without a<br>prefix, so the injected keys are live: `http.proxy.host`, `http.proxy.port`, `http.proxy.user` and<br>`http.proxy.pass` among them, as well as scheduling and request-shaping keys such as `depth`,<br>`max.depth`, `crawl.delay`, `http.content.limit` and `isSitemap`.<br><br>Where a proxy manager is configured, the consequence is not limited to corrupted scheduling data.<br>`SingleProxyManager.getProxy(Metadata)` consults the per-URL metadata first and returns what it finds,<br>so an injected proxy host and port take precedence over the operator's configured proxy and subsequent<br>fetches, together with any configured `Authorization` header, are routed through a host the crawled<br>content chose. A related defect in `AbstractStatusUpdaterBolt` compounds this: an injected<br>`status.store.as.is.with.nextfetchdate` that is not a valid instant escapes the enclosing try/catch and<br>stops the bolt, and because the stored row is replayed the failure repeats.<br><br>Deployments using the OpenSearch or Solr status backends are unaffected, because those serialise<br>metadata structurally.<br><br><b>Mitigation</b><br><br>Upgrade to 4.0.0, where the metadata column is written in an escaped form behind a format marker, rows<br>written by earlier versions are still decoded unchanged, and the stored next-fetch-date is parsed<br>defensively.<br><br>The fix does not repair rows written before the upgrade. Operators using the SQL status backend should<br>inspect the metadata column of an existing status table for tabulation characters and remove the<br>affected rows, and should assume any proxy credentials configured for the crawl may have been exercised<br>through an attacker-chosen proxy and rotate them. Users who cannot upgrade immediately can remove<br>`_redirTo` from `metadata.persist` to close the demonstrated path, though other crawled values reaching<br>persisted metadata remain.<br><br><b>Credit</b><br><br>Independently reported to the Apache StormCrawler PMC by n0mi1k, with a proof of concept.<br><br>Also found by the ASF -- using Claude agents to study the security of open-source projects, validated<br>and reported by Apache StormCrawler.<br>

### References
* https://lists.apache.org/thread/mt2623d6k6v7xqdmgsko04qqs4ffrgt5


### Credits
* n0mi1k (finder)
* The ASF using Claude Agents (finder)


## Host-Only Cookies Sent to Any Host ## { #CVE-2026-82444 }

CVE-2026-82444 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-82444) [\[CVE json\]](./CVE-2026-82444.cve.json) [\[OSV json\]](./CVE-2026-82444.osv.json)



_Last updated: 2026-11-24T10:38:35.139Z_

### Affected

* Apache StormCrawler from 3.0.0 before 4.0.0


### Description

<b>Description</b><br><br>`CookieConverter.getCookies` decides which stored cookies to attach to an outbound request. The<br>applicability check is nested inside a test for the presence of a `Domain` attribute, so a cookie<br>without one, which is the ordinary form of a session cookie, skips scoping entirely and is returned for<br>whatever target URL was passed. RFC 6265 requires the opposite: a cookie with no `Domain` attribute is<br>host-only and belongs to the host that set it.<br><br>Two further defects sit in the same method. The domain comparison has no notion of a registrable<br>domain, so a `Domain` value of `com` matches every host under it, and the comparison returns true when<br>it throws, so a failure to evaluate the check admits the cookie. Neither the converter nor<br>`MetadataTransfer`, which carries the stored cookie to outlinks, ever considers the host that issued<br>it.<br><br>Cookie handling is opt-in: it requires `http.use.cookies` to be set to true, which is not the default,<br>and the cookie key to be listed in `metadata.transfer`. The documented recipe does not work as written,<br>because the `metadata.transfer` example in the internals documentation names `set-cookie` while the key<br>present in metadata is `protocol.set-cookie` and the transfer matches key names exactly. Deployments<br>affected are therefore those where an operator determined the correct key, enabled cookie handling and<br>crawls an authenticated site whose pages link or redirect to other hosts. In that case the session<br>cookie of the authenticated origin is sent to those hosts.<br><br><b>Mitigation</b><br><br>Upgrade to 4.0.0, where a cookie without a `Domain` attribute is sent only to the host that set it, a<br>single-label domain is rejected and the domain check fails closed. Because the protocol does not yet<br>record the host that issued a cookie, cookies without a `Domain` attribute are not sent at all until<br>that host is recorded; operators relying on cookie transfer will notice this. The documentation error<br>is corrected in the same release.<br><br>Users who cannot upgrade immediately should confine an authenticated crawl to a topology whose URL<br>filters keep it on the origin that issued the credentials, and should not rely on cookie scoping as a<br>boundary. Rotating session credentials used for such crawls is advisable.<br><br><b>Credit</b><br><br>Independently reported to the Apache StormCrawler PMC by n0mi1k, with a proof of concept.<br><br>Also found by the ASF -- using Claude agents to study the security of open-source projects, validated<br>and reported by Apache StormCrawler.<br>

### References
* https://lists.apache.org/thread/wpt2bhzfrykymff888m6yd5wq07dmbdl


### Credits
* n0mi1k (finder)
* The ASF using Claude Agents (finder)


## HostURLFilter Domain Scoping Silently Disabled by a Wrong Variable Check ## { #CVE-2026-82442 }

CVE-2026-82442 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-82442) [\[CVE json\]](./CVE-2026-82442.cve.json) [\[OSV json\]](./CVE-2026-82442.osv.json)



_Last updated: 2026-11-24T10:37:55.528Z_

### Affected

* Apache StormCrawler from 3.0.0 before 4.0.0


### Description

<b>Description</b><br><br>`HostURLFilter.configure` reads the `ignoreOutsideDomain` parameter but tests the node belonging to<br>`ignoreOutsideHost` when deciding whether the domain mode was configured. A filter configuration that<br>names only `ignoreOutsideDomain`, which the class documentation presents as an independent mode, is<br>therefore discarded: the flag is forced to false, `filter` short-circuits on its guard and every URL is<br>returned unchanged. The filter enforces nothing while appearing to be configured, and the failure is<br>silent. The mirror-image configuration, naming only `ignoreOutsideHost`, fails with a<br>`NullPointerException` while the topology is starting.<br><br>The effect is the loss of a scope control the operator configured, so a crawled page's outlinks are<br>followed to hosts the operator intended to exclude. Impact beyond crawl scope depends on what the<br>crawler then fetches and is not claimed here. Projects generated from the StormCrawler Maven archetypes<br>are not affected, because all three shipped filter configurations set both parameters.<br><br><b>Mitigation</b><br><br>Upgrade to 4.0.0, where each parameter is tested independently. Operators whose configuration sets only<br>`ignoreOutsideDomain` will find the crawl restricted to the source domain, as configured, which may<br>reduce the number of outlinks accepted.<br><br>Users who cannot upgrade immediately should set both `ignoreOutsideHost` and `ignoreOutsideDomain`<br>explicitly in the `HostURLFilter` configuration, which produces the intended behaviour on affected<br>versions.<br><br><b>Credit</b><br><br>Independently reported to the Apache StormCrawler PMC by n0mi1k, with a proof of concept.<br><br>Also found by the ASF -- using Claude agents to study the security of open-source projects, validated<br>and reported by Apache StormCrawler.<br>

### References
* https://lists.apache.org/thread/m3onyhsfmby3sg85dsof87z9rtl4dqk1


### Credits
* n0mi1k (finder)
* The ASF using Claude Agents (finder)
