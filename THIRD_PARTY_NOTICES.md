# Third-party notices

RuleMesh is a modified downstream version of [SukkaW/Surge](https://github.com/SukkaW/Surge), initially adopted from commit `6172daf80ac3f9a1d2dbdb9ad6b559554aa8ac62`. The upstream project and this combined work are distributed under GNU AGPL-3.0. Copyright and modification notices are recorded in `NOTICE`.

## SukkaW/Surge rules and build implementation

Author: Sukka and SukkaW/Surge contributors.

RuleMesh retains and modifies the upstream build implementation, source rules, multi-client writers, modules, mock responses, generated-directory site, and publication workflow. The full AGPL-3.0 text is the repository `LICENSE`; a preserved reference copy is in `licenses/Sukka-AGPL-3.0.txt`.

## MetaCubeX service-domain data

The additional service categories are synchronized from MetaCubeX/meta-rules-dat and pinned by `sources/registry.json`, which is the authoritative current revision. MetaCubeX declares GNU GPL version 3; the selected data also traces to v2fly/domain-list-community, which is MIT licensed. Reference license texts are preserved in `licenses/MetaCubeX-GPL-3.0.txt` and `licenses/v2fly-MIT.txt`.

The domestic domain set combines Sukka rules with MetaCubeX `geo/geosite/cn.list`. The per-file revision in the registry takes precedence over the shared revision when present. RuleMesh preserves exact and suffix scope, applies reviewed overrides, and removes redundant descendants within the merged set. The v2fly CN and Douyin lists are also used as research samples. The OpenAI and Netflix service hostname patterns are adapted from v2fly/domain-list-community commit `6b562c47662274fd1c274e0ff6add469d31e3d14` under the MIT license (see `licenses/v2fly-MIT.txt`).

The imported categories were normalized into `Source/domainset`, `Source/non_ip`, and `Source/ip` and are processed by the inherited SukkaW/Surge pipeline. The manually pinned China IPv4/IPv6 snapshot from `geo/geoip/cn.list` is recorded separately in `sources/maintained.json` and normalized into resolve-allowed IP rules. File headers link back to the provenance and license records.

## Official network facts

Selected Telegram, Anthropic, OpenAI and GitHub network facts originate from their official published documentation and public data feeds. RuleMesh records them as routing facts and does not claim ownership of the providers' documentation or replace their terms.

Fixed network snapshots and manual sources are recorded in `sources/maintained.json`. The ChatGPT Voice list is fetched at build time from https://openai.com/chatgpt-voice.json and recorded in the artifact manifest. Service corrections cite their evidence in `sources/overrides.json`. These facts are kept separate from repositories used only as design references.

## Dependencies

The inherited build uses `hntrie`, `fast-cidr-tools`, and the other packages pinned by `pnpm-lock.yaml`. Their package metadata and license files remain authoritative. Reference MIT texts for `hntrie` and `fast-cidr-tools` are preserved in `licenses/`.
