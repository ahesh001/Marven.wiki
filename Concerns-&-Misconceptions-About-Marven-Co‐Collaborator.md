# Concerns and Misconceptions About Marven

Marven is an experimental AI collaborator, not a finished product or an authority. This page replaces earlier guarantees with expectations that match the current public repository.

## Is Marven more than a chatbot?

The project aims to build a governed system around a replaceable language model: memory, retrieval, permissions, audit records, tools, and interfaces. Today, many of those parts are still prototypes. Marven still relies on language models that can make mistakes.

## Does Marven make decisions for me?

It should not. Marven is intended to support reflection and planning, but users remain responsible for decisions. Do not delegate medical, legal, financial, safety-critical, or emergency judgment to the prototype.

## Is it safe to share private information?

Treat the current code as experimental. Conversations, memory, uploads, and logs may be stored in local files or databases. Those stores are not generally encrypted by Marven. Data may also leave the device when remote models, web access, speech services, proxies, or hosted assets are configured.

Read [PRIVACY.md](https://github.com/ahesh001/Marven/blob/main/PRIVACY.md), inspect the active configuration, and avoid secrets or regulated data.

## Does Marven prevent over-reliance?

That is a design goal, not a proven outcome. Any conversational system can encourage over-reliance if users treat its output as authoritative or replace human support with it. Marven should expose uncertainty, encourage independent verification, and avoid claiming a relationship or understanding it cannot establish.

## Does Marven replace therapy or mental-health care?

No. Marven is not a therapist, diagnostic system, crisis line, or medical device. It may help organize thoughts, but generated responses can be inappropriate or wrong. Contact a qualified professional or local emergency service when real-world care is needed.

## Can Marven manipulate emotions or beliefs?

Any adaptive conversational interface can influence a user through wording, framing, memory selection, or repeated suggestions. Marven's target design therefore emphasizes user control, inspectable memory, bounded personalization, and evaluation for dependency and persuasion risks. Those safeguards require continued testing; they are not a guarantee of neutrality.

## Is memory protected from attackers?

Security work now includes validated identifiers and paths, public-network URL checks, opaque API errors, capability policy, audit logs, and approval-based updates. These controls reduce specific risks but do not make the project a complete sandbox. Host security, file permissions, disk encryption, dependency updates, authentication, and careful deployment still matter.

Report suspected vulnerabilities privately through the [security policy](https://github.com/ahesh001/Marven/security/policy).

## Does Marven build a psychological profile?

The current public prototype includes lightweight reflection, memory, and emotion-signal experiments. It does not include a validated psychological assessment engine. Future personality-related features should be opt-in, explainable, reversible, and used only to adjust communication—not to diagnose, rank, or fix a person's identity.

## Is Marven conscious or emotionally alive?

No such claim is made. Terms such as `Self-aware`, identity, reflection, and emotion describe software modes, prompts, state, or user-interface concepts. They do not establish consciousness, sentience, feelings, agency, or access to a private inner experience.

## Can users delete everything Marven remembers?

Canonical memory deletion propagates to its current embedding, lexical,
hot-memory, evidence-graph, and saved retrieval-label references. Captured
retrieval runs can also be removed with their labels. Marven still lacks one
verified deletion workflow across every legacy history, cache, archive, audio
file, report, and optional external service, so users must inspect and remove
those stores separately.

## Is Marven already available on phones?

No native iOS or Android app is shipped in this repository. Phone screenshots and visual-presence videos are prototypes or product concepts. Any future store release must pass platform, privacy, permission, signing, testing, and deletion requirements.

## Bottom line

Marven's goal is user-controlled, grounded collaboration. The current code is useful for research and local experimentation, but users should evaluate it as a prototype, keep powerful capabilities least-privileged, protect local data, and verify important outputs.
