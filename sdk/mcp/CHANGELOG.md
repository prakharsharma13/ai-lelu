# Changelog

## [0.2.0](https://github.com/prakharsharma13/ai-lelu/compare/lelu-mcp-v0.1.9...lelu-mcp-v0.2.0) (2026-12-18)


### ⚠ BREAKING CHANGES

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

## [0.1.9](https://github.com/Lelu-ai/lelu/compare/lelu-mcp-v0.1.8...lelu-mcp-v0.1.9) (2026-12-17)


### Bug Fixes

* **mcp:** authorize resources/read before forwarding it ([a643610](https://github.com/Lelu-ai/lelu/commit/a643610e748714d52716b0c9650f1b0c93cf97af))
* **mcp:** escape default-deny reason so Windows paths load ([#455](https://github.com/Lelu-ai/lelu/issues/455)) ([1299dac](https://github.com/Lelu-ai/lelu/commit/1299dac43348b1d5f069aa114b20f494961c0f03)), closes [#454](https://github.com/Lelu-ai/lelu/issues/454)


### Documentation

* align docs and examples with current engine/SDK behavior ([#419](https://github.com/Lelu-ai/lelu/issues/419)) ([#420](https://github.com/Lelu-ai/lelu/issues/420)) ([f7c9295](https://github.com/Lelu-ai/lelu/commit/f7c92959691fd58b67644d161ca5a83c17ef0dc2))
* **mcp:** describe the registry listing by what people search for ([#457](https://github.com/Lelu-ai/lelu/issues/457)) ([e257a72](https://github.com/Lelu-ai/lelu/commit/e257a7259ef9041668f9793b8b6523b3911b5bb0))

## [0.1.8](https://github.com/Lelu-ai/lelu/compare/lelu-mcp-v0.1.7...lelu-mcp-v0.1.8) (2026-12-17)


### Documentation

* **mcp:** add install buttons and a filesystem approval recipe ([#448](https://github.com/Lelu-ai/lelu/issues/448)) ([6643276](https://github.com/Lelu-ai/lelu/commit/66432760c57f67ecd2302f6ce887d62e214a3d34))

## [0.1.7](https://github.com/Lelu-ai/lelu/compare/lelu-mcp-v0.1.6...lelu-mcp-v0.1.7) (2026-12-16)


### Bug Fixes

* **mcp:** answer the client while the engine downloads, and recover when it dies ([#424](https://github.com/Lelu-ai/lelu/issues/424)) ([bfb2552](https://github.com/Lelu-ai/lelu/commit/bfb25527c10dd7438a8a7011e73a91c9c2307242))
* resource values, starter policy gaps and hosted feature claims from the test report ([#432](https://github.com/Lelu-ai/lelu/issues/432)) ([f5b3322](https://github.com/Lelu-ai/lelu/commit/f5b3322b9714b00d016b73b7a05471d5eee7e76b))


### Miscellaneous

* **deps-dev:** keep TypeScript 5.9 for lelu-mcp and lelu-openclaw ([#390](https://github.com/Lelu-ai/lelu/issues/390)) ([2360e18](https://github.com/Lelu-ai/lelu/commit/2360e18a829646e99930bebbfea0b9acb458d69e))

## [0.1.6](https://github.com/Lelu-ai/lelu/compare/lelu-mcp-v0.1.5...lelu-mcp-v0.1.6) (2026-12-13)


### Miscellaneous

* **deps-dev:** bump typescript from 5.9.3 to 7.0.2 in /sdk/mcp ([#366](https://github.com/Lelu-ai/lelu/issues/366)) ([b425df7](https://github.com/Lelu-ai/lelu/commit/b425df7708acc907f5d3d3d1955b5f8075a6a8c9))
* **deps:** bump the npm-minor-and-patch group across 2 directories with 14 updates ([#369](https://github.com/Lelu-ai/lelu/issues/369)) ([b2af541](https://github.com/Lelu-ai/lelu/commit/b2af541e55de75bc343bb1a5bf013e3617573c27))

## [0.1.5](https://github.com/Lelu-ai/lelu/compare/lelu-mcp-v0.1.4...lelu-mcp-v0.1.5) (2026-12-11)


### Features

* **mcp:** add --audit-file to write the local engine's audit log to a file ([#334](https://github.com/Lelu-ai/lelu/issues/334)) ([7fe9e02](https://github.com/Lelu-ai/lelu/commit/7fe9e02990b2354c1e7ef655be4885ac6b58e673))

## [0.1.4](https://github.com/Lelu-ai/lelu/compare/lelu-mcp-v0.1.3...lelu-mcp-v0.1.4) (2026-12-11)


### Features

* **mcp:** inject vault credentials at execution time in proxy ([#229](https://github.com/Lelu-ai/lelu/issues/229)) ([#282](https://github.com/Lelu-ai/lelu/issues/282)) ([9c7e7d5](https://github.com/Lelu-ai/lelu/commit/9c7e7d539187dd593c3e5d5669f9b3b90fbc739d))


### Miscellaneous

* **deps-dev:** bump @types/node from 20.19.43 to 26.6.11 in /sdk/mcp ([#328](https://github.com/Lelu-ai/lelu/issues/328)) ([d8dfbd6](https://github.com/Lelu-ai/lelu/commit/d8dfbd6716aadc4254d1bab2d8ad1b848f0b2130))
* **deps:** bump node from 20-alpine to 26-alpine in /sdk/mcp ([#296](https://github.com/Lelu-ai/lelu/issues/296)) ([1da41b1](https://github.com/Lelu-ai/lelu/commit/1da41b10e337912c0737f60adc51a32ffb186b4c))

## [0.1.3](https://github.com/Lelu-ai/lelu/compare/lelu-mcp-v0.1.2...lelu-mcp-v0.1.3) (2026-12-09)


### Features

* **mcp:** filter always-denied tools from tools/list ([#263](https://github.com/Lelu-ai/lelu/issues/263)) ([#271](https://github.com/Lelu-ai/lelu/issues/271)) ([63d5173](https://github.com/Lelu-ai/lelu/commit/63d5173f89d17fa68b46dc990fd2b027418cba43))
* **mcp:** let the reviewer secret stay off the agent's machine ([#220](https://github.com/Lelu-ai/lelu/issues/220)) ([#285](https://github.com/Lelu-ai/lelu/issues/285)) ([6c45aaa](https://github.com/Lelu-ai/lelu/commit/6c45aaa2e0417ba30294b26027fb0993ec8ffd4b))
* **policy:** add except lists to rule patterns ([#224](https://github.com/Lelu-ai/lelu/issues/224)) ([#286](https://github.com/Lelu-ai/lelu/issues/286)) ([d9cdff1](https://github.com/Lelu-ai/lelu/commit/d9cdff1ac4ceb677cd81c27bc462dc2f9122bb3e))


### Bug Fixes

* bind the actor to the credential, and stop first-run review noise ([#128](https://github.com/Lelu-ai/lelu/issues/128), [#273](https://github.com/Lelu-ai/lelu/issues/273)) ([#274](https://github.com/Lelu-ai/lelu/issues/274)) ([8669b41](https://github.com/Lelu-ai/lelu/commit/8669b410d93d03f203cd5339dca762e7ab7deba2))
* **engine:** give anonymous /healthz callers liveness only ([#82](https://github.com/Lelu-ai/lelu/issues/82)) ([#284](https://github.com/Lelu-ai/lelu/issues/284)) ([f0a5852](https://github.com/Lelu-ai/lelu/commit/f0a5852c7a5123002615b39e69a0f47612a0d308))

## [0.1.2](https://github.com/Lelu-ai/lelu/compare/lelu-mcp-v0.1.1...lelu-mcp-v0.1.2) (2026-12-07)


### Features

* **mcp:** provision separate admin/reviewer/agent keys and scope MCP to agent credential ([1cf3811](https://github.com/Lelu-ai/lelu/commit/1cf3811d02a842a502ec868923335400f74f2e74))


### Bug Fixes

* **mcp:** use the local engine's key and explain non-JSON engine responses ([f312f53](https://github.com/Lelu-ai/lelu/commit/f312f53e1be0236a38ad61db0db2beebd175bbf8))
* **mcp:** wait for the engine's last audit events before exiting ([8c506e7](https://github.com/Lelu-ai/lelu/commit/8c506e77a8ab2cbeeefdd8b319448c52dbed302d))
* **security:** implement role-separated credentials and authorization ([#127](https://github.com/Lelu-ai/lelu/issues/127)) ([0501531](https://github.com/Lelu-ai/lelu/commit/050153149dcc4e872377d0a4274f6d11339b72b9))

## [0.1.1](https://github.com/Lelu-ai/lelu/compare/lelu-mcp-v0.1.0...lelu-mcp-v0.1.1) (2026-12-05)


### Features

* **mcp:** add `lelu-mcp proxy`, an enforcing proxy in front of any MCP server ([2e06993](https://github.com/Lelu-ai/lelu/commit/2e06993c3aa76c6acfcf41eb192a425c98a96073))
* **mcp:** gzipped engine downloads, proxy support, Node 20 minimum ([bd9f1f4](https://github.com/Lelu-ai/lelu/commit/bd9f1f47bfcb2dfe2f6ad1dac548a62ec3e47cd2))
* **mcp:** proxy remote MCP servers over HTTP (--url) ([5f9a992](https://github.com/Lelu-ai/lelu/commit/5f9a9925b0adfd9ea22a55a44103862932cf52f8))
* **mcp:** report output-scan taint to the engine ([bcdb8dd](https://github.com/Lelu-ai/lelu/commit/bcdb8dd66c9aff2880d8ac35249f1515008f5833)), closes [#216](https://github.com/Lelu-ai/lelu/issues/216)
* **mcp:** retry failed taint reports to the engine ([0b396cf](https://github.com/Lelu-ai/lelu/commit/0b396cf46c3379f1e971146c12d8da24cca11969)), closes [#216](https://github.com/Lelu-ai/lelu/issues/216)


### Bug Fixes

* **deps:** update cross-spawn to 7.1.2 (CVE-2026-137199) ([cfbbf60](https://github.com/Lelu-ai/lelu/commit/cfbbf6041f39b353c306c3007dccdf34201c9397))
* **engine:** show reviewers the arguments an approval is bound to ([022955b](https://github.com/Lelu-ai/lelu/commit/022955ba4357ed90787caff7bf32fae43b4e7fcc))
* **infra:** correct GCP, AWS and Helm deploy configs and docs ([38fd97e](https://github.com/Lelu-ai/lelu/commit/38fd97e9ae453674b5d126019020bdb5b6c6e7b6))
* **mcp:** explain GitHub rate limits and accept GITHUB_TOKEN ([ecaf368](https://github.com/Lelu-ai/lelu/commit/ecaf3682d06efbb132a573eb9784595fdc6ae5c9))
* **mcp:** generate a reviewer key in `lelu-mcp start` and document it ([b1a6267](https://github.com/Lelu-ai/lelu/commit/b1a6267e5d9838659864aa64c76c0e818c7a35a6))
* **mcp:** relay each local engine line whole in lelu-mcp start ([7b41323](https://github.com/Lelu-ai/lelu/commit/7b4132315969c0e8e7d2519e5d1d506b4122f6a9)), closes [#196](https://github.com/Lelu-ai/lelu/issues/196)
* **mcp:** screen tool lists, tool outputs and server instructions in the proxy ([a2be437](https://github.com/Lelu-ai/lelu/commit/a2be4375b264246483fd099cc0c8776bca56e24d))

## [0.1.0](https://github.com/Lelu-ai/lelu/compare/lelu-mcp-v0.0.38...lelu-mcp-v0.1.0) (2026-12-01)


### ⚠ BREAKING CHANGES

* **engine:** allowed is false for compute redirects and for read_only downgrades of non-read actions. Set LELU_LEGACY_COMPUTE=true on the engine for the old compute behaviour.

### Bug Fixes

* **engine:** return allowed:false for read-only writes and compute redirects ([6ca2aa1](https://github.com/Lelu-ai/lelu/commit/6ca2aa149bec958d7efc037c552a245ffdc43409)), closes [#114](https://github.com/Lelu-ai/lelu/issues/114) [#115](https://github.com/Lelu-ai/lelu/issues/115)

## [0.0.38](https://github.com/Lelu-ai/lelu/compare/lelu-mcp-v0.0.37...lelu-mcp-v0.0.38) (2026-11-28)


### Miscellaneous

* **npm:** repository URLs that match npm provenance ([0fd12e1](https://github.com/Lelu-ai/lelu/commit/0fd12e17127a36b1bfa537439d9089430d7d4d67))

## [0.0.37](https://github.com/Lelu-ai/lelu/compare/lelu-mcp-v0.0.36...lelu-mcp-v0.0.37) (2026-11-28)


### Bug Fixes

* install.sh finds the engine release and verifies it; changelog cleanup ([b6bf7c6](https://github.com/Lelu-ai/lelu/commit/b6bf7c6a63eb8ddea8babc13d70223f64747ccf2))
* **mcp:** accept token_id in lelu_revoke_token ([1fadd05](https://github.com/Lelu-ai/lelu/commit/1fadd0569974c5a2e075ac8800b24ecd14352e79))
* **mcp:** exit instead of falling back to localhost:8082 ([43c1e60](https://github.com/Lelu-ai/lelu/commit/43c1e609dd8178117ae245338ec3fa91717add62))
* **mcp:** give the local engine its own signing and vault keys ([e690a6c](https://github.com/Lelu-ai/lelu/commit/e690a6ce0c01018e4cb2a577ac6f29d4ce772bdb))
* **mcp:** make add --cursor / --open-code print a working stdio config ([41f9a75](https://github.com/Lelu-ai/lelu/commit/41f9a759c9c67ec7e5a7e2445a42c4d3fdfb337e))
* **mcp:** shut down when the stdio client closes stdin ([febc4c7](https://github.com/Lelu-ai/lelu/commit/febc4c77194c9f790bc717578f2f80cdbc9efdd0))
* **mcp:** upgrade the cached engine and report which version runs ([34e79cc](https://github.com/Lelu-ai/lelu/commit/34e79cca7eeba1125a96a3ad59bb1b1df43c4809))
* **mcp:** upgrade the cached engine, own signing key, clean shutdown, working add config ([2da8cd4](https://github.com/Lelu-ai/lelu/commit/2da8cd434282efc8da453dccd8a828ef780b4740))


### Documentation

* **changelog:** add changelogs for lelu-mcp and the Claude Code plugin ([7cb92c8](https://github.com/Lelu-ai/lelu/commit/7cb92c805343a77af96cc59d7e357570b67d15e7))


### Miscellaneous

* release main ([eb34e88](https://github.com/Lelu-ai/lelu/commit/eb34e88db06535f4d6ba4ded83e87913fe928e58))

## [0.0.36](https://github.com/Lelu-ai/lelu/releases/tag/lelu-mcp-v0.0.36) (2026-11-22)


### Bug Fixes

* **Install works again and keeps working.** `npx lelu-mcp start` downloads the newest engine release that actually has a binary for your platform and a `SHA256SUMS.txt`, instead of failing on a release whose files are missing (engine-v0.3.0 was published empty). ([cf3faf7](https://github.com/Lelu-ai/lelu/commit/cf3faf7fb5d4fd92dcfb7181f36a3bb60b6e1134))
* **Resumable, patient download.** A dropped or stalled connection resumes where it stopped (HTTP Range), with progress shown in 10% steps and retries that ride out about 1.5 minutes of outage. The binary is still checksum-verified before it is written. ([cf3faf7](https://github.com/Lelu-ai/lelu/commit/cf3faf7fb5d4fd92dcfb7181f36a3bb60b6e1134), [af1e26b](https://github.com/Lelu-ai/lelu/commit/af1e26b59a6c0700a9007135c73a399fb441aae2))
* **No more silent failure.** If no engine can be started and none is running on `localhost:8082`, lelu-mcp exits with the reason instead of serving tools with nothing behind them. ([cf3faf7](https://github.com/Lelu-ai/lelu/commit/cf3faf7fb5d4fd92dcfb7181f36a3bb60b6e1134))
* **`lelu_get_review` takes `review_id`**, the same name `lelu_agent_authorize` returns and its own description uses. It previously required `reviewId`, so passing the value straight back failed. ([af1e26b](https://github.com/Lelu-ai/lelu/commit/af1e26b59a6c0700a9007135c73a399fb441aae2))
* **Dependencies:** zod 4.6.7 and @modelcontextprotocol/sdk 1.32.2. `npm audit --omit=dev` is clean. ([af1e26b](https://github.com/Lelu-ai/lelu/commit/af1e26b59a6c0700a9007135c73a399fb441aae2))

From this release on, lelu-mcp is released and published automatically with release-please.
