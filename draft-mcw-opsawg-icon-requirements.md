---
title: "Architecture and Requirements for Autonomous Agent Observability, Control and Intervention"
abbrev: "icon requirements"
category: info

docname: draft-mcw-opsawg-icon-requirements-latest
submissiontype: IETF  # also: "independent", "editorial", "IAB", or "IRTF"
number:
date:
consensus: true
v: 3
# area: AREA
# workgroup: WG Working Group
keyword:
 - Autonomous Agents
 - Network Management Agent
 - Observability
 - Control
 - Intervention

author:
-
   fullname: Qin Wu
   organization: Huawei
   email: bill.wu@huawei.com
-
   fullname: Daniele Ceccarelli
   organization: Cisco
   email: dceccare@cisco.com
-
  fullname: Luis. M. Contreras
  organization: Telefonica
  email: luismiguel.contrerasmurillo@telefonica.com
-
  fullname: Daniel King
  organization: Lancaster University
  email: d.king@lancaster.ac.uk
-
  fullname: Giuseppe Fioccola
  organization: Huawei
  email: giuseppe.fioccola@huawei.com
-
  fullname: Cheng Zhou
  organization: China Mobile
  email: zhouchengyjy@chinamobile.com

contributor:
-
    fullname: Swamynathan Balasundaram
    organization: Nokia
    email: swamynathan.b@nokia.com
-
  fullname: Daniel Voyer
  organization: Cisco
  email: davoyer@cisco.com
-
   fullname: Qiufang Ma
   organization: Huawei
   email: maqiufang1@huawei.com

normative:

informative:

  IEEE-1588:
    title: "Standard for a Precision Clock Synchronization Protocol for Networked Measurement and Control Systems"
    target: https://ieeexplore.ieee.org/document/4579760
    date: March 2008

--- abstract

This document defines architecture and a set of requirements for Observability, Control,
and Intervention for Autonomous Agents. The Autonomous Agents can be any Agents such as Network management
Agents or Security Agents.

It identifies gaps in existing mechanisms and specifies required interaction capabilities
between Agent Supervisory Systems and Autonomous Agents across multi-vendor environments,
covering observability, control, and runtime intervention. While network and security operations
serve as primary motivating use cases and illustrative deployment targets, the resulting architecture
and requirements are designed to be domain-agnostic so operators can maintain lifecycle oversight and
operational resilience across diverse infrastructure environments.

--- middle

# Introduction

Autonomous Agents are increasingly deployed for AI driven network operation {{?I-D.wmz-nmrg-agent-ndt-arch}}
— including service provisioning and network configuration change, service assurance and automated
incident diagnosis and resolution. In high-scale AI data center environments, for example, agents already
execute fault diagnosis and remediation at machine speed across both the underlying network fabric and the
model-serving stack. While the introduction of autonomous agents significantly improves the
efficiency for network management, it also inevitably brings challenges such as hallucination and execution
unreliability.

Existing mechanisms for agent assurance typically rely on static guardrails (e.g., input/output
validation, operation allowlists/blocklists, pre-action approval), while assuming that all autonomous
software agent failure modes can be predefined. Unlike deterministic software systems, however, LLM-based agents
exhibit emergent behaviors that cannot be fully anticipated or encoded in static rules. When
agentic systems produce novel actions or reasoning paths that fall outside predefined static
boundaries, it might lead to risks such as unintended configuration changes, policy violations,
or cascading failures in the network — for instance, an erroneous remediation action in an AI data
center that degrades or disrupts thousands of interconnected accelerators simultaneously.

The operational problems, architectural challenges, and technical gaps regarding the observability,
control, and intervention of autonomous agents are thoroughly detailed in
{{?I-D.wnd-opsawg-icon-ps}}.

This document builds upon those identified gaps to specify a set of essential requirements that
supervisors need when deploying agents in real networks for agent observability, control, and
intervention. Furthermore, it also defines an architecture for ICON — Intervention, Control, and
Observability for Autonomous Agents.

Although network management and AI data center operations serve as the primary motivating use cases
and illustrative examples throughout this document, the architectural roles and functional requirements
specified herein are intended to be application-neutral and applicable to autonomous agents operating
across broader infrastructure and service domains.

This document specifies the architecture and communication requirements between the agent and
the supervision system. It does not standardize the internal LLM architecture, planning
algorithms, or training methodologies of the Autonomous Agents themselves.

This document does not specify a particular protocol, data model, or implementation API.
Those topics are orthogonal to the operational requirements defined here, which are
intended to be solution-neutral.

## Observability, Control and Intervention Workflow of Autonomous Agents

When AIOPS Assistant exchanges the user intent with an untrusted Autonomous Agent
or an Autonomous Agent with lowest trust score, the Agent Observability process and
Evaluation process will be intitialized to collect and evaluate Agent behavior information.
In case of high risk operation or agent deviating from what Agents are expected to do, the
decision will be escalated to the human. Human operation will use Intervention signal or
control signal to provide guardrail protection for Agent behavior.

~~~~
                           +---------------+
  +------------------+     | Human Operator|
  |                  |     |               |
  |  AIOPS Asssitant |     +----+----+-----+
  |                  |          |    |
  +--------^---------+      +---V----V-----+
           |    +-----------|              |
           |    |  |--------| AI Guardrail |
           |Control|        +-----^--------+
           |Signal |              |Report
   Intent  |    |  |        +--------------+
  Request  |    | Intervene |   Agent      |
 /Response |    |  |Signal  | Evaluation   |
           |    |  |        |   Process    |
           |    |  |        +-----^--------+
           |    |  |              |Report
  +--------V----V--V-+      +-----|-------+
  |   Autonomous     |      |    Agent    |
  |     Agent        +------>Observability|
  +------------------+      |   Process   |
                            +-------------+
                   Observability
                 Signal interface

~~~~
{: #flow title="Sample Workflow" artwork-align="center"}

# Conventions and Definitions

{::boilerplate bcp14-tagged}

 This document uses the following terms defined in {{!I-D.wnd-opsawg-icon-ps}}:

 * Observability

 * Intervention

 * Control

 * Human Oversight

 This document defines the following terms:

context:
: The network operational data, interaction history, and situational network parameters
  that allow Autonomous Agents to remember the history of a specific interaction over multiple
  turns.

# Existing Mechanisms for Agent Observability, Control, and Intervention

After receiving a user request, agents will perform a chain-of-thought (CoT) reasoning process,
then it will autonomously decide whether to break down the task into subtasks, or dynamically
decide to invoke multiple external tools, retrieve vector databases (RAG), or request more
information from the supervisor.

Existing telemetry mechanisms are excellent for tracking traditional network infrastructure
or software which are built for deterministic systems. However, as analyzed in {{?I-D.wnd-opsawg-icon-ps}},
they are facing severe limitations when applied to Autonomous Agents. For example, existing logging practices
only record what action was taken, completely missing why it was taken, including the agent's internal
reasoning provenance and confidence scores. Existing tracing mechanism designed for static and linear
execution path also cannot capture the complex and dynamic execution trajectories of Autonomous Agents.

Existing AI guardrails primarily operate at static boundaries, such as input/output validation and
pre-action checks. These mechanisms are designed to constrain Autonomous Agents within predefined operational
and compliance boundaries, but they assume that all possible violations can be anticipated and encoded
in static rules. As AI systems increasingly operate in non‑deterministic environments, these static
measures are proving insufficient as they cannot detect, interrupt, and recover from unanticipated
behaviors.

Although there are some modern agent systems that provide interrupt or kill switch capabilities, they
remain framework-specific, insufficient, or proprietary.

These gaps motivate the architectural framework and requirements for agent observability, control,
and intervention defined in {{architecture}} and {{requirements}}, respectively.


# Architectural Framework for ICON {#architecture}

This section describes the reference architecture for ICON. The architecture defined in {{arch}}
serves as the structural foundation to derive the requirements specified in {{requirements}}.

~~~~

   +-----------------------------------------------------+
   |                    Human Oversight                  |
   +--------------------------^--------------------------+
                              |
                              |
   +--------------------------v--------------------------+
   |   Agent Supervisory Plane                            |
   |                                                     |
   |   +-------------+    +-------+    +------------+    |
   |   |Observability|    |Control|    |Intervention|    |
   |   +-------^-----+    +---|---+    +-----^------+    |
   +-----------|--------------|--------------|-----------+
      Agent    |         Agent Control       | Agent
 Observability |           Signals           | Intervention
  Data Streaming              |              |    Signal
   +-----------|--------------v--------------V-----------+
   |  Agent Enforcement Plane                            |
   |  +-----------+    +-----------+       +-----------+ |
   |  |           |    |           |       |           | |
   |  |  Agent 1  <---->  Agent 2  <--...-->  Agent n  | |
   |  |           |    |           |       |           | |
   |  +-----^-----+    +-----^-----+       +-----^-----+ |
   |        |                |                   |       |
   |  +-----v----------------v-------------------v-----+ |
   |  |              Function Modules & Tools          | |
   |  +------------------------------------------------+ |
   +--------------------------^--------------------------+
~~~~
{: #arch title="ICON Architecture" artwork-align="center"}

The Agent Supervision Plane and Agent Enforcement Plane represent logical functional roles
rather than a requirement for a centralized platform. In multi-domain environments, autonomous
agents may operate inside independently administered domain controllers that retain authoritative
network context and local execution control, while exposing standardized ICON interfaces for
federated, cross-domain supervision.

Across administrative or trust boundaries, a Supervisory System MUST NOT reach inside an external
organization's private execution environment to directly terminate or inspect a third-party agent's
internal runtime. Instead, cross-boundary supervision and enforcement take place strictly at
domain-owned gateways and enforcement planes, which govern what external or unmanaged agents can
observe, invoke, or modify within local resources.

ICON does not assume that supervised agents are always cooperative or well-behaved. Deployments MUST
account for misbehaving, compromised, or rogue agents that attempt to suppress telemetry, tamper with
local logs, or ignore in-band guardrail signals. Accordingly, critical enforcement and observability
guarantees - such as tool-call mediation, credential revocation, and boundary event capture - MUST be
enforced out-of-band at independent enforcement planes and mediating gateways rather than relying
solely on self-reporting or voluntary compliance by the supervised agent.

Note that ICON observability is strictly limited to autonomous agent actions, authorization decisions,
and infrastructure state changes. It is not intended to monitor, profile, or track the personal behavior
of human end-users or operators interacting with agent systems.

## Human Oversight

Human oversight represents the top-level authority of the agent management. It provides the
post-execution feedback, injects global policies, reviews agent escalation requests, and issues
high-level intervention commands during crises or anomalies.

 * Policy and Constraint Injection:
 : Human operators could express high-level operational constraints or boundaries. These intents
 are translated into machine-readable policies by ICON client and sent to the policy enforcement
 component.

 * Escalation Handling:
 : When an active agent encounters an ambiguous scenario, a conflict between different policies,
 or a decision whose confidence score falls below a predefined threshold, the enforcement plane
 suspends the task and escalates it to operators. A human operator could either approve, reject,
 or modify the agent's pending action sequence.

 * Emergency Intervention Trigger:
 : In case of an unforeseen and deviated agent behavior (e.g., an agent entering an
 infinite inference loop or executing based on outdated data or incorrect assumption), human
 oversight allows immediate, manual injection of high-priority override instructions (e.g.,
 global kill switches or behavior corrections).

 * Post-Execution Feedback:
 : Beyond runtime intervention, human operators could also provide a critical retrospective evaluation
 feedback. Following an incident, anomaly, or successful resolution, human operators may inject
 multi-dimensional feedback (e.g., assessing the agent’s reasoning paths, correcting intermediate
 planning errors, or evaluating the quality of tool selection). This retrospective feedback could
 be used to update the prompt templates or refine downstream guardrail policies, preventing the
 recurrence of similar behavioral drifts.

It is worth mentioning that human operators rarely send raw agent control or intervention protocol
payloads directly. They could use more flexible and human-friendly formatting such as natural
language which is relayed to the agent supervisory plane to translate into structured control or
intervention signals for normalization and distribution.

## Agent Supervisory Plane

Agent supervisory plane is the Agent assurance capabilities which are used to manage, monitor, and
regulate autonomous agents on behalf of human operators. It is logically decoupled from the
agent enforcement plane.  It is possible to support multi-level agent supervisory. Every supervisor
agent sits inside the enforcement plane of a higher supervisory plane, and that the chain must terminate
at a human-operated plane with highest precedence (CTL-13). Note that agent
supervisory plane might include other technical and operational pillars such as agent lifecycle
management, which are out of the scope of this draft.

 * Observability:
 : It receives observation streams transmitted from the downstream Agent Enforcement Plane, providing
   human operators and supervisory logic with comprehensive behavioral visibility and the ability to
   identify operational anomalies or performance drifts. Within this component, a Quality Gate Evaluation
   function assesses incoming streams, workflow checkpoints, and proposed state transitions against
   predefined criteria across two complementary dimensions:

     - Agent Performance Evaluation: Assesses goal progress, efficiency, resource consumption, and
       behavioral drift against operational baselines to inform adaptive policy adjustments, throttling,
       or trajectory redirection.

     - Agent Failure and Safety Evaluation: Detects policy or guardrail breaches, invariant violations,
       tool-execution errors, and cascading faults to trigger immediate runtime intervention (such as
       action holds, suspension, termination, or recovery).

   Outcomes from both evaluations SHOULD be exposed by the Observability component as standardized
   observable events that explicitly distinguish performance degradation from failure or safety violations.

 * Policy Control:
 : It acts as the centralized Policy Decision Point (PDP) {{?RFC3198}} that translates human
   operator intent or operational guidelines into agent behavioral boundaries, guardrails, or
   operational constraints. It  dynamically pushes a set of structured rules or policy
   constraints down to agent enforcement plane.

 * Emergency Intervention:
 : It hosts the emergency orchestration logic required to reactively instruct agents in
   response to boundary violations, anomalies, failures, or operational risks. Upon
   detecting critical policy violations or receiving manual override commands from human
   oversight, it generates specific instructions (such as pause or terminate) and pushes
   them down to the enforcement component. In addition, it also receives upstream messages
   initiated by agents, such as escalation requests that proactively require human
   intervention.

In practical deployments, the agent supervisory plane may be embedded within network management
systems/OSS, an external Agent supervision or management platform, or even an upper-layer
supervisor Agent.

## Agent Enforcement Plane

The Agent Enfocement Plane is the runtime environment in which Autonomous Agents operate, perform
reasoning and planning, collaborate with other agents, and invoke capabilities exposed through
the Function Modules & Tools layer described in {{functions}}. Through that layer, agents
obtain operational telemetry and translate their reasoning outcomes into operations on the
managed infrastructure.

The Agent Enforcement Plane receives high-level intents originating from network operators or
upstream agents and executes the corresponding tasks step by step. An agent may delegate
parts of a task to other agents. Each execution step may involve invoking tools, function
calls, APIs, knowledge retrieval interfaces, or reusable agent skills exposed through the
Function Modules & Tools layer.

During and after task execution, the Agent Enforcement Plane collects execution status,
operational logs, tool invocation records, and resulting network observations. It provides
the corresponding agent observability data to the Agent supervisory Plane for supervision.

The Agent Enfocement Plane supports policy enforcement at critical points throughout task
execution, including before task processing, before tool invocation or network actions,
and before delivering a final response. It also accepts and applies Agent Control and
Intervention Signals received from the Agent supervisory Plane.

While internal model weights and transient inference context remain outside the scope of
ICON, persistent or shared agent memory stores (e.g., external vector databases, shared
knowledge bases, or cross-session context repositories) accessed through mediated interfaces
fall within the Agent Enforcement Plane. Read/write access to these stores is subject to
policy enforcement, and modifications to persistent or shared agent memory SHOULD be emitted
as observable events.

### Function Modules & Tools {#functions}

As depicted in {{arch}}, agents in the Agent Enforcement Plane act on the network
infrastructure via the Function Modules & Tools layer rather than interacting with
network devices directly. Agents invoke this layer to translate their reasoning
decisions into concrete operational actions on the underlying environment. In
managed AI data center deployments, accountability and attribution are strictly
separated: the human infrastructure operator (and their organization) remains
legally, operationally, and regulatorily accountable for both the physical/virtual
resources and the outcomes of autonomous agent actions, as deploying an agent is
an operational decision analogous to deploying traditional automation scripts.
Conversely, autonomous agents operate as attributable actors under bounded,
delegated authority. Therefore, the Function Modules & Tools layer and the
supervisory plane must preserve end-to-end attribution and traceability—recording
which agent instance, prompt context, and reasoning step triggered each
operational action across the network fabric and the model-serving or
accelerator layers—so the accountable operator can debug, contain incidents.


Although represented as a single functional block in {{arch}}, this layer could
abstract a richer and heterogeneous set of functions and tools. It may encompass,
for example, the tool and function-calling interfaces exposed to agents, network
management protocol adapters and clients (e.g., NETCONF {{?RFC6241}}, RESTCONF
{{?RFC8040}}), infrastructure and model-serving orchestration APIs, API gateways,
retrieval and knowledge access components (e.g.,
RAG or vector-database lookups), reusable agent skills, and automation scripts.

The internal composition, interfaces, and orchestration are implementation specific.
A detailed decomposition of this layer is outside the scope of this document, which
focuses on the requirements of observability, control, and intervention interactions
between the Agent supervisory Plane and the Agent Enforcement Plane. Consequently, this
layer is intentionally treated as an abstract entity in this framework.


# Requirements {#requirements}

## Observability Requirements

The observability requirements are organized into the following categories:

 * Execution Trajectory and Decision Logic ({{obs-trace}})

 * Data Governance, Accountability ({{obs-governance}})

 * Observability Infrastructure Requirements ({{obs-infrastructure}})

 * Agent Metrics Collection ({{obs-metrics}})

###  Execution Trajectory and Decision Logic {#obs-trace}

  OBS-1: Step-by-Step CoT and Execution Trajectory Capture
  :  The framework must support visibility into complete agent
     execution trajectories, including reasoning CoT, actions planning,
     executed steps, and network observations.  In a network change
     scenario, e.g., it must include capturing the specific mapping from
     the agents' reasoning chain and action planning to the generated
     network configuration diffs (e.g., CLI changes, Yang patches)
     and the subsequent network state observations including baseline
     (pre-change) and post-change states tied to the affected network
     resources, enabling end-to-end traceability from thinking to network
     effect.

  OBS-2: Reasoning and Knowledge Provenance
  :  The framework must support visibility into reasoning provenance,
     including intent understanding, inference, confidence scores, and
     evidence chains justifying why a specific network operation
     decision was made. It must also track external knowledge sources,
     version numbers, and matching weights retrieved and referenced by
     the agent during decision-making and enable traceability of how
     external information influenced the agent's reasoning steps.

  OBS-3: Tool Invocation Capture
  :  The framework must capture the complete input/output of
     all tools (Skills, APIs, CLIs, scripts) invoked by the agent, including
     tool selection logic and parameter bindings, and execution results (distinct
     from downstream network and service outcomes captured under OBS-5).

  OBS-4: Human-on-the-Loop and Multi-Agent Delegation
  :  It must capture human expert interventions (e.g., kill switch, pause, rollback),
     escalation handling, and feedback signals on agent actions in the workflows.
     In case of multi-agent collaboration, the framework must track inter-agent
     communication messages, task delegation paths, and dynamic collaboration.

 OBS-5: Network-Aware Outcome Correlation (Optional)
 :  Agent execution traces and tool invocation results alone do not establish whether
    an operation achieved its intended network or service objective. While operators
    typically rely on existing network assurance and telemetry mechanisms to verify
    operational success, an agent observability interface MAY additionally correlate
    and expose agent actions alongside affected network resources (e.g., network topology,
    devices, interfaces), operational intent, relevant network-state changes, and
    observed service outcomes (e.g., Post-change service health, SLA/KPI metrics). When
    supported, this correlation SHOULD distinguish between successful agent execution
    (e.g., a successful API call) and successful network operation (e.g., service recovery
    or SLA compliance).

###  Data Governance and Accountability {#obs-governance}

  OBS-6: Tamper-Proof Logging and Lossless Evidence Emission
  :  The framework MUST record all agent actions, reasoning steps, and intervention
     signals in tamper-proof, immutable audit logs so that agents cannot alter or
     erase their operational history. For network-impacting or state-modifying
     operations, the observability interface MUST NOT apply destructive sampling or
     truncation that discards decision evidence, and MUST emit structured, human-readable
     records enabling supervisors to inspect and evaluate agent behavior. Post-hoc
     archival retention schedules, cryptographic completeness attestation, and
     third-party audit verification of these records are out of scope for ICON
     and are addressed by dedicated auditing frameworks such as
     {{?I-D.kuehlewind-audit-architecture}}.

  OBS-7: Telemetry Integrity and Completeness Protection
  :  The framework must support tamper-evident mechanisms (e.g.,
     cryptographic hashing) to prevent unauthorized alteration or omission
     of execution trajectories.
     This ensures the integrity and completeness of observability data.

  OBS-8: Privacy Protection and Anti-Surveillance Safeguards
  :  The framework MUST enforce data minimization and purpose limitation so observability
     cannot be used for pervasive monitoring or behavioral profiling of human users
     ({{?RFC7258}}). Telemetry capture MUST exclude unrelated user conversations and strip
     or pseudonymize human end-user identifiers unless explicitly required for authorized
     operational accountability (OBS-9). Additionally, the framework MUST apply dynamic,
     context-aware redaction to sensitive payloads - including raw prompts, credentials,
     network topology secrets, and Personally Identifiable Information (PII) - before
     persistence or export, while preserving sufficient operational context for authorized
     fault diagnosis.

  OBS-9: Accountability
  :  The framework must support immutable audit logging of agent
     execution, enabling attribution of network outcomes (e.g., service
     degradation, configuration drift, new alarms) to specific intent
     interpretations, LLM inferences, tool/skill invocations, and
     actions for post-incident audit and compliance review. The
     framework must support reverse tracing from network operational
     state or newly raised alarms to the specific historical reasoning
     or tool/API invocation action that triggered it.

  OBS-10: Input Context Provenance and Freshness References
  :  To ensure supervisory systems can verify that an agent's reasoning
     was grounded in valid, authorized inputs without duplicating underlying
     network telemetry, the agent observability interface SHOULD expose
     lightweight metadata references describing the operational context
     consumed during decision-making. Specifically, these references SHOULD
     identify:
       - Source Provenance: An identifier or reference to the authoritative
         source or tool output from which the input context was retrieved.
       - Data Freshness: The collection timestamp or validity window of the
          consumed context, enabling supervisors to distinguish current
          state from stale or cached inputs.
       - Read Authorization Scope: The identity, role, or access scope under
         which the agent retrieved the context.

     Exposing these metadata references MUST NOT require replicating raw
     operational payloads, sensitive configuration state, or internal model
     reasoning within the agent observability stream.

### Observability Infrastructure Requirements {#obs-infrastructure}

  OBS-11: Authoritative Clock Synchronization & Event Ordering
  :  The framework MUST rely on an authoritative clock source and a causal
     event-ordering model across all distributed components so that agent
     reasoning steps, tool invocations, and network state changes are
     associated with a globally consistent timestamp baseline. ICON MUST
     NOT define separate clock-quality semantics; instead, it MUST reuse
     existing network time-synchronization mechanisms — such as PTP
     {{IEEE-1588}}, or NTP {{?RFC5905}} where PTP is unavailable — and
     identify the clock domain to which each timestamp belongs.

     Where the supervised agent holds administrative authority over the
     synchronization plane that stamps its own trajectory records (e.g.,
     managing PTP grandmaster selection or failover), existing
     synchronization-plane metadata (synchronization state, estimated
     offset, and error bound) SHOULD be observed independently of the
     supervised agent and carried alongside the timestamp and clock domain.

  OBS-12: Telemetry Pipeline Resilience
  :  The observability pipeline must support adaptive backpressure,
     dynamic sampling, and retention policies to prevent
     telemetry storms from overwhelming collectors caused by, e.g.,
     intensive agent Chain-of-Thought (CoT) reasoning logs or
     high-frequency tool invocation traces. The pipeline should
     additionally support self-health monitoring capabilities to
     detect data loss, transmission latency, or connectivity
     disruptions at telemetry collectors in real time.

  OBS-13: Integration with Existing Network Telemetry Infrastructure
  :  ICON MUST NOT require a separate or duplicate network observability
     infrastructure where existing network management and telemetry mechanisms
     (e.g., YANG-Push, BMP, IPFIX, syslog, and alarm management systems) can be
     reused. Instead, agent observability mechanisms SHOULD expose standardized
     correlation identifiers (such as execution IDs, timestamps, and target
     resource identifiers) to support correlation with existing network events,
     alarms, performance measurements, topology, and configuration state, including
     external outcome verification.

### Agent Metrics Collection {#obs-metrics}

  OBS-14: Operational Health, Resource, and Efficiency Metrics
  :  The framework must support the collection of metrics characterizing
     agent operational health, cost, and efficiency. This includes, but is
     not limited to failed tool/API invocation rates, action execution
     latency, configuration rollback rates, token consumption, Agent
     reasoning latency including Time to First Token (TTFT) and Time Per Output
     Token (TPOT), task completion rates and Mean Time To Repair (MTTR).
     taking an agent managing AI infrastructure or model-serving endpoints as an example,
     the observability framework SHOULD distinguish between agent operational
     telemetry characterizing the agent's own reasoning and inference performance
     (e.g., agent reasoning TTFT/TPOT, token consumption, and tool-call latency)
     and inference serving telemetry (e.g., serving-stack TTFT/TPOT, request
     queue depth, and KV-cache metrics) collected from the managed environment
     via existing telemetry mechanisms to assess operational impact.

  OBS-15: Behavioral and Performance Drift Detection
  :  The framework MUST support continuous detection of agent behavioral,
     reasoning, and performance drift relative to an operator-defined
     baseline. To enable operators to verify compliance, the observability
     subsystem MUST expose measurable detection metrics and verifiable
     pass/fail criteria, including:

     - Measurable Metrics: Operators MUST be able to measure detection
       latency (time elapsed from the onset of a baseline deviation to
       alert generation), true positive rate (recall of injected or known
       drift events), and false positive rate (rate of false drift alerts
       during steady-state operation) across key indicators such as
       tool-selection distribution shifts, intent-to-action deviation
       rates, and reasoning latency (TTFT/TPOT).

     - Verification Criteria (Passing Result): A deployment satisfies this
       requirement when, under controlled validation tests (such as synthetic
       policy or context perturbations), the observability mechanism detects
       baseline deviations within an operator-configured maximum detection
       latency threshold while meeting minimum precision/recall bounds defined
       by the operator's assurance policy.

  OBS-16: Quality Gate Evaluation Events
  :  Complementing the human escalation signals captured under OBS-4, the
     framework SHOULD expose the results of automated Quality Gate evaluations
     performed by the Observability component of the Agent Supervisory Plane as
     standardized observable events. Each event SHOULD identify the evaluation
     dimension (distinguishing agent performance evaluation from agent failure
     and safety evaluation), the evaluated workflow checkpoint or action identifier,
     the criteria or gate policy applied, the evaluation outcome (e.g., pass,
     fail, hold, or escalate), and a causal link to the triggering trajectory record.

  OBS-17: Externalized Agent Memory Modification Events
  : Complementing read-side knowledge provenance (OBS-2) and tool invocation logs
    (OBS-3), when an agent creates, updates, or deletes entries in an externalized
    or shared agent memory store mediated by the Agent Enforcement Plane, the
    framework SHOULD emit an observable state-modification event. Each event SHOULD
    identify the responsible agent instance, the target memory store or namespace,
    the operation type, and a reference or cryptographic digest of the modified state
    to enable drift detection and agent state rollback correlation.

  OBS-18: Operational Outcome Metrics
  :  In addition to tracking internal agent execution and model performance
     (e.g., reasoning latency, token consumption, and tool invocation success
     rates), agent metrics SHOULD capture operational task outcomes—such as
     intent fulfillment rate, rollback/intervention frequency, and post-action
     verification status—derived from correlation with existing network
     assurance mechanisms.

### Observability Verification and Evaluation {#obs-verification}

  OBS-19: Measurable Verification Criteria for Observability Capabilities
  :   Every observability capability specified in Section 5.1 MUST be accompanied
      by operator-verifiable metrics and explicit pass/fail acceptance criteria so
      that supervision mechanisms can be empirically tested prior to and during
      production deployment. Specifically:

      - Trajectory Completeness (verifying OBS-1 through OBS-4): Operators MUST
        be able to measure trajectory capture completeness (ratio of recorded
        reasoning steps, tool inputs/outputs, and inter-agent messages to actual
        runtime invocations) and telemetry export latency. A passing result requires
        zero unrecorded tool executions (100% action capture) and export delivery
        within the operator-configured observability window.

      - Integrity and Redaction Efficacy (verifying OBS-6 through OBS-8): Operators MUST
        be able to verify cryptographic tamper-evidence via automated hash-chain
        validation (passing result: 100% verification success on unaltered logs and
        deterministic detection of any modified or omitted record) and measure
        redaction accuracy against test datasets containing sensitive patterns
        (passing result: zero leakage of restricted credentials or PII without
        stripping required diagnostic fields).

      - Benchmarking Alignment: Benchmarking methodologies, reference workloads,
        and standardized test procedures for evaluating these observability metrics
        SHOULD align with relevant benchmarking frameworks developed in the IETF
        Benchmarking and Performance Measurement Working Group (BPM).

## Control Requirements

The control requirements are organized into the following categories:

 * Agent Execution Guardrails and Risk Control ({{ctl-execution}})

 * Authorization and Access Control ({{ctl-acl}})

 * Policy Precedence and Concurrency Control ({{ctl-concurrency}})

 * Agent Control Resilience ({{ctl-resilience}})

### Agent Execution Guardrails and Risk Control {#ctl-execution}

 CTL-1: Action Risk Classification
    : The framework MUST classify the risk level (e.g., Low, Medium, High,
      Critical) of every proposed agent action — distinguishing benign
      read-only diagnostics from state-modifying operations — prior to
      execution, based on operation type, target device roles/criticality,
      operational constraints, and potential impact on network stability.
      Downstream policy engines must consume this risk level to enforce
      differentiated approval workflows and constraints.

   CTL-2: Maximum Blast Radius Limits
      : The framework must enforce a configurable maximum blast radius for
      each agent action, restricting potential impact across device counts,
      link counts, compute or accelerator nodes,service impact, customer
      scope, and traffic volume. For example, in AI data center operations,
      blast radius limits prevent an automated fault-remediation action
      from simultaneously disrupting or draining thousands of interconnected
      GPU/accelerator nodes. The agent must evaluate the blast radius before
      execution and abort any action exceeding configured thresholds unless
      explicitly overridden by a human operator.

   CTL-3: Rate Limiting and Concurrency Control
      : The framework must enforce rate limits and concurrency controls on
      agent actions to prevent automation storms from overwhelming managed
      infrastructure or the management plane — such as machine-speed remediation
      loops issuing rapid, cascading configuration or workload-drain changes
      across a high-density fabric and serving cluster. Agents must comply
      with per-device, per endpoint, per-operator, and global rate limits,
      as well as maximum concurrent task thresholds. Exceeded actions must be
      queued or rejected with explicit feedback.

   CTL-4: Action Cancellation Semantics
    : The framework must define and support explicit cancellation semantics
      across three action states: Queued (remove without side effects),
      Executing (gracefully terminate and rollback where feasible), and
      Completed (interpret as a rollback request invoking inverse workflows).
      All cancellation results must be logged for accountability.

   CTL-5: Temporal and Contextual Validity
    : The framework must ensure that agents operate strictly within
      authorized network maintenance time windows. Additionally, agents
      must validate the freshness, integrity, and temporal validity of
      context, network state, and configuration data before acting upon it.

### Authorization and Access Control {#ctl-acl}

ICON consumes authorization decisions from existing mechanisms. Workload
identity comes from WIMSE, delegated authorization from OAuth 2.0
{{?RFC6749}}, and fine-grained decisions from an external Policy Decision
Point {{?RFC3198}} or from the access control model of the managed domain,
such as NACM {{?RFC8341}}. The requirements in this section apply to the
interface at which the Agent Enforcement Plane receives such a decision and
to the record ICON keeps of it.

  CTL-6: Separation of Duties
    : The framework must enforce strict separation among five operational
      roles: Read-Only, Propose, Validate, Approve, and Execute. Each role
      MUST be tied to distinct credentials and permissions. A single agent or
      operator must not possess end-to-end capabilities across all roles
      without explicit supervisory authorization. This separation must be
      enforceable at both agent and orchestrator levels.

   CTL-7: Fine-Grained Access and Permissions
     : The framework must provide mechanisms to define and enforce
       fine-grained operational boundaries. This MUST include restricting
       an agent's scope to specific network domains, device sets, protocols,
       and tools, as well as YANG node-level access control specifying permitted
      datastores, YANG data nodes, and RPCs for read or modification.

   CTL-8: Authorization and Approval Escalation
    : The framework must support designating specific high-risk network
      operations as requiring explicit human approval before execution. It
      SHOULD support configurable escalation chains and communication channels
      to route approval requests sequentially to designated personnel.
      A held operation MUST NOT execute before the approval decision is made.
      The decision MUST be recorded as a separate entry that references the
      held operation, and the entry for the held operation MUST NOT be
      modified.

   CTL-9: Progressive Authorization Upgrade and Downgrade
    : The framework must support a progressive authorization mechanism for
      Autonomous Agents during the deployment (e.g., from read-only,
      to restricted write, to autonomous execution), and the ability to
      immediately downgrade or or revoke operational authority during execution
      based on assessment results or policy triggers.

   CTL-10: Authority Preservation and Delegation Boundaries
    :  Agent control mechanisms MUST reuse existing domain authorization policies,
       preserve resource access constraints, and MUST NOT allow delegated agents
       or supervisory systems to expand permissions beyond their authorized
       operational scope.

   CTL-11: Authorization Decision Record
    : For each action, the framework MUST record the outcome of the
      authorization decision together with the result of each check the
      authorization layer evaluated, in evaluation order, so that the
      accountability record in OBS-9 can identify the check that permitted,
      held, or denied a given network change. For each check, the record MUST
      distinguish a check that was not attempted, a check that was attempted
      without a usable result, and a check that returned a result. Where the
      authorization layer does not report individual check results, the record
      MUST state this. Where applicable and available, the record SHOULD also
      identify any external input and version reported as consulted by each
      check, recording a failed retrieval separately from any previously
      retrieved copy used as a fallback.

### Policy Precedence and Concurrency Control {#ctl-concurrency}

   CTL-12: Cross-Domain Policy Conflict Resolution
      : The framework must implement deterministic cross-domain policy conflict
      resolution. When an action spans multiple policy domains (e.g., routing,
      security, QoS, multi-vendor domains) and generates conflicts, the
      framework MUST resolve them using configurable priority models (e.g.,
      security policies take precedence over routing policies). Actions MUST
      be halted until conflicts are resolved or overridden by a human supervisor.

   CTL-13: Deterministic Authority Precedence
      : The framework must enforce a deterministic hierarchy across four control
      sources: Human Operators (highest precedence), Supervisor Agents,
      Orchestrators, and Autonomous Agents. When conflicting instructions are
      received, higher-precedence sources MUST preempt lower-precedence ones,
      and lower-precedence sources MUST receive preemption notifications.

   CTL-14: Change Attribution and Concurrency Control
    :  The framework MUST support change attribution tracking and concurrency
       control mechanisms to detect and resolve conflicting concurrent operations
       across multiple agents, automation loops, or human operators acting on
       shared managed resources. The framework MUST coordinate access to target
       resources—reusing existing managed-domain concurrency or transaction
       mechanisms where available, without prescribing a specific locking protocol
       — and MUST queue, serialize, or reject conflicting requests with clear
       conflict notifications while respecting domain policies (CTL-12) and
       authority precedence (CTL-13).

   CTL-15: Intent Validation and Alignment
      : The framework must ensure agents validate high-level network intents
      received from operators or upstream agents before execution. Agents MUST
      verify that generated configuration syntax and semantics strictly align
      with network intents and operational constraints.

### Agent Control Resilience {#ctl-resilience}

   CTL-16: Degraded Behavior on Control Plane Unreachability
    : The framework must define deterministic degradation behaviors when an
      agent loses connectivity with the ICON control/management plane. Agents
      MUST support at least one configurable fallback mode: (a) Fail-Safe
      (abort active/pending actions and enter read-only state), (b) Fail-Hold
      (complete current action but reject new requests), or (c) Fail-Local
      (continue execution using local cached authorizations).

   CTL-17: Management Plane High Availability and Geographic Isolation
      : The framework must support high availability and geographically isolated
      deployments for ICON management plane components across multiple availability
      zones with automated failover. Active operations MUST be safely recovered
      or re-evaluated by the backup primary control plane without duplicate
      executions or data loss.

   CTL-18: Intended vs. Actual State Reconciliation
      : The framework must support continuous reconciliation between intended
      network state and actual state derived from telemetry. When state drift
      is detected, agents MUST trigger idempotent automated remediation
      workflows unless explicitly disabled by operators.

   CTL-19: Dynamic Boundary Adaptation
      : The framework must support the injection of global coordination policies
      across multi-agent environments and enable dynamic adjustment of
      operational boundaries (e.g., tightening permissions from read-write to
      read-only) based on real-time network operational health and threat levels.

   CTL-20: Federated Multi-Domain Supervision
      :  ICON MUST support interoperable supervision across independently administered
      network domains without requiring a centralized supervisory platform or a common
      agent runtime. Local domain controllers MUST retain authoritative network context
      and domain-level operational authority while adhering to deterministic
      degraded-mode behaviors (CTL-16) if cross-domain supervisory connectivity is
      interrupted.

      Cross-domain supervisory interactions MUST be mediated through local enforcement
      boundaries; an external supervisory plane may request or enforce constraints on
      actions targeting local domain resources, but MUST NOT assume direct control over
      an external domain's internal agent runtime.

## Intervention Requirements

The intervention requirements are organized into the following categories:

 * Runtime Execution Intervention ({{int-execution}})

 * Post-execution Rollback ({{int-rollback}})

 * Escalation ({{int-escalation}})

 * Correction ({{int-correction}})

### Runtime Execution Intervention {#int-execution}

INT-1: Execution Interruption
: The supervisor must be able to immediately stop or redirect or isolate or report a running
   agent's runtime execution.

  * Pause and Stop
  : The framework must support a temporary operational pause that preserves the execution
    state (e.g., giving human operators time to analyze before  deciding on further action),
    as well as a hard stop that terminates execution with or without instant configuration
    rollback when an agent is actively causing network instability.

    For externally hosted or cross-domain agents outside the local administrative trust
    boundary, execution interruption applies at the local enforcement plane—for example,
    by revoking delegated credentials, terminating active sessions, and blocking subsequent
    tool or API invocations targeting local infrastructure rather than directly terminating
    the remote agent process.

  * Emergency Intervention
  : Emergency intervention operations (e.g., pausing, terminating) must be executed
    independently of the agent's internal LLM reasoning state or responsiveness or
    other agent's runtime execution, i.e., the framework MUST support out-of-band
    emergency pause or kill-switch signals with bound intervention latency in cases
    where an agent encounters a major failure (e.g., infinite reasoning loops, deadlocks)
    or becomes totally unresponsive without affecting the other agent's runtime execution.

  * Verification and reporting
  : The framework must support explicit acknowledgement and effect reporting for
    intervention commands (e.g., termination, pause, stop), distinguishing between
    "command accepted" and "command applied". The agent enforcement plane must return
    the state of the intervention target within bound intervention latency before and after
    the command, the intervention result (completed, partially completed, failed, unknown),
    and the failure reason, and should support timeout reporting and retry semantics.

  * Agent vs. Network Operation State Separation
  : Intervention interfaces MUST distinguish the agent's runtime execution state (e.g.,
    running, paused, stopped) from the execution state of underlying network operations
    already initiated by that agent (e.g., pending, in progress, partially completed,
    completed, or failed). Because halting an agent process does not automatically terminate
    asynchronous or in-flight network changes, intervention acknowledgments MUST explicitly
    indicate both whether the agent accepted the intervention command and whether the
    underlying network operations were halted, left in progress, or require rollback (INT-2).

### Post-execution Rollback {#int-rollback}

INT-2: Rollback and Recovery
: The supervisor must be able to reverse actions already taken by an
  agent. The framework MUST support multiple granularities of action rollback.
  Based on the severity and impact of the failure, the rollback granularities
  SHOULD include:

  * Agent Workflow Level
  : Reverts a specific step or a subset of execution steps within the agent's
     execution chain, without canceling the overall task. This is applicable
     for localized errors. For example, When an agent is onboarding a network
     device, the supervisor rolls back only a failed post-configuration script
     execution step while keeping the successfully downloaded boot image.

  * Agent Task Level
  : Reverts an entire task execution, performing a comprehensive rollback of all
  network operations introduced since the initiation of the task. This is used as
  an emergency mechanism for severe failures where the agent's entire execution is
  failed. For example, when an agent fails to provision a network service, the
  supervisor triggers a full task rollback to wipe out the entire provisioning
  attempts across all affected nodes.

  * Agent Context Level
  : Reverts all network operations across multiple related tasks bound by the
  same context. This acts as an ultimate rollback mechanism to reset the entire
  multi-turn interaction or back to its original historical baseline. For example,
  during a multi-turn network troubleshooting conversation, an agent executes three
  tasks under the same context to mitigate an anomaly. If supervisor realizes the
  entire investigation pathway was flawed, they may select context level rollback
  to comprehensively wipe out all configuration changes made across all three tasks
  in this specific context.

Because stopping an agent does not automatically restore the network to its prior
state—and direct rollback may not always be possible or safe for partially completed
or non-reversible network operations—intervention mechanisms SHOULD support coordination
with existing network-management recovery, validation, and rollback mechanisms (e.g.,
configuration checkpoints, confirmed commits, or orchestrator transaction recovery)
as well as compensating actions when direct reversal is unsafe. Following any rollback
or compensating action, the framework SHOULD verify and report the resulting operational
state to the supervisor.

### Escalation {#int-escalation}

INT-3: Escalation
: The framework MUST support configurable escalation mechanisms allowing an agent or
  enforcement plane to route operational decisions, anomalies, and conflicts to a higher
  authority based on operational risk (CTL-1), action type, and authorization policies
  (CTL-8). Escalation policies SHOULD distinguish between operations permitted to
  proceed autonomously under progressive autonomy rules (CTL-9), operations suspended
  for explicit human approval (CTL-8), and operations explicitly denied by policy without
  escalation. During an escalation event, the framework MUST preserve the agent's runtime
  context and its full reasoning provenance trail (OBS-2) to enable a seamless handover.

### Correction {#int-correction}

Supervisory systems SHOULD correlate corrective actions with post-execution
network-state and service-outcome verification—using existing observability
correlation identifiers and external network assurance mechanisms
without requiring additional intervention protocol extensions. Post-action
verification SHOULD enable the supervisor to identify and report whether the
corrective action achieved a successful outcome, partial success, unintended
network changes, or unresolved operational deviations.

INT-4: Correction
: The supervisor MUST be able to correct an autonomous agent failure through
any of the following mechanisms:

 * Providing Refined Intent
 : Clarifying or refining the high-level intent when the agent misinterprets
 the operational goal.

 * Injecting Additional Operational Constraints
 : Appending runtime network constraints or specific limits.

 * Providing Missing or Correcting network context
 : supplying missing, updated or corrected network knowledge, telemetry data,
 or topological information that the agent relied on during its reasoning loop.

 * Modifying Pending Actions or Planned Configuration Changes
 : Adjusting the agent's generating configuration, tool selections, parameters,
 or execution order before they are applied to the network.


# Security Considerations

This document defines architectural roles and functional requirements for observability,
control, and runtime intervention of Autonomous Agents, primarily motivated by network
and infrastructure management scenarios. Because ICON interfaces govern both high-privilege
operational actions and runtime kill-switch mechanisms, deployments face distinct security
threats across three primary dimensions:

- Non-Cooperative, Compromised, or Rogue Agents: An autonomous agent may become compromised
  (e.g., via prompt injection or supply-chain tampering) and actively attempt to disable its
  own telemetry, falsify reasoning provenance, or bypass runtime guardrails. Under a
  non-cooperative threat model, internal agent self-reporting (such as CoT reasoning logs
  under OBS-1) cannot be treated as authoritative. Instead, security guarantees rely on
  agent-independent enforcement and capture at mediating gateways and Function Modules & Tools
  boundaries (Section 4.3), tamper-evident logging, independent clock/synchronization
  observation (OBS-11), and out-of-band capability revocation or session termination (INT-1)
  that execute without requiring the agent's cooperation.

- Supervisory Control and Intervention Channel Abuse: An interface capable of dynamically
  altering operational guardrails, redirecting workflows, or terminating active agents is
  an attractive target for attackers. Unauthorized access to the supervisory channel could
  allow an adversary to execute a Denial-of-Service (DoS) attack by halting legitimate
  remediation agents during an incident, or to weaken guardrails and hijack agent execution.
  Implementations MUST enforce mutual authentication, strict role-based authorization, and
  deterministic authority precedence, alongside cryptographic integrity, confidentiality,
  and replay protection for all control and intervention signaling.

- Pervasive Monitoring and User Privacy Risks: Because agents act on behalf of human operators
  or end-users, unfiltered trajectory logs could be misused to surveil human users or infer
  sensitive personal behavior ({{?RFC7258}}). To mitigate this risk, ICON restricts telemetry
  scope to agent-to-infrastructure interactions, mandates collection-time data minimization and
  pseudonymization of human identities, requires dynamic context-aware redaction, and enforces
  strict role-based access controls and bounded retention on all observability databases and
  storage systems.

# IANA Considerations

This document has no IANA actions.

# Acknowledgments
{:numbered="false"}

The authors of this document would also like to thank Adrian Farrel, Benoit Claise, Swamynathan B,
Hesham ElBakoury, Laurent Ciavaglia, Parisa Foroughi, Reza Rokui, Luis M. Contreras, Diego Lopez,
Oscar Gonzalez de Dios, ZhenQiang Li, Justin D. Kintzele, Dan Voyer, Jing Zhao, Danyang Cheng,
Thomas Graf, Alex Huang Feng, Zhaojin, Changhua Pei, Anton Maurette, Arashmid Akhavain, Hesham
Moussa, Giuseppe Fioccola, Yuanyuan Yang for review and comments.

--- back

# Changes between Revisions

  v04 - v05

    * Add Quality Gate Evaluation Events requirement
    * Add Externalized Agent Memory Modification Events Requirement
    * Make Read/write access to Agent Memory suject to Agent Policy Enforcement
    * Clarify how ICON authorization decisions from existing mechanisms and add Authorization Decision Record
    * Add Input Context Provenance and Freshness References Requirement
    * Add a requirement to prevent destructive sampling or truncation that discards decision evidence
    * Add Authoritative Clock Synchronization & Event Ordering requirement
    * Allow correlation of corrective actions with post-execution network-state and service-outcome verification
    * Support coordination with existing network-management recovery, validation, and rollback mechanisms,allow compensating actions when direct reversal is unsafe
    * Support Agent and Network Operation State Separation
    * Add Federated Multi-Domain Supervision requirement without centralized supervisory platform
    * Add Operational Outcome Metrics requirement and allow Integration with Existing Network Telemetry Infrastructure
    * Separate operator accountability from agent attribution
    * Add Measurable Verification Criteria requirement and Behavioral and Performance Drift Detection requirement
    * Support Latency bounded Intervention
    * Support multi-level agent supervisory
    * Address IAB received comments on Security,Privacy and Generalization vs Network Specific.
