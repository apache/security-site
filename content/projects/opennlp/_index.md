---
title: Apache OpenNLP security advisories
description: Security information for Apache OpenNLP
layout: single
---

# Reporting

Do you want to disclose a potential security issue for Apache OpenNLP? Send your report to the [Apache Security Team](mailto:security@apache.org?subject=OpenNLP).

You can read more about the security policy on:

- [Apache OpenNLP security model](https://github.com/apache/opennlp/security/policy)


# Advisories

This section is experimental: it provides advisories since 2023 and may lag behind the official CVE publications. It may also lack details found on the project security page linked above. If you have any feedback on how you would like this data to be provided, you are welcome to reach out on our public [mailinglist](/mailinglist) or privately on [security@apache.org](mailto:security@apache.org)
{.bg-warning}

## Denial of service via inefficient regular expression in the coordinate name finder ## { #CVE-2026-120404 }

CVE-2026-120404 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-120404) [\[CVE json\]](./CVE-2026-120404.cve.json) [\[OSV json\]](./CVE-2026-120404.osv.json)



_Last updated: 2026-11-19T10:51:13.321Z_

### Affected

* Apache OpenNLP from 2.0.0 before 2.5.13
* Apache OpenNLP from 3.0.0-M1 before 3.0.0


### Description

The built-in regular expression name finder for latitude and longitude coordinates uses a pattern that is vulnerable to excessive backtracking. An attacker who can supply text that an application analyzes with this name finder can cause high CPU consumption, leading to denial of service. Users are recommended to upgrade to version 2.5.13 or 3.0.0, which fix the issue.

### References
* https://lists.apache.org/thread/fz6hry1x6yo03qmd5l012t74krk3kr2l


### Credits
* Alex Palinkash / https://github.com/alex-sc (finder)


## ReDoS / stack exhaustion in RegexNameFinderFactory built-in EMAIL and URL patterns ## { #CVE-2026-82617 }

CVE-2026-82617 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-82617) [\[CVE json\]](./CVE-2026-82617.cve.json) [\[OSV json\]](./CVE-2026-82617.osv.json)



_Last updated: 2026-09-11T17:50:41.903Z_

### Affected

* Apache OpenNLP from 3.0.0-M1 before 3.0.0-M6
* Apache OpenNLP from 2.0.0 before 2.5.12


### Description

<p><span>The two built-in name-finder patterns exposed by
</span><code>opennlp.tools.namefind.RegexNameFinderFactory</code><span> - </span><code>DEFAULT_REGEX_NAME_FINDER.EMAIL</code><span>
and </span><code>DEFAULT_REGEX_NAME_FINDER.URL</code><span>&nbsp;- contain ambiguous nested quantifiers. An
application that obtains these finders through
</span><code>RegexNameFinderFactory.getDefaultRegexNameFinders(...)</code><span> and then applies them to
untrusted text through </span><code>RegexNameFinder.find(String[])</code><span> or </span><code>RegexNameFinder.find(String)</code><span>
can be driven into super-linear backtracking or into unbounded matcher recursion by a
small crafted input.</span></p>

<p>For the EMAIL pattern, a long run of local-part characters that is never followed by an
<code>@</code> forces the matcher to re-scan to end-of-input from every starting offset. Cost grows
quadratically with input length: an input of approximately 32 KB consumes several seconds
of CPU in a single <code>find()</code> call and returns no match, and each doubling of the input
multiplies the cost roughly four-fold.</p>

<p>For the URL pattern, the query-string sub-expression nests a capturing repetition inside
an outer repetition. The JDK matcher recurses once per query token, so an input of
approximately 4 KB containing many <code>&amp;</code>-separated tokens exhausts the thread stack and
causes <code>java.lang.StackOverflowError</code> to propagate out of <code>find()</code>, terminating the
calling thread. On a thread created with a smaller stack (for example <code>-Xss512k</code>, typical
of server worker pools) approximately 1 KB is sufficient.</p>

<p>In both cases an attacker who can supply text for analysis can convert a single request
into seconds to minutes of pinned CPU, or into an abrupt thread death, denying service to
the embedding application. No authentication, special configuration, or model file is
required beyond the application having selected one of the two built-in finders.</p>

<p>This issue affects Apache OpenNLP: from 2.0.0 through 2.5.11; from 3.0.0-M1 through
3.0.0-M5.</p><p>

</p><p>Users are recommended to upgrade to version 2.5.12, or to 3.0.0-M6 for users tracking the
3.0.0 milestone line, which fix the issue.</p>

<p><br></p>

### References
* https://lists.apache.org/thread/spzhcxxszqdpppg70m1zz2l3mv29mhl3


### Credits
* n0mi1k (finder)


## OOM DoS via Unbounded Array Allocation in SymSpellModelSerializer ## { #CVE-2026-67211 }

CVE-2026-67211 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-67211) [\[CVE json\]](./CVE-2026-67211.cve.json) [\[OSV json\]](./CVE-2026-67211.osv.json)



_Last updated: 2026-09-11T17:48:46.164Z_

### Affected

* Apache OpenNLP from 3.0.0-M4 before 3.0.0-M6


### Description

<b>OOM Denial of Service via Unbounded Map Pre-Sizing in Apache OpenNLP SymSpellModelSerializer</b><br><br><b>Versions Affected:</b> <br><br>- 3.0.0-M4<br>- 3.0.0-M5<br><br>(The opennlp-spellcheck extension was introduced in 3.0.0-M4. Releases 1.x and 2.x do not contain the affected code.)<br><br><b>Description:</b><br><br>The SymSpellModelSerializer.create() method reads two 32-bit signed integer count fields (unigramCount and bigramCount) from a binary SymSpell model stream and passes each value directly to LinkedHashMap.newLinkedHashMap() after validating only that it is non-negative. No upper bound is applied, so the count is fully attacker-controlled when the model file originates from an untrusted source.<br><br>A crafted .bin model file in which either count field is set to Integer.MAX_VALUE (or any value large enough to exhaust the available heap) causes the map to be pre-sized to a capacity of 2^30 entries. The oversized backing array is allocated on the first put() into that map, requesting 4–8 GB depending on whether compressed oops are in effect, and the load fails with an OutOfMemoryError. Because the count fields sit immediately after a fixed-size header (magic, format version, three UTF strings, the configuration fields, and the edit-distance identifier) the attacker pays no meaningful size cost to weaponize a payload: a file of well under 100 bytes plus a single real entry is sufficient to crash a JVM that loads it.<br><br>Any code path that deserializes a SymSpell model is affected, including SymSpellModels.deserialize(InputStream), SymSpellModels.fromBytes(byte[]), classpath model loading via SymSpellModelResolver.resolveByLanguage(String), the CorrectTextTool command-line tool, and model-archive loading through the registered ArtifactSerializer. The opennlp-spellcheck extension ships in the official OpenNLP binary distribution.<br><br>The practical impact is denial of service against processes that load SymSpell model files from untrusted or semi-trusted origins.<br><br><b>Mitigation:</b><br><br>- 3.x users should upgrade to 3.0.0-M6.<br><br>Note: The fix applies an upper bound to both count fields, checked before the map is pre-sized; counts that are negative or exceed the bound cause an IOException to be thrown and the read to fail fast with no large allocation. The bound is the existing AbstractModelReader.MAX_ENTRIES limit introduced earlie, which the current change promotes to public visibility so that serializers implementing their own binary format can share it. The default bound is 10,000,000, which is well above the entry counts of legitimate SymSpell dictionaries but far below any value that would threaten heap exhaustion. Deployments that legitimately need to load larger dictionaries can raise the limit at JVM startup by setting the OPENNLP_MAX_ENTRIES system property to the desired positive integer (e.g. -DOPENNLP_MAX_ENTRIES=50000000); invalid or non-positive values fall back to the default. Note that this property is shared with the model-reader limit and raising it relaxes both.<br><br>Users who cannot upgrade immediately should treat all SymSpell .bin model files as untrusted input unless their provenance is verified, and should avoid loading models supplied by end users or fetched from third-party repositories without integrity checks.<br><br>

### References
* https://lists.apache.org/thread/gnobdsj640c60xl76q8g9o73c7jsybjm


### Credits
* Arpit Jain / arpitjain099 (finder)


## Arbitrary Class Instantiation in GeneratorFactory via Feature Descriptor XML ## { #CVE-2026-63317 }

CVE-2026-63317 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-63317) [\[CVE json\]](./CVE-2026-63317.cve.json) [\[OSV json\]](./CVE-2026-63317.osv.json)



_Last updated: 2026-07-28T16:57:50.528Z_

### Affected

* Apache OpenNLP from 3.0.0-M1 before 3.0.0-M4
* Apache OpenNLP before 2.5.11


### Description

<b>Arbitrary Class Instantiation via XML Feature Generator Descriptor and Format Name in Apache OpenNLP</b><br><br>Versions Affected: <br><br>- before 2.5.10<br>- before 3.0.0-M5<br><br><b>Description:</b> <br><br>Three code paths in Apache OpenNLP load a class by its fully-qualified name via Class.forName() and invoke its no-arg constructor without any prior validation of the class name or its type.&nbsp;<br><br>The affected paths are: <br><br>(1) GeneratorFactory, which reads the class attribute of generator elements in an XML feature generator descriptor; such descriptors are embedded as artifacts in model archives (e.g. TokenNameFinder and POSTagger models) and are parsed during model loading, so an attacker who can supply a crafted model archive controls the class name directly. <br><br>(2) StreamFactoryRegistry.getFactory(Class, String), which falls back to interpreting an unregistered format name as the fully-qualified class name of an ObjectStreamFactory; this is exploitable in applications that pass untrusted format names (e.g. exposing the -format parameter of the command-line tooling to external input). <br><br>(3) StringInterners, which instantiates the interner implementation named by the opennlp.interner.class system property; this value is normally deployer-controlled, so it is hardened as defense in depth rather than being independently attacker-reachable.<br><br>Exploitation requires a class with attacker-useful side effects in its static initializer or no-arg constructor (JNDI lookup, outbound network I/O, filesystem access) to be present on the classpath, so this is not drop-in remote code execution. T<br><br><b>Mitigation:</b> <br><br>Upgrade to a fixed release. <br><br>The fix routes all three paths through ExtensionLoader.instantiateExtension(...), which consults a package-prefix allowlist before Class.forName() is invoked, so a disallowed class is never loaded, initialized, or constructed. <br>Classes under the opennlp. prefix remain permitted by default. Deployments that load models referencing feature generator factories, object stream factories, or string interners outside opennlp.* must opt those packages in, either programmatically via ExtensionLoader.registerAllowedPackage(String) before the first model load, or by setting the OPENNLP_EXT_ALLOWED_PACKAGES system property to a comma-separated list of allowed package prefixes. <br><br>Users who cannot upgrade immediately should ensure all model files and format names are sourced from trusted origins and should audit their classpath for classes with side-effecting static initializers or constructors.<br><br>

### References
* https://lists.apache.org/thread/myr446n8t3gv8gq8wbpxm41olx16d8yj


### Credits
* Subramanian S (finder)


## Unsafe Java Deserialization in SvmDoccatModel ## { #CVE-2026-43825 }

CVE-2026-43825 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-43825) [\[CVE json\]](./CVE-2026-43825.cve.json) [\[OSV json\]](./CVE-2026-43825.osv.json)



_Last updated: 2026-07-06T15:41:58.595Z_

### Affected

* Apache OpenNLP :: Core :: ML :: LibSVM from 3.0.0-M1 before 3.0.0-M4


### Description

<b>Untrusted Java Deserialization in Apache OpenNLP SvmDoccatModel</b><br><br><b>Versions Affected:</b><br>&nbsp; before 3.0.0-M4 (libsvm document categorization module; introduced in<br>&nbsp; OPENNLP-1808 and only present on the 3.x line)<br><br><b>Description:</b><br>SvmDoccatModel.deserialize(InputStream) reads an attacker-controlled<br>stream with java.io.ObjectInputStream and calls readObject() without an<br>ObjectInputFilter installed. ObjectInputStream materialises every class<br>referenced in the stream before the resulting object is cast to<br>SvmDoccatModel, so the cast that follows readObject() executes only<br>after the foreign object graph has already been deserialised in full.<br><br>If a Java deserialization gadget chain is available on the consumer's<br>classpath, a crafted payload supplied to<br>deserialize() executes arbitrary code in the JVM that loads it. Apache<br>OpenNLP itself does not ship a known gadget chain, so the realistic<br>risk is to downstream applications that embed the libsvm module<br>alongside vulnerable transitive dependencies. The method is public and<br>static, so any caller can pass an untrusted stream to it directly.<br><br>The practical impact is remote code execution against processes that<br>load SvmDoccatModel instances from untrusted or semi-trusted origins.<br><br><b>Mitigation:</b><br><br>3.x users should upgrade to 3.0.0-M4.<br><br>Users who cannot upgrade immediately should treat all serialized<br>SvmDoccatModel streams as untrusted input unless their provenance is<br>verified, and should avoid invoking SvmDoccatModel.deserialize() on<br>streams supplied by end users or fetched from third-party sources<br>without integrity checks.<br><br>

### References
* https://lists.apache.org/thread/c7kom0pgk9cbpfnbooh5m3g85ndf50hn


### Credits
* Subramanian S (finder)


## OOM DoS via Unbounded Array Allocation in AbstractModelReader ## { #CVE-2026-42440 }

CVE-2026-42440 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-42440) [\[CVE json\]](./CVE-2026-42440.cve.json) [\[OSV json\]](./CVE-2026-42440.osv.json)



_Last updated: 2026-06-30T04:39:58.456Z_

### Affected

* Apache OpenNLP from 2.0 before 2.5.9
* Apache OpenNLP from 3.0.0-M1 before 3.0.0-M3
* Apache OpenNLP before 1.9.5


### Description

<p><b>OOM Denial of Service via Unbounded Array Allocation in Apache OpenNLP AbstractModelReader&nbsp;</b></p><p><b>Versions Affected:</b>&nbsp;</p>before 1.9.5<br><p>before 2.5.9</p><p>before 3.0.0-M3&nbsp;</p><p><b>Description:</b></p>
<p>The <code>AbstractModelReader</code> methods <code>getOutcomes()</code>, <code>getOutcomePatterns()</code>, and <code>getPredicates()</code> each read a 32-bit signed integer count field from a binary model stream and pass that value directly to an array allocation (<code>new String[numOutcomes]</code>, <code>new int[numOCTypes][]</code>, <code>new String[NUM_PREDS]</code>) without validating that the value is non-negative or within a reasonable bound. The count is therefore fully attacker-controlled when the model file originates from an untrusted source.</p>
<p>A crafted <code>.bin</code> model file in which any of these count fields is set to <code>Integer.MAX_VALUE</code> (or any value large enough to exhaust the available heap) triggers an <code>OutOfMemoryError</code> at the array allocation itself, before the corresponding label or pattern data is consumed from the stream. The error occurs very early in deserialization: for a GIS model, <code>getOutcomes()</code> is reached after only the model-type string, the correction constant, and the correction parameter have been read; so the attacker pays no meaningful size cost to weaponize a payload, and a single small file can crash a JVM that loads it. Any code path that deserializes a <code>.bin</code> model is affected, including direct use of <code>GenericModelReader</code> and any higher-level component that delegates to it during model load.</p>
<p>The practical impact is denial of service against processes that load model files from untrusted or semi-trusted origins.&nbsp;&nbsp;</p>
<p><b>Mitigation:</b></p>
<ul>
<li>2.x users should upgrade to 2.5.9.</li>
<li>3.x users should upgrade to 3.0.0-M3.</li>
</ul>
<p><b>Note:</b> The fix introduces an upper bound on each of the three count fields, checked before array allocation; counts that are negative or exceed the bound cause an <code>IllegalArgumentException</code> to be thrown and the read to fail fast with no large allocation. The default bound is 10,000,000, which is well above the entry counts of legitimate OpenNLP models but far below any value that would threaten heap exhaustion. Deployments that legitimately need to load models with more entries than the default can raise the limit at JVM startup by setting the <code>OPENNLP_MAX_ENTRIES</code> system property to the desired positive integer (e.g. <code>-DOPENNLP_MAX_ENTRIES=50000000</code>); invalid or non-positive values fall back to the default.</p>
<p>Users who cannot upgrade immediately should treat all <code>.bin</code> model files as untrusted input unless their provenance is verified, and should avoid loading models supplied by end users or fetched from third-party repositories without integrity checks.&nbsp;</p>

### References
* https://lists.apache.org/thread/s8xlkx1gqbxfsq48py5h6jphjvgqp1jo


### Credits
* Subramanian S (finder)


## Arbitrary Class Instantiation via Model Manifest in ExtensionLoader ## { #CVE-2026-42027 }

CVE-2026-42027 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-42027) [\[CVE json\]](./CVE-2026-42027.cve.json) [\[OSV json\]](./CVE-2026-42027.osv.json)



_Last updated: 2026-06-30T07:17:51.901Z_

### Affected

* Apache OpenNLP from 2.0 before 2.5.9
* Apache OpenNLP from 3.0.0-M1 before 3.0.0-M3
* Apache OpenNLP before 1.9.5


### Description

<div><div><p><b>Arbitrary Class Instantiation via Model Manifest in Apache OpenNLP ExtensionLoader</b></p></div></div><div><div><p><b>Versions Affected:&nbsp;</b>before 1.9.5, before 2.5.9, before 3.0.0-M3</p></div></div><div><div><p><b>Description:</b>&nbsp;</p><p>The <code>ExtensionLoader.instantiateExtension(Class, String)</code>&nbsp;method loads a class by its fully-qualified name via <code>Class.forName()</code>&nbsp;and invokes its no-arg constructor, with the class name sourced from the <code>manifest.properties</code>&nbsp;entry of a model archive. The existing <code>isAssignableFrom</code>&nbsp;check correctly rejects classes that are not subtypes of the expected extension interface (<code>BaseToolFactory</code>&nbsp;for <code>factory=</code>, <code>ArtifactSerializer</code>&nbsp;for <code>serializer-class-*</code>), but the check runs <em><b>after</b></em>&nbsp;<code>Class.forName()</code>&nbsp;has already loaded and initialized the named class. </p><p><code>Class.forName()</code>&nbsp;with default initialization semantics executes the target class's static initializer before returning, so an attacker who can supply a crafted model archive can cause the static initializer of any class on the classpath to run during model loading, regardless of whether that class passes the subsequent type check. </p><p>Exploitation requires a class with attacker-useful side effects in its static initializer (for example, JNDI lookup, outbound network I/O, or filesystem access) to be <b>present on the classpath</b>, so this is not a drop-in remote code execution; however, the attack surface grows as third-party model distribution becomes more common (community model repositories, Hugging Face-style sharing), where users routinely load model files from origins they do not control. A secondary, narrower vector affects deployments that ship legitimate <code>BaseToolFactory</code>&nbsp;or <code>ArtifactSerializer</code>&nbsp;subclasses with side-effecting no-arg constructors: a malicious manifest can name such a class and force its constructor to run during model load.</p></div></div><div><div><p><b>Mitigation:</b>&nbsp;</p><p></p><ul><li>2.x users should upgrade to 2.5.9. </li><li>3.x users should upgrade to 3.0.0-M3. </li></ul><p></p><p>Note: The fix introduces a package-prefix allowlist that is consulted before <code>Class.forName()</code>&nbsp;is invoked, so the static initializer of a disallowed class is never executed. Classes under the <code>opennlp.</code>&nbsp;prefix remain permitted by default. Deployments that load models referencing factories or serializers outside <code>opennlp.*</code>&nbsp;must opt those packages in, either programmatically via <code>ExtensionLoader.registerAllowedPackage(String)</code>&nbsp;before the first model load, or by setting the <code><b>OPENNLP_EXT_ALLOWED_PACKAGES</b></code>&nbsp;system property to a comma-separated list of allowed package prefixes. </p><p>Users who cannot upgrade immediately should ensure that all model files are sourced from <b>trusted origins</b>&nbsp;and should audit their classpath for classes with side-effecting static initializers or constructors, particularly any that perform JNDI lookups, network requests, or filesystem operations during class initialization.</p></div></div><br><br>

### References
* https://lists.apache.org/thread/ltlo4powjfc0w2w2yyl1o5tc7q1gcb2y


### Credits
* Subramanian S (finder)


## XXE via Dictionary Parsing in DictionaryEntryPersistor ## { #CVE-2026-40682 }

CVE-2026-40682 [\[CVE\]](https://cve.org/CVERecord?id=CVE-2026-40682) [\[CVE json\]](./CVE-2026-40682.cve.json) [\[OSV json\]](./CVE-2026-40682.osv.json)



_Last updated: 2026-06-30T04:40:05.111Z_

### Affected

* Apache OpenNLP from 2.0 before 2.5.9
* Apache OpenNLP from 3.0.0-M1 before 3.0.0-M3
* Apache OpenNLP before 1.9.5


### Description

<p><strong>XML External Entity (XXE) via Unsanitized Dictionary Parsing in Apache OpenNLP DictionaryEntryPersistor</strong></p>
<p><strong>Versions Affected:</strong> before 2.5.9, before 3.0.0-M3</p>
<p><strong>Description:</strong> The <code>DictionaryEntryPersistor</code> class initializes a static <code>SAXParserFactory</code> at class-load time without enabling <code>FEATURE_SECURE_PROCESSING</code> or disabling DTD processing. When <code>create(InputStream, EntryInserter)</code> is invoked, the only feature set on the <code>XMLReader</code> is namespace support — external entity resolution and DOCTYPE declarations remain fully enabled. An attacker who can supply a crafted dictionary file (e.g., a stop-word list or domain dictionary) containing a malicious DOCTYPE declaration can trigger local file disclosure via <code>file://</code> entity references or server-side request forgery via <code>http://</code> entity references during SAX parsing, before the application processes a single dictionary entry. This is inconsistent with the project's own <code>XmlUtil.createSaxParser()</code> helper, which correctly sets <code>FEATURE_SECURE_PROCESSING</code> and <code>disallow-doctype-decl</code> and is used by all other XML parsing paths in the codebase. The public <code>Dictionary(InputStream)</code> constructor delegates directly to this method and is the documented API for loading user-supplied dictionaries, making untrusted input a realistic scenario.</p>
<p><strong>Mitigation:</strong> 2.x users should upgrade to 2.5.9. 3.x users should upgrade to 3.0.0-M3. Users who cannot upgrade immediately should ensure that all dictionary files are sourced from trusted origins and should consider wrapping the <code>Dictionary(InputStream)</code> constructor with input validation that rejects any XML containing a DOCTYPE declaration before it reaches the parser.<br></p>

### References
* https://lists.apache.org/thread/r6jpt0qr9nj67gqhppqg7jxf8vsbo0w6


### Credits
* Subramanian S (finder)
