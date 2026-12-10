# Descriptive Perspective and Cross-Level Consistency Protocol
# 記述視点と階層間整合性の規約

- Version / 版: v0.1.1
- Date / 日付: 2026-12-10
- Research author / 研究者: 水月凜々 (riri-ml3)
- Status / 状態: Provisional shared research methodology / 暫定共通研究方法論
- Scope / 適用範囲: Cross-disciplinary research program; initially applied to psychological generation / 学際的研究体系全体（心理生成原理に先行適用）
- Provisional location / 暫定配置: `methodology/descriptive_perspective_protocol.md` in `psychological-generation-theory` until a canonical shared location is identified / 共通仕様の原本の所在が確認されるまでの暫定配置
- Drafting and translation / 文書化・翻訳: AI-assisted / AI補助

## 1. Purpose | 目的

This protocol prevents unintended changes in a theory when statements are transferred between descriptive perspectives, domains, explanatory levels, or evidential statuses. It supplements, rather than replaces, existing research-management concepts: invariants, definition ledgers, two-layer specifications, mapping contracts, claims catalogs, falsification hooks, and update rules. It does not establish a new logical calculus or a natural law.

本規約は、記述視点、対象領域、説明階層または根拠の異なる命題を移行・比較する際に、理論が意図せず変質することを防ぐための方法論である。不変条件、定義台帳、二層仕様、写像契約、命題台帳、反証接点および更新則を補完するものであり、それらを上書きするものではない。新たな論理体系や自然法則を主張するものでもない。

Earlier research-management plans included definition preservation, regime specification and explicit mappings. Their canonical files have not been identified; reconciliation with the original specifications remains pending.

既存の研究管理構想には定義保存、適用領域の明示および写像の明示が含まれる。正式な原本の所在は未特定であり、原本との照合は未完了である。

## 2. Independent descriptive axes | 独立した記述軸

| Axis / 軸 | Meaning / 意味 |
|---|---|
| Perspective / 記述視点 | Observer-relative, structural/model-based, or another explicitly specified viewpoint / 観測者に相対的な視点、構造・モデル上の視点、その他の明示された視点 |
| Domain and explanatory level / 対象領域・説明階層 | Entity, process, function, or mechanism being described / 対象、現象、機能、機構など |
| Epistemic status / 認識論的状態 | Definition, assumption, hypothesis, conditional deduction, empirical finding, or open question / 定義、前提、仮説、条件付き帰結、経験的知見、未解決課題 |

A structural or meta-perspective is a specified mode of description, not a guarantee of epistemic superiority or direct access to ultimate observer-independent reality. An analytical level is not automatically an independently existing ontological level. These axes do not replace existing theory-specific layers.

メタ・構造視点とは指定された記述の視点であり、認識論的優位性や観測者を超越した究極的実在への直接アクセスを保証しない。分析上の階層を独立した実在層と同一視しない。上記の軸は個別理論の既存階層を置き換えない。

## 3. Normative requirements | 共通規約

| ID | Requirement / 規約 |
|---|---|
| DPC-01 | Explicitly distinguish observer-relative and meta-structural descriptions where relevant. / 関係する命題について観測者視点とメタ・構造視点を明示的に区別する。 |
| DPC-02 | Distinguish manifestation, experience, and the conditions or principles hypothesized to underlie generation. / 現象の顕現、経験、および生成条件・生成原理に関する仮説を区別する。 |
| DPC-03 | Do not infer contradiction, equivalence, reduction or integration across domains without justifying the comparison or bridge. / 異なる領域・視点間の矛盾、同値性、還元、統合を、比較条件または接続の正当化なしに結論しない。 |
| DPC-04 | State relevant changes in meaning, domain, subject, time, scale, quantification and evaluation criteria. / 命題に影響する意味、定義域、主体、時刻、尺度、量化、評価基準の変化を明示する。 |
| DPC-05 | Identify bridge assumptions, mappings or other justified relations, applicability, preservation conditions and inference limits. / 階層間推論の接続仮定、写像等の正当化された関係、適用範囲、保存条件、限界を明示する。 |
| DPC-06 | Record perspective, explanatory level and epistemic status independently; distinguish validity from empirical support. / 記述視点、説明階層、認識論的状態を独立して管理し、論理的妥当性と経験的支持を区別する。 |
| DPC-07 | Do not equate a meta-perspective with transcendence of epistemic limits. / メタ視点の設定を観測者の認識限界の超越と同一視しない。 |

DPC-03 does not assert universal compatibility. Once a justified interpretation or bridge is established, genuine contradictions must be investigated rather than dismissed as perspective differences.

DPC-03は異なる階層の命題が常に両立することを主張しない。正当化された解釈・接続条件の下で矛盾が判明した場合には、視点の差として退けず検討する。

## 4. Logical safeguards | 論理学による補助規則

These are methodological applications of established logic, not new axioms of nature. Formal implementation remains a future task.

以下は既存論理学を利用した方法論上の補助規則であり、新たな自然法則の公理ではない。形式的実装は今後の課題である。

### 4.1 Negation and relational counterparts | 否定と関係的対

A relational counterpart is not automatically logical negation. The pairing of propositions P and Q alone does not entail Q = ¬P, mutual exclusion, equal magnitude, cancellation, or simultaneity. Each additional property needs its own definition or justification.

関係的な対は、命題の論理的否定と自動的に同一になるものではない。命題P、Qが対をなすという関係のみから、Q = ¬P、相互排他性、等量性、相殺、同時性を導くことはできない。各性質には別個の定義または正当化が必要である。

Classical contradiction requires a proposition and its negation under the same relevant interpretation and conditions. Failure to observe a property is distinct from observation of its absence unless an appropriate detection rule justifies the inference.

古典論理上の矛盾を判定する際には、同一の関連する解釈・条件下での命題とその否定を比較する。ある性質が観測されなかったことと、その性質の不在が観測されたことも、検出規則によって推論が正当化されない限り区別する。

### 4.2 Typed domains | 型づけられた定義域

Use domain distinctions inspired by many-sorted logic and typing disciplines. A quantity or predicate defined in one domain must not be silently applied to another. Cross-domain relations can be explicitly defined; domain distinctions do not imply causal independence.

多ソート論理および型づけの考え方を参考に、定義域を区別する。ある領域に定義された量や述語を別の領域に暗黙に適用してはならない。領域間の関係は明示的に定義できる。定義域の区別は因果的独立を意味しない。

### 4.3 Context | 文脈

Specify the relevant observer, system boundary, time, scale and interpretation. The same expression can convey different propositions in different contexts. Record context shifts rather than silently substituting them.

関連する観測者、システム境界、時刻、尺度および解釈を指定する。同一表現が異なる文脈で異なる命題を表す場合がある。文脈の移動は暗黙の置換をせず記録する。

### 4.4 Consequence and countermodels | 帰結と反モデル

For an intended deductive inference, let Γ be the premises and C the conclusion. Under a specified semantics, Γ ⊨ C means that C holds in every model satisfying Γ. A countermodel satisfying Γ but not C invalidates the claimed entailment. A valid deduction does not establish that its premises describe nature. Check premise satisfiability; do not use inconsistent premises as substantive support for arbitrary conclusions.

演繹を意図する場合、Γを明示した前提集合、Cを結論とする。指定された意味論の下でΓ ⊨ Cとは、Γを満たすすべてのモデルでCが成立することを意味する。Γを満たしCを満たさない反モデルがあれば、その帰結関係は成立しない。演繹の妥当性は前提が自然界に適合することを保証しない。前提の充足可能性を確認し、矛盾した前提集合を任意の結論の実質的根拠として利用してはならない。

### 4.5 Bridge inference | 接続推論

Distinguish correspondence, analogy, causal hypothesis, mathematical mapping and demonstrated equivalence. When applicable, record deductions conditional on premises and bridge assumptions. A mapping alone does not establish causation, invertibility, preservation of all properties, or empirical equivalence.

階層間推論では、対応、類推、因果仮説、数学的写像および証明された同値性を区別する。必要に応じて前提と接続仮定からの条件付き帰結として記録する。写像の存在のみから因果、可逆性、全性質の保存、経験的同値性は導かれない。

## 5. Mathematical safeguards | 数学的補助規約

These requirements supplement DPC-01–DPC-07 and the logical safeguards. They specify checks when mathematical descriptions are used, not a commitment to a particular state space, metric, or physical ontology.

以下の規約はDPC-01〜DPC-07および論理学上の補助規則を補完する。数学的記述を使用する際の検査条件であり、特定の状態空間・距離・物理的存在論の採用を要求するものではない。

| ID | Requirement / 規約 |
|---|---|
| DPC-M01 | Distinguish a change of representation from a change in the modeled object. / 表現の変換と対象そのものの変化を区別する。 |
| DPC-M02 | Do not infer structural, statistical or causal independence from analytical separation or mathematical orthogonality alone. / 分析上の分離または数学的直交性のみから構造的・統計的・因果的独立性を導かない。 |
| DPC-M03 | Specify the domain, codomain, assumptions and applicability of a cross-level map. / 階層間写像の定義域・終域・前提・適用条件を明示する。 |
| DPC-M04 | Identify preserved and lost distinctions, injectivity, and the scope of possible reconstruction. / 写像によって保持・喪失する区別、単射性および復元可能性の範囲を明示する。 |
| DPC-M05 | Specify the properties or invariants claimed to be preserved and justify preservation under the stated transformations. / 保存されると主張する性質・不変量を明示し、指定した変換に対する保存を正当化する。 |
| DPC-M06 | Where applicable, check consistency between specified mapping paths, including commutativity, approximation error and counterexamples. / 適用可能な場合、指定した写像経路間の整合性を可換性・近似誤差・反例等によって検査する。 |

### 5.1 Representation, projection and decomposition | 表現変換・射影・分解

An invertible change of basis describes the same vector using different coordinates. A non-injective observation map may discard distinctions. A projection need not be orthogonal; orthogonal decomposition requires an appropriate inner-product space and specified subspaces. No orthogonality or additive decomposition of disciplines is presumed. A representation change is not in itself a temporal reversal or a physical process.

可逆的な基底変換は同一のベクトルを異なる座標で記述する。非単射の観測写像は状態間の区別を失い得る。射影は必ずしも直交射影ではなく、直交分解には適切な内積空間と部分空間の指定が必要である。学問領域間の直交性や加法的分解を前提としない。表現変換それ自体は時間の逆行や物理過程を意味しない。

### 5.2 General mappings and reconstruction | 一般写像と復元

Let $X$ be an explicitly specified model domain and $Y_i$ a descriptive domain. A deterministic observation or description map may be written $f_i:X\to Y_i$. If the observation is stochastic, use a suitable conditional distribution or other specified relation instead. The choice of $X$ does not establish access to complete information or ultimate reality.

$X$を明示的に指定されたモデルの定義域、$Y_i$を記述領域とする。決定論的な観測・記述写像は$f_i:X\to Y_i$と表せる。観測が確率的である場合は適切な条件付き分布等を別途指定する。$X$の設定は完全情報や究極的実在へのアクセスを意味しない。

If $x_1\ne x_2$ but $f_i(x_1)=f_i(x_2)$, the observation alone does not distinguish those states. This is a conditional mathematical consequence of the specified mapping, not proof of any particular physical or psychological theory. Additional measurements, assumptions or constraints may permit reconstruction on a restricted domain.

$x_1\ne x_2$かつ$f_i(x_1)=f_i(x_2)$である場合、その観測値単独では両状態を識別できない。これは指定した写像に基づく条件付きの数学的帰結であり、個別の物理的・心理的理論を証明するものではない。追加観測、仮定、制約により制限された定義域で復元が可能になる場合がある。

Coarse-graining and inverse-problem analysis may be used to examine such losses of distinction and the conditions of inference. They do not by themselves establish that any observer or discipline realizes the proposed mapping.

粗視化と逆問題の分析は、このような区別の喪失や推定の成立条件を検討するために使用できる。それだけで実際の観測者や学問領域が提案された写像を実現しているとはいえない。

### 5.3 Cross-level path consistency | 階層間の写像経路整合性

For maps $F:X\to X'$, $G:Y\to Y'$, $\pi_1:X\to Y$ and $\pi_2:X'\to Y'$, a possible consistency test is

$
\pi_2\circ F = G\circ\pi_1.
$

This equality must be justified on a specified domain; it is not a universal requirement. It is relevant when both routes are intended to represent the same target and operation. If approximate consistency is intended, define a suitable discrepancy measure, tolerance and applicable regime in advance. Failure of commutativity can reveal an inadequate mapping, missing state variables, or a genuinely different operation; it does not uniquely identify the cause.

上記の写像に対し、二経路の一致を整合性検査の候補とする。この等式は指定した定義域で正当化されるべきものであり、普遍的な要求ではない。両経路が同一の終域・操作を記述する意図を持つ場合に適用する。近似的な整合性を扱う場合は、適切な乖離尺度・許容範囲・適用領域を事前に指定する。非可換性は写像の不備、状態変数の欠落、あるいは実際に異なる操作を示す場合があるが、その原因を一意には特定しない。

For example, if two source states share the same $\pi_1$ value but their $\pi_2\circ F$ values differ, no deterministic $G$ on that observed state alone can satisfy the equality for both states. This offers a counterexample-based check for insufficient state descriptions.

例えば二つの始域状態が同一の$\pi_1$の値を持つ一方、$\pi_2\circ F$の値が異なる場合、当該観測状態のみを入力とする決定論的な$G$は両状態について等式を満たせない。これは状態記述の不十分さを反例によって検査する方法である。

### 5.4 Model-specific techniques | 個別モデルに依存する手法

Factorization, additive or multiplicative models, partial differentiation and interaction analysis are optional methods for studying generation or sensitivity once variables and model assumptions are defined. A product form imposes conditions not implied by the mere existence of multiple factors. A partial derivative describes sensitivity under the model's specified fixed conditions, not empirical causality by itself. These techniques are not mandatory components of the common protocol.

因数分解、加法・乗法モデル、偏微分および相互作用分析は、変数とモデルの前提を定義した後に生成・感度を調べるための選択的手法である。積形式は複数要因の存在だけからは導かれない条件を課す。偏微分はモデルで指定した固定条件下の感度を記述するものであり、それ単独で経験的因果性を示さない。これらは共通規約の必須構成要素ではない。

## 6. Minimal claim record | 最小命題記録

For substantive cross-level claims, record the following fields. / 重要な階層間命題について次の項目を記録する。

| Field / 項目 | Description / 内容 |
|---|---|
| Claim ID and wording / 命題ID・記述 | Exact proposition and references to definitions / 命題および既存定義への参照 |
| Context and domain / 文脈・定義域 | Subject, system boundary, time/scale, interpretation / 主体、境界、時刻・尺度、解釈 |
| Perspective and level / 視点・階層 | Descriptive perspective and explanatory target / 記述視点・説明対象 |
| Status / 状態 | Definition, premise, hypothesis, deduction, evidence, open question / 定義、前提、仮説、帰結、知見、未解決 |
| Bridge / 接続 | Source and target domains, assumptions, justified relation, limits / 始域・終域、前提、正当化された関係、限界 |
| Preservation and loss / 保存・喪失 | Preserved properties, lost distinctions, reversibility or reconstruction limits, where applicable / 保存性質、失われる区別、可逆性・復元限界（該当時） |
| Check / 検査 | Counterexamples, countermodels, empirical discriminators as applicable / 該当する反例・反モデル・経験的識別条件 |
| Provenance / 来歴 | Source and version, changes, unresolved issues / 出典・版・変更・未確定点 |

Mark unestablished bridges as pending; do not silently supply missing definitions.

未確立の接続は未確定と明示し、不足した定義を暗黙に補完してはならない。

## 7. Examples | 適用例

A material system may be macroscopically stationary while its microscopic components are in motion. These descriptions are not direct logical negations: their predicates and scales differ. Compatibility depends on the specified model and aggregation conditions. This does not establish equivalence with psychological or social systems.

ある物質系は、巨視的な状態を維持しながら微視的な構成要素が運動している場合がある。両記述は述語および尺度が異なるため、直接の論理的否定ではない。その両立性は指定されたモデルおよび集約条件に依存する。この例は心理系・社会系との同値性を証明するものではない。

A report of mixed emotions is a statement about experience. It neither establishes nor, by itself, refutes an additional hypothesis about their underlying relational structure. A testable bridge must specify observations that distinguish the proposed structure from alternatives.

混合感情の報告は経験についての命題であり、その背後の関係構造に関する追加仮説を単独で証明も反証もしない。検証可能な接続では、提案された構造と代替モデルを識別する経験的観測を指定する必要がある。

## 8. Revision and application | 更新・適用

- Apply this protocol to psychological generation and related work before publication; do not require completion of every foundational theory. / 心理生成原理および関連研究の公開前監査に適用する。すべての基礎理論の完成を前提としない。
- Preserve existing definitions and explicit uncertainties; record discrepancies rather than silently rewriting Core. / 既存定義と明示された不確実性を維持し、Coreを暗黙に書き換えず相違を記録する。
- Reconcile this provisional document with existing shared specifications when their canonical source is identified. Maintain one canonical version and reference it from other documents. / 既存共通仕様の原本が特定された段階で本暫定文書との整合性を監査する。原本を一箇所で維持し、他文書から参照する。
- This version is a prose audit specification, not a machine-verified formal system. No formal proof or empirical validation is claimed. / 本版は文章による監査仕様であり、機械検証済みの形式体系ではない。形式的証明や経験的妥当性を主張しない。

## 9. Methodological references | 方法論上の参考資料

These scholarly reference articles support methodological distinctions, not the truth of particular hypotheses in the research program. / 以下は方法論上の区別を参照するための学術的参考資料であり、個別の研究仮説の正しさを支持する証拠として扱わない。

- Stanford Encyclopedia of Philosophy, [Many-Sorted Logic](https://plato.stanford.edu/entries/logic-many-sorted/).
- Stanford Encyclopedia of Philosophy, [Logical Consequence](https://plato.stanford.edu/entries/logical-consequence/).
- Stanford Encyclopedia of Philosophy, [Model Theory](https://plato.stanford.edu/entries/model-theory/).
- Stanford Encyclopedia of Philosophy, [Indexicals](https://plato.stanford.edu/entries/indexicals/).
- Stanford Encyclopedia of Philosophy, [Mechanisms in Science](https://plato.stanford.edu/entries/science-mechanisms/).
- Stanford Encyclopedia of Philosophy, [Intertheory Relations in Physics](https://plato.stanford.edu/archives/fall2025/entries/physics-interrelate/).

Reference access / 参照日: 2026-12-10 (reference entries identified; full primary-source audit pending / 参考項目を確認。原著の全文監査は未実施).

## 10. Rights and record | 権利・記録

Copyright © 2026 水月凜々 (riri-ml3), to the extent applicable. No general license is granted by this document. Lawful quotation, statutory exceptions and applicable platform terms remain unaffected. No exclusive claim is made to established logic, scientific facts, abstract ideas or independent research.

適用される範囲において権利を留保する。本文書は包括的な利用許諾を付与しない。適法な引用、法令上の例外および適用されるプラットフォーム規約を妨げない。既存論理学、科学的事実、抽象的アイデアおよび独立した研究に対する排他的権利は主張しない。

v0.1 (unpublished draft / 未公開草案): Initial provisional specification; adds logical safeguards and a minimal claim record to the previously agreed descriptive-perspective requirements. / 初版。合意済みの記述視点規約に論理学上の補助規則および最小命題記録を追加した暫定仕様である。

v0.1.1: First public version; adds DPC-M01–DPC-M06 and mathematical safeguards, preserving the original DPC-01–DPC-07. / 初回公開版。DPC-01〜DPC-07を維持し、DPC-M01〜DPC-M06および数学的補助規約を追加した。
