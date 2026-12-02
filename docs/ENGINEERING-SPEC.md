# Vintage Printer — Engineering Specification

## 1. Document status and requirement language

- **Working project name:** Vintage Printer
- **Revision:** 0.1
- **Date:** 2026-12-02
- **Status:** Preliminary

SHALL and SHALL NOT identify requirements within the milestone to which they apply. SHOULD identifies a recommendation requiring a documented reason for departure. MAY identifies an option. Mature-product requirements below SHALL NOT be interpreted as requirements for the initial evaluation milestone. Implementation language, engine, framework, dependencies, final name and project licence remain undecided. This specification authorizes planning and evaluation; implementation is not to begin as part of the repository bootstrap.

## 2. Purpose and scope

### 2.1. Purpose

Vintage Printer SHALL emulate historical Epson printers' functional behavior and physical printed output. PDF SHALL be the primary output format, PNG the secondary output format, and native raw ESC/P capture, import and replay SHALL be supported.

### 2.2. Initial and later model scope

The initial emulated model SHALL be the Epson FX-80, using ESC/P only. Later roadmap models MAY include Epson FX, MX (including Graftrax variants), RX, LX and LQ printers; ESC/P2 MAY be considered later. Non-Epson emulation is outside the roadmap.

The architecture SHALL permit model and language variation without speculative implementation of future models or a general plugin platform.

## 3. Milestones and delivery boundaries

### 3.1. Initial milestone: evaluation

The first milestone SHALL investigate existing engines and supporting tools, establish source provenance, test representative input and output paths, and compare adoption, extension, integration and new implementation. It SHALL produce evidence, limitations and a recommended approach before committing to an engine, language or framework. The candidate investigation and required experiments are defined in Section 13. Measurable release acceptance criteria SHALL be established after evaluation; this preliminary specification does not assert that they are settled.

### 3.2. Subsequent delivery sequence

The planned sequence SHALL be: evaluation; core FX-80 emulation; offline clean PDF/PNG output; virtual paper and physical effects; GUI; live service; native host integration; further Epson models. Detailed boundaries MAY be revised in light of evaluation, with requirements and deferrals recorded explicitly.

The core milestone SHALL establish FX-80 parsing, model state and intended printing events. The offline milestone SHALL provide file rendering and clean exports. Paper, realism, GUI, service and host-integration requirements describe subsequent product capabilities and SHALL NOT all be made prerequisites of the evaluation or first core milestone.

## 4. Architecture and historical fidelity

### 4.1. Components

The system SHALL have an independent headless engine shared by GUI, CLI, offline and live operation. Responsibilities SHALL be separated into input/transport, printer-language interpretation, model definition, virtual printing mechanism, intended pin-strike/event record, physical simulation, paper subsystem and export. GUI and CLI SHALL operate through the engine rather than implement separate printer semantics.

The printer-language module SHALL be replaceable at source level through an internal, revisable interface. Dynamic plugins and a public SDK are not initial requirements. Modularity SHALL serve evidenced needs rather than speculative future implementation.

### 4.2. Model definitions and evidence

Model definitions SHALL account for model-specific semantics, firmware behavior and defaults, character matrices, pin geometry, carriage width, graphics capabilities and DIP-switch settings. Fidelity work SHALL use original manufacturer documentation, firmware analysis and actual reference print samples where available. Sources, uncertainty and provenance SHALL be recorded. Original glyphs and ROM-derived material SHALL be assessed for rights and provenance before inclusion or redistribution; availability SHALL NOT be treated as permission.

### 4.3. Incremental interpretation and state

The engine SHALL parse binary ESC/P incrementally across arbitrary buffer boundaries, including boundaries within commands and graphics or downloadable-character payloads. It SHALL preserve printer state across input chunks and relevant transport boundaries. Model behavior SHALL cover graphics, downloadable characters, positioning, carriage return, line feed, form feed, tabs, margins and print modes, including their interactions. Buffering and incomplete-input behavior SHALL be defined and tested rather than silently changing command semantics.

## 5. Intended printing events and text semantics

The engine SHALL retain an intended pin-strike/event record separately from the final visual representation. It SHALL preserve intended coordinates, pin identity, pass direction, ordering, paper movement and overprints, with sufficient metadata to re-render the same interpreted output.

Original character codes, active character sets, reliable Unicode mappings, character positions and print order SHALL be preserved separately from physical strike effects. Repeated strikes used to form a character SHALL NOT create duplicate searchable characters. Event and text schemas remain internal and revisable pending evaluation.

Changing appearance alone SHALL permit re-rendering without reinterpreting the source stream. Appearance state SHALL NOT erase the intended mechanical events or original text semantics.

## 6. Physical output simulation

### 6.1. Modes and controls

The product SHALL offer selectable ideal, crisp, authentic dot-matrix output and realistic output. It SHALL provide normal, fresh and worn ribbon presets and mechanical-condition presets. Controls SHALL cover ink density and colour, nonuniform ribbon wear, individual pin strength, dot shape and size, carriage alignment, bidirectional alignment, paper-feed accuracy, ink spread and texture.

Variation SHALL be reproducible through a recorded seed. Physical appearance SHALL be independent of whether export uses vector or raster representation: crisp output SHALL NOT require vector output, and realistic output SHALL NOT be defined merely as raster output.

### 6.2. Calibration and deferrals

Realistic effects SHALL be calibrated against documented evidence and reference samples where available. Uncalibrated approximations SHALL be identified. Progressive wear over time and maintenance simulation are deferred; static presets and appearance controls SHALL NOT imply those features are implemented.

## 7. Paper and stationery

### 7.1. Physical fanfold surface and presentation

Paper SHALL be represented internally as a physical fanfold surface. Presentation SHALL be selectable between paginated forms separated at physical transverse perforations and a continuous uninterrupted surface. Presentation choice SHALL be independent of on-screen viewing versus export. Logical form boundaries SHALL remain distinct from actual paper perforations.

Single-sheet feeding and roll feeding are not requirements. Fanfold separation SHALL NOT be recast as a requirement for another paper-feed mechanism.

### 7.2. Independent separation controls

Transverse separation of forms and longitudinal removal of detachable tractor-feed strips SHALL be independent controls. All four combinations SHALL be supported: continuous with strips retained; continuous with strips removed; separated forms with strips retained; separated forms with strips removed.

Removing tractor strips SHALL reduce physical paper width without scaling printed content or repositioning it relative to the remaining paper. Coordinates and clipping SHALL respect the resulting physical surface.

### 7.3. Paper appearance

Paper settings SHALL include configurable dimensions and colour, optional visible tractor holes when strips are retained, vertical and transverse perforations where applicable, subtle realistically torn or clean separated top/bottom and side edges, optional folds or creases, and texture. Edge treatment SHALL follow the applicable separation settings.

Listing bands SHALL be independently selectable: none (the default), green, blue, grey or a custom colour. Band height and intensity SHALL be configurable. Bands SHALL be anchored to physical paper rather than printed text or logical forms. Preview, PDF and PNG SHALL reflect the selected paper and listing-band settings.

### 7.4. Paper operations and resources

Paper loading, LF/FF, scrolling, selection and tear-off SHALL be supported without implicitly resetting printer state. Long sessions SHALL be processed incrementally without allocating a single giant raster for the entire surface. Storage, rendering and selection strategies SHALL be evaluated for bounded practical resource use.

## 8. Export requirements

### 8.1. PDF and PNG

PDF SHALL be the primary export and SHALL support conventional clean pages, paginated fanfold forms and selected regions. Continuous export SHALL support a single-page PDF subject to PDF page-size and viewer limits; those limits and behavior when exceeded SHALL be determined, documented and tested rather than promising unlimited page size.

The mature product SHALL support vector and raster PDF options independently of physical appearance. PNG SHALL support individual forms and selected regions at configurable resolution. Export geometry SHALL preserve the chosen physical paper dimensions, separation and appearance settings.

### 8.2. Searchable text

An invisible searchable, selectable and copyable PDF text layer SHALL be enabled by default, with an off switch in both GUI and CLI. Only reliable Unicode mappings SHALL be emitted. The system SHALL NOT guess text for ambiguous custom glyphs or bitmap graphics. It SHALL avoid duplicate text for multiple strikes and preserve visible output regardless of text-layer setting. Turning the layer off SHALL affect export only, not printer interpretation or retained text metadata.

### 8.3. Raw streams

Raw capture and replay files SHALL preserve the original bytes unmodified and SHALL NOT contain proprietary headers. Session metadata SHALL be stored separately as specified in Section 12.

## 9. Input, transport and session boundaries

An offline utility SHALL open existing ESC/P files without requiring a service, driver or network connection. Input paths SHALL include files and stdin/pipes. Live service capabilities SHALL include raw TCP; serial input is eventual roadmap work. OS spooler input and physical adapters SHALL be investigated and supported as feasible rather than assumed available.

Capture and replay SHALL be byte exact. Operator sessions SHALL be distinct from OS print jobs and connection boundaries. A job or connection boundary SHALL NOT implicitly reset printer state. Job-boundary policy SHALL be configurable and documented.

## 10. Host integration and installation

The eventual product SHOULD be usable as a printer destination on macOS, Windows and Linux. Existing drivers SHALL be reused where practical. Evaluation SHALL distinguish conversion of modern documents into ESC/P from emulation of already-native ESC/P streams; success at one SHALL NOT establish the other.

Native host integration feasibility SHALL be verified before developing new drivers. Installation modes SHALL accommodate the utility alone, utility plus service, and native printer registration where feasible. Offline utility operation SHALL NOT require administrator privileges. Host-specific service and registration requirements SHALL be documented when established.

## 11. GUI and CLI

The GUI SHALL expose model and DIP-switch configuration, paper and physical settings, input interfaces and output settings. It SHALL provide continuous and paginated viewing, zoom, scrolling, selection, tear-off and export. Live and offline workflows SHALL share the same engine.

The CLI SHALL support rendering and serving, with batch use supported. Command syntax is provisional and SHALL be established after evaluation. CLI controls SHALL include the PDF text-layer off switch and the settings needed for reproducible rendering.

## 12. Sessions, archives and reproducibility

The raw stream SHALL remain independently available. A separate optional session archive SHALL preserve the model, initial state, operator interventions, stationery settings, appearance settings and variation seed needed for reproducibility. It SHALL preserve raw bytes without modification.

Archive format is deferred. Its design SHALL consider versioning, schema evolution and the limits of reproducibility across engine/model revisions. A raw byte stream alone SHALL NOT be presented as a complete record of operator actions or initial printer conditions.

## 13. Evaluation plan

### 13.1. Candidates and source verification

Evaluation SHALL investigate Papyrium, retroapple-printers, web-a2e, EscaPy, FX-80 ROM analysis, DOSBox-X, and CUPS/Ghostscript. Their existence, identity, licences, supported models, actual capabilities and extension constraints SHALL be verified directly from primary material. Claims from earlier conversations are not independently verified and SHALL NOT be treated as findings. This specification records investigation targets, not endorsements or verified capabilities.

### 13.2. Required experiments

Evaluation SHALL test modern-driver ESC/P generation, offline rendering, raw TCP and system-printer routing, and real CP/M/WordStar captures. It SHALL examine extension points for continuous paper, intended printing events, physical rendering and reliable text metadata. Results SHALL distinguish tested behavior from inference and unsupported assumptions.

### 13.3. Decision record

The evaluation SHALL compare adopting, extending, integrating and implementing anew. The comparison SHALL address fidelity, licensing/provenance, portability, headless use, state preservation, resource behavior, paper and physical-rendering extensibility, export and testability. No engine, programming language or framework is selected by this revision.

## 14. Verification and testing

Validation SHALL cover the following as their respective milestones are implemented:

1. ESC/P command coverage and interactions, character metrics, graphics, positioning and paper movement.
2. Logical form boundaries versus physical perforations, margins, tabs and model/DIP defaults.
3. Arbitrary chunking, partial commands and binary payload handling.
4. Byte-exact capture/replay and state preservation across chunks, jobs and connections under configured policy.
5. Intended pin strikes, ordering, direction, overprints and retained text semantics.
6. Deterministic seeded appearance and re-rendering without stream reinterpretation.
7. Default searchable PDF text, its GUI/CLI off switches, reliable Unicode only and absence of duplicate text from repeated strikes.
8. All four transverse-separation/tractor-strip combinations, physical width and unchanged content placement relative to retained paper.
9. None/green/blue/grey/custom listing bands, height/intensity and physical anchoring across preview, PDF and PNG.
10. PDF geometry, vector/raster alternatives, continuous-page limits and representative viewer interoperability.
11. PNG form/region geometry and configurable resolution.
12. Long-session memory/storage behavior and incremental processing without a giant full-session raster.
13. Driver, transport and host interoperability where supported.
14. Comparisons with actual printer samples and scans where available, with provenance and calibration limitations recorded.

The project SHALL define measurable release acceptance criteria before declaring a release ready. Numeric tolerances and required corpus coverage remain open decisions rather than invented guarantees in this preliminary revision.

## 15. Roadmap and deferred work

The roadmap SHALL proceed through the milestone sequence in Section 3. Further Epson models and possible ESC/P2 SHALL follow evidence from the FX-80 architecture and tests. Dynamic plugins, a public SDK, progressive wear and maintenance simulation are deferred. Serial, physical-adapter and native-printer work SHALL follow feasibility findings. Non-Epson printers remain outside scope.

## 16. Open decisions and repository policy

The following SHALL remain explicit decisions pending evidence or owner choice:

1. Implementation approach, dependencies, engine, language and framework.
2. Internal model/language interfaces and intended-event/text schema.
3. ROM and original glyph rights, provenance and redistribution policy.
4. Physical-effect calibration sources, presets and tolerances.
5. PDF page-size/viewer limits and handling of oversized continuous surfaces.
6. Host-driver, spooler, service and physical-interface feasibility.
7. Optional archive format, versioning and reproducibility guarantees.
8. Final project name and project licence.
9. Measurable milestone and release acceptance criteria.

Repository ownership, availability of the chosen repository name, access and visibility SHALL be verified before creation. Existing repositories SHALL NOT be overwritten during bootstrap. No licence SHALL be selected implicitly. The initial repository SHALL contain this complete specification at `docs/ENGINEERING-SPEC.md` and a short README linking to it; implementation SHALL not begin during this bootstrap task.
