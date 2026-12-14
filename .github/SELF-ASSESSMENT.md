# Security Self-Assessment

This document follows the CNCF TAG Security
[self-assessment template](https://github.com/cncf/tag-security/blob/main/community/assessments/guide/self-assessment.md).
Sections are added as the sub-issues of
[#11](https://github.com/privateerproj/.github/issues/11) land.

## Overview

### Goals

The Privateer project intends to create an ecosystem of post-deployment
validation tools that can be easily incorporated into any automation pipeline.
Privateer Core (`pvtr`) runs community-built plugins against deployed systems,
and each plugin checks one kind of resource against the controls in a
[Gemara](https://gemara.openssf.org) catalog. One config can list any number of
targets, and every plugin reports its results in the same machine-readable
format. The Privateer SDK gives plugin authors the evaluation logic, the output
formats, and scaffolding generated from a control catalog.

To do that, Privateer reaches the internet (it installs plugins from and
publishes them to grc.store, and plugins connect to the systems they test),
runs plugin binaries, reads a user-written config, and holds the credentials
that plugins need to reach their targets. Its security goals cover those areas.

#### Run only the plugin the user installed

`pvtr install` verifies a plugin's signature, signer identity, and digest chain
before anything is written to disk. Each binary is hashed again just before it
starts, so a binary replaced after install fails that plugin instead of running.
With `--require-signed-plugins`, Privateer refuses local installs and any plugin
that `plugins.json` does not record as signature-verified.

#### Give each target only its own variables

Each plugin runs as its own process, started by Privateer and called over
HashiCorp go-plugin RPC. For plugins built on the SDK, a target's config holds
the global vars plus that target's own vars, so a plugin never handles another
target's credentials by mistake.

This is a guardrail for well-behaved plugins, not a boundary between plugins.
Every plugin process receives the path to the full config file and inherits
Privateer's environment, so it can read every target's vars. Users should give
a plugin only the config and environment they would trust it with. This is
threat
[PrivProj.CLI.TH02](https://github.com/privateerproj/pvtr/blob/main/.github/threat-assessment.yaml)
in the Privateer Core threat assessment.

#### Keep secrets out of logs and results

When the SDK logs a target's vars, values under names containing `token`,
`auth`, `password`, `secret`, `apikey`, or `api_key` are redacted, at any
depth. Vars are never serialized, so `--include-payload` does not write
credentials into results files that get shared or published.

#### Change the target only when the user allows it

The SDK permits a plugin's registered changes only when the run sets
`invasive`. A change manager that is not registered with the orchestrator can
still permit changes through the deprecated `ChangeManager.Allow`. Like the
variable scoping above, this prevents accidental changes and does not stop a
plugin that changes its target without the SDK.
