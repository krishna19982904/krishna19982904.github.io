# Saqr Icons --- Agent Implementation Specification

**Project:** Saqr Icons\
**Organization:** Saqr Corp\
**Repository:** `saqr-icons`\
**Public website:** `https://icons.saqrtech`\
**Primary hosting:** GitHub Pages\
**Document purpose:** Authoritative implementation brief for the coding
agent

------------------------------------------------------------------------

## 1. Mission and outcome

Build Saqr Icons into a professional, maintainable, multi-platform icon
ecosystem. The project is more than an icon website: it is a canonical
icon collection with automated generation and multiple ways for
designers and developers to discover, download, install, and reuse the
assets.

The intended public experience should be comparable in functionality and
polish to established icon libraries such as Google Material Symbols,
Bootstrap Icons, and Lucide, while retaining Saqr's own identity and
original visual direction.

The repository must contain the canonical icon source assets, metadata,
website, build and validation scripts, package source, font-generation
pipeline, documentation, tests, and automation.

**Core architectural rule: one canonical icon source, multiple generated
distribution formats.** The website, packages, downloadable SVGs, CSS
classes, and icon fonts must not become separately maintained
collections.

### Definition of success

A user can:

1.  Discover and search icons at `https://icons.saqrtech`.
2.  Preview an icon and inspect its variants.
3.  Copy its SVG or download it.
4.  Install the icon package through npm.
5.  Use the collection in plain web projects, React, and Svelte.
6.  Use generated CSS icon-font classes backed by WOFF2 files.
7.  Consume versioned assets through a CDN.
8.  Read clear usage, contribution, attribution, and licensing
    documentation.

All these outputs must be generated from one validated,
version-controlled source collection.

------------------------------------------------------------------------

## 2. Authority, boundaries, and decision rights

This is an implementation assignment. The project owner controls Saqr's
vision, product direction, priorities, requirements, visual identity,
licensing decisions, and final acceptance.

The agent is responsible for engineering execution: repository
inspection, architecture implementation, coding, testing, automation,
security review, documentation, and reporting.

The agent may research alternatives, challenge technical assumptions,
and recommend improvements. It must explain material trade-offs and
provide evidence. It must not silently change the product vision or make
intellectual-property decisions.

### Stop and request approval before

-   Redesigning, replacing, or materially modifying existing icon
    artwork.
-   Changing Saqr's visual identity, naming, or brand rules.
-   Changing copyright ownership, licenses, trademark policy, or
    contributor rights.
-   Deleting existing source assets or rewriting Git history.
-   Publishing packages or assets to external registries under Saqr's
    name before publishing authorization and credentials are approved.
-   Changing repository visibility, organization permissions, DNS,
    domain ownership, or irreversible GitHub settings.
-   Merging to a protected production branch where approval is required.

Routine, reversible engineering decisions within this specification may
be made autonomously. Record significant decisions and their rationale.

------------------------------------------------------------------------

## 3. Repository creation settings

The repository owner will create the GitHub repository. Use these
settings unless the owner explicitly changes them.

  -----------------------------------------------------------------------
  Setting                             Selection
  ----------------------------------- -----------------------------------
  Repository name                     `saqr-icons`

  Description                         A cross-platform icon system by
                                      Saqr Corp, with reusable SVG
                                      assets, developer packages, icon
                                      fonts, and a searchable icon
                                      library.

  Visibility                          Public

  Initialize with README              Enabled

  `.gitignore` template               None at creation; generate an
                                      appropriate one after auditing the
                                      actual stack

  GitHub license dropdown             None at creation

  Default branch                      `main`

  Issues                              Enabled

  Discussions                         Enabled if useful and available

  Wiki                                Disabled; keep canonical
                                      documentation in the repository

  Projects                            Optional; not required for initial
                                      release

  GitHub Actions                      Enabled

  GitHub Pages                        Configure after the site build is
                                      ready
  -----------------------------------------------------------------------

Do not add a single MIT license through GitHub's creation wizard. The
repository contains both creative icon artwork and software code, which
have different intended license scopes.

### Suggested GitHub repository topics

`icons`, `icon-library`, `svg`, `icon-font`, `woff2`, `css`,
`design-system`, `open-source`, `typescript`, `react`, `svelte`,
`saqr-corp`

------------------------------------------------------------------------

## 4. Licensing and intellectual property

### 4.1 Intended licensing model

The intended starting model is:

  -----------------------------------------------------------------------
  Material                            Intended license
  ----------------------------------- -----------------------------------
  Original Saqr icon artwork and      Creative Commons Attribution 4.0
  associated visual assets            International (`CC BY 4.0`)

  Website source code, build scripts, MIT License
  generators, package implementation  
  code, and other software            

  Third-party assets                  Their own verified original
                                      licenses

  Saqr Corp name, logos, trademarks,  Not licensed by either of the
  and brand identity                  above; governed by a separate
                                      trademark policy
  -----------------------------------------------------------------------

Official license references:

-   CC BY 4.0: https://creativecommons.org/licenses/by/4.0/
-   MIT: https://opensource.org/license/mit
-   Creative Commons guidance on software:
    https://creativecommons.org/faq/#can-i-apply-a-creative-commons-license-to-software

### 4.2 What the licenses mean

CC BY 4.0 is intended to allow reuse, redistribution, modification, and
commercial use of the covered icon artwork, subject to attribution and
the license conditions. It does not require downstream users to
contribute improvements back to Saqr or license their entire product
under CC BY.

MIT is intended for the covered software code. It permits broad reuse,
including commercial and proprietary use, subject to retaining the
required copyright and license notices.

Neither license grants permission to imply that a product, company, or
service is officially affiliated with, endorsed by, or produced by Saqr
Corp. Trademark rights must be addressed separately.

### 4.3 Required license files and scope clarity

Prepare the following files:

-   `LICENSE-CC-BY-4.0` --- applies to original Saqr icon artwork and
    only the artwork/material explicitly identified as covered.
-   `LICENSE-MIT` --- applies to project software code, including
    website code, build scripts, generators, and package implementation
    code.
-   `TRADEMARKS.md` --- explains that Saqr Corp names, logos, marks, and
    branding are not granted under the artwork or software licenses.
-   `NOTICE` --- identifies relevant copyright holders and any required
    third-party notices, where applicable.

Use the exact canonical license texts from their official sources. Do
not paraphrase or invent license text.

The README must explain the scope of each license in plain language. Do
not imply that one license applies to every file in the repository.

If the ownership or provenance of any icon is uncertain, flag it for
owner review. Do not assume every existing asset is eligible for CC BY
4.0.

### 4.4 Attribution guidance

Provide a practical attribution example, such as:

> Icons provided by Saqr Icons --- https://icons.saqrtech\
> Licensed under CC BY 4.0.

Explain that attribution should identify Saqr Icons, link to the source
and license, and indicate modifications where required. Give practical
examples for documentation, credits pages, and other reasonable
attribution locations.

### 4.5 Contributors and third-party assets

Do not add a Contributor License Agreement, copyright assignment, or
additional contributor rights policy without owner approval.

Do not import third-party icons, fonts, or artwork without checking
their provenance, license compatibility, attribution requirements, and
redistribution conditions. Preserve their original notices and licenses.

------------------------------------------------------------------------

## 5. Initial repository audit --- mandatory first stage

Before implementation or destructive changes:

1.  Inspect the complete repository tree.
2.  Identify all existing icon files and formats.
3.  Identify styles and variants, including outline, solid, filled,
    brand, or other existing categories.
4.  Inspect SVG viewBoxes, dimensions, fills, strokes, colors, naming,
    and structural consistency.
5.  Find duplicate, malformed, inaccessible, or suspicious SVGs.
6.  Inspect existing README, license files, copyright notices, package
    files, framework, scripts, and build system.
7.  Inspect Git remotes, branches, commit history, release tags, and
    current workflow.
8.  Identify any existing website or package implementation that should
    be preserved.
9.  Identify assets whose ownership or license status is unclear.
10. Identify existing tests, deployment configuration, and known
    limitations.

Create `docs/audit/INITIAL_AUDIT.md` containing:

-   Current repository structure.
-   Existing asset inventory and counts.
-   Existing technology stack.
-   Existing conventions and compatibility constraints.
-   Problems found, with file paths and evidence.
-   License/provenance questions.
-   Recommended implementation architecture.
-   Any owner decisions required.

Do not delete, rename, replace, or redesign existing icons during the
audit. Preserve the original assets and Git history.

------------------------------------------------------------------------

## 6. Target architecture

Use this as a conceptual target, not a command to create empty folders
indiscriminately. Adapt it to the actual repository and stack.

``` text
saqr-icons/
├── icons/
│   ├── outline/
│   ├── solid/
│   ├── filled/
│   └── brands/
├── metadata/
│   ├── icons.json
│   ├── categories.json
│   ├── tags.json
│   └── codepoints.json
├── packages/
│   ├── core/
│   ├── web/
│   ├── react/
│   └── svelte/
├── fonts/
│   ├── css/
│   └── generated/
├── website/
├── scripts/
│   ├── validation/
│   ├── optimization/
│   ├── generation/
│   ├── font-building/
│   └── release/
├── docs/
│   ├── audit/
│   ├── installation/
│   ├── usage/
│   ├── platforms/
│   ├── licensing/
│   └── contributing/
├── tests/
├── .github/
│   └── workflows/
├── README.md
├── CONTRIBUTING.md
├── LICENSE-CC-BY-4.0
├── LICENSE-MIT
├── TRADEMARKS.md
├── NOTICE
└── package.json
```

Avoid unnecessary packages and duplicated source assets. Keep canonical
artwork framework-independent.

------------------------------------------------------------------------

## 7. Canonical icons and metadata

The original SVG collection is the single source of truth.

Define and document a machine-readable metadata schema. Each icon should
support, where applicable:

-   Stable, unique ID.
-   Display name.
-   Filename and canonical source path.
-   Category.
-   Search tags and keywords.
-   Style or variant.
-   ViewBox information.
-   Related variants.
-   Aliases.
-   Optional description.
-   License/provenance reference when assets have differing terms.

Illustrative record:

``` json
{
  "id": "home",
  "name": "Home",
  "category": "navigation",
  "tags": ["house", "building", "dashboard"],
  "style": "outline",
  "file": "outline/home.svg",
  "aliases": ["homepage", "house"]
}
```

Requirements:

-   Preserve existing identifiers and names where practical.
-   Establish consistent filename and identifier rules.
-   Support multiple variants of the same conceptual icon.
-   Reject duplicate IDs and invalid paths.
-   Ensure each metadata record resolves to a real asset.
-   Ensure each canonical asset is represented in metadata.
-   Generate metadata automatically where reliable.
-   Do not silently discard icons that fail validation.
-   Keep codepoint assignments in a separate stable mapping file.

Document how to add an icon and update its metadata.

------------------------------------------------------------------------

## 8. Public website: `icons.saqrtech`

Build a responsive, accessible, fast icon catalogue. It should be
functionally comparable to established icon libraries, without copying
their branding or design.

### 8.1 Catalogue

-   Display the complete collection.
-   Search by name, ID, category, tags, and aliases.
-   Filter by category and style.
-   Support efficient browsing, pagination, or virtualization as
    appropriate.
-   Display responsive icon grids.
-   Include useful empty and error states.
-   Provide shareable icon detail URLs if appropriate.

The catalogue must be generated from canonical metadata, not a manually
maintained list.

### 8.2 Icon detail and preview

Selecting an icon should provide:

-   Large preview.
-   Name, ID, category, tags, and variants.
-   Size controls.
-   Color controls where the artwork supports them.
-   Preview background options.
-   SVG source preview.
-   Copy SVG action.
-   Download SVG action.
-   Copy package usage example.
-   CSS class usage example.
-   Font glyph usage example.
-   Relevant license and attribution information.

Customization must affect the preview or exported copy only. Never
mutate the canonical source SVG as a side effect.

### 8.3 Website quality

-   Responsive desktop, tablet, and mobile layouts.
-   Keyboard-operable navigation and controls.
-   Accessible labels for icon previews and controls.
-   Visible focus states.
-   Sensible color contrast.
-   Reduced-motion support.
-   Efficient search and rendering.
-   Avoid unnecessary external dependencies.
-   Do not load every full SVG into the page if a more efficient preview
    strategy is appropriate.
-   Ensure direct navigation and refresh work on GitHub Pages and the
    custom domain.

------------------------------------------------------------------------

## 9. Distribution channel: npm

Create a framework-independent core package and appropriate framework
adapters.

Proposed package name:

`@saqr-corp/icons`

This name is provisional. Check availability and organization ownership
before publishing. Do not claim the package name is reserved or owned
until verified.

Example installation:

``` bash
npm install @saqr-corp/icons
```

The package should provide:

-   Canonical or optimized SVG assets.
-   Machine-readable metadata.
-   TypeScript declarations.
-   Stable exports and documented paths.
-   Tree-shakeable imports where applicable.
-   Predictable package contents.
-   Versioning and release notes.
-   Correct license and notice files.

The API must be designed around the actual build and asset model. Do not
force an illustrative API if it produces poor tree-shaking, large
bundles, or awkward usage.

Test the package by building it locally and installing the generated
package archive into a separate test project.

Do not publish to npm until the owner approves the package identity,
account, access, release process, and credentials.

------------------------------------------------------------------------

## 10. Framework integrations

Provide usable integrations for:

-   Plain HTML, CSS, JavaScript, and TypeScript.
-   React.
-   Svelte.

Requirements:

-   All integrations derive from the same canonical source.
-   Keep the core package framework-independent.
-   Avoid requiring React or Svelte as dependencies of the core package.
-   Provide TypeScript support where appropriate.
-   Document imports, properties, customization, accessibility, and
    bundling.
-   Test each integration in a small real consumer project.
-   Avoid maintaining manually edited duplicate icon collections.

Do not claim support for a framework until its integration has been
built and tested.

------------------------------------------------------------------------

## 11. Versioned CDN distribution

Support CDN use through a published, versioned npm package where
possible.

Illustrative usage:

``` html
<img
  src="https://cdn.jsdelivr.net/npm/@saqr-corp/icons@1.0.0/svg/outline/home.svg"
  alt="Home"
/>
```

The actual path must match the published package layout.

Requirements:

-   Use immutable versioned URLs in production documentation.
-   Do not recommend `main`, `latest`, or other moving references for
    production asset URLs.
-   Verify MIME types and cross-origin behavior.
-   Document caching and version upgrades.
-   Ensure the package actually contains the referenced files.
-   Treat GitHub Pages website hosting and package CDN delivery as
    separate concerns.

The website domain may also host selected static SVG files, but the
canonical distribution strategy must be documented and versioned.

------------------------------------------------------------------------

## 12. CSS icon font generation

Implement an automated pipeline that generates icon fonts from the
canonical SVG collection.

Target outputs:

-   WOFF2.
-   WOFF where compatibility requirements justify it.
-   TTF if useful for desktop/design-tool workflows.
-   CSS stylesheet.
-   Machine-readable glyph mapping.

Example usage:

``` html
<i class="saqr-icon saqr-icon-home" aria-hidden="true"></i>
```

Example CSS concept:

``` css
@font-face {
  font-family: "Saqr Icons";
  src: url("./fonts/saqr-icons.woff2") format("woff2");
  font-display: block;
}

.saqr-icon {
  font-family: "Saqr Icons";
  font-style: normal;
  font-weight: normal;
  display: inline-block;
}
```

Requirements:

1.  Use mature, maintained font-generation tooling. Do not write a font
    compiler from scratch.
2.  Generate font files from canonical assets.
3.  Assign stable Unicode Private Use Area codepoints.
4.  Store the mapping in version control.
5.  Never reassign an existing codepoint to a different icon.
6.  New icons must receive unused codepoints.
7.  Generate CSS class names automatically.
8.  Validate that all mapped glyphs exist in the font.
9.  Test browser rendering.
10. Document accessibility limitations and usage.

Private-use glyphs are not meaningful text by themselves. Document when
to use `aria-hidden="true"` and how to provide an accessible name or
adjacent text.

------------------------------------------------------------------------

## 13. SVG downloads and archives

Provide the ability to:

-   Download an individual SVG.
-   Download a selected style or category.
-   Download the complete collection.
-   Download optimized SVG assets.
-   Obtain metadata alongside the archive.

Use predictable filenames and folder structures. Ensure archive contents
include applicable license and attribution information.

Do not silently modify canonical artwork during export. Optimization
must be reproducible and preserve intended appearance.

------------------------------------------------------------------------

## 14. Figma and design-tool distribution

At minimum:

-   Organize SVGs for straightforward Figma import.
-   Use consistent names and categories.
-   Document how designers can import and reuse the assets.
-   Provide a clean downloadable collection.

If feasible, implement a Figma plugin that can search, preview, and
insert icons.

A Figma Community library or plugin must not be described as published
unless it has actually been submitted and published through an
authorized account. Publishing requires owner authorization.

------------------------------------------------------------------------

## 15. Future platform integrations

Prepare the architecture and document possible future distribution
through:

-   Flutter / pub.dev.
-   Android / Maven Central.
-   Apple platforms / Swift Package Manager.
-   .NET / NuGet.

Do not create empty, placeholder, or nonfunctional packages merely to
claim platform support. Implement these only when there is a real,
testable integration and an approved release plan.

------------------------------------------------------------------------

## 16. Build, validation, and generation pipeline

Create reproducible scripts that generate distribution outputs from
canonical source assets.

Conceptual pipeline:

``` text
Canonical SVG collection
          |
          v
SVG validation
          |
          v
SVG optimization
          |
          v
Metadata validation/generation
          |
          +----------------------+
          |          |           |
          v          v           v
      Website      npm        SVG exports
          |       packages
          |          |
          +----------+
          |
          v
     Font generation
          |
          v
   WOFF2 + CSS + mappings
```

Requirements:

-   Deterministic builds.
-   Reproducible outputs.
-   Clear errors and actionable diagnostics.
-   No manual copying between generated directories.
-   No accidental mutation of canonical source files.
-   Clear distinction between source and generated output.
-   Documented commands to regenerate each format.
-   CI must detect stale generated artifacts where applicable.

------------------------------------------------------------------------

## 17. GitHub Actions, deployment, and releases

### 17.1 Pull request checks

Create workflows that:

-   Validate SVG XML and structure.
-   Detect duplicate icon IDs and filenames.
-   Validate metadata references.
-   Validate codepoint uniqueness and stability.
-   Run unit and integration tests.
-   Build packages.
-   Build the website.
-   Validate generated artifacts.
-   Run relevant accessibility and dependency checks.
-   Report failures clearly.

### 17.2 Main branch

After a successful merge to the configured deployment branch:

-   Build the website.
-   Deploy to GitHub Pages.
-   Preserve deployment logs and useful failure messages.

### 17.3 Versioned releases

Prepare release automation to:

-   Build package artifacts.
-   Generate font and CSS outputs.
-   Generate downloadable archives.
-   Prepare release notes.
-   Support npm publishing after explicit authorization.

Do not publish to external registries automatically until credentials,
permissions, package ownership, and release approvals are configured.

Use GitHub Actions secrets for credentials. Never commit tokens,
passwords, private keys, or other secrets.

Apply least-privilege permissions to workflows. Pin third-party GitHub
Actions to trusted versions or immutable commit SHAs according to
repository security policy.

------------------------------------------------------------------------

## 18. GitHub Pages and custom domain

Prepare the website for:

`https://icons.saqrtech`

Requirements:

-   Configure the correct GitHub Pages build/deployment workflow.
-   Include the required `CNAME` file with `icons.saqrtech`.
-   Configure correct base paths and asset URLs.
-   Document the DNS records the owner must configure with the domain
    provider.
-   Enable HTTPS after DNS and GitHub Pages configuration are correct.
-   Verify direct navigation, page refresh, and asset loading.
-   Verify the final custom-domain URL only after deployment and DNS are
    actually working.

Do not claim DNS has been configured, HTTPS is active, or the website is
live unless verified. The agent may prepare repository configuration but
must not change domain registrar settings without authorization.

------------------------------------------------------------------------

## 19. Testing and quality assurance

### SVG safety and correctness

Check:

-   Valid XML.
-   Valid viewBox.
-   No broken internal references.
-   No unexpected external resources.
-   No embedded scripts.
-   No unsafe event handlers.
-   No unexpected raster dependencies.
-   No malformed or empty assets.

### Metadata

Check:

-   Unique identifiers.
-   Valid categories and tags.
-   Valid file paths.
-   Every asset represented.
-   No missing assets.
-   No duplicate codepoints.
-   Stable aliases and mappings.

### Packages

Check:

-   Package archive contents.
-   Local installation.
-   Export resolution.
-   TypeScript definitions.
-   Tree-shaking where promised.
-   React and Svelte consumer examples.
-   License and notice inclusion.

### Website

Check:

-   Search.
-   Filters.
-   Icon previews.
-   Variant selection.
-   Copy actions.
-   Downloads.
-   Mobile layout.
-   Keyboard navigation.
-   Accessibility basics.
-   Direct route navigation and refresh.
-   Production asset paths.

### Fonts

Check:

-   WOFF2 validity.
-   Glyph coverage.
-   Codepoint mapping.
-   CSS class generation.
-   Browser rendering.
-   Stability between builds.

**Do not report a test as passed unless it was actually executed.**
Include commands, results, and evidence for significant checks.
Distinguish automated tests from manual checks and unverified
assumptions.

------------------------------------------------------------------------

## 20. Documentation deliverables

Create and maintain:

-   `README.md` --- project introduction, features, installation, links,
    license scope, and contribution entry point.
-   `CONTRIBUTING.md` --- how to contribute, validate, and submit
    changes.
-   `TRADEMARKS.md` --- Saqr name, logo, and brand-use rules.
-   `docs/audit/INITIAL_AUDIT.md` --- initial repository audit.
-   `docs/architecture/` --- architecture and important design
    decisions.
-   `docs/installation/` --- package installation.
-   `docs/usage/` --- web, React, Svelte, CSS, and SVG usage.
-   `docs/platforms/` --- supported platforms and future integrations.
-   `docs/licensing/` --- scope, attribution, third-party notices, and
    license FAQs.
-   `docs/releases/` --- versioning and release procedure.
-   `docs/development/` --- local development, tests, generation, and
    deployment.

Documentation must reflect actual implemented behavior. Do not document
planned features as though they already work.

------------------------------------------------------------------------

## 21. Engineering standards

-   Prefer established, maintained tools.
-   Inspect the existing stack before introducing new technologies.
-   Avoid unnecessary dependencies and abstractions.
-   Keep canonical artwork independent of frameworks.
-   Preserve existing compatibility where possible.
-   Document breaking changes.
-   Use strict TypeScript where applicable.
-   Include meaningful automated tests.
-   Avoid hardcoded icon catalogues.
-   Avoid manually duplicated generated assets.
-   Keep the site lightweight and accessible.
-   Keep build and release steps reproducible.
-   Explain architectural trade-offs in concise decision records.

Do not replace an existing working stack merely because another
framework is fashionable. Propose a migration only when there is a
concrete engineering benefit.

------------------------------------------------------------------------

## 22. Execution plan

Work through these stages. Report stage completion and blockers.

### Stage 1 --- Audit and architecture

-   Inspect the repository.
-   Create the initial audit report.
-   Inventory assets and existing licenses.
-   Recommend final architecture.
-   Identify decisions requiring owner approval.

Do not begin destructive changes before the audit is reviewed.

### Stage 2 --- Canonical source and generation

-   Standardize metadata.
-   Implement SVG validation.
-   Implement optimization.
-   Implement deterministic generation.
-   Establish stable font codepoint mappings.

### Stage 3 --- Website

-   Build searchable catalogue.
-   Build icon detail and preview.
-   Implement copy and download actions.
-   Add documentation pages.
-   Verify responsive behavior and accessibility.

### Stage 4 --- Developer packages

-   Implement core package.
-   Implement React integration.
-   Implement Svelte integration.
-   Test local package installation in consumer projects.

### Stage 5 --- Fonts and CDN

-   Implement font generation.
-   Generate CSS and WOFF2.
-   Verify versioned CDN paths against the actual package layout.
-   Document usage.

### Stage 6 --- Automation and deployment

-   Add GitHub Actions.
-   Add pull request validation.
-   Add GitHub Pages deployment.
-   Prepare release automation without publishing externally.

### Stage 7 --- Final audit

-   Run all relevant tests.
-   Inspect final repository diff.
-   Verify generated outputs.
-   Verify deployment configuration.
-   Review license scope and notices.
-   Document incomplete items and owner actions.

------------------------------------------------------------------------

## 23. Git workflow and commit requirements

-   Work in the existing authorized repository.
-   Preserve Git history.
-   Create a feature branch unless the repository workflow specifies
    otherwise.
-   Use logical, reviewable commits.
-   Use meaningful commit messages.
-   Do not commit caches, temporary files, secrets, or unnecessary build
    output.
-   Include all required source assets and generation scripts.
-   Include generated artifacts only when intentionally required for
    distribution or deployment.
-   Run relevant tests before committing.
-   Review the complete diff.
-   Push the feature branch only when repository access is authorized.
-   Never force-push or rewrite existing history.
-   Do not merge to a protected production branch without approval.

Suggested commit sequence:

1.  `docs: add project audit and architecture`
2.  `build: add canonical icon validation and metadata pipeline`
3.  `feat: add searchable icon catalogue`
4.  `feat: add core icon package`
5.  `feat: add React and Svelte integrations`
6.  `build: generate CSS icon font assets`
7.  `ci: add validation and GitHub Pages deployment`
8.  `docs: add installation, usage, and licensing guides`

Adapt commit boundaries to the actual work. Do not create empty commits
just to match this list.

------------------------------------------------------------------------

## 24. Final report required from the agent

At completion, provide:

1.  Initial repository audit report.
2.  Final architecture and directory tree.
3.  List of preserved, modified, added, and removed assets.
4.  Implemented website features.
5.  Local development instructions.
6.  Build, validation, and test commands.
7.  npm package name and release readiness status.
8.  React and Svelte integration status.
9.  Generated font formats and CSS usage.
10. SVG download and CDN instructions.
11. GitHub Actions workflow summary.
12. GitHub Pages and custom-domain configuration status.
13. License scope and unresolved provenance questions.
14. Test results and evidence.
15. Known limitations and incomplete work.
16. Required owner actions, such as DNS, account permissions, secrets,
    or publishing approval.
17. Git branch, commit hashes, and remote push status.

Use explicit statuses: **Implemented and tested**, **Implemented but not
fully verified**, **Prepared but awaiting owner action**, **Not
implemented**, or **Blocked**.

Never claim an external publication, deployment, package release, or
domain configuration succeeded unless it was actually completed and
verified.

------------------------------------------------------------------------

## 25. Final product principle

Saqr Icons must be a coherent, reusable product---not merely a visually
attractive website or a folder of SVG files.

The website is the discovery and documentation interface. GitHub is the
source and collaboration home. The canonical SVG collection is the
source of truth. Automated tooling produces the packages, framework
integrations, CSS, fonts, and downloads.

Keep those responsibilities distinct, connected, and reproducible.
