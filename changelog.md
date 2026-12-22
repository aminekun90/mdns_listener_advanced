# Changelog

This file contains a list of all the changes made to this project.

## v4.1.2

**Security.** No API change, no runtime dependency.

- 27 Dependabot alerts fixed in the dev toolchain: vite (critical, dev server RCE),
  cross-spawn, tar (via node-gyp), glob, minimatch, semver; `yarn npm audit`
  reports nothing
- `node-gyp` and `minimatch` pinned in `resolutions` until glob and fsevents
  pick up the patched majors
- dev dependencies bumped to their latest minor: Vite 8.4, Vitest 5.1, ESLint 10.17,
  typescript-eslint 8.77; TypeScript stays on 6.0 (typescript-eslint supports < 6.1)

## v4.1.1

**Security and tooling.** No API change.

- 9 Dependabot alerts fixed in the dev toolchain (source-map-js, http-cache-semantics,
  brace-expansion, fast-uri, ip-address); `yarn npm audit` reports nothing
- unused `vite-tsconfig-paths` removed
- dev dependencies at their latest version: Vitest 5, tsup 9, ESLint 10.13,
  typescript-eslint 8.72; TypeScript stays on 6.0 (typescript-eslint does not
  support 7 yet)

## v4.1.0

**Responder correlation.** A device announces itself through several records —
a PTR per service type, an SRV and a TXT per instance, an A or AAAA for its
hostname. Until now those arrived one by one and nothing tied them together.
They are now joined on the SRV `target`, the real hostname, and surfaced as a
single `Responder`: addresses plus every service the machine offers.

- new events `RESPONDER_FOUND`, `RESPONDER_UPDATED`, `RESPONDER_LOST`
- new methods `getResponders()`, `getResponder(hostname)`

**Device identification.** Vendor, model and category are inferred from
`_device-info._tcp`, vendor-documented TXT keys, and service types. Every
identity carries a `confidence` level and the `evidence` it was built on —
the library never asserts without saying why.

- `addSignature()` registers your own signatures, evaluated first

**Tree walking.** `scan()` only ever sent the meta-query, which returns service
*types*, not devices. Each PTR now triggers the next step automatically:
types → instances → SRV and TXT. Each name is queried once. `setAutoWalk(false)`
turns it off.

**Cache-flush bit** (RFC 6762 §10.2) is now honoured. The record class was parsed
and then ignored, so a machine that changed address dragged the old one along
indefinitely.

Everything is additive — no existing event, method or type changed.

Miscellaneous : kept 0 prod dependencies Goal. 🎉

## v3.4.5

- Fixed security issue with a vulnerability in vite
- Updated Dev dependencies
- Add changelog.md file to track changes

Miscellaneous : kept 0 prod dependencies Goal. 🎉

## v3.4.4

- Be able to listen for a host by providing one or multiple hosts

```typescript
// Before this PR
const ref = "Mydevice1";
const mdns = new Core([ref,"Device2"]);// with an empty array an error is triggered
mdns.listen();
```

```typescript
// After This PR you can listen for one or multiple hosts separated with "\n"
const mdns = new Core();
mdns.listen("Mydevice1\nDevice2");
// Without any param it will show an error !! 
mdns.listen();
// output : [MDNS ADVANCED] INFO: ❌ Error: Error in MDNS listener! Report: https://www.npmjs.com/package/mdns-listener-advanced
```

- Add unit tests for all files in the project

| File            | % Stmts   | % Branch   | % Funcs   | % Lines   | Uncovered Line #s                                     |
|-----------------|-----------|------------|-----------|-----------|-------------------------------------------------------|
| All files       | 91.18     | 81.89      | 95.83     | 93.87     |                                                       |
| src             | 86.84     | 80         | 93.93     | 90.34     |                                                       |
| Core.ts         | 86.18     | 79.51      | 93.75     | 89.88     | 105-107,262,272-273,344,385-387,450,471-475,515,530   |
| const.ts        | 100       | 100        | 100       | 100       |                                                       |
| types.ts        | 100       | 100        | 100       | 100       |                                                       |
| src/protocol    | 99.03     | 91.3       | 100       | 100       |                                                       |
| DNSBuffer.ts    | 99.03     | 91.3       | 100       | 100       | 24,29                                                 |
| src/utils       | 91.42     | 75         | 100       | 94.11     |                                                       |
| Logger.ts       | 100       | 100        | 100       | 100       |                                                       |
| parsers.ts      | 82.35     | 50         | 100       | 87.5      | 23-24                                                 |

- Fix for mDNS discovery does not work as documented #43

## v3.4.3

- Clean up workflows
- Better workflow on tag release basically I'm reversing the current release-main.yml
- Create Tag from remote or from GitHub UI
- Triggers Release & Build workflow
- publish to Npm and GitHub packages.
- A running example you can now do a yarn start it will run an example inside example.ts file using npx and tsx
- Possibility to import using import {Core} from "mdns-listener-advanced"; and also import Core from "mdns-listener-advanced";
- update Dev dependencies and remove deprecated packages
- We always have 0 Prod dependencies 🎉

## v3.4.2

- Removing rimraf dependency because it includes glob which is a nightmare of CVE security issues
- Add interval for publish to be able to detect the published devices if the listener starts after publish
- Add and fix eslint issues.

## v3.4.0 and v3.4.1

This Release is a refining of the complete rewrite of the core architecture in 3.4.0. The library has moved from being a wrapper around external libraries to a Zero-Dependency, Native Node.js implementation using TypeScript.

### Overview

We have replaced bonjour-service and multicast-dns with a custom, lightweight DNS packet parser/encoder using native dgram sockets. This significantly reduces the bundle size, improves security, and gives us low-level control over the mDNS protocol.

let celebrate our 70th tag/ 56th release with all these exciting changes 🎉

### ✨ Key Features

1. Active Service Discovery (Scanning)

   - New Method: Added core.scan(serviceType).
   - Functionality: Unlike the passive listener, this allows the library to actively query the network.
   - Use Cases: Find all Google Casts (_googlecast._tcp.local), Printers (_ipp._tcp.local), or AirPlay devices (_airplay._tcp.local).

2. Expanded Protocol Support
    - SRV Records: Now parses Service records to extract Ports, Priority, and Weights.
    - PTR Records: Now follows Pointers to discover service instances.
    - A Records: improved IPv4 address extraction.

3. New Event: `EmittedEvent.DISCOVERY`

- A new event type tailored for scanning results.
- Returns a normalized Device object containing type (PTR/SRV/A) and parsed data.

### Other

- Stability & Logic Improvements
- Documentation update Readme refactoring Done

### ⚠️ Breaking Changes

- Internal: The mdnsInstance and publisher properties no longer exist on the Core class (as we removed the libraries they relied on).
- Output: The RAW_RESPONSE event now returns the structure from our custom parser, which may differ slightly from the old library's format.

## Before v3.4.0

- Old library include bonjour and mdns dependencies if you want to use it check the old mdns-listener-advanced library [changes here](https://github.com/aminekun90/mdns_listener_advanced/releases)

- Note : You can still use the old library from version 3.3.6 all versions bellow are not supported and deprecated
