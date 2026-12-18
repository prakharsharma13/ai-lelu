:robot: I have created a release *beep* *boop*
---


<details><summary>engine: 0.3.0</summary>

## [0.3.0](https://github.com/prakharsharma13/ai-lelu/compare/engine-v0.4.9...engine-v0.3.0) (2026-12-18)


###   BREAKING CHANGES

* **engine:** allowed is false for compute redirects and for read_only downgrades of non-read actions. Set LELU_LEGACY_COMPUTE=true on the engine for the old compute behaviour.

### Features

* **audit:** sign and chain audit events into tamper-evident receipts ([26d8fc1](https://github.com/prakharsharma13/ai-lelu/commit/26d8fc13942777d305cb8ca1174e6e4875b886b8))
* **auth:** add Principal.Class, central route authorization table, and route enumeration test ([8b933b9](https://github.com/prakharsharma13/ai-lelu/commit/8b933b9112b0626f7c77fc5580e17193b7f8e00f))
* **auth:** add role-separated credential configuration and dev provisioning ([9dde31b](https://github.com/prakharsharma13/ai-lelu/commit/9dde31b5c00a99b666229ca983456391466d9977))
* **cli:** add `lelu-cli audit verify` to check receipt chains and signatures ([6eac15a](https://github.com/prakharsharma13/ai-lelu/commit/6eac15a0d98be238ed2672974a62dac91f983553))
* **cli:** add `lelu-cli audit verify` to check receipt chains and signatures ([bf3a1e2](https://github.com/prakharsharma13/ai-lelu/commit/bf3a1e2f13c7f1b4364aea31dc2024b948249e86)), closes [#116](https://github.com/prakharsharma13/ai-lelu/issues/116)
* **cli:** add `lelu-cli policy replay` to test a policy against real audit history ([37905f3](https://github.com/prakharsharma13/ai-lelu/commit/37905f3b9d5fb08a9129dc352d2d467eb592768c))
* **cli:** add `lelu-cli policy replay` to test a policy against real audit history ([f7ee06e](https://github.com/prakharsharma13/ai-lelu/commit/f7ee06e76d478ae38457fe72819d0709efe42f8f))
* compliance pack: threat model, OWASP Agentic mapping, EU AI Act notes and `lelu-cli audit evidence` ([1bc61d4](https://github.com/prakharsharma13/ai-lelu/commit/1bc61d433832ce1e51637fea8d70959cbe0980ca))
* compliance pack: threat model, OWASP Agentic mapping, EU AI Act notes and `lelu-cli audit evidence` ([9023f3c](https://github.com/prakharsharma13/ai-lelu/commit/9023f3c07e7de26907e77247ec012793ee293767)), closes [#152](https://github.com/prakharsharma13/ai-lelu/issues/152)
* **config:** deny destructive SQL and shell arguments for cloud agents ([264b8ee](https://github.com/prakharsharma13/ai-lelu/commit/264b8ee516c6d26fb055b72d1c9a110d06e63828))
* **engine:** add LELU_AUDIT_PAYLOAD_MODE to keep tool-call payloads out of the audit log ([a451871](https://github.com/prakharsharma13/ai-lelu/commit/a451871e1306fe7a465e6e20c9c02980ff9289da))
* **engine:** approve and deny reviews from Slack buttons ([#388](https://github.com/prakharsharma13/ai-lelu/issues/388)) ([d2ec32a](https://github.com/prakharsharma13/ai-lelu/commit/d2ec32a6fd7a76a5bdb4ccf46226cd291bd07355)), closes [#383](https://github.com/prakharsharma13/ai-lelu/issues/383)
* **engine:** argument-aware `when:` conditions on YAML rules, using CEL ([9e4f07a](https://github.com/prakharsharma13/ai-lelu/commit/9e4f07a5ba386d6768eb8d9705f086a5554a75cc))
* **engine:** argument-aware `when:` conditions on YAML rules, using CEL ([ae2a505](https://github.com/prakharsharma13/ai-lelu/commit/ae2a5053965ed01aadb6609a5a74a96555215602)), closes [#143](https://github.com/prakharsharma13/ai-lelu/issues/143)
* **engine:** audit failed auth, rate limits, token mint, agent registry and vault access ([#117](https://github.com/prakharsharma13/ai-lelu/issues/117)) ([#287](https://github.com/prakharsharma13/ai-lelu/issues/287)) ([8900802](https://github.com/prakharsharma13/ai-lelu/commit/8900802ffc042cf53a4b346c78df0c850ec607d7))
* **engine:** close session-taint escapes and add external taint endpoint ([8a4f75f](https://github.com/prakharsharma13/ai-lelu/commit/8a4f75f9eec8f957701a6914e9d061c0484f8f7e))
* **engine:** count the prompt-injection score below the review band ([#465](https://github.com/prakharsharma13/ai-lelu/issues/465)) ([c486112](https://github.com/prakharsharma13/ai-lelu/commit/c4861121fa513aa1479649767ba181fbd03e6255))
* **engine:** decode encoded injections and flag exfil, authority and non-English overrides ([cd394c6](https://github.com/prakharsharma13/ai-lelu/commit/cd394c618810ce7dc51ab99c6bfc84ac4dd34da0))
* **engine:** export the audit log to SIEMs as OCSF, Splunk HEC, Elastic or OTLP logs ([76285ba](https://github.com/prakharsharma13/ai-lelu/commit/76285ba3f49c969716671d9007305b7ecc8924dc))
* **engine:** export the audit log to SIEMs as OCSF, Splunk HEC, Elastic or OTLP logs ([290d975](https://github.com/prakharsharma13/ai-lelu/commit/290d975e9d2de292cbfc8aa9564fc6ed36fb6340))
* **engine:** per-rule review deadlines (review_sla) with breach flag and metric ([#385](https://github.com/prakharsharma13/ai-lelu/issues/385)) ([1476fcb](https://github.com/prakharsharma13/ai-lelu/commit/1476fcb1233ee8431848658ff8f45a2e0fef354d)), closes [#382](https://github.com/prakharsharma13/ai-lelu/issues/382)
* **engine:** pin MCP tool definitions and scan descriptions for injection ([6ac3110](https://github.com/prakharsharma13/ai-lelu/commit/6ac3110c2a41eec678eed8fa915bb6de2dfdd3eb))
* **engine:** pin MCP tool definitions and scan tool descriptions for injection ([5a76dad](https://github.com/prakharsharma13/ai-lelu/commit/5a76dada9070f33f33537147b10e44f2a1633dd7))
* **engine:** policy test runner, provider-signal policy input, reviewer metrics ([#371](https://github.com/prakharsharma13/ai-lelu/issues/371)) ([ad2bac1](https://github.com/prakharsharma13/ai-lelu/commit/ad2bac1091a088723febe8052a89ab6280a0ed50))
* **engine:** standing grants, multi-reviewer quorum, escalation and execution receipts ([cd922e1](https://github.com/prakharsharma13/ai-lelu/commit/cd922e1e468606629545568c51bfc95bd313cb81))
* **engine:** standing grants, multi-reviewer quorum, escalation and execution receipts ([af69a86](https://github.com/prakharsharma13/ai-lelu/commit/af69a8602ce6ea26c3288e20b4f5a637de92a85b))
* **engine:** use human review verdicts as the reputation outcome signal ([b241085](https://github.com/prakharsharma13/ai-lelu/commit/b241085737d840da607da029684cb35a969622f9))
* **engine:** use human review verdicts as the reputation outcome signal ([c1bf0e2](https://github.com/prakharsharma13/ai-lelu/commit/c1bf0e2cb35060ce9595609d07203e5614b8f4ff))
* **engine:** wire the identity registry into agent authorization ([13d7bb7](https://github.com/prakharsharma13/ai-lelu/commit/13d7bb7185950486c9fa74cb37faa7c86306d194))
* **engine:** write the audit log to a file with LELU_AUDIT_LOG_PATH ([#277](https://github.com/prakharsharma13/ai-lelu/issues/277)) ([12c0e92](https://github.com/prakharsharma13/ai-lelu/commit/12c0e9281dc60c7b0ef59976aaf7aedc3ca06e1c)), closes [#245](https://github.com/prakharsharma13/ai-lelu/issues/245)
* hosted review queue, MCP gateway, verified agent and user identity, task-aligned auto-approve ([#464](https://github.com/prakharsharma13/ai-lelu/issues/464)) ([e03cc40](https://github.com/prakharsharma13/ai-lelu/commit/e03cc408745e7796cefa1af95eb4357153d08106))
* **mcp:** filter always-denied tools from tools/list ([#263](https://github.com/prakharsharma13/ai-lelu/issues/263)) ([#271](https://github.com/prakharsharma13/ai-lelu/issues/271)) ([63d5173](https://github.com/prakharsharma13/ai-lelu/commit/63d5173f89d17fa68b46dc990fd2b027418cba43))
* **mcp:** inject vault credentials at execution time in proxy ([#229](https://github.com/prakharsharma13/ai-lelu/issues/229)) ([#282](https://github.com/prakharsharma13/ai-lelu/issues/282)) ([9c7e7d5](https://github.com/prakharsharma13/ai-lelu/commit/9c7e7d539187dd593c3e5d5669f9b3b90fbc739d))
* **mcp:** let the reviewer secret stay off the agent's machine ([#220](https://github.com/prakharsharma13/ai-lelu/issues/220)) ([#285](https://github.com/prakharsharma13/ai-lelu/issues/285)) ([6c45aaa](https://github.com/prakharsharma13/ai-lelu/commit/6c45aaa2e0417ba30294b26027fb0993ec8ffd4b))
* **policy:** add except lists to rule patterns ([#224](https://github.com/prakharsharma13/ai-lelu/issues/224)) ([#286](https://github.com/prakharsharma13/ai-lelu/issues/286)) ([d9cdff1](https://github.com/prakharsharma13/ai-lelu/commit/d9cdff1ac4ceb677cd81c27bc462dc2f9122bb3e))
* **policy:** set action criticality in the policy ([#251](https://github.com/prakharsharma13/ai-lelu/issues/251)) ([#283](https://github.com/prakharsharma13/ai-lelu/issues/283)) ([4748f7f](https://github.com/prakharsharma13/ai-lelu/commit/4748f7f717bc46ec361cdc3d8d9ff74ff6e6c2f2))
* **queue:** bind approvals to a payload fingerprint, revalidate at execution ([dd0d090](https://github.com/prakharsharma13/ai-lelu/commit/dd0d0901f8e41fa1acc1013020030ec243a11f58))
* replay-to-test cases, confidence source in the dashboard, why a review was flagged ([#384](https://github.com/prakharsharma13/ai-lelu/issues/384)) ([5677d0a](https://github.com/prakharsharma13/ai-lelu/commit/5677d0a528b9061abc13f622ad798d782eb2dfb2)), closes [#236](https://github.com/prakharsharma13/ai-lelu/issues/236) [#253](https://github.com/prakharsharma13/ai-lelu/issues/253) [#237](https://github.com/prakharsharma13/ai-lelu/issues/237)
* **reputation:** calibrate agent confidence by bucket and add trust tiers ([#265](https://github.com/prakharsharma13/ai-lelu/issues/265)) ([#279](https://github.com/prakharsharma13/ai-lelu/issues/279)) ([c23afd2](https://github.com/prakharsharma13/ai-lelu/commit/c23afd24819332e22714cf16c2db73c65f49ccec))
* session taint rules, review egress after a sensitive read ([#151](https://github.com/prakharsharma13/ai-lelu/issues/151)) ([71b3b75](https://github.com/prakharsharma13/ai-lelu/commit/71b3b750a5023f94698634540a7617364457ddb1))
* session taint rules, review egress after a sensitive read ([#151](https://github.com/prakharsharma13/ai-lelu/issues/151)) ([2351b1f](https://github.com/prakharsharma13/ai-lelu/commit/2351b1fbc9a5a503040050dbb01d93a7dde286a6))
* signed hosted audit log, Teams approvals, Cedar policies, consistency confidence and injection scoring ([#462](https://github.com/prakharsharma13/ai-lelu/issues/462)) ([52a7e27](https://github.com/prakharsharma13/ai-lelu/commit/52a7e27faec488616328f3201927dc78b3fd4d37))


### Bug Fixes

* act on round-1 security audit findings ([29b2431](https://github.com/prakharsharma13/ai-lelu/commit/29b2431f38b461749fa6e9b92a264b29234558a9))
* act on round-1 security audit findings ([5f680c7](https://github.com/prakharsharma13/ai-lelu/commit/5f680c76c7407bd98f8b0abcc822c022a88529b1))
* **api:** validate authorize request fields ([#240](https://github.com/prakharsharma13/ai-lelu/issues/240)) ([885894f](https://github.com/prakharsharma13/ai-lelu/commit/885894f1303c4b195647d3ff7f19deb1c26f1de3))
* **api:** validate authorize request fields ([#240](https://github.com/prakharsharma13/ai-lelu/issues/240)) ([8f52c03](https://github.com/prakharsharma13/ai-lelu/commit/8f52c03d0854316603acf6381a0055f084aef402))
* **audit:** detect log truncation, not just gaps between events ([4e4d7f7](https://github.com/prakharsharma13/ai-lelu/commit/4e4d7f7e1ffbd200757da2409d6c41cc88cb7877))
* **auth:** use constant-time collision check and writable dev credential fallback ([b94cc7a](https://github.com/prakharsharma13/ai-lelu/commit/b94cc7ae1cc2b6504b7b971bacd7fc5263355d2c))
* bind the actor to the credential, and stop first-run review noise ([#128](https://github.com/prakharsharma13/ai-lelu/issues/128), [#273](https://github.com/prakharsharma13/ai-lelu/issues/273)) ([#274](https://github.com/prakharsharma13/ai-lelu/issues/274)) ([8669b41](https://github.com/prakharsharma13/ai-lelu/commit/8669b410d93d03f203cd5339dca762e7ab7deba2))
* **config:** send oversized SQL and shell arguments to review, not deny ([8b4fed7](https://github.com/prakharsharma13/ai-lelu/commit/8b4fed702a8bbf85c057590a106fbbb44cb01955))
* **engine:** answer a rate-limited call with a denial and Retry-After ([0c77c11](https://github.com/prakharsharma13/ai-lelu/commit/0c77c11b9e5f1e4d171568076db58953b29e52b3)), closes [#239](https://github.com/prakharsharma13/ai-lelu/issues/239)
* **engine:** apply the Slack, Teams and PagerDuty webhook settings ([752c5b8](https://github.com/prakharsharma13/ai-lelu/commit/752c5b859130582e84672b1edc24f6485868975a))
* **engine:** bind audit attribution to the verified tenant, not the claim ([f78851a](https://github.com/prakharsharma13/ai-lelu/commit/f78851af38acfbf7b046693b1deb784d340638fa))
* **engine:** block on a full audit buffer by default ([633ee48](https://github.com/prakharsharma13/ai-lelu/commit/633ee480d5f48a4d0b5b4b383c9d683bc13e49fb)), closes [#241](https://github.com/prakharsharma13/ai-lelu/issues/241)
* **engine:** bound attacker-controlled actor state ([4a04719](https://github.com/prakharsharma13/ai-lelu/commit/4a047196a9300aa21adf3b70d388d91533a8b761))
* **engine:** bound attacker-controlled actor state ([fb64978](https://github.com/prakharsharma13/ai-lelu/commit/fb6497816074730d2096ba54e45ea3f0379ee53f))
* **engine:** check agent ownership before issuing an agent token ([484110d](https://github.com/prakharsharma13/ai-lelu/commit/484110d825ce81eb4c441e73cec9743d46bac43e))
* **engine:** confine account-bound keys to their own account outside strict mode ([ff57d49](https://github.com/prakharsharma13/ai-lelu/commit/ff57d494c7e2c268cb5969431161d58a5fc5d3d1))
* **engine:** correct default issuer for an explicit listen host ([a83c442](https://github.com/prakharsharma13/ai-lelu/commit/a83c442748f77b11e4a4ec3ac1d6f8f9e02859df))
* **engine:** deduplicate pending reviews and cap them per actor ([#112](https://github.com/prakharsharma13/ai-lelu/issues/112)) ([#288](https://github.com/prakharsharma13/ai-lelu/issues/288)) ([fe10403](https://github.com/prakharsharma13/ai-lelu/commit/fe10403292c39c51408fd5cb4bbab804c330d3df))
* **engine:** delete unused apikeys/middleware packages with live bugs ([b1ca106](https://github.com/prakharsharma13/ai-lelu/commit/b1ca106d6b96b6ee7a76a80a1706857e03441e8d))
* **engine:** gate OAuth client registration/authorize, reject self-approval ([6970fd8](https://github.com/prakharsharma13/ai-lelu/commit/6970fd8e5a406930abcfeacd8c4ffcf6ea15e608))
* **engine:** give anonymous /healthz callers liveness only ([#82](https://github.com/prakharsharma13/ai-lelu/issues/82)) ([#284](https://github.com/prakharsharma13/ai-lelu/issues/284)) ([f0a5852](https://github.com/prakharsharma13/ai-lelu/commit/f0a5852c7a5123002615b39e69a0f47612a0d308))
* **engine:** give each engine its own audit chain state file ([26ad1f8](https://github.com/prakharsharma13/ai-lelu/commit/26ad1f80b59913834e9cb0cd589dceaf457242f0))
* **engine:** keep caller-named actions out of the evidence bundle's reviews, grants and policy updates ([0674b57](https://github.com/prakharsharma13/ai-lelu/commit/0674b573d21e2681f8743d7550ac71949363de4e))
* **engine:** keep every digit of numbers in args, and cap pending reviews per agent key ([8e62db8](https://github.com/prakharsharma13/ai-lelu/commit/8e62db8694888a6655646355acf7354edd0a89c4))
* **engine:** keep policy denies without confidence, persist review queue ([e5c8f80](https://github.com/prakharsharma13/ai-lelu/commit/e5c8f806e4817a7304b527e34f1574e8f2d1801c)), closes [#63](https://github.com/prakharsharma13/ai-lelu/issues/63)
* **engine:** key reputation on verified agent identity ([f7168e7](https://github.com/prakharsharma13/ai-lelu/commit/f7168e754606b7a102825129174b531e00a943e7))
* **engine:** key reputation on verified agent identity ([cd49051](https://github.com/prakharsharma13/ai-lelu/commit/cd4905151ed2db995f5fcf830e1abbf980b026fd))
* **engine:** let long-poll review waits outlast the 10 s write timeout ([65706ce](https://github.com/prakharsharma13/ai-lelu/commit/65706ceee99d4163ef6f80bbdf9d185115c9ecc8))
* **engine:** let TENANT_AUTH_RATE_LIMIT=0 and TENANT_MINT_RATE_LIMIT=0 disable the limit ([511da07](https://github.com/prakharsharma13/ai-lelu/commit/511da074c14150e5ebfe005dcae146ded422e1ad))
* **engine:** let TENANT_AUTH_RATE_LIMIT=0 and TENANT_MINT_RATE_LIMIT=0 disable the limit ([bbf86d0](https://github.com/prakharsharma13/ai-lelu/commit/bbf86d010738523ce3f24eb4f6c0389dc5a86db3)), closes [#195](https://github.com/prakharsharma13/ai-lelu/issues/195)
* **engine:** normalize action names, harden the injection screen ([9e24f97](https://github.com/prakharsharma13/ai-lelu/commit/9e24f97293f147ab65bd6ac735ad3dab0561111c))
* **engine:** prefer clean actor eviction ([f2c6658](https://github.com/prakharsharma13/ai-lelu/commit/f2c6658d8b4364ffd38a7d6d8796a536c5afc50a))
* **engine:** publish a container image for every engine release ([c91ca22](https://github.com/prakharsharma13/ai-lelu/commit/c91ca2238a5be1a1f78d3613a87123842654e115))
* **engine:** re-vendor after deleting apikeys/middleware ([17cdb13](https://github.com/prakharsharma13/ai-lelu/commit/17cdb13cc55ea1502668a4e95158938590200858))
* **engine:** reject compute rules without safe_tool under agent scopes ([1283ed9](https://github.com/prakharsharma13/ai-lelu/commit/1283ed9d500876b82d599a21f44a9d055b4e76e6))
* **engine:** rename ConfidenceVerified to ProviderSignalPresent ([ba7d3fb](https://github.com/prakharsharma13/ai-lelu/commit/ba7d3fb6f01d263e66477a993307e4def19c0fdd))
* **engine:** reorder calibrated deny/review checks in Escalate() ([42cdedf](https://github.com/prakharsharma13/ai-lelu/commit/42cdedfcd7c72268469ae4b08392bbc2a57178ed))
* **engine:** respect DATABASE_PATH override for directory creation ([dc29d9d](https://github.com/prakharsharma13/ai-lelu/commit/dc29d9d5fa17aa097758d7c8f979c1b322daafbf))
* **engine:** return allowed:false for read-only writes and compute redirects ([6ca2aa1](https://github.com/prakharsharma13/ai-lelu/commit/6ca2aa149bec958d7efc037c552a245ffdc43409)), closes [#114](https://github.com/prakharsharma13/ai-lelu/issues/114) [#115](https://github.com/prakharsharma13/ai-lelu/issues/115)
* **engine:** review waits past 10 s, agent token ownership, compute rules without a safe tool ([37676ec](https://github.com/prakharsharma13/ai-lelu/commit/37676ec744e3f28216eb53e1589cda783f56c151))
* **engine:** scope the review queue to the caller's account ([85f95a1](https://github.com/prakharsharma13/ai-lelu/commit/85f95a15f582757ba89f1e81c0ac5acd3aa746ce))
* **engine:** scope the review queue to the caller's account ([e61be0e](https://github.com/prakharsharma13/ai-lelu/commit/e61be0e0ff5e2067fcebdc06e5c042ab66697f86))
* **engine:** send two observability errors to the logger, not stdout ([#276](https://github.com/prakharsharma13/ai-lelu/issues/276)) ([3d6f027](https://github.com/prakharsharma13/ai-lelu/commit/3d6f027a2d138ca1b3a723b961e99da35da95a1e)), closes [#245](https://github.com/prakharsharma13/ai-lelu/issues/245)
* **engine:** show reviewers the arguments an approval is bound to ([022955b](https://github.com/prakharsharma13/ai-lelu/commit/022955ba4357ed90787caff7bf32fae43b4e7fcc))
* **engine:** sign audit events as they are stored, so an empty resource verifies ([31629ad](https://github.com/prakharsharma13/ai-lelu/commit/31629ad131a2a28374e6dded5c6a58dd0f444432))
* **engine:** validate risk threshold gaps against epsilon ([f91663f](https://github.com/prakharsharma13/ai-lelu/commit/f91663f8780bb0a6068597e6513288cbf7f74f1b))
* **engine:** validate risk threshold gaps against epsilon ([fc5dc6c](https://github.com/prakharsharma13/ai-lelu/commit/fc5dc6c69b45dc03ab61bb487e94beb9a5a06958))
* **injection:** complete the confusables table and fold before the fuzzy layer ([f4bafb6](https://github.com/prakharsharma13/ai-lelu/commit/f4bafb668eef3523c438d389bf115972fcaa711f))
* **injection:** complete the confusables table and fold before the fuzzy layer ([#20](https://github.com/prakharsharma13/ai-lelu/issues/20)) ([c47f59c](https://github.com/prakharsharma13/ai-lelu/commit/c47f59c7a9243578974d935fe26e87eef7d398e3))
* **injection:** scan argument keys and fold enclosed alphanumerics ([#248](https://github.com/prakharsharma13/ai-lelu/issues/248)) ([14fc7e5](https://github.com/prakharsharma13/ai-lelu/commit/14fc7e550370badef7d1db5988c0e86ced42eb3a))
* **injection:** scan argument keys and fold enclosed alphanumerics ([#248](https://github.com/prakharsharma13/ai-lelu/issues/248)) ([1c57381](https://github.com/prakharsharma13/ai-lelu/commit/1c57381f5a3327e851e2e91383a54f78fc2ab41d))
* install.sh finds the engine release and verifies it; changelog cleanup ([b6bf7c6](https://github.com/prakharsharma13/ai-lelu/commit/b6bf7c6a63eb8ddea8babc13d70223f64747ccf2))
* make agent registry responses match the SDKs ([a75d52e](https://github.com/prakharsharma13/ai-lelu/commit/a75d52ec51277319b4fb206412c4c774e2718757))
* make agent registry responses match the SDKs ([6431bec](https://github.com/prakharsharma13/ai-lelu/commit/6431becd8b6c8036626a130a44ef258a6e60e00c))
* **mcp:** answer the client while the engine downloads, and recover when it dies ([#424](https://github.com/prakharsharma13/ai-lelu/issues/424)) ([bfb2552](https://github.com/prakharsharma13/ai-lelu/commit/bfb25527c10dd7438a8a7011e73a91c9c2307242))
* **mcpauth:** handle redirect URI edge cases and add table tests ([948d209](https://github.com/prakharsharma13/ai-lelu/commit/948d2090e45fc8e44084f4acd0ba57ec35fa949e))
* **mcpauth:** handle redirect URI edge cases and add table tests ([b5406c4](https://github.com/prakharsharma13/ai-lelu/commit/b5406c4116cb426cb1af17094d244a1b900a7aa3))
* **mcpauth:** refuse unsafe redirect URIs at client registration ([525887a](https://github.com/prakharsharma13/ai-lelu/commit/525887abd85c42bfc062e8fac3e13d85ae59b50b))
* **mcpauth:** refuse unsafe redirect URIs at client registration ([96424c1](https://github.com/prakharsharma13/ai-lelu/commit/96424c10dd7c38b2377c2320400c3a2b50ee6143))
* **mcpauth:** replace a registered code/state instead of appending a second ([ffcd848](https://github.com/prakharsharma13/ai-lelu/commit/ffcd848df5926d82b9295e1dcff09ba640d68ede))
* **mcpauth:** URL-encode state when building the OAuth redirect ([#84](https://github.com/prakharsharma13/ai-lelu/issues/84)) ([b7d27f9](https://github.com/prakharsharma13/ai-lelu/commit/b7d27f9cfccf1a1ebb85ccb2f0a2fd3fb6f740f7))
* **mcpauth:** URL-encode state when building the OAuth redirect ([#84](https://github.com/prakharsharma13/ai-lelu/issues/84)) ([21d2db2](https://github.com/prakharsharma13/ai-lelu/commit/21d2db243874a64bf7a035b1467cea46ead29e78))
* **policy:** check SQL and shell in every argument, and review non-read-only code calls ([cd92a2f](https://github.com/prakharsharma13/ai-lelu/commit/cd92a2f0042977a3619f4ba0d21eb3b7aad68bde)), closes [#246](https://github.com/prakharsharma13/ai-lelu/issues/246)
* resource values, starter policy gaps and hosted feature claims from the test report ([#432](https://github.com/prakharsharma13/ai-lelu/issues/432)) ([f5b3322](https://github.com/prakharsharma13/ai-lelu/commit/f5b3322b9714b00d016b73b7a05471d5eee7e76b))
* **risk:** fail loudly on misconfigured risk band env vars ([7bc2723](https://github.com/prakharsharma13/ai-lelu/commit/7bc27237d96bda6221a0faebdc162260cd450e48))
* **risk:** persist actor reliability via ReputationManager when available ([03bf5ef](https://github.com/prakharsharma13/ai-lelu/commit/03bf5ef8e7f073cb3395184addae8e80203601f9))
* **risk:** reject collapsed band boundaries, not just inverted ones ([7b8b7f4](https://github.com/prakharsharma13/ai-lelu/commit/7b8b7f46297782c329ce136d64cb6b7a1da4632e))
* **risk:** reject criticality-band cancellation, fix test env isolation ([ec6a420](https://github.com/prakharsharma13/ai-lelu/commit/ec6a420b2f1dfc6074f28eddc27c36882d64d3b7))
* **risk:** resolve criticality/band cancellation from issue [#44](https://github.com/prakharsharma13/ai-lelu/issues/44) ([9af05bb](https://github.com/prakharsharma13/ai-lelu/commit/9af05bbd841ed65540e93fa03868799e43059b90))
* **risk:** resolve criticality/band cancellation from issue [#44](https://github.com/prakharsharma13/ai-lelu/issues/44) ([1d5359a](https://github.com/prakharsharma13/ai-lelu/commit/1d5359a4f333c557967ca843ddecbbe146b2377b))
* **risk:** resolve criticality/band cancellation from issue [#44](https://github.com/prakharsharma13/ai-lelu/issues/44) ([3b1c1a1](https://github.com/prakharsharma13/ai-lelu/commit/3b1c1a1ca2186e0bb2b0f0162b1ed4f57c8ea146))
* **risk:** resolve read_only/review severity inversion from PR [#45](https://github.com/prakharsharma13/ai-lelu/issues/45) review ([ea7ec0e](https://github.com/prakharsharma13/ai-lelu/commit/ea7ec0e71a24c737216a83b2c9d2e0994a0f5ed7))
* **security:** address dynamic peer-audit findings across audit, review queue, OAuth and deployment ([f02f2f5](https://github.com/prakharsharma13/ai-lelu/commit/f02f2f5b2061346e29a99d574039687d085636ed))
* **security:** bind agent rate limits to credential ID, scope agent token mint/revoke, and consolidate reviewer store ([10c2dde](https://github.com/prakharsharma13/ai-lelu/commit/10c2dde27c37e1c740143c6059a83ec03ea45d2c))
* **security:** correct four confidence/enforcement bugs across engine and SDKs ([73498cb](https://github.com/prakharsharma13/ai-lelu/commit/73498cb0c7896f9b12fafab9dbfc4d38c1833f3a))
* **security:** detect external image exfiltration in arguments ([#247](https://github.com/prakharsharma13/ai-lelu/issues/247)) ([#335](https://github.com/prakharsharma13/ai-lelu/issues/335)) ([447759f](https://github.com/prakharsharma13/ai-lelu/commit/447759f19c40e23ff2f554eb60904d304cef0621))
* **security:** enforce role-separated auth, review ownership, and block unauthenticated once approvals ([b716ab8](https://github.com/prakharsharma13/ai-lelu/commit/b716ab8331f06585a3d6528f4ddc99e6d0afaed6))
* **security:** implement role-separated credentials and authorization ([#127](https://github.com/prakharsharma13/ai-lelu/issues/127)) ([0501531](https://github.com/prakharsharma13/ai-lelu/commit/050153149dcc4e872377d0a4274f6d11339b72b9))
* **security:** resolve five CodeQL code scanning alerts ([#339](https://github.com/prakharsharma13/ai-lelu/issues/339)) ([67e038e](https://github.com/prakharsharma13/ai-lelu/commit/67e038e0f5286dd3fae7ac632b476808169df677))
* **server:** bind verified identity to policy, vault, agent, and rate-limit checks ([5bd6e93](https://github.com/prakharsharma13/ai-lelu/commit/5bd6e93da3adb486909a8458738a1ded71ff6fa4))
* **server:** log effective auth mode when role-separated keys are configured ([#269](https://github.com/prakharsharma13/ai-lelu/issues/269)) ([fd29459](https://github.com/prakharsharma13/ai-lelu/commit/fd29459d1cc57e3378d9b8917f36bf38c5cd033d))
* **server:** rate-limit static key on credential, not claimed tenant ([ffe242e](https://github.com/prakharsharma13/ai-lelu/commit/ffe242e08515048147a32e310fdc1116c7b29e07))
* **server:** rate-limit static key on credential, not claimed tenant (fixes [#113](https://github.com/prakharsharma13/ai-lelu/issues/113)) ([99b0307](https://github.com/prakharsharma13/ai-lelu/commit/99b0307834ec46c20ac54ff19778472a5e57b3e8))
* **server:** use one fixed rate-limit key for the static credential ([7f99b89](https://github.com/prakharsharma13/ai-lelu/commit/7f99b89e68fd1d8e10e8e8480face160ac95657e))
* SQL/shell argument rules, denial-shaped 429, audit backpressure by default ([fd2d56b](https://github.com/prakharsharma13/ai-lelu/commit/fd2d56b3190c31d4be28d297a1c4ccc0895fd651))
* **sqlite:** maintain WAL checkpoint size ([#243](https://github.com/prakharsharma13/ai-lelu/issues/243)) ([67025c5](https://github.com/prakharsharma13/ai-lelu/commit/67025c58c8c432baf91526d70ba65abea9436eb4))
* **sqlite:** maintain WAL checkpoint size ([#243](https://github.com/prakharsharma13/ai-lelu/issues/243)) ([c35e99a](https://github.com/prakharsharma13/ai-lelu/commit/c35e99aa2249eefe2e6412b53b4bebeca94ea8d3))
* ten open issues: OAuth redirect audit, Go SDK engine route and discovery, plugin path rules, fuzz tests, CI hardening, and docs ([#289](https://github.com/prakharsharma13/ai-lelu/issues/289)) ([7a3cb9f](https://github.com/prakharsharma13/ai-lelu/commit/7a3cb9ff31919c3d02ca6733d24e64622e79d5d2))
* ten open issues: reviewer queue, notifications, SDK waits and health, compose settings, VS Code setup and release checks ([#458](https://github.com/prakharsharma13/ai-lelu/issues/458)) ([31c6ed6](https://github.com/prakharsharma13/ai-lelu/commit/31c6ed6da87650851fbd0b894c343495b68f68e4))


### Documentation

* both compose files and the risk-assessment page. ([ed7dbb9](https://github.com/prakharsharma13/ai-lelu/commit/ed7dbb97dc735c9ad14c7b92cf096a1940f358a4))
* **changelog:** file shipped notes under their releases and drop doubled entries ([89ce782](https://github.com/prakharsharma13/ai-lelu/commit/89ce782c00fce3661c11c8b5a999a3764868fb2c))
* **engine:** changelog for the wait, agent token and compute rule fixes ([fac4aff](https://github.com/prakharsharma13/ai-lelu/commit/fac4aff9fd2ee2bbea17932d5b890df201bf0094))
* **policy:** clarify Rego replaces YAML configuration ([#242](https://github.com/prakharsharma13/ai-lelu/issues/242)) ([4ca4c0f](https://github.com/prakharsharma13/ai-lelu/commit/4ca4c0f7ae923e708d9c7eeb037cfc7083ed7a7b))
* **policy:** clarify Rego replaces YAML configuration ([#242](https://github.com/prakharsharma13/ai-lelu/issues/242)) ([b7e3585](https://github.com/prakharsharma13/ai-lelu/commit/b7e3585bc789953ff48d7da8702744e81e0a721d))


### Miscellaneous

* **deps:** bump github.com/open-policy-agent/opa in /engine ([#355](https://github.com/prakharsharma13/ai-lelu/issues/355)) ([3874feb](https://github.com/prakharsharma13/ai-lelu/commit/3874feb813195c40144945cd41aae668a01581f7))
* **deps:** bump golang from 1.24-alpine to 1.25-alpine in /engine ([#295](https://github.com/prakharsharma13/ai-lelu/issues/295)) ([c74ec8c](https://github.com/prakharsharma13/ai-lelu/commit/c74ec8cb9d52d96ff64e61d6b90366bf1d7f5e53))
* **deps:** bump the go-engine group in /engine with 13 updates ([#354](https://github.com/prakharsharma13/ai-lelu/issues/354)) ([d7d9307](https://github.com/prakharsharma13/ai-lelu/commit/d7d93076a32b574175564610d2402dd7b732986b))
* **engine:** release 0.2.1 ([88728e0](https://github.com/prakharsharma13/ai-lelu/commit/88728e079a1758c14f643f6ddef85c4636fd8fe9))
* **python-sdk:** release 0.4.4 ([450221a](https://github.com/prakharsharma13/ai-lelu/commit/450221aade022bc9815cb3e754161021e9de7363))
* release main ([e7ab650](https://github.com/prakharsharma13/ai-lelu/commit/e7ab65097c9b1471bf378745e980e3e56d16f684))
* release main ([0ded5fe](https://github.com/prakharsharma13/ai-lelu/commit/0ded5fec75a8a39764fb9bd8f6c49a57e8061218))
* release main ([7e46f4d](https://github.com/prakharsharma13/ai-lelu/commit/7e46f4d685e602ef5862b640a208a8b99231db9b))
* release main ([e7eb762](https://github.com/prakharsharma13/ai-lelu/commit/e7eb76297bff0b022b52888080e1758ea5555de3))
* release main ([31aafd6](https://github.com/prakharsharma13/ai-lelu/commit/31aafd6084ab20e51eaee7246690b9bb725d5ea0))
* release main ([fe1f3b6](https://github.com/prakharsharma13/ai-lelu/commit/fe1f3b6b014299392dee7909d9ea68739eb7a262))
* release main ([9110f8d](https://github.com/prakharsharma13/ai-lelu/commit/9110f8d07d65c0842b1d80833095ec9a28bb6086))
* release main ([a550504](https://github.com/prakharsharma13/ai-lelu/commit/a5505045d2d46d862b373c0cfb54eb99c1d4ba74))
* release main ([7525ffc](https://github.com/prakharsharma13/ai-lelu/commit/7525ffcd32533148cc80287067fb8ab069e87b6e))
* release main ([eb34e88](https://github.com/prakharsharma13/ai-lelu/commit/eb34e88db06535f4d6ba4ded83e87913fe928e58))
* release main ([6e97bf5](https://github.com/prakharsharma13/ai-lelu/commit/6e97bf513d8c2e9eab1892914f5040ee2a2d1c45))
* release main ([1943084](https://github.com/prakharsharma13/ai-lelu/commit/1943084116fb4aa47ceba91e41cc1c5ded773924))
* release main ([ac8df23](https://github.com/prakharsharma13/ai-lelu/commit/ac8df2315d1d0effd12e8bf5ac39e91410c6d862))
* release main ([979e861](https://github.com/prakharsharma13/ai-lelu/commit/979e86185c79b66c6bb89b24a1bd3a6e2447d1dd))
* release main ([#244](https://github.com/prakharsharma13/ai-lelu/issues/244)) ([702e1a9](https://github.com/prakharsharma13/ai-lelu/commit/702e1a932c9e7bb90295d3b674ce23a12ef77e2f))
* release main ([#275](https://github.com/prakharsharma13/ai-lelu/issues/275)) ([1ea3b33](https://github.com/prakharsharma13/ai-lelu/commit/1ea3b3323e6447684a5b90ba0b696e0123ed1bbf))
* release main ([#333](https://github.com/prakharsharma13/ai-lelu/issues/333)) ([71e99a5](https://github.com/prakharsharma13/ai-lelu/commit/71e99a53ee7c343ea35e1ec2580649420555e3f2))
* release main ([#338](https://github.com/prakharsharma13/ai-lelu/issues/338)) ([d329777](https://github.com/prakharsharma13/ai-lelu/commit/d329777786973e9827ed749ec476988022cbaf26))
* release main ([#391](https://github.com/prakharsharma13/ai-lelu/issues/391)) ([fbd949a](https://github.com/prakharsharma13/ai-lelu/commit/fbd949a63aa3e29db82c15ddfe2cb202464e514f))
* release main ([#434](https://github.com/prakharsharma13/ai-lelu/issues/434)) ([d4542de](https://github.com/prakharsharma13/ai-lelu/commit/d4542de4f10416b47f4e6dd0dc0886096ad12069))
* release main ([#435](https://github.com/prakharsharma13/ai-lelu/issues/435)) ([b3c33a0](https://github.com/prakharsharma13/ai-lelu/commit/b3c33a0041fee2178fa0d3fb30207ccaec4be21c))
* release main ([#456](https://github.com/prakharsharma13/ai-lelu/issues/456)) ([1809b35](https://github.com/prakharsharma13/ai-lelu/commit/1809b35934fec9217c9cc37d1ec35f9acc6c686d))
* **release:** prepare engine 0.2.0 and python-sdk 0.5.0 ([904788e](https://github.com/prakharsharma13/ai-lelu/commit/904788ebdff5b3cd07fb1a42f7ef2af0667170cb))
* remove dead files and committed engine binary ([ae2b4f4](https://github.com/prakharsharma13/ai-lelu/commit/ae2b4f443c7b319a5a80d44c9a8bddc8483d291c))
</details>

<details><summary>typescript-sdk: 0.4.0</summary>

## [0.4.0](https://github.com/prakharsharma13/ai-lelu/compare/typescript-sdk-v0.3.6...typescript-sdk-v0.4.0) (2026-12-18)


###   BREAKING CHANGES

* **sdk:** Python and Go clients no longer default to the cloud when only an API key is given. Pass base_url / BaseURL (or set LELU_BASE_URL) explicitly.
* **engine:** allowed is false for compute redirects and for read_only downgrades of non-read actions. Set LELU_LEGACY_COMPUTE=true on the engine for the old compute behaviour.
* **sdk-typescript:** AuthDecision.allowed is false for a compute decision (it was true, copied from the engine), and a compute decision without a safe tool is returned as a deny. Branch on `decision` (or `computed`) to run safeTool with safeArgs.
* **sdk-typescript:** auth.handler refuses every route except GET /ok until an `authenticate` option is passed, and ignores `resolvedBy` in the request body.

### Features

* **engine:** standing grants, multi-reviewer quorum, escalation and execution receipts ([cd922e1](https://github.com/prakharsharma13/ai-lelu/commit/cd922e1e468606629545568c51bfc95bd313cb81))
* **engine:** standing grants, multi-reviewer quorum, escalation and execution receipts ([af69a86](https://github.com/prakharsharma13/ai-lelu/commit/af69a8602ce6ea26c3288e20b4f5a637de92a85b))
* hosted review queue, MCP gateway, verified agent and user identity, task-aligned auto-approve ([#464](https://github.com/prakharsharma13/ai-lelu/issues/464)) ([e03cc40](https://github.com/prakharsharma13/ai-lelu/commit/e03cc408745e7796cefa1af95eb4357153d08106))
* **sdk:** add Strands Agents integration for Python and TypeScript ([23f3dcb](https://github.com/prakharsharma13/ai-lelu/commit/23f3dcb0f3a3988a7926235e644b720be35cb122))
* **sdk:** close TS/Python SDK parity gaps + backfill changelogs ([ae42b0e](https://github.com/prakharsharma13/ai-lelu/commit/ae42b0ee9664a0d7626b2c99d14403b1a395bb24))
* **sdk:** expose provider signal, review why and deadlines in the TypeScript and Python SDKs ([#389](https://github.com/prakharsharma13/ai-lelu/issues/389)) ([527fb1b](https://github.com/prakharsharma13/ai-lelu/commit/527fb1b5d23d6036a41260f7cc7658f288788836))
* session taint rules, review egress after a sensitive read ([#151](https://github.com/prakharsharma13/ai-lelu/issues/151)) ([71b3b75](https://github.com/prakharsharma13/ai-lelu/commit/71b3b750a5023f94698634540a7617364457ddb1))
* session taint rules, review egress after a sensitive read ([#151](https://github.com/prakharsharma13/ai-lelu/issues/151)) ([2351b1f](https://github.com/prakharsharma13/ai-lelu/commit/2351b1fbc9a5a503040050dbb01d93a7dde286a6))
* signed hosted audit log, Teams approvals, Cedar policies, consistency confidence and injection scoring ([#462](https://github.com/prakharsharma13/ai-lelu/issues/462)) ([52a7e27](https://github.com/prakharsharma13/ai-lelu/commit/52a7e27faec488616328f3201927dc78b3fd4d37))


### Bug Fixes

* **engine:** return allowed:false for read-only writes and compute redirects ([6ca2aa1](https://github.com/prakharsharma13/ai-lelu/commit/6ca2aa149bec958d7efc037c552a245ffdc43409)), closes [#114](https://github.com/prakharsharma13/ai-lelu/issues/114) [#115](https://github.com/prakharsharma13/ai-lelu/issues/115)
* **engine:** show reviewers the arguments an approval is bound to ([022955b](https://github.com/prakharsharma13/ai-lelu/commit/022955ba4357ed90787caff7bf32fae43b4e7fcc))
* install.sh finds the engine release and verifies it; changelog cleanup ([b6bf7c6](https://github.com/prakharsharma13/ai-lelu/commit/b6bf7c6a63eb8ddea8babc13d70223f64747ccf2))
* make agent registry responses match the SDKs ([a75d52e](https://github.com/prakharsharma13/ai-lelu/commit/a75d52ec51277319b4fb206412c4c774e2718757))
* make agent registry responses match the SDKs ([6431bec](https://github.com/prakharsharma13/ai-lelu/commit/6431becd8b6c8036626a130a44ef258a6e60e00c))
* **mcp:** answer the client while the engine downloads, and recover when it dies ([#424](https://github.com/prakharsharma13/ai-lelu/issues/424)) ([bfb2552](https://github.com/prakharsharma13/ai-lelu/commit/bfb25527c10dd7438a8a7011e73a91c9c2307242))
* resource values, starter policy gaps and hosted feature claims from the test report ([#432](https://github.com/prakharsharma13/ai-lelu/issues/432)) ([f5b3322](https://github.com/prakharsharma13/ai-lelu/commit/f5b3322b9714b00d016b73b7a05471d5eee7e76b))
* REST accepts context.signal and actor; SDK reports real latencyMs and rule ([07886d3](https://github.com/prakharsharma13/ai-lelu/commit/07886d3a71fda401e140fba3ac62d6cfd400fbff))
* **sdk-ts:** bin paths were silently dropped from every npm publish ([b8506e1](https://github.com/prakharsharma13/ai-lelu/commit/b8506e13442c11c77f1a5112fddc4f93de25db50))
* **sdk-typescript:** load optional OpenAI peer lazily ([65f689f](https://github.com/prakharsharma13/ai-lelu/commit/65f689f5e53f27b878b157be203d4bcd7a8e1647))
* **sdk-typescript:** load optional OpenAI peer lazily ([8ea6340](https://github.com/prakharsharma13/ai-lelu/commit/8ea63408ccb7d1ad4d0a69d63a6e05426b645f2d))
* **sdk-typescript:** redeemReview returns refusal result on 403 ([ba6434c](https://github.com/prakharsharma13/ai-lelu/commit/ba6434c408166a382a4dc3ab8c161613b9b094b8))
* **sdk-typescript:** redeemReview returns refusal result on 403 ([8f00af5](https://github.com/prakharsharma13/ai-lelu/commit/8f00af5ce045b250861334767eaefb57736784ac))
* **sdk-typescript:** report allowed: false on a compute decision ([ed8954f](https://github.com/prakharsharma13/ai-lelu/commit/ed8954f3768e0a1a52e64c289d9c29c421593d2c))
* **sdk-typescript:** report real latencyMs and rule in authorize() ([492f235](https://github.com/prakharsharma13/ai-lelu/commit/492f235b8a0b6c5dc94ace67bd2c48316de54e24))
* **sdk-typescript:** require app authentication in auth.handler ([6532b88](https://github.com/prakharsharma13/ai-lelu/commit/6532b88a06e58ceca87ea6e20bf4791fc2616169))
* **sdk-typescript:** return pending instead of throwing when a review wait times out ([70bbb26](https://github.com/prakharsharma13/ai-lelu/commit/70bbb265abeb4b879636a6fc04e06b95c9ca40dd))
* **sdk:** an API key alone no longer selects the cloud; add a compatibility page ([#136](https://github.com/prakharsharma13/ai-lelu/issues/136)) ([241ae90](https://github.com/prakharsharma13/ai-lelu/commit/241ae906ac641b8bed6798574abacf9015e08541))
* **sdk:** compute is not allowed; timed-out waits return pending; docs examples branch on the decision ([1908045](https://github.com/prakharsharma13/ai-lelu/commit/19080452e316b40717a8b98942f4c47311926f16))
* **sdk:** correct SimulatorDecision.outcome literal to match the engine ([a85360a](https://github.com/prakharsharma13/ai-lelu/commit/a85360a133373d9a1e8dd72f03c4c4e493fdfab9))
* **sdk:** give the TypeScript SDK the redemption path, and verify both sides ([03c9a33](https://github.com/prakharsharma13/ai-lelu/commit/03c9a33a45207cb61c1d033abd91443ba7ccbe2a))
* **sdk:** make both CI gates pass  mypy on the Strands module, tsc on openai ([bbd9cdf](https://github.com/prakharsharma13/ai-lelu/commit/bbd9cdfc8af81fa0e1d66315e0430da7d6eba94f))
* **sdk:** rewrite the Strands integration against the real intervention API ([6c0c590](https://github.com/prakharsharma13/ai-lelu/commit/6c0c590e3aee6a27e6725daa53f15e14f51415e2))
* **sdk:** send resource on authorize and explain non-JSON engine responses ([6966aed](https://github.com/prakharsharma13/ai-lelu/commit/6966aed0773d82b1fcd4cd6fdc743315277c1204))
* **security:** correct four confidence/enforcement bugs across engine and SDKs ([73498cb](https://github.com/prakharsharma13/ai-lelu/commit/73498cb0c7896f9b12fafab9dbfc4d38c1833f3a))
* **security:** resolve five CodeQL code scanning alerts ([#339](https://github.com/prakharsharma13/ai-lelu/issues/339)) ([67e038e](https://github.com/prakharsharma13/ai-lelu/commit/67e038e0f5286dd3fae7ac632b476808169df677))
* ten open issues: OAuth redirect audit, Go SDK engine route and discovery, plugin path rules, fuzz tests, CI hardening, and docs ([#289](https://github.com/prakharsharma13/ai-lelu/issues/289)) ([7a3cb9f](https://github.com/prakharsharma13/ai-lelu/commit/7a3cb9ff31919c3d02ca6733d24e64622e79d5d2))


### Documentation

* **changelog:** file shipped notes under their releases and drop doubled entries ([89ce782](https://github.com/prakharsharma13/ai-lelu/commit/89ce782c00fce3661c11c8b5a999a3764868fb2c))
* fix first-use docs and examples from the Nauro pilot (round 1) ([3e1906f](https://github.com/prakharsharma13/ai-lelu/commit/3e1906fc68a20c9ef12335b772c511a83531ae95))
* fix the pages Nauro round 2 found still out of date ([ac2d57a](https://github.com/prakharsharma13/ai-lelu/commit/ac2d57ad1c78caa3f55c13b36a6aa93a655b04f0))
* fix the pages Nauro round 2 found still out of date ([3769938](https://github.com/prakharsharma13/ai-lelu/commit/376993891651fcacf2e7a819461de387599113b5))
* **platform:** update SSO and self-hosting guidance ([71e26e6](https://github.com/prakharsharma13/ai-lelu/commit/71e26e6ebbb9fbdd9641229340118b16eb0b855a))
* **platform:** update SSO and self-hosting guidance ([d5bcaf6](https://github.com/prakharsharma13/ai-lelu/commit/d5bcaf673d28d1c18a45c624e71bfd25b30488de))
* **sdk:** correct the changelogs to the API that actually ships ([ff945d0](https://github.com/prakharsharma13/ai-lelu/commit/ff945d0114eccce98831fc61982faa3221c36850))
* **sdk:** say what the hosted cloud serves in the TypeScript client comments ([f2c2f2f](https://github.com/prakharsharma13/ai-lelu/commit/f2c2f2f5d9b6d51aa37d7f85892302e836a7797a))


### Miscellaneous

* **deps-dev:** bump @types/node in /sdk/typescript ([#330](https://github.com/prakharsharma13/ai-lelu/issues/330)) ([80b40cc](https://github.com/prakharsharma13/ai-lelu/commit/80b40cc0dd3801be1d394b08008fd443f697aea3))
* **deps-dev:** bump typescript from 5.9.3 to 7.0.2 in /sdk/typescript ([#368](https://github.com/prakharsharma13/ai-lelu/issues/368)) ([8115cf0](https://github.com/prakharsharma13/ai-lelu/commit/8115cf0938b31b15dccf66b14ac705bef6504294))
* **deps:** bump the npm-minor-and-patch group across 2 directories with 14 updates ([#369](https://github.com/prakharsharma13/ai-lelu/issues/369)) ([b2af541](https://github.com/prakharsharma13/ai-lelu/commit/b2af541e55de75bc343bb1a5bf013e3617573c27))
* **npm:** repository URLs that match npm provenance ([3334d88](https://github.com/prakharsharma13/ai-lelu/commit/3334d88f09faf6b437b37495bdbfac61d3d19c75))
* **npm:** repository URLs that match npm provenance ([0fd12e1](https://github.com/prakharsharma13/ai-lelu/commit/0fd12e17127a36b1bfa537439d9089430d7d4d67))
* release main ([e7ab650](https://github.com/prakharsharma13/ai-lelu/commit/e7ab65097c9b1471bf378745e980e3e56d16f684))
* release main ([0ded5fe](https://github.com/prakharsharma13/ai-lelu/commit/0ded5fec75a8a39764fb9bd8f6c49a57e8061218))
* release main ([7e46f4d](https://github.com/prakharsharma13/ai-lelu/commit/7e46f4d685e602ef5862b640a208a8b99231db9b))
* release main ([e7eb762](https://github.com/prakharsharma13/ai-lelu/commit/e7eb76297bff0b022b52888080e1758ea5555de3))
* release main ([0b9855c](https://github.com/prakharsharma13/ai-lelu/commit/0b9855cf03a3abf727946a5a526a5bac52151543))
* release main ([700a3d0](https://github.com/prakharsharma13/ai-lelu/commit/700a3d09cd2b2aded2e9aedb9990805ad0242530))
* release main ([9110f8d](https://github.com/prakharsharma13/ai-lelu/commit/9110f8d07d65c0842b1d80833095ec9a28bb6086))
* release main ([a550504](https://github.com/prakharsharma13/ai-lelu/commit/a5505045d2d46d862b373c0cfb54eb99c1d4ba74))
* release main ([7525ffc](https://github.com/prakharsharma13/ai-lelu/commit/7525ffcd32533148cc80287067fb8ab069e87b6e))
* release main ([eb34e88](https://github.com/prakharsharma13/ai-lelu/commit/eb34e88db06535f4d6ba4ded83e87913fe928e58))
* release main ([53dd01f](https://github.com/prakharsharma13/ai-lelu/commit/53dd01ff783bba4c62bb94bcb840e0da767c50d7))
* release main ([e3fc222](https://github.com/prakharsharma13/ai-lelu/commit/e3fc22290d59530aca206fb83e62766900cd7dc4))
* release main ([6e97bf5](https://github.com/prakharsharma13/ai-lelu/commit/6e97bf513d8c2e9eab1892914f5040ee2a2d1c45))
* release main ([1943084](https://github.com/prakharsharma13/ai-lelu/commit/1943084116fb4aa47ceba91e41cc1c5ded773924))
* release main ([ac8df23](https://github.com/prakharsharma13/ai-lelu/commit/ac8df2315d1d0effd12e8bf5ac39e91410c6d862))
* release main ([979e861](https://github.com/prakharsharma13/ai-lelu/commit/979e86185c79b66c6bb89b24a1bd3a6e2447d1dd))
* release main ([#244](https://github.com/prakharsharma13/ai-lelu/issues/244)) ([702e1a9](https://github.com/prakharsharma13/ai-lelu/commit/702e1a932c9e7bb90295d3b674ce23a12ef77e2f))
* release main ([#275](https://github.com/prakharsharma13/ai-lelu/issues/275)) ([1ea3b33](https://github.com/prakharsharma13/ai-lelu/commit/1ea3b3323e6447684a5b90ba0b696e0123ed1bbf))
* release main ([#333](https://github.com/prakharsharma13/ai-lelu/issues/333)) ([71e99a5](https://github.com/prakharsharma13/ai-lelu/commit/71e99a53ee7c343ea35e1ec2580649420555e3f2))
* release main ([#338](https://github.com/prakharsharma13/ai-lelu/issues/338)) ([d329777](https://github.com/prakharsharma13/ai-lelu/commit/d329777786973e9827ed749ec476988022cbaf26))
* release main ([#391](https://github.com/prakharsharma13/ai-lelu/issues/391)) ([fbd949a](https://github.com/prakharsharma13/ai-lelu/commit/fbd949a63aa3e29db82c15ddfe2cb202464e514f))
* remove dead files and committed engine binary ([ae2b4f4](https://github.com/prakharsharma13/ai-lelu/commit/ae2b4f443c7b319a5a80d44c9a8bddc8483d291c))
* **sdk:** release python 0.4.41 and typescript 0.0.36 ([5e7dfe1](https://github.com/prakharsharma13/ai-lelu/commit/5e7dfe19e5d5c2d4fc4efb646aefd4968d15de88))
</details>

<details><summary>go-sdk: 0.3.0</summary>

## [0.3.0](https://github.com/prakharsharma13/ai-lelu/compare/go-sdk-v0.2.3...go-sdk-v0.3.0) (2026-12-18)


###   BREAKING CHANGES

* **sdk:** Python and Go clients no longer default to the cloud when only an API key is given. Pass base_url / BaseURL (or set LELU_BASE_URL) explicitly.

### Features

* hosted review queue, MCP gateway, verified agent and user identity, task-aligned auto-approve ([#464](https://github.com/prakharsharma13/ai-lelu/issues/464)) ([e03cc40](https://github.com/prakharsharma13/ai-lelu/commit/e03cc408745e7796cefa1af95eb4357153d08106))
* signed hosted audit log, Teams approvals, Cedar policies, consistency confidence and injection scoring ([#462](https://github.com/prakharsharma13/ai-lelu/issues/462)) ([52a7e27](https://github.com/prakharsharma13/ai-lelu/commit/52a7e27faec488616328f3201927dc78b3fd4d37))


### Bug Fixes

* **sdk:** an API key alone no longer selects the cloud; add a compatibility page ([#136](https://github.com/prakharsharma13/ai-lelu/issues/136)) ([241ae90](https://github.com/prakharsharma13/ai-lelu/commit/241ae906ac641b8bed6798574abacf9015e08541))
* **security:** resolve five CodeQL code scanning alerts ([#339](https://github.com/prakharsharma13/ai-lelu/issues/339)) ([67e038e](https://github.com/prakharsharma13/ai-lelu/commit/67e038e0f5286dd3fae7ac632b476808169df677))
* ten open issues: OAuth redirect audit, Go SDK engine route and discovery, plugin path rules, fuzz tests, CI hardening, and docs ([#289](https://github.com/prakharsharma13/ai-lelu/issues/289)) ([7a3cb9f](https://github.com/prakharsharma13/ai-lelu/commit/7a3cb9ff31919c3d02ca6733d24e64622e79d5d2))
* ten open issues: reviewer queue, notifications, SDK waits and health, compose settings, VS Code setup and release checks ([#458](https://github.com/prakharsharma13/ai-lelu/issues/458)) ([31c6ed6](https://github.com/prakharsharma13/ai-lelu/commit/31c6ed6da87650851fbd0b894c343495b68f68e4))


### Documentation

* align docs and examples with current engine/SDK behavior ([#419](https://github.com/prakharsharma13/ai-lelu/issues/419)) ([#420](https://github.com/prakharsharma13/ai-lelu/issues/420)) ([f7c9295](https://github.com/prakharsharma13/ai-lelu/commit/f7c92959691fd58b67644d161ca5a83c17ef0dc2))
* fix first-use docs and examples from the Nauro pilot (round 1) ([3e1906f](https://github.com/prakharsharma13/ai-lelu/commit/3e1906fc68a20c9ef12335b772c511a83531ae95))


### Miscellaneous

* **deps:** bump the go group across 1 directory with 3 updates ([#293](https://github.com/prakharsharma13/ai-lelu/issues/293)) ([d0e0d62](https://github.com/prakharsharma13/ai-lelu/commit/d0e0d621096435df37a8ec5ca29a601e9490e47a))
* release main ([9110f8d](https://github.com/prakharsharma13/ai-lelu/commit/9110f8d07d65c0842b1d80833095ec9a28bb6086))
* release main ([a550504](https://github.com/prakharsharma13/ai-lelu/commit/a5505045d2d46d862b373c0cfb54eb99c1d4ba74))
* release main ([7525ffc](https://github.com/prakharsharma13/ai-lelu/commit/7525ffcd32533148cc80287067fb8ab069e87b6e))
* release main ([eb34e88](https://github.com/prakharsharma13/ai-lelu/commit/eb34e88db06535f4d6ba4ded83e87913fe928e58))
* release main ([ac8df23](https://github.com/prakharsharma13/ai-lelu/commit/ac8df2315d1d0effd12e8bf5ac39e91410c6d862))
* release main ([979e861](https://github.com/prakharsharma13/ai-lelu/commit/979e86185c79b66c6bb89b24a1bd3a6e2447d1dd))
* release main ([#275](https://github.com/prakharsharma13/ai-lelu/issues/275)) ([1ea3b33](https://github.com/prakharsharma13/ai-lelu/commit/1ea3b3323e6447684a5b90ba0b696e0123ed1bbf))
* release main ([#333](https://github.com/prakharsharma13/ai-lelu/issues/333)) ([71e99a5](https://github.com/prakharsharma13/ai-lelu/commit/71e99a53ee7c343ea35e1ec2580649420555e3f2))
* release main ([#338](https://github.com/prakharsharma13/ai-lelu/issues/338)) ([d329777](https://github.com/prakharsharma13/ai-lelu/commit/d329777786973e9827ed749ec476988022cbaf26))
* release main ([#456](https://github.com/prakharsharma13/ai-lelu/issues/456)) ([1809b35](https://github.com/prakharsharma13/ai-lelu/commit/1809b35934fec9217c9cc37d1ec35f9acc6c686d))
</details>

<details><summary>python-sdk: 0.6.0</summary>

## [0.6.0](https://github.com/prakharsharma13/ai-lelu/compare/python-sdk-v0.5.6...python-sdk-v0.6.0) (2026-12-18)


###   BREAKING CHANGES

* **sdk:** Python and Go clients no longer default to the cloud when only an API key is given. Pass base_url / BaseURL (or set LELU_BASE_URL) explicitly.
* **engine:** allowed is false for compute redirects and for read_only downgrades of non-read actions. Set LELU_LEGACY_COMPUTE=true on the engine for the old compute behaviour.
* **sdk-python:** auth.handler refuses everything but GET /ok until lelu() is given an authenticate callback, and ignores resolved_by in request bodies.

### Features

* **engine:** count the prompt-injection score below the review band ([#465](https://github.com/prakharsharma13/ai-lelu/issues/465)) ([c486112](https://github.com/prakharsharma13/ai-lelu/commit/c4861121fa513aa1479649767ba181fbd03e6255))
* **engine:** standing grants, multi-reviewer quorum, escalation and execution receipts ([cd922e1](https://github.com/prakharsharma13/ai-lelu/commit/cd922e1e468606629545568c51bfc95bd313cb81))
* **engine:** standing grants, multi-reviewer quorum, escalation and execution receipts ([af69a86](https://github.com/prakharsharma13/ai-lelu/commit/af69a8602ce6ea26c3288e20b4f5a637de92a85b))
* hosted review queue, MCP gateway, verified agent and user identity, task-aligned auto-approve ([#464](https://github.com/prakharsharma13/ai-lelu/issues/464)) ([e03cc40](https://github.com/prakharsharma13/ai-lelu/commit/e03cc408745e7796cefa1af95eb4357153d08106))
* **python-sdk:** expose approval redemption via wait_and_redeem ([6e04bee](https://github.com/prakharsharma13/ai-lelu/commit/6e04bee24ac8ee63819b351359a7f03d6f9ae807))
* **sdk-python:** send confidence_signal and add signal_from builders ([ebbdf8e](https://github.com/prakharsharma13/ai-lelu/commit/ebbdf8e12c90e62e716535c80ece36ce2e4de541))
* **sdk-python:** send confidence_signal and add signal_from builders ([#121](https://github.com/prakharsharma13/ai-lelu/issues/121)) ([6876a18](https://github.com/prakharsharma13/ai-lelu/commit/6876a1858224abbdbad83fa0014c7fe0306f5eb4))
* **sdk:** add Strands Agents integration for Python and TypeScript ([23f3dcb](https://github.com/prakharsharma13/ai-lelu/commit/23f3dcb0f3a3988a7926235e644b720be35cb122))
* **sdk:** close TS/Python SDK parity gaps + backfill changelogs ([ae42b0e](https://github.com/prakharsharma13/ai-lelu/commit/ae42b0ee9664a0d7626b2c99d14403b1a395bb24))
* **sdk:** expose provider signal, review why and deadlines in the TypeScript and Python SDKs ([#389](https://github.com/prakharsharma13/ai-lelu/issues/389)) ([527fb1b](https://github.com/prakharsharma13/ai-lelu/commit/527fb1b5d23d6036a41260f7cc7658f288788836))
* session taint rules, review egress after a sensitive read ([#151](https://github.com/prakharsharma13/ai-lelu/issues/151)) ([71b3b75](https://github.com/prakharsharma13/ai-lelu/commit/71b3b750a5023f94698634540a7617364457ddb1))
* session taint rules, review egress after a sensitive read ([#151](https://github.com/prakharsharma13/ai-lelu/issues/151)) ([2351b1f](https://github.com/prakharsharma13/ai-lelu/commit/2351b1fbc9a5a503040050dbb01d93a7dde286a6))
* signed hosted audit log, Teams approvals, Cedar policies, consistency confidence and injection scoring ([#462](https://github.com/prakharsharma13/ai-lelu/issues/462)) ([52a7e27](https://github.com/prakharsharma13/ai-lelu/commit/52a7e27faec488616328f3201927dc78b3fd4d37))


### Bug Fixes

* **engine:** return allowed:false for read-only writes and compute redirects ([6ca2aa1](https://github.com/prakharsharma13/ai-lelu/commit/6ca2aa149bec958d7efc037c552a245ffdc43409)), closes [#114](https://github.com/prakharsharma13/ai-lelu/issues/114) [#115](https://github.com/prakharsharma13/ai-lelu/issues/115)
* **engine:** show reviewers the arguments an approval is bound to ([022955b](https://github.com/prakharsharma13/ai-lelu/commit/022955ba4357ed90787caff7bf32fae43b4e7fcc))
* install.sh finds the engine release and verifies it; changelog cleanup ([b6bf7c6](https://github.com/prakharsharma13/ai-lelu/commit/b6bf7c6a63eb8ddea8babc13d70223f64747ccf2))
* make agent registry responses match the SDKs ([a75d52e](https://github.com/prakharsharma13/ai-lelu/commit/a75d52ec51277319b4fb206412c4c774e2718757))
* make agent registry responses match the SDKs ([6431bec](https://github.com/prakharsharma13/ai-lelu/commit/6431becd8b6c8036626a130a44ef258a6e60e00c))
* **python-sdk:** take the decision object for redemption, not a bare ID ([e54a24f](https://github.com/prakharsharma13/ai-lelu/commit/e54a24f9a7272618c589e381d4c95914c865c333))
* resource values, starter policy gaps and hosted feature claims from the test report ([#432](https://github.com/prakharsharma13/ai-lelu/issues/432)) ([f5b3322](https://github.com/prakharsharma13/ai-lelu/commit/f5b3322b9714b00d016b73b7a05471d5eee7e76b))
* **sdk-python:** read __version__ from the installed package ([e7cf61a](https://github.com/prakharsharma13/ai-lelu/commit/e7cf61a9cfda7c4b8bf4d9c0f3bd9d624911d503))
* **sdk-python:** reviewer key on approve/deny; require authentication on auth.handler ([c4ed72e](https://github.com/prakharsharma13/ai-lelu/commit/c4ed72e0cebe32399a766585d38171e47ce45e5c))
* **sdk-python:** skip test_fastapi.py gracefully when fastapi isn't installed ([50ee7eb](https://github.com/prakharsharma13/ai-lelu/commit/50ee7eb9570c9df4e470ac292d239a2ed0744c2a))
* **sdk-python:** treat a compute decision without a safe tool as deny ([fedfc69](https://github.com/prakharsharma13/ai-lelu/commit/fedfc6941bf9d945c13a8ca7739b3590b0851e3c))
* **sdk:** an API key alone no longer selects the cloud; add a compatibility page ([#136](https://github.com/prakharsharma13/ai-lelu/issues/136)) ([241ae90](https://github.com/prakharsharma13/ai-lelu/commit/241ae906ac641b8bed6798574abacf9015e08541))
* **sdk:** compute is not allowed; timed-out waits return pending; docs examples branch on the decision ([1908045](https://github.com/prakharsharma13/ai-lelu/commit/19080452e316b40717a8b98942f4c47311926f16))
* **sdk:** correct SimulatorDecision.outcome literal to match the engine ([a85360a](https://github.com/prakharsharma13/ai-lelu/commit/a85360a133373d9a1e8dd72f03c4c4e493fdfab9))
* **sdk:** make both CI gates pass  mypy on the Strands module, tsc on openai ([bbd9cdf](https://github.com/prakharsharma13/ai-lelu/commit/bbd9cdfc8af81fa0e1d66315e0430da7d6eba94f))
* **sdk:** rewrite the Strands integration against the real intervention API ([6c0c590](https://github.com/prakharsharma13/ai-lelu/commit/6c0c590e3aee6a27e6725daa53f15e14f51415e2))
* **sdk:** send resource on authorize and explain non-JSON engine responses ([6966aed](https://github.com/prakharsharma13/ai-lelu/commit/6966aed0773d82b1fcd4cd6fdc743315277c1204))
* **sdk:** stop the Strands tests breaking collection without strands-agents ([88fd4e8](https://github.com/prakharsharma13/ai-lelu/commit/88fd4e874561e6c2eb4d2247d671ea885a91d03f))
* **security:** correct four confidence/enforcement bugs across engine and SDKs ([73498cb](https://github.com/prakharsharma13/ai-lelu/commit/73498cb0c7896f9b12fafab9dbfc4d38c1833f3a))
* ten open issues: reviewer queue, notifications, SDK waits and health, compose settings, VS Code setup and release checks ([#458](https://github.com/prakharsharma13/ai-lelu/issues/458)) ([31c6ed6](https://github.com/prakharsharma13/ai-lelu/commit/31c6ed6da87650851fbd0b894c343495b68f68e4))


### Documentation

* add LangChain authorization example ([69f1000](https://github.com/prakharsharma13/ai-lelu/commit/69f1000767aad5b04b30538e5f2d493f3a4fd2c6))
* **changelog:** file shipped notes under their releases and drop doubled entries ([89ce782](https://github.com/prakharsharma13/ai-lelu/commit/89ce782c00fce3661c11c8b5a999a3764868fb2c))
* fix first-use docs and examples from the Nauro pilot (round 1) ([3e1906f](https://github.com/prakharsharma13/ai-lelu/commit/3e1906fc68a20c9ef12335b772c511a83531ae95))
* **sdk:** correct the changelogs to the API that actually ships ([ff945d0](https://github.com/prakharsharma13/ai-lelu/commit/ff945d0114eccce98831fc61982faa3221c36850))


### Miscellaneous

* **deps:** update opentelemetry-instrumentation requirement ([#300](https://github.com/prakharsharma13/ai-lelu/issues/300)) ([3c5d60a](https://github.com/prakharsharma13/ai-lelu/commit/3c5d60a47ef14e0417554ebf36efd56aaab40976))
* **deps:** update opentelemetry-sdk requirement in /sdk/python ([#299](https://github.com/prakharsharma13/ai-lelu/issues/299)) ([e57179d](https://github.com/prakharsharma13/ai-lelu/commit/e57179dadbc9fb9641823290b1b9fc3f62b7af0f))
* **deps:** update orjson requirement in /sdk/python ([#298](https://github.com/prakharsharma13/ai-lelu/issues/298)) ([97c82b6](https://github.com/prakharsharma13/ai-lelu/commit/97c82b6a45edf1e58b3701d6c1609da15a7cac59))
* **deps:** update pytest-cov requirement in /sdk/python ([#297](https://github.com/prakharsharma13/ai-lelu/issues/297)) ([ee68760](https://github.com/prakharsharma13/ai-lelu/commit/ee68760300882efa4bfa744f06f4699751ad839d))
* **python-sdk:** release 0.4.4 ([450221a](https://github.com/prakharsharma13/ai-lelu/commit/450221aade022bc9815cb3e754161021e9de7363))
* release main ([e7ab650](https://github.com/prakharsharma13/ai-lelu/commit/e7ab65097c9b1471bf378745e980e3e56d16f684))
* release main ([0ded5fe](https://github.com/prakharsharma13/ai-lelu/commit/0ded5fec75a8a39764fb9bd8f6c49a57e8061218))
* release main ([7e46f4d](https://github.com/prakharsharma13/ai-lelu/commit/7e46f4d685e602ef5862b640a208a8b99231db9b))
* release main ([e7eb762](https://github.com/prakharsharma13/ai-lelu/commit/e7eb76297bff0b022b52888080e1758ea5555de3))
* release main ([9110f8d](https://github.com/prakharsharma13/ai-lelu/commit/9110f8d07d65c0842b1d80833095ec9a28bb6086))
* release main ([a550504](https://github.com/prakharsharma13/ai-lelu/commit/a5505045d2d46d862b373c0cfb54eb99c1d4ba74))
* release main ([7525ffc](https://github.com/prakharsharma13/ai-lelu/commit/7525ffcd32533148cc80287067fb8ab069e87b6e))
* release main ([eb34e88](https://github.com/prakharsharma13/ai-lelu/commit/eb34e88db06535f4d6ba4ded83e87913fe928e58))
* release main ([ab0958b](https://github.com/prakharsharma13/ai-lelu/commit/ab0958bd13628681de3b072b6e63120d0aa82a86))
* release main ([8071219](https://github.com/prakharsharma13/ai-lelu/commit/807121934949b22a50b9bfab1711a2b7d24650f1))
* release main ([ac8df23](https://github.com/prakharsharma13/ai-lelu/commit/ac8df2315d1d0effd12e8bf5ac39e91410c6d862))
* release main ([979e861](https://github.com/prakharsharma13/ai-lelu/commit/979e86185c79b66c6bb89b24a1bd3a6e2447d1dd))
* release main ([#244](https://github.com/prakharsharma13/ai-lelu/issues/244)) ([702e1a9](https://github.com/prakharsharma13/ai-lelu/commit/702e1a932c9e7bb90295d3b674ce23a12ef77e2f))
* release main ([#275](https://github.com/prakharsharma13/ai-lelu/issues/275)) ([1ea3b33](https://github.com/prakharsharma13/ai-lelu/commit/1ea3b3323e6447684a5b90ba0b696e0123ed1bbf))
* release main ([#333](https://github.com/prakharsharma13/ai-lelu/issues/333)) ([71e99a5](https://github.com/prakharsharma13/ai-lelu/commit/71e99a53ee7c343ea35e1ec2580649420555e3f2))
* release main ([#338](https://github.com/prakharsharma13/ai-lelu/issues/338)) ([d329777](https://github.com/prakharsharma13/ai-lelu/commit/d329777786973e9827ed749ec476988022cbaf26))
* release main ([#391](https://github.com/prakharsharma13/ai-lelu/issues/391)) ([fbd949a](https://github.com/prakharsharma13/ai-lelu/commit/fbd949a63aa3e29db82c15ddfe2cb202464e514f))
* **release:** prepare engine 0.2.0 and python-sdk 0.5.0 ([904788e](https://github.com/prakharsharma13/ai-lelu/commit/904788ebdff5b3cd07fb1a42f7ef2af0667170cb))
* remove dead files and committed engine binary ([ae2b4f4](https://github.com/prakharsharma13/ai-lelu/commit/ae2b4f443c7b319a5a80d44c9a8bddc8483d291c))
* **sdk-python:** list pytest-httpx in requirements-test.txt ([aa148ce](https://github.com/prakharsharma13/ai-lelu/commit/aa148ce761fcf6a9976e3dc0c5d9dc9d29ff8137))
* **sdk:** release python 0.4.41 and typescript 0.0.36 ([5e7dfe1](https://github.com/prakharsharma13/ai-lelu/commit/5e7dfe19e5d5c2d4fc4efb646aefd4968d15de88))
* **sdk:** stop tracking stale Python build artifacts ([73afc66](https://github.com/prakharsharma13/ai-lelu/commit/73afc665bee91786723985f738f25960d678a4cc))
</details>

<details><summary>lelu-mcp: 0.2.0</summary>

## [0.2.0](https://github.com/prakharsharma13/ai-lelu/compare/lelu-mcp-v0.1.9...lelu-mcp-v0.2.0) (2026-12-18)


###   BREAKING CHANGES

* **engine:** allowed is false for compute redirects and for read_only downgrades of non-read actions. Set LELU_LEGACY_COMPUTE=true on the engine for the old compute behaviour.

### Features

* hosted review queue, MCP gateway, verified agent and user identity, task-aligned auto-approve ([#464](https://github.com/prakharsharma13/ai-lelu/issues/464)) ([e03cc40](https://github.com/prakharsharma13/ai-lelu/commit/e03cc408745e7796cefa1af95eb4357153d08106))
* **mcp:** add --audit-file to write the local engine's audit log to a file ([#334](https://github.com/prakharsharma13/ai-lelu/issues/334)) ([7fe9e02](https://github.com/prakharsharma13/ai-lelu/commit/7fe9e02990b2354c1e7ef655be4885ac6b58e673))
* **mcp:** add `lelu-mcp proxy`, an enforcing proxy in front of any MCP server ([b79b507](https://github.com/prakharsharma13/ai-lelu/commit/b79b50708cf066fb0009e434f72e171518e13a1d))
* **mcp:** add `lelu-mcp proxy`, an enforcing proxy in front of any MCP server ([2e06993](https://github.com/prakharsharma13/ai-lelu/commit/2e06993c3aa76c6acfcf41eb192a425c98a96073))
* **mcp:** approve a held call in the chat with --approve-in-chat ([#461](https://github.com/prakharsharma13/ai-lelu/issues/461)) ([c5451b9](https://github.com/prakharsharma13/ai-lelu/commit/c5451b93cd067728366603b4267f3d8c18c985a1))
* **mcp:** filter always-denied tools from tools/list ([#263](https://github.com/prakharsharma13/ai-lelu/issues/263)) ([#271](https://github.com/prakharsharma13/ai-lelu/issues/271)) ([63d5173](https://github.com/prakharsharma13/ai-lelu/commit/63d5173f89d17fa68b46dc990fd2b027418cba43))
* **mcp:** gzipped engine downloads, proxy support, Node 20 minimum ([bd9f1f4](https://github.com/prakharsharma13/ai-lelu/commit/bd9f1f47bfcb2dfe2f6ad1dac548a62ec3e47cd2))
* **mcp:** inject vault credentials at execution time in proxy ([#229](https://github.com/prakharsharma13/ai-lelu/issues/229)) ([#282](https://github.com/prakharsharma13/ai-lelu/issues/282)) ([9c7e7d5](https://github.com/prakharsharma13/ai-lelu/commit/9c7e7d539187dd593c3e5d5669f9b3b90fbc739d))
* **mcp:** let the reviewer secret stay off the agent's machine ([#220](https://github.com/prakharsharma13/ai-lelu/issues/220)) ([#285](https://github.com/prakharsharma13/ai-lelu/issues/285)) ([6c45aaa](https://github.com/prakharsharma13/ai-lelu/commit/6c45aaa2e0417ba30294b26027fb0993ec8ffd4b))
* **mcp:** list lelu-mcp in Cursor Directory ([165459f](https://github.com/prakharsharma13/ai-lelu/commit/165459f9af997f0062e2007afe41674cdee77bda))
* **mcp:** pass through review and compute fields, add coding-agent preset ([663a3e7](https://github.com/prakharsharma13/ai-lelu/commit/663a3e7549d11c8f664837515d3b9906c9445a95)), closes [#62](https://github.com/prakharsharma13/ai-lelu/issues/62) [#64](https://github.com/prakharsharma13/ai-lelu/issues/64) [#65](https://github.com/prakharsharma13/ai-lelu/issues/65)
* **mcp:** provision separate admin/reviewer/agent keys and scope MCP to agent credential ([1cf3811](https://github.com/prakharsharma13/ai-lelu/commit/1cf3811d02a842a502ec868923335400f74f2e74))
* **mcp:** proxy remote MCP servers over HTTP (--url) ([5f9a992](https://github.com/prakharsharma13/ai-lelu/commit/5f9a9925b0adfd9ea22a55a44103862932cf52f8))
* **mcp:** report output-scan taint to the engine ([bcdb8dd](https://github.com/prakharsharma13/ai-lelu/commit/bcdb8dd66c9aff2880d8ac35249f1515008f5833)), closes [#216](https://github.com/prakharsharma13/ai-lelu/issues/216)
* **mcp:** retry failed taint reports to the engine ([0b396cf](https://github.com/prakharsharma13/ai-lelu/commit/0b396cf46c3379f1e971146c12d8da24cca11969)), closes [#216](https://github.com/prakharsharma13/ai-lelu/issues/216)
* **policy:** add except lists to rule patterns ([#224](https://github.com/prakharsharma13/ai-lelu/issues/224)) ([#286](https://github.com/prakharsharma13/ai-lelu/issues/286)) ([d9cdff1](https://github.com/prakharsharma13/ai-lelu/commit/d9cdff1ac4ceb677cd81c27bc462dc2f9122bb3e))
* signed hosted audit log, Teams approvals, Cedar policies, consistency confidence and injection scoring ([#462](https://github.com/prakharsharma13/ai-lelu/issues/462)) ([52a7e27](https://github.com/prakharsharma13/ai-lelu/commit/52a7e27faec488616328f3201927dc78b3fd4d37))


### Bug Fixes

* bind the actor to the credential, and stop first-run review noise ([#128](https://github.com/prakharsharma13/ai-lelu/issues/128), [#273](https://github.com/prakharsharma13/ai-lelu/issues/273)) ([#274](https://github.com/prakharsharma13/ai-lelu/issues/274)) ([8669b41](https://github.com/prakharsharma13/ai-lelu/commit/8669b410d93d03f203cd5339dca762e7ab7deba2))
* **deps:** update cross-spawn to 7.1.2 (CVE-2026-137199) ([91982b3](https://github.com/prakharsharma13/ai-lelu/commit/91982b30dbde153be8a5581eb701f30668098f2c))
* **deps:** update cross-spawn to 7.1.2 (CVE-2026-137199) ([cfbbf60](https://github.com/prakharsharma13/ai-lelu/commit/cfbbf6041f39b353c306c3007dccdf34201c9397))
* **deps:** update proxy-addr to 2.0.8 ([025bead](https://github.com/prakharsharma13/ai-lelu/commit/025bead18ae4b4fb96a0c01a57e74daa28599e78))
* **engine:** give anonymous /healthz callers liveness only ([#82](https://github.com/prakharsharma13/ai-lelu/issues/82)) ([#284](https://github.com/prakharsharma13/ai-lelu/issues/284)) ([f0a5852](https://github.com/prakharsharma13/ai-lelu/commit/f0a5852c7a5123002615b39e69a0f47612a0d308))
* **engine:** rename ConfidenceVerified to ProviderSignalPresent ([ba7d3fb](https://github.com/prakharsharma13/ai-lelu/commit/ba7d3fb6f01d263e66477a993307e4def19c0fdd))
* **engine:** return allowed:false for read-only writes and compute redirects ([6ca2aa1](https://github.com/prakharsharma13/ai-lelu/commit/6ca2aa149bec958d7efc037c552a245ffdc43409)), closes [#114](https://github.com/prakharsharma13/ai-lelu/issues/114) [#115](https://github.com/prakharsharma13/ai-lelu/issues/115)
* **engine:** show reviewers the arguments an approval is bound to ([022955b](https://github.com/prakharsharma13/ai-lelu/commit/022955ba4357ed90787caff7bf32fae43b4e7fcc))
* **infra:** correct GCP, AWS and Helm deploy configs and docs ([38fd97e](https://github.com/prakharsharma13/ai-lelu/commit/38fd97e9ae453674b5d126019020bdb5b6c6e7b6))
* install.sh finds the engine release and verifies it; changelog cleanup ([b6bf7c6](https://github.com/prakharsharma13/ai-lelu/commit/b6bf7c6a63eb8ddea8babc13d70223f64747ccf2))
* **mcp,ci:** make the first install work and stay working ([cf3faf7](https://github.com/prakharsharma13/ai-lelu/commit/cf3faf7fb5d4fd92dcfb7181f36a3bb60b6e1134))
* **mcp:** accept token_id in lelu_revoke_token ([1fadd05](https://github.com/prakharsharma13/ai-lelu/commit/1fadd0569974c5a2e075ac8800b24ecd14352e79))
* **mcp:** answer the client while the engine downloads, and recover when it dies ([#424](https://github.com/prakharsharma13/ai-lelu/issues/424)) ([bfb2552](https://github.com/prakharsharma13/ai-lelu/commit/bfb25527c10dd7438a8a7011e73a91c9c2307242))
* **mcp:** authorize resources/read before forwarding it ([a643610](https://github.com/prakharsharma13/ai-lelu/commit/a643610e748714d52716b0c9650f1b0c93cf97af))
* **mcp:** escape default-deny reason so Windows paths load ([#455](https://github.com/prakharsharma13/ai-lelu/issues/455)) ([1299dac](https://github.com/prakharsharma13/ai-lelu/commit/1299dac43348b1d5f069aa114b20f494961c0f03)), closes [#454](https://github.com/prakharsharma13/ai-lelu/issues/454)
* **mcp:** exit instead of falling back to localhost:8082 ([43c1e60](https://github.com/prakharsharma13/ai-lelu/commit/43c1e609dd8178117ae245338ec3fa91717add62))
* **mcp:** explain GitHub rate limits and accept GITHUB_TOKEN ([ecaf368](https://github.com/prakharsharma13/ai-lelu/commit/ecaf3682d06efbb132a573eb9784595fdc6ae5c9))
* **mcp:** generate a reviewer key in `lelu-mcp start` and document it ([b1a6267](https://github.com/prakharsharma13/ai-lelu/commit/b1a6267e5d9838659864aa64c76c0e818c7a35a6))
* **mcp:** generate a reviewer key in `lelu-mcp start` and document it ([25b9f0c](https://github.com/prakharsharma13/ai-lelu/commit/25b9f0c05de1cbb4c26daeda9d60ce143516964d)), closes [#87](https://github.com/prakharsharma13/ai-lelu/issues/87) [#79](https://github.com/prakharsharma13/ai-lelu/issues/79)
* **mcp:** give the local engine its own signing and vault keys ([e690a6c](https://github.com/prakharsharma13/ai-lelu/commit/e690a6ce0c01018e4cb2a577ac6f29d4ce772bdb))
* **mcp:** make add --cursor / --open-code print a working stdio config ([41f9a75](https://github.com/prakharsharma13/ai-lelu/commit/41f9a759c9c67ec7e5a7e2445a42c4d3fdfb337e))
* **mcp:** print --transport sse in the Claude Code setup hint ([0f28c36](https://github.com/prakharsharma13/ai-lelu/commit/0f28c36b1a3b3307cfdc99051f815be7561ca86b))
* **mcp:** relay each local engine line whole in lelu-mcp start ([d28b2c5](https://github.com/prakharsharma13/ai-lelu/commit/d28b2c5622cd1e88b941f712d5f4c740dc776ac6))
* **mcp:** relay each local engine line whole in lelu-mcp start ([7b41323](https://github.com/prakharsharma13/ai-lelu/commit/7b4132315969c0e8e7d2519e5d1d506b4122f6a9)), closes [#196](https://github.com/prakharsharma13/ai-lelu/issues/196)
* **mcp:** screen tool lists, tool outputs and server instructions in the proxy ([a2be437](https://github.com/prakharsharma13/ai-lelu/commit/a2be4375b264246483fd099cc0c8776bca56e24d))
* **mcp:** show the held call and its arguments in the first lines of the chat prompt ([#463](https://github.com/prakharsharma13/ai-lelu/issues/463)) ([8249683](https://github.com/prakharsharma13/ai-lelu/commit/82496836bf3bef02bead18948cf2f8121709f80a))
* **mcp:** shut down when the stdio client closes stdin ([febc4c7](https://github.com/prakharsharma13/ai-lelu/commit/febc4c77194c9f790bc717578f2f80cdbc9efdd0))
* **mcp:** sync server.json with published npm version; add nauro-bridge example ([579272f](https://github.com/prakharsharma13/ai-lelu/commit/579272f496c28bc972ac7c52d364f517e72615e2))
* **mcp:** take review_id in lelu_get_review, patch zod, release 0.0.36 ([af1e26b](https://github.com/prakharsharma13/ai-lelu/commit/af1e26b59a6c0700a9007135c73a399fb441aae2))
* **mcp:** upgrade the cached engine and report which version runs ([34e79cc](https://github.com/prakharsharma13/ai-lelu/commit/34e79cca7eeba1125a96a3ad59bb1b1df43c4809))
* **mcp:** upgrade the cached engine, own signing key, clean shutdown, working add config ([2da8cd4](https://github.com/prakharsharma13/ai-lelu/commit/2da8cd434282efc8da453dccd8a828ef780b4740))
* **mcp:** use the local engine's key and explain non-JSON engine responses ([f312f53](https://github.com/prakharsharma13/ai-lelu/commit/f312f53e1be0236a38ad61db0db2beebd175bbf8))
* **mcp:** wait for the engine's last audit events before exiting ([8c506e7](https://github.com/prakharsharma13/ai-lelu/commit/8c506e77a8ab2cbeeefdd8b319448c52dbed302d))
* resource values, starter policy gaps and hosted feature claims from the test report ([#432](https://github.com/prakharsharma13/ai-lelu/issues/432)) ([f5b3322](https://github.com/prakharsharma13/ai-lelu/commit/f5b3322b9714b00d016b73b7a05471d5eee7e76b))
* **security:** address dynamic peer-audit findings across audit, review queue, OAuth and deployment ([f02f2f5](https://github.com/prakharsharma13/ai-lelu/commit/f02f2f5b2061346e29a99d574039687d085636ed))
* **security:** implement role-separated credentials and authorization ([#127](https://github.com/prakharsharma13/ai-lelu/issues/127)) ([0501531](https://github.com/prakharsharma13/ai-lelu/commit/050153149dcc4e872377d0a4274f6d11339b72b9))
* ten open issues: reviewer queue, notifications, SDK waits and health, compose settings, VS Code setup and release checks ([#458](https://github.com/prakharsharma13/ai-lelu/issues/458)) ([31c6ed6](https://github.com/prakharsharma13/ai-lelu/commit/31c6ed6da87650851fbd0b894c343495b68f68e4))


### Documentation

* align docs and examples with current engine/SDK behavior ([#419](https://github.com/prakharsharma13/ai-lelu/issues/419)) ([#420](https://github.com/prakharsharma13/ai-lelu/issues/420)) ([f7c9295](https://github.com/prakharsharma13/ai-lelu/commit/f7c92959691fd58b67644d161ca5a83c17ef0dc2))
* **changelog:** add changelogs for lelu-mcp and the Claude Code plugin ([7cb92c8](https://github.com/prakharsharma13/ai-lelu/commit/7cb92c805343a77af96cc59d7e357570b67d15e7))
* fix first-use docs and examples from the Nauro pilot (round 1) ([3e1906f](https://github.com/prakharsharma13/ai-lelu/commit/3e1906fc68a20c9ef12335b772c511a83531ae95))
* **mcp:** add install buttons and a filesystem approval recipe ([#448](https://github.com/prakharsharma13/ai-lelu/issues/448)) ([6643276](https://github.com/prakharsharma13/ai-lelu/commit/66432760c57f67ecd2302f6ce887d62e214a3d34))
* **mcp:** describe the registry listing by what people search for ([#457](https://github.com/prakharsharma13/ai-lelu/issues/457)) ([e257a72](https://github.com/prakharsharma13/ai-lelu/commit/e257a7259ef9041668f9793b8b6523b3911b5bb0))


### Miscellaneous

* **deps-dev:** bump @types/node from 20.19.43 to 26.6.11 in /sdk/mcp ([#328](https://github.com/prakharsharma13/ai-lelu/issues/328)) ([d8dfbd6](https://github.com/prakharsharma13/ai-lelu/commit/d8dfbd6716aadc4254d1bab2d8ad1b848f0b2130))
* **deps-dev:** bump typescript from 5.9.3 to 7.0.2 in /sdk/mcp ([#366](https://github.com/prakharsharma13/ai-lelu/issues/366)) ([b425df7](https://github.com/prakharsharma13/ai-lelu/commit/b425df7708acc907f5d3d3d1955b5f8075a6a8c9))
* **deps-dev:** keep TypeScript 5.9 for lelu-mcp and lelu-openclaw ([#390](https://github.com/prakharsharma13/ai-lelu/issues/390)) ([2360e18](https://github.com/prakharsharma13/ai-lelu/commit/2360e18a829646e99930bebbfea0b9acb458d69e))
* **deps:** bump node from 20-alpine to 26-alpine in /sdk/mcp ([#296](https://github.com/prakharsharma13/ai-lelu/issues/296)) ([1da41b1](https://github.com/prakharsharma13/ai-lelu/commit/1da41b10e337912c0737f60adc51a32ffb186b4c))
* **deps:** bump the npm-minor-and-patch group across 2 directories with 14 updates ([#369](https://github.com/prakharsharma13/ai-lelu/issues/369)) ([b2af541](https://github.com/prakharsharma13/ai-lelu/commit/b2af541e55de75bc343bb1a5bf013e3617573c27))
* **npm:** repository URLs that match npm provenance ([3334d88](https://github.com/prakharsharma13/ai-lelu/commit/3334d88f09faf6b437b37495bdbfac61d3d19c75))
* **npm:** repository URLs that match npm provenance ([0fd12e1](https://github.com/prakharsharma13/ai-lelu/commit/0fd12e17127a36b1bfa537439d9089430d7d4d67))
* release main ([e7ab650](https://github.com/prakharsharma13/ai-lelu/commit/e7ab65097c9b1471bf378745e980e3e56d16f684))
* release main ([0ded5fe](https://github.com/prakharsharma13/ai-lelu/commit/0ded5fec75a8a39764fb9bd8f6c49a57e8061218))
* release main ([7e46f4d](https://github.com/prakharsharma13/ai-lelu/commit/7e46f4d685e602ef5862b640a208a8b99231db9b))
* release main ([e7eb762](https://github.com/prakharsharma13/ai-lelu/commit/e7eb76297bff0b022b52888080e1758ea5555de3))
* release main ([0b9855c](https://github.com/prakharsharma13/ai-lelu/commit/0b9855cf03a3abf727946a5a526a5bac52151543))
* release main ([700a3d0](https://github.com/prakharsharma13/ai-lelu/commit/700a3d09cd2b2aded2e9aedb9990805ad0242530))
* release main ([9110f8d](https://github.com/prakharsharma13/ai-lelu/commit/9110f8d07d65c0842b1d80833095ec9a28bb6086))
* release main ([a550504](https://github.com/prakharsharma13/ai-lelu/commit/a5505045d2d46d862b373c0cfb54eb99c1d4ba74))
* release main ([7525ffc](https://github.com/prakharsharma13/ai-lelu/commit/7525ffcd32533148cc80287067fb8ab069e87b6e))
* release main ([eb34e88](https://github.com/prakharsharma13/ai-lelu/commit/eb34e88db06535f4d6ba4ded83e87913fe928e58))
* release main ([#244](https://github.com/prakharsharma13/ai-lelu/issues/244)) ([702e1a9](https://github.com/prakharsharma13/ai-lelu/commit/702e1a932c9e7bb90295d3b674ce23a12ef77e2f))
* release main ([#275](https://github.com/prakharsharma13/ai-lelu/issues/275)) ([1ea3b33](https://github.com/prakharsharma13/ai-lelu/commit/1ea3b3323e6447684a5b90ba0b696e0123ed1bbf))
* release main ([#333](https://github.com/prakharsharma13/ai-lelu/issues/333)) ([71e99a5](https://github.com/prakharsharma13/ai-lelu/commit/71e99a53ee7c343ea35e1ec2580649420555e3f2))
* release main ([#337](https://github.com/prakharsharma13/ai-lelu/issues/337)) ([496fcce](https://github.com/prakharsharma13/ai-lelu/commit/496fcce08d6e9dd6d61767525a02cbcdfd295700))
* release main ([#338](https://github.com/prakharsharma13/ai-lelu/issues/338)) ([d329777](https://github.com/prakharsharma13/ai-lelu/commit/d329777786973e9827ed749ec476988022cbaf26))
* release main ([#391](https://github.com/prakharsharma13/ai-lelu/issues/391)) ([fbd949a](https://github.com/prakharsharma13/ai-lelu/commit/fbd949a63aa3e29db82c15ddfe2cb202464e514f))
* release main ([#449](https://github.com/prakharsharma13/ai-lelu/issues/449)) ([dbe2fc9](https://github.com/prakharsharma13/ai-lelu/commit/dbe2fc90852cb066f30c516a63131b768a29835c))
* release main ([#456](https://github.com/prakharsharma13/ai-lelu/issues/456)) ([1809b35](https://github.com/prakharsharma13/ai-lelu/commit/1809b35934fec9217c9cc37d1ec35f9acc6c686d))
</details>

<details><summary>lelu-openclaw: 0.1.8</summary>

## [0.1.8](https://github.com/prakharsharma13/ai-lelu/compare/lelu-openclaw-v0.1.7...lelu-openclaw-v0.1.8) (2026-12-18)


### Features

* **openclaw:** Lelu guard plugin for OpenClaw ([92dea2e](https://github.com/prakharsharma13/ai-lelu/commit/92dea2e558ff357a834ea7f57cc723c7cc32dc5b))


### Bug Fixes

* install.sh finds the engine release and verifies it; changelog cleanup ([b6bf7c6](https://github.com/prakharsharma13/ai-lelu/commit/b6bf7c6a63eb8ddea8babc13d70223f64747ccf2))
* **openclaw:** check bash/shell tools, fix the install command, add an icon ([25761a3](https://github.com/prakharsharma13/ai-lelu/commit/25761a30441274c26386e4e3b41d091f8040100f))
* **openclaw:** check bash/shell tools, fix the install command, add an icon ([1d72392](https://github.com/prakharsharma13/ai-lelu/commit/1d723921c07839721f0c8f5c961b3861f12b1d70))
* **openclaw:** use the current Lelu logo for the plugin icon ([d504276](https://github.com/prakharsharma13/ai-lelu/commit/d50427609d7206a566b4d06cfdd040ac6ef99960))
* **openclaw:** use the current Lelu logo for the plugin icon ([b1444c3](https://github.com/prakharsharma13/ai-lelu/commit/b1444c3cec4d874b7edbeece8ae1def44a640e3c))


### Documentation

* **changelog:** file shipped notes under their releases and drop doubled entries ([89ce782](https://github.com/prakharsharma13/ai-lelu/commit/89ce782c00fce3661c11c8b5a999a3764868fb2c))
* **openclaw:** install from ClawHub now that the plugin is listed there ([bbd1e24](https://github.com/prakharsharma13/ai-lelu/commit/bbd1e249b41a5862dbefec898103caaf9b45e126))
* **openclaw:** install from ClawHub now that the plugin is listed there ([039d3fc](https://github.com/prakharsharma13/ai-lelu/commit/039d3fcc0282d61c78b558789616fdde663bcd91))
* **openclaw:** mention OpenClaw's npm-source confirmation on install ([ae2fa55](https://github.com/prakharsharma13/ai-lelu/commit/ae2fa55e83c99bd47e786a193b08a1ad2de2848c))
* **openclaw:** mention OpenClaw's npm-source confirmation on install ([984089e](https://github.com/prakharsharma13/ai-lelu/commit/984089e6edcab1f3046605d334530421c3ddaf54))


### Miscellaneous

* **deps-dev:** bump @types/node in /sdk/openclaw ([#329](https://github.com/prakharsharma13/ai-lelu/issues/329)) ([8310763](https://github.com/prakharsharma13/ai-lelu/commit/831076377ac04b99fb898e6681770669d709992e))
* **deps-dev:** bump typescript from 5.9.3 to 7.0.2 in /sdk/openclaw ([#367](https://github.com/prakharsharma13/ai-lelu/issues/367)) ([acbdcf3](https://github.com/prakharsharma13/ai-lelu/commit/acbdcf3c467e9859372e874b314c26039c1c4510))
* **deps-dev:** keep TypeScript 5.9 for lelu-mcp and lelu-openclaw ([#390](https://github.com/prakharsharma13/ai-lelu/issues/390)) ([2360e18](https://github.com/prakharsharma13/ai-lelu/commit/2360e18a829646e99930bebbfea0b9acb458d69e))
* **deps:** bump the npm-minor-and-patch group across 2 directories with 14 updates ([#369](https://github.com/prakharsharma13/ai-lelu/issues/369)) ([b2af541](https://github.com/prakharsharma13/ai-lelu/commit/b2af541e55de75bc343bb1a5bf013e3617573c27))
* release main ([9110f8d](https://github.com/prakharsharma13/ai-lelu/commit/9110f8d07d65c0842b1d80833095ec9a28bb6086))
* release main ([a550504](https://github.com/prakharsharma13/ai-lelu/commit/a5505045d2d46d862b373c0cfb54eb99c1d4ba74))
* release main ([7525ffc](https://github.com/prakharsharma13/ai-lelu/commit/7525ffcd32533148cc80287067fb8ab069e87b6e))
* release main ([eb34e88](https://github.com/prakharsharma13/ai-lelu/commit/eb34e88db06535f4d6ba4ded83e87913fe928e58))
* release main ([9072621](https://github.com/prakharsharma13/ai-lelu/commit/9072621492e9aae41287aa2b14849961ddcc94a5))
* release main ([1140cd8](https://github.com/prakharsharma13/ai-lelu/commit/1140cd8d0f03466996541b3059a6ca68634cc24a))
* release main ([08ce27f](https://github.com/prakharsharma13/ai-lelu/commit/08ce27fb7a53964adfff34bc5211a220d852627f))
* release main ([6d3c9c5](https://github.com/prakharsharma13/ai-lelu/commit/6d3c9c5a9fce5ed50c3604db855a3be6452179fe))
* release main ([ab0958b](https://github.com/prakharsharma13/ai-lelu/commit/ab0958bd13628681de3b072b6e63120d0aa82a86))
* release main ([8071219](https://github.com/prakharsharma13/ai-lelu/commit/807121934949b22a50b9bfab1711a2b7d24650f1))
* release main ([#333](https://github.com/prakharsharma13/ai-lelu/issues/333)) ([71e99a5](https://github.com/prakharsharma13/ai-lelu/commit/71e99a53ee7c343ea35e1ec2580649420555e3f2))
* release main ([#338](https://github.com/prakharsharma13/ai-lelu/issues/338)) ([d329777](https://github.com/prakharsharma13/ai-lelu/commit/d329777786973e9827ed749ec476988022cbaf26))
* release main ([#391](https://github.com/prakharsharma13/ai-lelu/issues/391)) ([fbd949a](https://github.com/prakharsharma13/ai-lelu/commit/fbd949a63aa3e29db82c15ddfe2cb202464e514f))
</details>

---
This PR was generated with [Release Please](https://github.com/googleapis/release-please). See [documentation](https://github.com/googleapis/release-please#release-please).