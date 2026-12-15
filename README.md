# sca-supplychain-canary

Benchmark fixture used to compare SCA / software supply chain security scanners.

**Do not install these dependencies.** The manifests intentionally reference:

- historically compromised or malicious npm versions (event-stream 3.3.6 / flatmap-stream 0.1.1, ua-parser-js 0.7.29, coa 2.0.3, rc 1.2.9, eslint-scope 3.7.2, crossenv typosquat)
- protestware / sabotage (node-ipc 10.1.1, colors 1.4.1)
- known-CVE controls (lodash 4.17.15, minimist 1.2.5, axios 0.21.1, jsonwebtoken 8.5.1)
- PyPI: compromised ctx 0.2.2, typosquats jeIlyfish / colourama, and CVE controls (requests, PyYAML, Django, urllib3)
