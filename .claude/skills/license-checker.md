# License Checker Skill

## Purpose
Help developers choose appropriate open source licenses for their projects, ensure compliance with dependency licenses, identify license compatibility issues, and automate license auditing across codebases.

## When to Use
- Before starting a new project (license selection)
- Before adding new dependencies
- During dependency updates
- Before releasing open source software
- When preparing for commercial distribution
- During security audits and compliance reviews
- Before merging pull requests that add dependencies
- When transitioning from proprietary to open source
- During M&A due diligence
- As part of CI/CD pipeline

## What This Skill Covers

### 1. License Selection
- Choosing the right license for your project
- Understanding license implications
- Aligning license with business goals
- Community preferences and norms

### 2. License Compliance
- Dependency license auditing
- License compatibility checking
- Attribution requirements
- Distribution restrictions

### 3. Risk Assessment
- Identifying problematic licenses
- Copyleft contamination risks
- Commercial use restrictions
- Legal liability concerns

### 4. Automation
- CI/CD integration
- Automated license scanning
- License change detection
- Compliance reporting

## Open Source Licenses Explained

### Permissive Licenses

Permissive licenses allow maximum freedom with minimal restrictions.

#### MIT License
```
Permissions:
✓ Commercial use
✓ Modification
✓ Distribution
✓ Private use

Conditions:
• Include license and copyright notice

Limitations:
✗ No liability
✗ No warranty

Use Cases:
- JavaScript libraries (React, Vue, Express)
- Developer tools and utilities
- Projects seeking maximum adoption
- Corporate-friendly projects

Example Projects:
- Node.js, jQuery, Rails, .NET Core
```

#### Apache License 2.0
```
Permissions:
✓ Commercial use
✓ Modification
✓ Distribution
✓ Patent use
✓ Private use

Conditions:
• Include license and copyright notice
• State significant changes
• Include NOTICE file if present

Limitations:
✗ Trademark use
✗ No liability
✗ No warranty

Additional Features:
- Express patent grant
- Patent retaliation clause
- Better protection against patent trolls

Use Cases:
- Enterprise software
- Projects with patent concerns
- Android, Kubernetes, TensorFlow
- Corporate contributions

Example Projects:
- Android, Kubernetes, Apache HTTP Server
```

#### BSD Licenses (2-Clause and 3-Clause)

**BSD 2-Clause (Simplified)**
```
Permissions:
✓ Commercial use
✓ Modification
✓ Distribution
✓ Private use

Conditions:
• Include license and copyright notice

Limitations:
✗ No liability
✗ No warranty

Very similar to MIT, slightly different wording.
```

**BSD 3-Clause (New/Modified)**
```
Same as 2-Clause, plus:

Conditions:
• Cannot use author's name for endorsement
  without permission

Use Cases:
- Academic projects
- Research software
- When you want protection against endorsement misuse

Example Projects:
- Python, NGINX, Redis
```

#### ISC License
```
Very similar to MIT, even simpler wording.
Used by: npm, OpenBSD, Bind DNS

Functionally equivalent to MIT.
```

### Copyleft Licenses

Copyleft licenses require derivative works to use the same license.

#### GNU GPL (General Public License)

**GPL-3.0**
```
Permissions:
✓ Commercial use
✓ Modification
✓ Distribution
✓ Patent use

Conditions:
• Disclose source code
• Include license and copyright notice
• State changes
• Use same license (strong copyleft)

Limitations:
✗ No liability
✗ No warranty

Key Feature: "Viral" - derivative works must be GPL

Impact:
- Any software linking to GPL code must also be GPL
- Cannot combine with proprietary software
- Must provide source code to users
- Anti-Tivoization clauses (GPL-3.0)

Use Cases:
- Free software projects
- Preventing proprietary derivatives
- Ensuring user freedoms

Example Projects:
- Linux kernel (GPL-2.0), GCC, GIMP, WordPress
```

**GPL-2.0 vs GPL-3.0**
```
GPL-2.0:
- More permissive with hardware restrictions
- No patent protection clause
- Used by Linux kernel

GPL-3.0:
- Anti-Tivoization (prevent hardware lockdown)
- Better patent protection
- Better international language
- Not compatible with GPL-2.0

⚠️ GPL-2.0-only and GPL-3.0 are incompatible!
```

#### GNU LGPL (Lesser General Public License)

**LGPL-3.0**
```
Permissions:
✓ Commercial use
✓ Modification
✓ Distribution
✓ Patent use
✓ Linking from proprietary software

Conditions:
• Disclose source code (of LGPL parts only)
• Include license and copyright notice
• State changes
• Use same license (weak copyleft)

Key Feature: "Weak copyleft" - only modifications
to LGPL code must be LGPL. Linking is allowed.

Impact:
- Can use in proprietary software as library
- Must provide LGPL library source
- Modifications to library must be LGPL
- Application code can be proprietary

Use Cases:
- Libraries meant for wide adoption
- When you want copyleft but need proprietary use
- Balancing openness and adoption

Example Projects:
- GNU C Library, Qt (dual-licensed), FFmpeg
```

#### GNU AGPL (Affero General Public License)

**AGPL-3.0**
```
Permissions:
✓ Commercial use
✓ Modification
✓ Distribution
✓ Patent use

Conditions:
• Disclose source code
• Include license and copyright notice
• State changes
• Use same license (network copyleft)
• Provide source to network users

Key Feature: "Network copyleft" - SaaS loophole closed

Impact:
- Must provide source to users accessing over network
- Prevents "ASP loophole" in GPL
- Most restrictive copyleft license
- Cannot use in proprietary SaaS

Use Cases:
- Preventing proprietary SaaS derivatives
- Ensuring freedoms for web service users
- Anti-cloud-washing

Example Projects:
- MongoDB (was AGPL), Mastodon, GitLab (EE parts)

⚠️ MOST RESTRICTIVE - avoid in dependencies
```

#### Mozilla Public License 2.0 (MPL-2.0)

```
Permissions:
✓ Commercial use
✓ Modification
✓ Distribution
✓ Patent use
✓ Can combine with proprietary code

Conditions:
• Disclose source code (file-level copyleft)
• Include license and copyright notice
• Use same license for modified files

Key Feature: "File-level copyleft" - middle ground

Impact:
- Modifications to MPL files must be MPL
- Can add proprietary files to same project
- More permissive than GPL, more protective than MIT
- Compatible with GPL and proprietary licenses

Use Cases:
- When you want some copyleft protection
- Allowing proprietary extensions
- Corporate-friendly copyleft

Example Projects:
- Firefox, Thunderbird, LibreOffice
```

### Creative Commons Licenses

Used for creative works, documentation, and data (not recommended for software).

```
CC0 (Public Domain)
- No restrictions
- Use for data, documentation

CC-BY (Attribution)
- Require attribution
- Most permissive CC license

CC-BY-SA (Attribution-ShareAlike)
- Require attribution
- Derivative works use same license
- Like copyleft for creative works

CC-BY-NC (Attribution-NonCommercial)
- No commercial use
- ⚠️ Not open source!

CC-BY-ND (Attribution-NoDerivatives)
- No modifications allowed
- ⚠️ Not open source!

⚠️ WARNING: Don't use CC licenses (except CC0) for code!
   Use CC-BY for documentation
   Use CC0 for public domain dedication
```

### Public Domain and Permissive Dedications

#### Unlicense
```
Public domain dedication
- No conditions
- No restrictions
- Use for maximum freedom
- May have legal issues in some jurisdictions
```

#### WTFPL (Do What The F*** You Want To Public License)
```
Extremely permissive
- Do whatever you want
- Not recommended for professional projects
```

### Dual Licensing

Offering software under multiple licenses simultaneously.

```
Common Patterns:

1. GPL + Commercial
   - Free version: GPL
   - Paid version: Proprietary
   - Examples: MySQL, Qt, Ghostscript

2. AGPL + Commercial
   - Open source: AGPL
   - Paid: Commercial (avoids AGPL restrictions)
   - Examples: MongoDB (historically), Grafana

3. Apache + MIT
   - Choose either license
   - Maximum compatibility
   - Examples: Some Rust crates

4. MPL + GPL + LGPL
   - Firefox uses this (tri-licensing)
   - Maximum compatibility

Benefits:
- Monetization strategy
- Flexibility for users
- Encourage contributions
- Prevent cloud providers from monetizing

Considerations:
- Requires CLA (Contributor License Agreement)
- All contributors must agree
- Complex to maintain
```

## License Compatibility Matrix

### Quick Reference

```
                  Can be included in →
License ↓        MIT  Apache-2.0  LGPL  GPL  AGPL  Proprietary
─────────────────────────────────────────────────────────────
MIT               ✓      ✓        ✓     ✓    ✓        ✓
Apache-2.0        ✓      ✓        ✓     ✓    ✓        ✓
BSD (2/3)         ✓      ✓        ✓     ✓    ✓        ✓
ISC               ✓      ✓        ✓     ✓    ✓        ✓
LGPL-2.1          ✗      ✗        ✓     ✓    ✓        △¹
LGPL-3.0          ✗      ✗        ✓     ✓    ✓        △¹
GPL-2.0           ✗      ✗        ✗     △²   ✗        ✗
GPL-3.0           ✗      ✗        ✗     ✓    ✓        ✗
AGPL-3.0          ✗      ✗        ✗     ✗    ✓        ✗
MPL-2.0           ✓      ✓        ✓     ✓    ✓        △³
Unlicense/CC0     ✓      ✓        ✓     ✓    ✓        ✓

Legend:
✓ = Compatible
✗ = Incompatible
△ = Conditional

Conditions:
¹ Can link dynamically, cannot modify and distribute as proprietary
² GPL-2.0 and GPL-3.0 are generally incompatible
³ MPL files stay MPL, can add proprietary files
```

### Detailed Compatibility Rules

#### Combining Permissive Licenses
```
✓ MIT + Apache-2.0 = Apache-2.0
✓ MIT + BSD = MIT or BSD
✓ MIT + ISC = MIT or ISC
✓ Apache-2.0 + BSD = Apache-2.0

Rule: Use the more restrictive license for the combined work.
```

#### Combining Permissive with Copyleft
```
✓ MIT → GPL (can use MIT in GPL project)
✓ Apache-2.0 → GPL-3.0 (GPL-3.0 is compatible)
✗ Apache-2.0 → GPL-2.0 (patent clause conflict)
✓ BSD → GPL (can use BSD in GPL project)

Rule: Permissive code can be included in copyleft projects.
      Result must be under copyleft license.
```

#### Combining Copyleft Licenses
```
✗ GPL-2.0 + GPL-3.0 (incompatible)
✓ GPL-2.0-or-later + GPL-3.0 (compatible)
✓ LGPL-3.0 → GPL-3.0 (can upgrade)
✓ GPL-3.0 → AGPL-3.0 (can upgrade)
✗ AGPL-3.0 → GPL-3.0 (cannot downgrade)
✗ GPL + Apache-2.0 + MIT all together (GPL incompatible with Apache-2.0 in some cases)

Rule: Generally cannot combine different copyleft licenses
      unless explicitly compatible or upgrading is allowed.
```

#### Proprietary Compatibility
```
✓ MIT + Proprietary (allowed)
✓ Apache-2.0 + Proprietary (allowed)
✓ BSD + Proprietary (allowed)
△ LGPL + Proprietary (only as library)
✗ GPL + Proprietary (not allowed)
✗ AGPL + Proprietary (not allowed)

Rule: Only permissive licenses (and LGPL as library)
      can be used in proprietary software.
```

### Common Compatibility Scenarios

#### Scenario 1: Web Application
```
Your App: MIT
├─ express (MIT) ✓
├─ react (MIT) ✓
├─ lodash (MIT) ✓
├─ axios (MIT) ✓
└─ some-gpl-library (GPL-3.0) ✗ PROBLEM!

Issue: GPL library makes entire app GPL
Solution:
1. Find MIT/Apache alternative
2. Make app GPL (if acceptable)
3. Don't use the GPL library
```

#### Scenario 2: npm Library
```
Your Library: MIT
├─ dependency-a (MIT) ✓
├─ dependency-b (Apache-2.0) ✓ (upgrade to Apache-2.0)
├─ dependency-c (BSD-3) ✓
└─ dependency-d (LGPL-3.0) ✗ PROBLEM!

Issue: LGPL requires source disclosure
Solution:
1. Remove LGPL dependency
2. Change library license to LGPL
3. Make dependency optional (peer dependency)
```

#### Scenario 3: Commercial Product
```
Your Product: Proprietary
├─ framework (MIT) ✓
├─ library-a (Apache-2.0) ✓
├─ library-b (BSD) ✓
├─ library-c (LGPL-3.0) △ OK if dynamically linked
└─ library-d (GPL-3.0) ✗ CANNOT USE!

Issue: GPL requires your product to be GPL
Solution:
1. Remove GPL dependency immediately
2. Never add GPL dependencies to proprietary software
```

#### Scenario 4: Open Source SaaS
```
Your SaaS: Apache-2.0
├─ backend-lib (MIT) ✓
├─ database-driver (Apache-2.0) ✓
├─ queue-system (MPL-2.0) ✓
└─ analytics (AGPL-3.0) ✗✗ MAJOR PROBLEM!

Issue: AGPL requires your SaaS source to be AGPL
Solution:
1. Remove AGPL dependency IMMEDIATELY
2. Find alternative (many AGPL projects offer commercial licenses)
3. Run AGPL service separately (microservice isolation)

⚠️ AGPL is extremely dangerous for SaaS companies!
```

## How to Choose a License for Your Project

### Decision Tree

```
START: Are you choosing a license?
  │
  ├─ No, company policy decides → Use company standard
  │
  └─ Yes, I can choose
      │
      ├─ Want maximum adoption and freedom?
      │   ├─ Yes → MIT (simplest, most permissive)
      │   └─ Need patent protection? → Apache-2.0
      │
      ├─ Want to prevent proprietary derivatives?
      │   ├─ Software only → GPL-3.0
      │   ├─ Library (allow proprietary apps) → LGPL-3.0
      │   ├─ Web service / SaaS → AGPL-3.0
      │   └─ Want middle ground → MPL-2.0
      │
      ├─ Want dual-licensing business model?
      │   └─ Yes → AGPL-3.0 + Commercial
      │       (forces companies to pay for commercial license)
      │
      └─ Public domain dedication?
          └─ Yes → Unlicense or CC0
```

### License Selection Guide

#### Choose MIT when:
- You want maximum adoption
- You're building a library or framework
- You don't care if others profit from your work
- You want minimal legal complexity
- Example: JavaScript libraries, utilities, small tools

#### Choose Apache-2.0 when:
- You want patent protection
- Working on enterprise software
- Accepting corporate contributions
- Want to prevent patent trolls
- Example: Cloud infrastructure, enterprise tools

#### Choose GPL-3.0 when:
- You want to ensure derivatives stay open
- Building end-user applications
- Philosophically committed to free software
- Want to prevent proprietary forks
- Example: Desktop apps, system utilities

#### Choose LGPL-3.0 when:
- Building a library
- Want copyleft but need wide adoption
- Want to allow proprietary applications to use your library
- Example: System libraries, frameworks

#### Choose AGPL-3.0 when:
- Building a web service or SaaS
- Want to close the "ASP loophole"
- Want to force competitors to open source or buy license
- Dual-licensing business model
- Example: Databases, monitoring tools, SaaS platforms

#### Choose MPL-2.0 when:
- Want weak copyleft (file-level)
- Want to allow mixing with proprietary code
- Building a library or framework
- Want middle ground between MIT and GPL
- Example: Browser components, libraries

#### Choose BSD-3-Clause when:
- Similar to MIT but want endorsement protection
- Academic or research projects
- Example: University projects, research software

#### Choose Unlicense/CC0 when:
- Want to dedicate to public domain
- No restrictions whatsoever
- Example: Code snippets, examples, tutorials

### License Selection Questionnaire

Answer these questions to choose a license:

```
1. Can others use your code in proprietary software?
   [ ] Yes, I don't mind → Permissive (MIT/Apache)
   [ ] No, must stay open source → Copyleft (GPL/AGPL)
   [ ] Yes, but modifications must be shared → Weak copyleft (LGPL/MPL)

2. Do you want patent protection?
   [ ] Yes → Apache-2.0 or GPL-3.0
   [ ] No → MIT or GPL-2.0

3. Is this a library or application?
   [ ] Library → MIT, Apache-2.0, LGPL-3.0, or MPL-2.0
   [ ] Application → MIT, Apache-2.0, or GPL-3.0
   [ ] Web service → MIT, Apache-2.0, or AGPL-3.0

4. Do you plan to offer commercial licenses?
   [ ] Yes → AGPL-3.0 + Commercial (dual licensing)
   [ ] No → MIT or Apache-2.0

5. Are you accepting contributions from corporations?
   [ ] Yes → Apache-2.0 (corporate-friendly)
   [ ] No → MIT or GPL

6. Do you want maximum adoption?
   [ ] Yes → MIT (most permissive)
   [ ] No, I want to ensure freedoms → GPL/AGPL

7. Is this project owned by a company?
   [ ] Yes → Company policy decides (often Apache-2.0)
   [ ] No, personal project → Choose based on philosophy

8. Do you want to prevent cloud providers from monetizing your work?
   [ ] Yes → AGPL-3.0 or dual licensing
   [ ] No → MIT or Apache-2.0
```

### Community Norms by Language/Platform

```
JavaScript/Node.js
└─ Standard: MIT
   └─ Reasoning: Maximum compatibility, npm ecosystem standard
   └─ Examples: React, Vue, Express, Lodash

Python
└─ Standard: MIT or Apache-2.0
   └─ Reasoning: PyPI defaults to MIT
   └─ Examples: Django (BSD), Flask (BSD), Pandas (BSD)

Ruby
└─ Standard: MIT
   └─ Reasoning: RubyGems standard
   └─ Examples: Rails (MIT), Sinatra (MIT)

Go
└─ Standard: Apache-2.0 or MIT
   └─ Reasoning: Google (Apache-2.0), community (MIT)
   └─ Examples: Kubernetes (Apache-2.0), Docker (Apache-2.0)

Rust
└─ Standard: MIT + Apache-2.0 (dual)
   └─ Reasoning: Rust community convention
   └─ Examples: Most Rust crates dual-licensed

Java
└─ Standard: Apache-2.0
   └─ Reasoning: Enterprise preference
   └─ Examples: Spring (Apache-2.0), Maven (Apache-2.0)

C/C++
└─ Standard: Varies (MIT, BSD, GPL)
   └─ Reasoning: Depends on project type
   └─ Examples: Linux (GPL-2.0), LLVM (Apache-2.0)

.NET
└─ Standard: MIT
   └─ Reasoning: Microsoft's standard for .NET Core
   └─ Examples: .NET (MIT), ASP.NET (MIT)

Databases
└─ Standard: AGPL-3.0 or dual licensing
   └─ Reasoning: Prevent cloud provider monetization
   └─ Examples: MongoDB (SSPL/custom), InfluxDB (varies)
```

## Checking Dependency Licenses

### Manual Inspection

#### Node.js/npm
```bash
# View single package license
npm view package-name license

# View package.json
cat node_modules/package-name/package.json | grep license

# Find LICENSE file
find node_modules/package-name -name "LICENSE*" -o -name "COPYING*"

# Check multiple packages
npm view express license
npm view react license
npm view lodash license
```

#### Python/pip
```bash
# Show package info including license
pip show package-name

# List all package licenses
pip-licenses

# Check requirements
pip-licenses --from=requirements.txt

# Find LICENSE file
find venv/lib/python*/site-packages/package-name -name "LICENSE*"
```

#### Ruby/Bundler
```bash
# Check gem license
gem specification package-name license

# List all gem licenses
bundle exec gem list

# Check Gemfile.lock licenses
cat Gemfile.lock
```

#### Go
```bash
# Check module license
go list -m -json package-name | grep License

# Find LICENSE file
find $GOPATH/pkg/mod/package-name -name "LICENSE*"
```

#### Rust
```bash
# Check crate license
cargo metadata --format-version 1 | jq '.packages[] | {name: .name, license: .license}'

# List all licenses
cargo tree --format "{p} {l}"
```

### Automated Tools

#### license-checker (npm)

Most popular tool for Node.js projects.

```bash
# Install globally
npm install -g license-checker

# Basic usage
license-checker

# Production dependencies only
license-checker --production

# Output to JSON
license-checker --json > licenses.json

# Output to CSV
license-checker --csv > licenses.csv

# Custom format
license-checker --customFormat '{name}:{license}:{repository}'

# Only show specific licenses
license-checker --onlyAllow 'MIT;Apache-2.0;BSD-3-Clause'

# Exclude specific licenses
license-checker --exclude 'GPL-3.0;AGPL-3.0'

# Show packages with unknown licenses
license-checker --unknown

# Generate summary
license-checker --summary

# Include package.json details
license-checker --json --files 'package.json'

# Fail on specific licenses (CI/CD)
license-checker --failOn 'GPL-3.0;AGPL-3.0' || exit 1

# Advanced filtering
license-checker \
  --production \
  --json \
  --out licenses.json \
  --onlyAllow 'MIT;Apache-2.0;BSD-2-Clause;BSD-3-Clause;ISC;CC0-1.0' \
  --excludePackages 'test-package;dev-package'
```

**Sample output:**
```
├─ express@4.18.2
│  ├─ licenses: MIT
│  ├─ repository: https://github.com/expressjs/express
│  ├─ publisher: TJ Holowaychuk
│  └─ licenseFile: /path/to/node_modules/express/LICENSE

├─ react@18.2.0
│  ├─ licenses: MIT
│  ├─ repository: https://github.com/facebook/react
│  └─ licenseFile: /path/to/node_modules/react/LICENSE

└─ some-gpl-package@1.0.0
   ├─ licenses: GPL-3.0
   ├─ repository: https://github.com/user/package
   └─ ⚠️  WARNING: GPL license detected!
```

#### license-checker-rseidelsohn (npm)

Fork of license-checker with more features.

```bash
npm install -g license-checker-rseidelsohn

# Same commands as license-checker, plus:

# Generate markdown report
license-checker-rseidelsohn --markdown > LICENSES.md

# Include direct vs transitive
license-checker-rseidelsohn --direct 0

# Limit depth
license-checker-rseidelsohn --depth 3
```

#### nlf (Node License Finder)

```bash
# Install
npm install -g nlf

# Basic scan
nlf

# Find specific format
nlf --format standard

# Check summary
nlf --summary detail
```

#### licensee (npm)

```bash
# Install
npm install -g licensee

# Check licenses against allow list
licensee --production --errors-only

# Initialize config
licensee init

# With config file (.licensee.json)
{
  "licenses": {
    "spdx": ["MIT", "Apache-2.0", "BSD-3-Clause"],
    "corrections": {
      "old-package": "MIT"
    }
  }
}
```

### pip-licenses (Python)

Comprehensive license checker for Python.

```bash
# Install
pip install pip-licenses

# Basic usage
pip-licenses

# Table format (default)
pip-licenses --format=plain-vertical

# Markdown format
pip-licenses --format=markdown

# JSON format
pip-licenses --format=json > licenses.json

# CSV format
pip-licenses --format=csv > licenses.csv

# HTML format
pip-licenses --format=html > licenses.html

# With URL to license file
pip-licenses --with-urls

# With license text
pip-licenses --with-license-file --no-license-path

# Check requirements.txt
pip-licenses --from=requirements.txt

# Filter by license
pip-licenses --filter-strings 'MIT,Apache'

# Fail on specific licenses
pip-licenses \
  --fail-on 'GPL-3.0;AGPL-3.0' \
  --allow-only 'MIT;Apache-2.0;BSD-3-Clause'

# Ignore packages
pip-licenses --ignore-packages 'test-package;dev-tool'

# Summary view
pip-licenses --summary

# Complete report
pip-licenses \
  --format=markdown \
  --with-urls \
  --with-description \
  --with-authors \
  --output-file=LICENSES.md
```

**Sample output:**
```
 Name           Version    License
 Django         4.2.0      BSD License
 requests       2.28.2     Apache 2.0
 numpy          1.24.2     BSD License
 Flask          2.3.0      BSD-3-Clause
 problematic    1.0.0      GPL-3.0  ⚠️ WARNING
```

### go-licenses (Go)

Official Google tool for Go license compliance.

```bash
# Install
go install github.com/google/go-licenses@latest

# Check licenses
go-licenses check ./...

# List all licenses
go-licenses report ./...

# CSV report
go-licenses csv ./...

# Save license files
go-licenses save ./... --save_path=./licenses

# Check for forbidden licenses
go-licenses check \
  --disallowed_types=forbidden,restricted \
  ./...

# Ignore specific packages
go-licenses check \
  --ignore github.com/example/internal \
  ./...

# Configuration file (go-licenses.yaml)
disallowed_types:
  - forbidden
  - restricted
  - reciprocal

allowed_licenses:
  - MIT
  - Apache-2.0
  - BSD-3-Clause

ignored_packages:
  - github.com/company/internal
```

### license-maven-plugin (Java)

Maven plugin for license management.

```xml
<!-- Add to pom.xml -->
<plugin>
  <groupId>org.codehaus.mojo</groupId>
  <artifactId>license-maven-plugin</artifactId>
  <version>2.2.0</version>
  <configuration>
    <includedScopes>compile</includedScopes>
    <licenseMerges>
      <licenseMerge>Apache 2.0|Apache License, Version 2.0</licenseMerge>
      <licenseMerge>BSD|BSD License|BSD-3-Clause</licenseMerge>
      <licenseMerge>MIT|MIT License</licenseMerge>
    </licenseMerges>
  </configuration>
  <executions>
    <execution>
      <id>download-licenses</id>
      <goals>
        <goal>download-licenses</goal>
        <goal>add-third-party</goal>
      </goals>
    </execution>
  </executions>
</plugin>
```

```bash
# Generate license report
mvn license:download-licenses

# Generate third-party license file
mvn license:add-third-party

# Fail on missing licenses
mvn license:add-third-party -Dlicense.failOnMissing=true

# Fail on blacklisted licenses
mvn license:add-third-party -Dlicense.failOnBlacklist=true

# Configure in pom.xml
<configuration>
  <failOnBlacklist>true</failOnBlacklist>
  <excludedGroups>com.company.internal</excludedGroups>
  <includedLicenses>
    <includedLicense>Apache 2.0</includedLicense>
    <includedLicense>MIT</includedLicense>
    <includedLicense>BSD</includedLicense>
  </includedLicenses>
  <excludedLicenses>
    <excludedLicense>GPL</excludedLicense>
    <excludedLicense>AGPL</excludedLicense>
  </excludedLicenses>
</configuration>
```

### gradle-license-plugin (Gradle)

```gradle
// build.gradle
plugins {
    id "com.github.hierynomus.license" version "0.16.1"
}

license {
    header = file('LICENSE-HEADER.txt')
    includes(["**/*.java", "**/*.kt"])
    strictCheck true
}

// Or use jk1.dependency-license-report
plugins {
    id 'com.github.jk1.dependency-license-report' version '2.5'
}

licenseReport {
    renderers = [
        new com.github.jk1.license.render.InventoryHtmlReportRenderer(),
        new com.github.jk1.license.render.CsvReportRenderer()
    ]
    filters = [new com.github.jk1.license.filter.LicenseBundleNormalizer()]
    allowedLicensesFile = file('allowed-licenses.json')
}
```

```bash
# Generate report
./gradlew generateLicenseReport

# Check licenses
./gradlew checkLicense
```

### Other Universal Tools

#### FOSSology

Open source license compliance system.

```bash
# Install via Docker
docker pull fossology/fossology

# Run scanner
docker run -p 8081:80 fossology/fossology

# Upload and scan projects through web UI
```

#### ScanCode Toolkit

Comprehensive license and copyright scanner.

```bash
# Install
pip install scancode-toolkit

# Scan directory
scancode -clpieu --json-pp output.json /path/to/code

# Options:
# -c: copyright
# -l: licenses
# -p: packages
# -i: info
# -e: emails
# -u: urls

# HTML output
scancode -clpieu --html output.html /path/to/code

# Only licenses
scancode -l --json-pp licenses.json /path/to/code

# Summary only
scancode -l --license-score 80 --summary /path/to/code
```

#### FOSSA CLI

Commercial tool (free for open source).

```bash
# Install
curl -H 'Cache-Control: no-cache' https://raw.githubusercontent.com/fossas/fossa-cli/master/install-latest.sh | bash

# Analyze project
fossa analyze

# Test for issues
fossa test

# Report
fossa report licenses > licenses.txt
```

#### licensebat

Simple license checker with config file.

```bash
# Install
npm install -g licensebat

# Create config (.licensebat.json)
{
  "dependencies": true,
  "devDependencies": false,
  "peerDependencies": false,
  "licenses": {
    "allow": ["MIT", "Apache-2.0", "BSD-3-Clause"],
    "deny": ["GPL-3.0", "AGPL-3.0"]
  }
}

# Run check
licensebat --path /path/to/project

# CI mode (fail on violations)
licensebat --path . --failOnViolation
```

## License Compliance Issues

### Common Problems

#### 1. GPL Contamination

**Problem:** GPL dependency makes entire project GPL.

```
Your MIT Project
└─ express (MIT)
    └─ some-library (MIT)
        └─ deep-dependency (GPL-3.0)  ❌

Result: Your project must be GPL-3.0!
```

**Detection:**
```bash
# Find GPL licenses in dependency tree
license-checker --production | grep GPL

# More specific
license-checker --json | jq '.[] | select(.licenses | contains("GPL"))'

# Python
pip-licenses | grep GPL

# Go
go-licenses check ./... 2>&1 | grep GPL
```

**Solutions:**
```bash
# Option 1: Remove GPL dependency
npm uninstall problematic-package

# Option 2: Find alternative
npm search alternative-to-gpl-package --prefer=MIT

# Option 3: Fork and relicense (if you own copyright)
# Option 4: Change your project license to GPL (last resort)

# Option 5: Request exception from copyright holder
# Write to maintainer asking for dual license or permission
```

#### 2. AGPL in SaaS

**Problem:** AGPL requires providing source to network users.

```
Your SaaS Application (Proprietary)
└─ agpl-database-client (AGPL-3.0)  ❌❌

Result: Must open source entire SaaS application!
```

**Detection:**
```bash
# Find AGPL in dependencies
license-checker --production | grep AGPL

# Alert on AGPL
license-checker --failOn 'AGPL-3.0;AGPL-1.0' || {
  echo "⚠️⚠️ AGPL LICENSE DETECTED - CRITICAL! ⚠️⚠️"
  exit 1
}
```

**Solutions:**
```bash
# IMMEDIATELY remove AGPL dependency
npm uninstall agpl-package

# Check for alternatives with commercial licenses
# Example: MongoDB (SSPL) → PostgreSQL (PostgreSQL License)
# Example: InfluxDB (AGPL parts) → TimescaleDB (Apache-2.0)

# If no alternative:
# 1. Purchase commercial license from vendor
# 2. Run as separate service (controversial, legal grey area)
# 3. Don't use the software
```

#### 3. Missing Licenses

**Problem:** Dependency has no license or unclear license.

```
some-package@1.0.0
└─ licenses: UNKNOWN  ⚠️
```

**Detection:**
```bash
# Find packages with unknown licenses
license-checker --unknown

# More detailed
license-checker --json | jq '.[] | select(.licenses == "UNKNOWN" or .licenses == null)'

# Python
pip-licenses | grep UNKNOWN
```

**Solutions:**
```bash
# 1. Check repository manually
npm view package-name repository
# Visit repo and look for LICENSE file

# 2. Contact maintainer
# Open GitHub issue asking for license

# 3. Assume all rights reserved (cannot use)

# 4. Find alternative with clear license

# 5. Document the risk
echo "package-name: No license found - assuming proprietary" >> LICENSE-RISKS.md
```

#### 4. License Changes

**Problem:** Package changes license between versions.

```
package@1.0.0 (MIT) ✓
package@2.0.0 (AGPL-3.0) ❌
```

**Detection:**
```bash
# Compare licenses across versions
npm view package-name@1.0.0 license
npm view package-name@2.0.0 license

# Check changelog
npm view package-name@2.0.0 --json | jq .version

# Automated detection in CI/CD (see below)
```

**Solutions:**
```bash
# 1. Pin to older version with acceptable license
npm install package-name@1.0.0 --save-exact

# 2. Fork old version
# 3. Find alternative
# 4. Negotiate with maintainer
```

#### 5. Attribution Missing

**Problem:** Required attribution not provided.

```
MIT/Apache/BSD require including copyright notice
and license text in distribution.
```

**Solutions:**
```bash
# Generate THIRD-PARTY-LICENSES.txt
license-checker --csv > THIRD-PARTY-LICENSES.csv

# Or markdown
license-checker-rseidelsohn --markdown > THIRD-PARTY-LICENSES.md

# Include in distribution
# For web apps: /licenses or /legal page
# For npm packages: THIRD-PARTY-LICENSES.txt in package
# For binaries: Include in installer/about dialog
```

### Risk Assessment

```
Risk Level Matrix:

CRITICAL (immediate action required):
- GPL in MIT/Apache project
- AGPL in any proprietary project
- AGPL in SaaS application
- Commercial software with GPL dependencies

HIGH (address within week):
- LGPL used incorrectly (static linking)
- Missing licenses in production dependencies
- License incompatibilities
- GPL-2.0 + Apache-2.0 combination

MEDIUM (address within month):
- Unclear license terms
- Deprecated packages with license issues
- Attribution requirements not met
- License changes in minor updates

LOW (monitor):
- Dev dependencies with restrictive licenses
- Dual-licensed with acceptable option
- Permissive license variations (MIT vs ISC)
```

## License Violations and How to Fix Them

### Identifying Violations

#### Automated Scanning

```bash
# Run comprehensive scan
license-checker \
  --production \
  --failOn 'GPL-2.0;GPL-3.0;AGPL-1.0;AGPL-3.0;SSPL-1.0' \
  --excludePrivatePackages \
  > license-report.txt || {
    echo "❌ License violations found!"
    cat license-report.txt
    exit 1
  }

# Python equivalent
pip-licenses \
  --fail-on 'GPL-2.0;GPL-3.0;AGPL-1.0;AGPL-3.0' \
  --allow-only 'MIT;Apache-2.0;BSD-3-Clause;ISC' \
  || exit 1

# Create violation report
license-checker --json | jq '
  to_entries |
  map(select(.value.licenses | contains("GPL") or contains("AGPL"))) |
  map({
    package: .key,
    license: .value.licenses,
    repository: .value.repository
  })
' > violations.json
```

### Fixing Violations

#### Step 1: Identify the violation

```bash
# Example output
{
  "package": "problematic-lib@2.0.0",
  "license": "GPL-3.0",
  "repository": "https://github.com/user/problematic-lib",
  "path": "node_modules/express/node_modules/problematic-lib"
}
```

#### Step 2: Understand the impact

```bash
# Find what depends on it
npm ls problematic-lib

# Output shows dependency chain:
your-app@1.0.0
└─ express@4.18.0
   └─ problematic-lib@2.0.0

# This means express pulls in GPL code
```

#### Step 3: Choose a remediation strategy

**Strategy A: Update parent package**
```bash
# Check if newer version of express fixes it
npm outdated express

# Update express
npm update express

# Verify issue is fixed
npm ls problematic-lib  # Should be gone
license-checker | grep problematic-lib  # Should return nothing
```

**Strategy B: Replace package**
```bash
# Find alternatives to problematic-lib
npm search alternative-to-problematic-lib

# Or search on:
# - npms.io
# - bundlephobia.com
# - npm trends

# Replace express with alternative that doesn't use GPL dep
npm uninstall express
npm install fastify  # Example alternative
```

**Strategy C: Remove feature**
```bash
# If dependency is for a non-critical feature
npm uninstall express-optional-feature

# Update code to handle missing feature
# Add feature flag or graceful degradation
```

**Strategy D: Negotiate with maintainer**
```markdown
# Open GitHub issue on problematic-lib

Subject: Request for dual licensing or MIT relicense

Hello,

We're using problematic-lib in our MIT-licensed project, but the GPL-3.0
license is incompatible with our project's license.

Would you consider:
1. Dual-licensing under MIT + GPL-3.0?
2. Relicensing to MIT or Apache-2.0?
3. Providing a commercial license?

This would greatly benefit the community and increase adoption.

Thank you for your consideration.
```

**Strategy E: Fork and replace**
```bash
# Last resort: fork the dependency and relicense
# (only if you have legal right - e.g., contributor agreement)

# 1. Fork repository
git clone https://github.com/user/problematic-lib
cd problematic-lib

# 2. Remove copyleft code or replace with permissive alternative
# ... make changes ...

# 3. Change license to MIT
cat > LICENSE << 'EOF'
MIT License
Copyright (c) 2025 Your Name
...
EOF

# 4. Publish to npm with different name
npm publish --access public

# 5. Use your fork
npm install @yourscope/permissive-lib
```

#### Step 4: Verify fix

```bash
# Verify violation is resolved
license-checker --production | grep GPL
# Should return nothing

# Verify app still works
npm test
npm run build
npm start

# Update documentation
echo "Replaced problematic-lib with alternative-lib" >> CHANGELOG.md
```

#### Step 5: Prevent future violations

```bash
# Add pre-commit hook
# .husky/pre-commit

#!/bin/sh
if git diff --cached --name-only | grep -q "package-lock.json"; then
  echo "Checking for license violations..."
  license-checker --failOn 'GPL-2.0;GPL-3.0;AGPL-1.0;AGPL-3.0' || {
    echo "❌ License violation detected! Cannot commit."
    exit 1
  }
fi
```

### Common Violation Scenarios

#### Scenario 1: Transitive GPL dependency

```bash
# Problem:
your-app (MIT)
└─ some-lib (MIT)
   └─ deep-dep (GPL-3.0)  # Hidden violation

# Fix:
# 1. Update some-lib to version without GPL dep
npm update some-lib

# 2. Or use npm overrides (npm 8.3+)
# package.json:
{
  "overrides": {
    "some-lib": {
      "deep-dep": "^2.0.0"  // Version with MIT license
    }
  }
}

# 3. Or use resolutions (Yarn)
# package.json:
{
  "resolutions": {
    "deep-dep": "^2.0.0"
  }
}
```

#### Scenario 2: LGPL linked statically

```bash
# Problem:
# Using LGPL library in proprietary app
# Linking statically (embedding code)

# Fix:
# 1. Dynamic linking only (load at runtime)
# 2. Or find MIT/Apache alternative
# 3. Or change app license to LGPL
# 4. Or purchase commercial license
```

#### Scenario 3: Missing attribution

```bash
# Problem:
# Using MIT libraries but not providing attribution

# Fix:
# 1. Generate license file
license-checker-rseidelsohn --markdown > THIRD-PARTY-LICENSES.md

# 2. Include in distribution
cp THIRD-PARTY-LICENSES.md dist/

# 3. For web apps, create /licenses page
mkdir public/licenses
cp THIRD-PARTY-LICENSES.md public/licenses/index.md

# 4. Link from About page
# Add to footer: <a href="/licenses">Third Party Licenses</a>
```

### Documentation Template

Create `LICENSE-COMPLIANCE.md`:

```markdown
# License Compliance Report

## Project License
This project is licensed under MIT License.

## Dependency Licenses

### Allowed Licenses
- MIT
- Apache-2.0
- BSD-2-Clause
- BSD-3-Clause
- ISC
- CC0-1.0

### Prohibited Licenses
- GPL-2.0, GPL-3.0 (copyleft)
- AGPL-1.0, AGPL-3.0 (strong copyleft)
- SSPL-1.0 (restricted)
- Any commercial/proprietary licenses

## License Audit Results

Last audit: 2025-11-08

Total dependencies: 458
- Production: 32
- Development: 426

License breakdown:
- MIT: 380
- Apache-2.0: 52
- BSD-3-Clause: 18
- ISC: 8

## Known Issues

### None

Last checked: All dependencies compliant.

## Attribution

See [THIRD-PARTY-LICENSES.md](./THIRD-PARTY-LICENSES.md) for full attribution.

## Compliance Process

1. Run `npm run license-check` before each release
2. Review any new dependencies before merging PRs
3. Update this document quarterly
4. Report violations to legal team immediately

## Contact

For license questions: legal@company.com
```

## CI/CD Integration for License Checks

### GitHub Actions

```yaml
# .github/workflows/license-check.yml
name: License Compliance

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]
  schedule:
    - cron: '0 0 * * 1'  # Weekly on Monday

jobs:
  license-check:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Install dependencies
        run: npm ci

      - name: Install license-checker
        run: npm install -g license-checker

      - name: Check licenses
        run: |
          license-checker \
            --production \
            --failOn 'GPL-2.0;GPL-3.0;AGPL-1.0;AGPL-3.0;SSPL-1.0;UNKNOWN' \
            --onlyAllow 'MIT;Apache-2.0;BSD-2-Clause;BSD-3-Clause;ISC;CC0-1.0;Unlicense;Python-2.0;0BSD' \
            || {
              echo "❌ License violations found!"
              exit 1
            }

      - name: Generate license report
        run: |
          license-checker --json > license-report.json
          license-checker --markdown > THIRD-PARTY-LICENSES.md

      - name: Upload license report
        uses: actions/upload-artifact@v3
        with:
          name: license-report
          path: |
            license-report.json
            THIRD-PARTY-LICENSES.md

      - name: Check for license changes
        if: github.event_name == 'pull_request'
        run: |
          # Compare licenses with main branch
          git fetch origin main
          git checkout origin/main -- package-lock.json
          mv package-lock.json package-lock-main.json
          git checkout HEAD -- package-lock.json

          # Generate reports for both
          npm ci
          license-checker --json > licenses-pr.json

          npm ci --package-lock-only --package-lock=package-lock-main.json
          license-checker --json > licenses-main.json

          # Compare (requires jq)
          diff <(jq -S 'to_entries | map(.value.licenses) | sort' licenses-main.json) \
               <(jq -S 'to_entries | map(.value.licenses) | sort' licenses-pr.json) \
               || {
                 echo "⚠️ License changes detected in PR"
                 # Don't fail, just warn
               }

      - name: Comment on PR
        if: github.event_name == 'pull_request' && failure()
        uses: actions/github-script@v6
        with:
          script: |
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: '❌ **License check failed**\n\nThis PR introduces dependencies with incompatible licenses.\n\nPlease review the license-check workflow logs.'
            })

  python-license-check:
    runs-on: ubuntu-latest
    if: hashFiles('requirements.txt') != ''

    steps:
      - uses: actions/checkout@v3

      - name: Setup Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.11'

      - name: Install pip-licenses
        run: pip install pip-licenses

      - name: Check Python licenses
        run: |
          pip install -r requirements.txt
          pip-licenses \
            --fail-on 'GPL-2.0;GPL-3.0;AGPL-1.0;AGPL-3.0' \
            --allow-only 'MIT;Apache-2.0;BSD-3-Clause;BSD-2-Clause;PSF-2.0;ISC;MPL-2.0' \
            || exit 1

      - name: Generate Python license report
        run: |
          pip-licenses --format=markdown --with-urls > PYTHON-LICENSES.md

      - name: Upload report
        uses: actions/upload-artifact@v3
        with:
          name: python-licenses
          path: PYTHON-LICENSES.md

  fossa-scan:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3

      - name: Run FOSSA scan
        uses: fossas/fossa-action@v1
        with:
          api-key: ${{ secrets.FOSSA_API_KEY }}

      - name: Run FOSSA test
        uses: fossas/fossa-action@v1
        with:
          api-key: ${{ secrets.FOSSA_API_KEY }}
          run-tests: true
```

### GitLab CI

```yaml
# .gitlab-ci.yml
stages:
  - compliance

license-check:
  stage: compliance
  image: node:18
  script:
    - npm ci
    - npm install -g license-checker
    - |
      license-checker \
        --production \
        --failOn 'GPL-2.0;GPL-3.0;AGPL-1.0;AGPL-3.0' \
        --json > license-report.json || {
          echo "❌ License violations found!"
          exit 1
        }
    - license-checker --markdown > THIRD-PARTY-LICENSES.md
  artifacts:
    reports:
      license_scanning: license-report.json
    paths:
      - THIRD-PARTY-LICENSES.md
  only:
    - merge_requests
    - main

python-license-check:
  stage: compliance
  image: python:3.11
  script:
    - pip install pip-licenses
    - pip install -r requirements.txt
    - pip-licenses --fail-on 'GPL-2.0;GPL-3.0;AGPL-1.0;AGPL-3.0'
    - pip-licenses --format=markdown > PYTHON-LICENSES.md
  artifacts:
    paths:
      - PYTHON-LICENSES.md
  only:
    changes:
      - requirements.txt
```

### Jenkins Pipeline

```groovy
pipeline {
    agent any

    stages {
        stage('License Check') {
            steps {
                script {
                    // Install license-checker
                    sh 'npm install -g license-checker'

                    // Run license check
                    def licenseCheck = sh(
                        script: '''
                            license-checker \
                                --production \
                                --failOn 'GPL-2.0;GPL-3.0;AGPL-1.0;AGPL-3.0' \
                                --json > license-report.json
                        ''',
                        returnStatus: true
                    )

                    if (licenseCheck != 0) {
                        currentBuild.result = 'FAILURE'
                        error('License violations detected!')
                    }

                    // Generate report
                    sh 'license-checker --markdown > THIRD-PARTY-LICENSES.md'
                }
            }
        }

        stage('Python License Check') {
            when {
                expression { fileExists('requirements.txt') }
            }
            steps {
                sh 'pip install pip-licenses'
                sh 'pip install -r requirements.txt'
                sh '''
                    pip-licenses \
                        --fail-on 'GPL-2.0;GPL-3.0;AGPL-1.0;AGPL-3.0' \
                        --format=markdown > PYTHON-LICENSES.md
                '''
            }
        }

        stage('Archive Reports') {
            steps {
                archiveArtifacts artifacts: '*-LICENSES.md, license-report.json'
            }
        }
    }

    post {
        failure {
            emailext(
                subject: "License violation in ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: "License check failed. See ${env.BUILD_URL}",
                to: "legal@company.com"
            )
        }
    }
}
```

### Pre-commit Hook

```bash
# .husky/pre-commit
#!/bin/sh
. "$(dirname "$0")/_/husky.sh"

# License check on package.json changes
if git diff --cached --name-only | grep -qE "package(-lock)?.json|requirements.txt|go.mod"; then
  echo "📋 Checking licenses..."

  # Node.js
  if git diff --cached --name-only | grep -q "package.json"; then
    if command -v license-checker &> /dev/null; then
      license-checker \
        --production \
        --failOn 'GPL-2.0;GPL-3.0;AGPL-1.0;AGPL-3.0;UNKNOWN' \
        --summary || {
          echo "❌ License violations detected!"
          echo "Run 'license-checker' for details"
          exit 1
        }
    else
      echo "⚠️  license-checker not installed, skipping check"
      echo "Install: npm install -g license-checker"
    fi
  fi

  # Python
  if git diff --cached --name-only | grep -q "requirements.txt"; then
    if command -v pip-licenses &> /dev/null; then
      pip-licenses --fail-on 'GPL-2.0;GPL-3.0;AGPL-1.0;AGPL-3.0' || {
        echo "❌ Python license violations detected!"
        exit 1
      }
    fi
  fi

  echo "✓ License check passed"
fi
```

### Package.json Scripts

```json
{
  "scripts": {
    "license-check": "license-checker --production --failOn 'GPL-2.0;GPL-3.0;AGPL-1.0;AGPL-3.0;UNKNOWN'",
    "license-report": "license-checker --json > license-report.json && license-checker --markdown > THIRD-PARTY-LICENSES.md",
    "license-summary": "license-checker --summary",
    "precommit": "npm run license-check",
    "prepublishOnly": "npm run license-check && npm run license-report"
  }
}
```

### Automated Monitoring

```yaml
# .github/workflows/license-monitor.yml
name: Weekly License Audit

on:
  schedule:
    - cron: '0 0 * * 1'  # Every Monday at midnight
  workflow_dispatch:  # Allow manual trigger

jobs:
  audit:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Install dependencies
        run: npm ci

      - name: Full license audit
        run: |
          npm install -g license-checker
          license-checker --json > current-licenses.json

      - name: Compare with previous audit
        run: |
          # Download previous audit from artifacts
          # Compare licenses
          # Report new/changed/removed licenses

      - name: Check for new restrictive licenses
        run: |
          license-checker --json | jq '
            to_entries |
            map(select(.value.licenses | contains("GPL") or contains("AGPL"))) |
            length
          ' | read count
          if [ "$count" -gt 0 ]; then
            echo "⚠️ Found $count GPL/AGPL licensed packages"
            # Send notification
          fi

      - name: Create issue if problems found
        if: failure()
        uses: actions/github-script@v6
        with:
          script: |
            github.rest.issues.create({
              owner: context.repo.owner,
              repo: context.repo.repo,
              title: 'License compliance issue detected',
              body: 'Weekly license audit found issues. Please review.',
              labels: ['legal', 'compliance']
            })
```

## Best Practices

### 1. Establish License Policy

Create `LICENSE-POLICY.md`:

```markdown
# License Policy

## Approved Licenses

### Preferred (Always Allowed)
- MIT
- Apache-2.0
- BSD-2-Clause
- BSD-3-Clause
- ISC

### Acceptable (Case-by-Case)
- MPL-2.0 (Mozilla Public License)
- LGPL-2.1, LGPL-3.0 (if used as library only)
- CC0-1.0 (for data/documentation)

### Prohibited (Never Use)
- GPL-2.0, GPL-3.0 (copyleft)
- AGPL-1.0, AGPL-3.0 (strong copyleft)
- SSPL-1.0 (Server Side Public License)
- Any proprietary/commercial license without approval
- UNKNOWN or missing licenses

## Review Process

### For New Dependencies
1. Run `npm run license-check` before adding
2. Review license in package repository
3. Document in PR if non-standard license
4. Get legal approval for grey-area licenses

### For Updates
1. Automated CI checks on every PR
2. Review license changes in major updates
3. Alert team if license changes

### Exceptions
All exceptions require:
- Legal team approval
- Documentation in LICENSE-EXCEPTIONS.md
- Regular review (quarterly)

## Responsibilities

- **Developers**: Check licenses before adding dependencies
- **Reviewers**: Verify license compliance in PRs
- **Legal Team**: Final approval for exceptions
- **DevOps**: Maintain CI/CD license checks

## Resources

- [Choose a License](https://choosealicense.com/)
- [SPDX License List](https://spdx.org/licenses/)
- [TLDRLegal](https://tldrlegal.com/)
```

### 2. Dependency Vetting Checklist

Before adding any dependency:

```markdown
## Dependency Vetting Checklist

Package: _______________________
Version: _______________________
License: _______________________

- [ ] License is on approved list
- [ ] License file exists in package
- [ ] No conflicting licenses in transitive dependencies
- [ ] Actively maintained (updated within 6 months)
- [ ] No known security vulnerabilities
- [ ] Reasonable number of dependencies
- [ ] Matches our license policy
- [ ] Attribution requirements understood
- [ ] Commercial use allowed (if applicable)
- [ ] Patent grant included (Apache-2.0) or not needed
- [ ] Checked alternatives with better licenses

**Approved by:** _____________
**Date:** _____________
```

### 3. Regular License Audits

```bash
#!/bin/bash
# scripts/quarterly-license-audit.sh

echo "Quarterly License Audit Report"
echo "=============================="
echo "Date: $(date)"
echo ""

# Node.js licenses
if [ -f "package.json" ]; then
  echo "Node.js Dependencies:"
  license-checker --summary
  echo ""
  license-checker --json > audit/licenses-$(date +%Y-%m-%d).json
fi

# Python licenses
if [ -f "requirements.txt" ]; then
  echo "Python Dependencies:"
  pip-licenses --summary
  echo ""
  pip-licenses --format=json > audit/python-licenses-$(date +%Y-%m-%d).json
fi

# Check for problematic licenses
echo "Checking for GPL/AGPL..."
license-checker | grep -E "GPL|AGPL" || echo "✓ No GPL/AGPL found"

# Generate compliance report
cat > audit/COMPLIANCE-REPORT-$(date +%Y-%m-%d).md << 'EOF'
# Quarterly License Compliance Report

**Date:** $(date)
**Auditor:** [Name]
**Status:** [Pass/Fail/Review Required]

## Summary
- Total dependencies: [count]
- New dependencies since last audit: [count]
- License changes: [count]
- Violations: [count]

## Action Items
- [ ] Item 1
- [ ] Item 2

## Sign-off
- Engineering: ___________
- Legal: ___________
EOF

echo "Report generated: audit/COMPLIANCE-REPORT-$(date +%Y-%m-%d).md"
```

### 4. License Documentation

Generate comprehensive license documentation:

```bash
#!/bin/bash
# scripts/generate-license-docs.sh

# Generate THIRD-PARTY-LICENSES.md
license-checker-rseidelsohn \
  --markdown \
  --production \
  --relativeLicensePath \
  --customPath <(echo '{"name": "Package", "licenses": "License", "repository": "Repository", "licenseFile": "License File"}') \
  > THIRD-PARTY-LICENSES.md

# Generate LICENSE-SUMMARY.txt
license-checker --summary > LICENSE-SUMMARY.txt

# Generate detailed JSON
license-checker \
  --json \
  --production \
  --customPath <(cat << 'EOF'
{
  "name": "",
  "version": "",
  "licenses": "",
  "repository": "",
  "publisher": "",
  "email": "",
  "licenseFile": "",
  "licenseModified": ""
}
EOF
) > licenses-detailed.json

# Create attribution page for web app
mkdir -p public/legal
cat > public/legal/licenses.html << 'EOF'
<!DOCTYPE html>
<html>
<head>
  <title>Third Party Licenses</title>
  <style>
    body { font-family: sans-serif; max-width: 900px; margin: 0 auto; padding: 20px; }
    h1 { border-bottom: 2px solid #333; }
    .package { margin: 20px 0; padding: 15px; border: 1px solid #ddd; }
    .license { background: #f5f5f5; padding: 10px; margin-top: 10px; font-family: monospace; font-size: 12px; }
  </style>
</head>
<body>
  <h1>Third Party Licenses</h1>
  <p>This application uses open source software. The following is a list of all third-party packages and their licenses.</p>

  <!-- Generated content -->

</body>
</html>
EOF

echo "License documentation generated:"
echo "- THIRD-PARTY-LICENSES.md"
echo "- LICENSE-SUMMARY.txt"
echo "- licenses-detailed.json"
echo "- public/legal/licenses.html"
```

### 5. Contributor License Agreement (CLA)

If accepting contributions:

```markdown
# Contributor License Agreement

By contributing to this project, you agree that:

1. **License Grant**: You grant the project a perpetual, worldwide,
   non-exclusive, royalty-free license to use, reproduce, modify, and
   distribute your contributions under the project's license (MIT).

2. **Original Work**: Your contributions are your original work or you
   have the right to submit them under the project license.

3. **No Conflicts**: Your contributions do not include code under
   incompatible licenses (GPL, AGPL, etc.).

4. **Attribution**: You agree to be listed as a contributor.

To indicate acceptance, add your name below:

## Contributors

- [Your Name] - [Date] - [GitHub username]
```

### 6. License Change Policy

```markdown
# License Change Policy

## When Can We Change the License?

The project license can only be changed:
1. With unanimous consent of all copyright holders
2. For minor clarifications (not substantive changes)
3. To add more permissive terms (e.g., MIT → Public Domain)

## When Can We NOT Change the License?

The license CANNOT be changed to:
1. More restrictive terms (MIT → GPL) without unanimous consent
2. Proprietary/commercial terms without unanimous consent
3. Incompatible licenses

## Process for License Changes

1. Propose change in GitHub issue
2. Notify all contributors
3. Collect approvals (signatures)
4. Update LICENSE file
5. Update all file headers
6. Document change in CHANGELOG.md
7. Create new version tag

## Handling Objections

If any contributor objects:
1. Their code must be removed, OR
2. Change cannot proceed, OR
3. Fork project with new license (without objector's code)
```

### 7. Dependency Update Strategy

```markdown
# Dependency Update Strategy

## Before Updating

1. Check license hasn't changed
   ```bash
   npm view package@old license
   npm view package@new license
   ```

2. Review changelog for license mentions

3. Run license check
   ```bash
   npm install package@new
   npm run license-check
   ```

## During Update

1. Update package
2. Run full test suite
3. Check for license changes in lock file
4. Verify compliance

## After Update

1. Update THIRD-PARTY-LICENSES.md
2. Commit with license verification
3. Document any license changes in PR
```

## Resources

### License Selection Tools

- **[Choose a License](https://choosealicense.com/)** - GitHub's license picker
- **[TLDRLegal](https://tldrlegal.com/)** - Plain English license explanations
- **[License Compatibility Chart](https://www.gnu.org/licenses/gpl-faq.html#AllCompatibility)** - GNU compatibility guide
- **[OSI Approved Licenses](https://opensource.org/licenses)** - Open Source Initiative list
- **[SPDX License List](https://spdx.org/licenses/)** - Standardized license identifiers
- **[Blue Oak Council](https://blueoakcouncil.org/list)** - License ratings

### Legal Resources

- **[Software Freedom Law Center](https://softwarefreedom.org/)** - Free software legal resources
- **[FOSS Legal Primer](https://github.com/todogroup/foss-compliance-resources)** - Compliance resources
- **[Google Open Source Docs](https://opensource.google/documentation/reference/thirdparty/licenses)** - Best practices
- **[Linux Foundation Compliance](https://compliance.linuxfoundation.org/)** - Training and resources

### License Scanners

- **[FOSSA](https://fossa.com/)** - Commercial license scanner (free for OSS)
- **[WhiteSource](https://www.whitesourcesoftware.com/)** - Enterprise license management
- **[Black Duck](https://www.blackducksoftware.com/)** - Comprehensive scanning
- **[Snyk](https://snyk.io/)** - Security + license scanning
- **[FOSSology](https://www.fossology.org/)** - Open source scanner
- **[ScanCode](https://scancode-toolkit.readthedocs.io/)** - Detailed code scanning

### Documentation

- **[npm license-checker](https://github.com/davglass/license-checker)** - Node.js tool
- **[pip-licenses](https://github.com/raimon49/pip-licenses)** - Python tool
- **[go-licenses](https://github.com/google/go-licenses)** - Go tool
- **[cargo-license](https://github.com/onur/cargo-license)** - Rust tool
- **[license-maven-plugin](https://www.mojohaus.org/license-maven-plugin/)** - Maven plugin

### Legal Precedents

- **[Jacobsen v. Katzer](https://en.wikipedia.org/wiki/Jacobsen_v._Katzer)** - Open source enforcement
- **[Oracle v. Google](https://en.wikipedia.org/wiki/Google_LLC_v._Oracle_America,_Inc.)** - API copyrights
- **[MongoDB SSPL Controversy](https://www.mongodb.com/licensing/server-side-public-license)** - License debates
- **[FSF GPL Violations](https://www.fsf.org/licensing/licenses/gpl-violation)** - Enforcement examples

### Books and Guides

- **"Understanding Open Source and Free Software Licensing"** by Andrew M. St. Laurent
- **"Intellectual Property and Open Source"** by Van Lindberg
- **"The International Free and Open Source Software Law Book"** - Multiple authors
- **[GitHub's Open Source Guide](https://opensource.guide/legal/)** - Practical guidance

### Community Forums

- **[Open Source Stack Exchange](https://opensource.stackexchange.com/)** - Q&A on licensing
- **[Reddit r/opensource](https://www.reddit.com/r/opensource/)** - Community discussions
- **[Software Freedom Conservancy](https://sfconservancy.org/)** - Advocacy and support

### Standards and Organizations

- **[Open Source Initiative (OSI)](https://opensource.org/)** - License approval
- **[Free Software Foundation (FSF)](https://www.fsf.org/)** - Free software advocacy
- **[Software Package Data Exchange (SPDX)](https://spdx.dev/)** - License standardization
- **[TODO Group](https://todogroup.org/)** - Open source program offices
- **[Linux Foundation](https://www.linuxfoundation.org/)** - Open source support

### Package Registries

- **[npm](https://www.npmjs.com/)** - Check "license" field
- **[PyPI](https://pypi.org/)** - Check "License" classifier
- **[crates.io](https://crates.io/)** - Check "license" field
- **[Maven Central](https://search.maven.org/)** - Check POM license
- **[pkg.go.dev](https://pkg.go.dev/)** - Check LICENSE file

---

## When to Use This Skill

Invoke this skill when you need to:

1. **Choose a license** for a new project
2. **Check dependency licenses** before adding packages
3. **Audit licenses** in an existing project
4. **Resolve license conflicts** or violations
5. **Set up automated license checking** in CI/CD
6. **Generate attribution documentation** for distribution
7. **Understand license implications** before making decisions
8. **Plan open source strategy** for commercial products
9. **Prepare for compliance audits** or due diligence
10. **Research license compatibility** for specific combinations

## Output Format

When performing license analysis, provide:

```
License Analysis Report
======================

Project: [name]
Current License: [license]
Date: [date]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SUMMARY
Total Dependencies: [count]
License Issues Found: [count]
Compatibility: [Pass/Fail/Review Required]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

LICENSE BREAKDOWN
├─ MIT: [count] ✓
├─ Apache-2.0: [count] ✓
├─ BSD-3-Clause: [count] ✓
├─ ISC: [count] ✓
└─ GPL-3.0: [count] ❌ VIOLATION

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

VIOLATIONS

[CRITICAL] GPL-3.0 License Detected
  Package: some-package@1.0.0
  License: GPL-3.0
  Impact: Entire project must be GPL-3.0
  Dependency Path: your-app → express → some-package

  Remediation:
  1. Remove dependency: npm uninstall some-package
  2. Find alternative: [suggestions]
  3. Change project license to GPL-3.0 (if acceptable)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

RECOMMENDATIONS

Immediate Actions:
1. [Action 1]
2. [Action 2]

Long-term:
1. [Action 1]
2. [Action 2]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

COMPLIANCE STATUS

Attribution: [Complete/Incomplete]
Distribution: [Compliant/Non-compliant]
Commercial Use: [Allowed/Restricted]

Next Audit: [date]
```
