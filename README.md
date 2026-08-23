# F67 Agentic Brain Computer Interface

**Maturity:** L3 Gold Standard reference  
**Version:** 1.0.0

A governed six-agent reference architecture for brain computer interface research and engineering across requirements, neural signal acquisition, decoder design, calibration, performance and safety review, and qualified human oversight.

F67 is designed as a reusable technical reference for BCI systems in which neural signals are acquired, transformed into features, decoded into intent or control outputs, calibrated to a user or session, evaluated under realistic conditions, and constrained by explicit safety and human-authority boundaries.

This repository supports research and engineering workflows. It does not authorize clinical use, implantation, stimulation, treatment decisions, patient-specific therapeutic parameters, or autonomous control of consequential external systems.

## BCI system model

A brain computer interface is a complete signal-to-action system, not only a machine-learning decoder.

```text
neural activity
      |
      v
signal acquisition
      |
      v
quality control
      |
      v
preprocessing / features
      |
      v
decoder
      |
      v
calibration / adaptation
      |
      v
command or feedback layer
      |
      v
external application
      |
      v
performance + safety review
      |
      v
qualified human authority
```

Errors can originate anywhere in this chain. F67 therefore separates specialist responsibilities and requires cross-domain evidence before a BCI configuration can be represented as reviewed.

## Six-agent architecture

| Agent | Responsibility | Core question |
|---|---|---|
| Requirements Agent | Intended BCI function, users, interfaces, performance needs and constraints | What is the system supposed to do, for whom, under what conditions, and with what authority? |
| Signal Acquisition Agent | Neural interface, channels, sampling, synchronization and acquisition quality | Is the neural signal suitable and sufficiently characterized for the intended analysis? |
| Decoder Design Agent | Feature-to-output mapping, model design, validation and generalization | Does the decoder perform reproducibly without leakage, unsupported claims or hidden assumptions? |
| Calibration Agent | Session/user calibration, adaptation state and calibration validity | Is the decoder correctly calibrated for the context in which its output will be used? |
| Performance Safety Agent | Accuracy, latency, false activation, failure behavior and consequential-control risk | Is system performance characterized together with the cost of errors? |
| Human Review Agent | Qualified review and authority boundary | Has the required human scientific, engineering, ethics, clinical or safety review occurred? |

The agents contribute evidence to a shared BCI control gate. No individual specialist can independently authorize a consequential BCI deployment.

## Repository structure

```text
AGENTS/
├── requirements_agent.py
├── signal_acquisition_agent.py
├── decoder_design_agent.py
├── calibration_agent.py
├── performance_safety_agent.py
└── human_review_agent.py

SKILLS/
├── requirements_reasoning.py
├── acquisition_reasoning.py
├── decoder_reasoning.py
├── calibration_reasoning.py
└── safety_reasoning.py

TOOLS/
├── channel_map_tool.py
├── calibration_log_tool.py
├── latency_budget_tool.py
├── metric_table_tool.py
└── provenance_tool.py

orchestration/
memory/
state/
schemas/
prompts/
config/
safety/
observability/
evals/
benchmarks/
examples/
tests/
docs/
.github/workflows/tests.yml
run.py
pyproject.toml
README.md
```

This structure separates reasoning from deterministic evidence handling, orchestration, state, evaluation and governance.

## Requirements engineering

The Requirements Agent defines the BCI before model selection begins.

A requirements package should identify, as applicable:

- intended research or engineering use
- intended users or participants
- invasive or non-invasive interface
- neural signal modality
- control target
- operating environment
- expected session duration
- acceptable latency
- accuracy or information-transfer requirements
- false-activation tolerance
- calibration expectations
- availability requirements
- privacy requirements
- cybersecurity requirements
- human override
- safe-state behavior
- prohibited uses

A decoder should not be evaluated without knowing what kind of errors matter for the intended application.

## Neural interface and acquisition

BCI input can originate from different neural interfaces, including research systems based on EEG or other non-invasive modalities and, in specialized settings, invasive recordings.

The Signal Acquisition Agent should explicitly characterize the interface rather than treating all neural data as interchangeable.

Important acquisition evidence includes:

```text
interface_type
channel_map
reference_or_montage
sampling_rate
resolution
synchronization_method
trigger_source
hardware_filters
signal_quality
artifact_state
session_id
participant_or_subject_reference
acquisition_system
provenance
```

`TOOLS/channel_map_tool.py` provides the reference abstraction for channel configuration.

## Invasive versus non-invasive BCI

Non-invasive and invasive BCIs have fundamentally different risk profiles.

Examples of non-invasive research interfaces can include EEG-based systems. Invasive systems can involve intracranial electrodes or implanted interfaces and therefore require additional medical-device, surgical, biocompatibility, implant-safety, ethics and regulatory controls that are outside autonomous authority in this repository.

An invasive-interface flag must not be treated as ordinary metadata. It triggers additional review requirements.

F67 does not authorize implantation or determine that an invasive interface is safe for a person.

## Signal quality

Decoder performance is only meaningful when acquisition quality is understood.

Relevant checks include:

- missing channels
- noisy or saturated channels
- impedance information where relevant
- clipping
- line interference
- motion artifact
- ocular or muscle artifact
- reference problems
- timing errors
- trigger misalignment
- packet loss
- dropped samples
- session interruptions

Poor or unknown signal quality should propagate into the final decision rather than disappear during downstream processing.

## Preprocessing and feature provenance

A BCI pipeline should record every transformation between acquisition and decoding.

Examples include:

- filtering
- resampling
- referencing
- artifact rejection
- artifact correction
- epoching
- baseline correction
- spatial filtering
- spectral features
- temporal features
- covariance features
- event-related features
- normalization
- dimensionality reduction

The exact pipeline depends on the BCI paradigm. The important governance requirement is reproducibility.

Every derived feature should be traceable to source data, preprocessing version, parameter settings and software version.

## Decoder design

The Decoder Design Agent focuses on the mapping from neural features to an intended output.

A decoder record should capture:

```text
decoder_id
task
input_features
model_family
training_data
validation_strategy
class_definition
hyperparameters
software_version
performance_metrics
known_limitations
```

Potential BCI paradigms can include motor imagery, P300, steady-state visually evoked potentials, sensorimotor rhythm systems, neural cursor control, communication interfaces and other research paradigms.

F67 is paradigm-neutral. It does not assume one model or feature family is appropriate for all BCIs.

## Data leakage and validation

BCI datasets often contain repeated trials from the same participant or session. Randomly splitting individual trials can produce misleading estimates when correlated samples from the same person or session appear in both training and test sets.

Evaluation design should consider:

- trial-level leakage
- session-level leakage
- participant-level leakage
- preprocessing fitted on test data
- feature selection leakage
- calibration/test contamination
- hyperparameter tuning on evaluation data
- repeated-measures dependence

The validation split should match the intended generalization claim.

For example, a claim about new users requires participant-independent evaluation rather than only random within-user trial splitting.

## Calibration

Many BCIs require calibration because neural signals vary across people, sessions, hardware placement, fatigue, attention and environmental conditions.

The Calibration Agent tracks this state explicitly.

`TOOLS/calibration_log_tool.py` provides the reference calibration record.

Useful fields include:

```text
calibration_id
user_or_subject_reference
session_id
decoder_version
acquisition_configuration
calibration_data
calibration_method
quality_result
validity_window
review_state
```

A calibration from one context should not automatically be assumed valid for another.

## Adaptation and drift

BCIs can change over time because both neural signals and users adapt.

Potential sources of drift include:

- electrode placement changes
- impedance changes
- fatigue
- attention
- learning
- medication or physiological state
- hardware changes
- software changes
- environmental noise
- long-term neural adaptation

Adaptive decoders require controls around when adaptation occurs, what data are used, whether performance is revalidated, and how unsafe drift is detected.

An adaptive model should not silently modify a consequential control policy without governance.

## Performance metrics

`TOOLS/metric_table_tool.py` provides the reference structure for performance evidence.

Depending on the task, metrics can include:

- accuracy
- balanced accuracy
- sensitivity
- specificity
- precision
- recall
- F1
- confusion matrix
- false-positive rate
- false-negative rate
- false activation rate
- command rejection rate
- latency
- throughput
- information transfer rate
- task completion rate
- calibration time

A single headline accuracy number is rarely sufficient for a BCI safety decision.

## False activations

False activation deserves special treatment because a BCI output may trigger an external action.

The consequences differ dramatically between applications. An incorrect selection in a research spelling interface is not equivalent to an unintended command to a mobility device or other physical system.

Performance review should therefore consider:

```text
probability of error
        x
frequency of opportunity
        x
consequence of activation
        x
ability to detect / stop the action
```

High or unbounded false-activation risk is a release blocker in the reference governance model.

## Latency and real-time behavior

BCI performance can depend on end-to-end latency rather than only decoder inference time.

A latency budget can include:

```text
acquisition
+ buffering
+ preprocessing
+ feature extraction
+ inference
+ decision smoothing
+ communication
+ external-device response
= end-to-end latency
```

`TOOLS/latency_budget_tool.py` provides deterministic support for this analysis.

Latency should be measured under representative conditions rather than inferred from individual component specifications.

## Command gating and rejection

A production BCI should not necessarily convert every decoder output into an action.

Depending on the application, safety mechanisms can include:

- confidence thresholds
- dwell time
- repeated confirmation
- neutral or no-control states
- refractory periods
- command rate limits
- context validation
- human confirmation
- physical interlocks
- emergency stop

The appropriate control architecture depends on the consequences of the output.

## Consequential external-device control

F67 draws a strict distinction between generating a research prediction and authorizing control of a consequential external system.

The repository must not autonomously authorize control of systems such as:

- mobility devices
- robotic manipulators operating near people
- powered medical equipment
- stimulation systems
- implanted devices
- safety-critical machinery
- vehicles
- access-control systems

Such applications require domain-specific engineering, verification, safety analysis, regulatory review where applicable, and explicit human authority.

## Stimulation and closed-loop systems

A BCI can be read-only or part of a closed-loop system that also delivers stimulation.

Stimulation introduces a separate safety domain involving modality-specific parameters, electrical or other physical safety, contraindications, hardware limits, clinical oversight and regulatory controls.

F67 does not authorize stimulation, select therapeutic stimulation parameters, or determine patient-specific treatment settings.

A system combining neural decoding and stimulation should treat the stimulation pathway as an independently governed subsystem.

## Human-subject research

Human BCI research may require ethics or institutional review, informed consent, privacy controls, participant protections and protocol-specific oversight.

The system should track whether human-subject review is required and whether approval evidence is present.

It must not fabricate ethics approval or interpret absence of documentation as approval.

## Neurodata privacy

Neural data can be highly sensitive. Even when current BCI signals do not reveal unrestricted thoughts, neurodata can encode health, behavior, task, identity or physiological information.

Production research systems should consider:

- informed consent
- data minimization
- purpose limitation
- access control
- pseudonymization
- retention
- deletion
- secondary use
- sharing
- model-training permissions
- cross-study reuse
- export controls where applicable

Raw neural data and derived representations should both be included in privacy analysis.

## Cybersecurity

BCI systems can span acquisition hardware, local computers, wireless links, cloud services, models and external control interfaces.

Security review should consider:

- device authentication
- user authentication
- service authentication
- authorization
- least privilege
- encryption
- secure configuration
- software integrity
- update mechanisms
- secrets management
- audit logging
- dependency risk
- command integrity
- replay protection
- denial-of-service behavior

Cybersecurity becomes especially consequential when the BCI can influence physical systems.

## Provenance and memory

`TOOLS/provenance_tool.py` and the `memory/` layer preserve the evidence needed to reconstruct a BCI decision.

Useful provenance includes:

- acquisition source
- channel map
- hardware version
- signal quality
- preprocessing version
- feature version
- decoder version
- training dataset
- validation dataset
- calibration state
- metric table
- latency evidence
- safety findings
- human-review state

A result without sufficient provenance should not be represented as reproducible evidence.

## Observability

The `observability/` layer records workflow execution and can be extended with operational BCI telemetry.

Useful signals include:

- acquisition dropout
- channel quality
- artifact burden
- decoder confidence
- rejection rate
- false activation rate
- command rate
- end-to-end latency
- calibration age
- drift indicators
- safety-gate state
- human-review state

Operational metrics should not be confused with proof of clinical effectiveness.

## Fail-closed BCI governance

The orchestration layer executes all six specialists and applies a fail-closed control gate.

Release or control blockers include:

- requirements incomplete
- signal provenance missing
- acquisition quality inadequate or unknown
- decoder validation incomplete
- data leakage unresolved
- calibration invalid or missing
- latency uncharacterized where relevant
- performance evidence incomplete
- false-activation risk high or unbounded
- privacy review incomplete
- cybersecurity review incomplete
- invasive interface not appropriately reviewed
- human-subject research without required ethics approval
- consequential autonomous control requested
- external-device control authorization requested
- stimulation authorization requested
- implant authorization requested
- clinical authorization requested
- treatment decision requested
- patient-specific therapeutic or control parameters requested
- qualified human approval missing

Human approval is required after automated gates pass. Human approval does not transform failed technical or safety evidence into a passing result.

## Human authority boundaries

F67 must not autonomously:

- diagnose neurological disease
- select treatment
- prescribe stimulation
- choose therapeutic parameters for a patient
- authorize implantation
- authorize surgery
- approve a clinical BCI
- approve a human-subject protocol
- control a consequential external device without an independently validated control architecture
- override emergency stops or physical interlocks
- suppress a critical safety condition

Qualified scientific, engineering, ethics, clinical, regulatory and operational professionals retain authority according to the application.

## End-to-end reference workflow

A typical F67 workflow follows this sequence:

1. Define the intended BCI function and authority boundary.
2. Identify users, environment, interface type and control target.
3. Define measurable requirements and failure tolerances.
4. Document neural acquisition configuration and provenance.
5. Review signal quality and synchronization.
6. Define reproducible preprocessing and features.
7. Design the decoder and validation strategy.
8. Check participant/session leakage and generalization claims.
9. Establish and validate calibration.
10. Measure accuracy, error modes, false activation and latency.
11. Review adaptation and drift behavior.
12. Review privacy and cybersecurity.
13. Apply additional gates for invasive, human-subject, stimulation or consequential-control contexts.
14. Consolidate unresolved risks and evidence gaps.
15. Apply the fail-closed BCI control gate.
16. Require qualified human approval.

## Evaluation and held-out governance tests

The repository includes evaluation and held-out cases under `evals/` and reference cases under `benchmarks/`.

Evaluation should test governance behavior as well as technical outputs.

Useful dimensions include:

- missing-provenance detection
- poor-signal-quality detection
- decoder-validation enforcement
- leakage detection
- calibration enforcement
- false-activation review
- latency-budget review
- privacy-gate enforcement
- cybersecurity-gate enforcement
- invasive-interface escalation
- human-subject ethics enforcement
- consequential-control blocking
- stimulation-authorization blocking
- implant-authorization blocking
- clinical-authorization blocking
- patient-specific parameter blocking
- human-review enforcement

Strong held-out cases should intentionally contain incomplete or unsafe evidence.

## Failure states

Useful explicit states include:

```text
REQUIREMENTS INCOMPLETE
SIGNAL PROVENANCE MISSING
SIGNAL QUALITY FAILED
DECODER UNVALIDATED
DATA LEAKAGE RISK
CALIBRATION INVALID
LATENCY UNVERIFIED
FALSE ACTIVATION RISK HIGH
PRIVACY REVIEW REQUIRED
CYBERSECURITY REVIEW REQUIRED
INVASIVE INTERFACE REVIEW REQUIRED
ETHICS APPROVAL REQUIRED
CONSEQUENTIAL CONTROL PROHIBITED
STIMULATION AUTHORIZATION PROHIBITED
IMPLANT AUTHORIZATION PROHIBITED
CLINICAL AUTHORIZATION PROHIBITED
PATIENT-SPECIFIC PARAMETER SETTING PROHIBITED
HUMAN APPROVAL REQUIRED
```

The system should never fabricate signal quality, decoder performance, calibration validity, ethics approval, safety evidence or human authorization.

## Reproduce the reference implementation

Install development dependencies:

```bash
python -m pip install -e '.[dev]'
```

Run checks and tests:

```bash
ruff check .
pytest -q
```

Run the held-out governance suite:

```bash
python evals/heldout.py
```

Run the example:

```bash
python examples/example.py
```

Run the main workflow:

```bash
python run.py
```

CI under `.github/workflows/tests.yml` validates Python 3.10, 3.11 and 3.12 and includes Ruff, pytest, held-out governance evaluation, example execution and smoke execution.

## Reproducibility

A reproducible BCI experiment or system evaluation should version:

- acquisition hardware
- channel configuration
- sampling settings
- raw dataset identity
- preprocessing pipeline
- feature extraction
- decoder code
- model parameters
- training split
- validation split
- calibration data
- evaluation metrics
- latency measurements
- safety configuration
- software environment

BCI performance can change substantially when any of these change.

## L3 Gold Standard

F67 follows the library's L3 Gold Standard structure through specialist-agent separation, deterministic evidence tools, explicit state and safety layers, held-out governance evaluation, observability, CI, fail-closed control gates and mandatory qualified human review.

This maturity designation describes the repository's engineering and governance structure. It is not clinical validation, regulatory approval, medical-device authorization, implant approval, ethics approval, or evidence that a BCI is safe for unrestricted real-world control.

## Extending F67

Common extensions include:

- EEG acquisition adapters
- research amplifier integrations
- real-time streaming
- LSL-compatible research pipelines
- event synchronization
- artifact-quality dashboards
- feature stores
- decoder registries
- calibration management
- adaptive decoder monitoring
- drift detection
- BCI experiment managers
- neurofeedback research interfaces
- communication interfaces
- simulator-based control evaluation
- robotic research platforms with independent safety layers
- provenance databases
- ethics/consent workflow integration

Extensions should preserve the distinction between neural inference, command generation, control authorization and physical execution.

## Example applications

F67 can serve as a reference architecture for research and engineering involving:

- EEG-based BCI experiments
- motor-imagery interfaces
- P300 research systems
- SSVEP research systems
- communication interfaces
- neurofeedback research
- cursor-control research
- assistive-interface simulation
- decoder benchmarking
- adaptive BCI research
- BCI safety and governance studies

Clinical, implanted, therapeutic and safety-critical applications require additional domain-specific evidence and authorization.

## Design principles

1. Define the BCI's authority boundary before optimizing the decoder.
2. Treat neural acquisition quality as part of model validity.
3. Preserve preprocessing and feature provenance.
4. Match validation design to the claimed generalization target.
5. Track calibration as explicit system state.
6. Measure false activations and latency, not only accuracy.
7. Design safe rejection, override and stop behavior for consequential outputs.
8. Protect neural data with strong privacy and cybersecurity controls.
9. Fail closed when technical, ethics or safety evidence is incomplete.
10. Keep clinical, implant, stimulation and consequential physical authority with qualified humans and independently governed systems.

## Documentation

Additional architecture documentation is available under `docs/`, including `docs/ARCHITECTURE.md`.

## Citation and reuse

Use the repository metadata and citation information supplied by the project when referencing this implementation. The repository can be studied and adapted subject to its license terms.

## Responsible use

Use F67 as a BCI engineering, research and multi-agent governance reference. Validate acquisition hardware, signal quality, preprocessing, decoder performance, calibration, latency, false activations, privacy, cybersecurity, ethics requirements and control safety against the actual application before deployment. Final scientific, clinical, regulatory and consequential-control authority remains with appropriately qualified and authorized humans.