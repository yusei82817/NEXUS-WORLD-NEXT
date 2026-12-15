# NEXUS-WORLD-NEXT
# NEXUS WORLD
### Dedicated VR Device Development Project

<br>

> **「現実と仮想世界を、より自然につなぐ。」**

NEXUS WORLDにおける操作性・没入感の向上を目的とした、専用ウェアラブルデバイスの開発構想。

---

## 1. Project Overview

NEXUS WORLDでは、従来のPC・スマートフォンによる操作に加え、VR・ARデバイスを利用した新しい体験を目指す。

本プロジェクトでは、身体の動きと仮想空間を連動させる専用デバイスの開発を検討する。

<br>

## 2. Device Development

### ① VR Boots（Foot Device）

足の動作検出および触覚フィードバックを担当するデバイス。

**Planned Features**
- 足の位置・向きの検出
- 歩行・走行動作の認識
- 足裏への振動フィードバック
- 圧力検出
- 仮想地面に応じた触覚演出

※温度制御は現段階では対象外。

<br>

### ② VR Controller（Hand Device）

手の動作検出および仮想空間内の操作を担当するデバイス。

**Planned Features**
- 手の位置・向きの検出
- 仮想オブジェクトの操作
- 道具・アイテムの使用
- ボタン入力
- 触覚フィードバック

<br>

### ③ VR Glasses（Visual Device）

仮想空間の映像表示を担当するデバイス。

**Planned Features**
- 3D映像表示
- 頭部追跡
- 空間オーディオ
- 視線追跡（対応機器の場合）

<br>

## 3. Supported Platforms

将来的な対応プラットフォームとして、以下を想定する。

| Platform | Status |
|---|---|
| PC | 開発対象 |
| Smartphone | 開発対象 |
| AR Glasses | 将来対応 |
| VR Headset | 将来対応 |
| Contact Lens Display | 長期構想 |

<br>

## 4. Development Policy

- ワールド本体とデバイス制御を分離する。
- デバイスごとに操作方法を最適化する。
- 共通のワールド情報を利用する。
- 安全性と装着性を重視する。
- 段階的に試作・検証する。
- 特定のハードウェアに依存しない設計を目指す。

<br>

## 5. Technical Research

今後の調査・検討項目。

- VR Bootsの構造・触覚技術
- VR Controllerの操作方式
- VR Glassesの映像表示方式
- デバイス間の通信規格
- バッテリー・電源管理
- ハプティクス技術
- NEXUS WORLDとの接続方式

<br>

## 6. Development Roadmap

| Phase | Development |
|---|---|
| Phase 1 | 基本構想・仕様策定 |
| Phase 2 | 各デバイスの技術調査 |
| Phase 3 | 基礎試作 |
| Phase 4 | NEXUS WORLDとの連携 |
| Phase 5 | 統合テスト・改善 |

<br>

---

## Project Philosophy

**NEXUS WORLD is not limited to a single device.**

デバイスの進化に合わせて、仮想世界へのアクセス方法も進化させる。

本プロジェクトは、現実世界と仮想世界の新しい接続方法を目指す長期開発構想である。

<br>

<sub>© NEXUS WORLD Project. All Rights Reserved.</sub>

<sub>Document Status: Initial Concept / Subject to Change</sub>

<hr>

# NEXUS WORLD
## VR Device Development Policy

<br>

> **現実と仮想世界を、より自然につなぐ。**

NEXUS WORLDでは、従来の画面操作に加え、身体の動作や感覚を仮想空間に反映する新しい操作環境を目指す。

本構想では、専用ウェアラブルデバイスの開発と、それらを利用した没入型体験の実現を目標とする。

---

## 1. 基本方針

- 特定のデバイスに依存しない。
- PC・スマートフォン・AR・VRに対応する。
- 身体の動作を仮想空間に反映する。
- 視覚だけでなく、触覚による体験も重視する。
- 操作性・安全性・装着性を優先する。
- 将来的なデバイスの進化にも対応できる設計にする。

<br>

## 2. 専用デバイス構想

### VR Boots（足）

足の動作検出と触覚フィードバックを担当。

- 歩行・走行の認識
- 足の位置・向きの検出
- 足裏への振動フィードバック
- 圧力検出
- 仮想地面に応じた触覚表現

### VR Controller（手）

手の動作検出と仮想空間内の操作を担当。

- 手の位置・向きの検出
- オブジェクトの操作
- アイテム・道具の使用
- ボタン入力
- 触覚フィードバック

### VR Glasses（視覚・頭部）

仮想空間の映像表示と視点操作を担当。

- 3D映像表示
- 頭部追跡
- 空間オーディオ
- 視線追跡（対応機器の場合）

<br>

## 3. VR Bootsとゲーム内装備の連携

NEXUS WORLDでは、アバターの着せ替え機能とVR Bootsの触覚表現を連動させる構想を持つ。

特に靴については、外見だけでなく、ゲーム内で設定された靴の特性を触覚フィードバックに反映する。

**想定する表現**
- スニーカー：クッション性を意識した演出
- 革靴：硬めの接地感を意識した演出
- ブーツ：重厚な足音・接地振動
- スリッパ：柔らかな接地感を意識した演出

また、靴の特性と地面の材質を別々に管理し、組み合わせによって異なる触覚表現を実現する。

※実際の重量・硬さ・クッション性を完全再現するものではなく、振動や圧力による疑似的な表現を基本とする。

<br>

## 4. 物理学・工学的な研究方針

開発にあたり、以下の分野を研究対象とする。

| 分野 | 研究内容 |
|---|---|
| 力学 | 歩行・接地・身体運動 |
| 電磁気学 | センサー・電子回路・通信 |
| 光学 | VR映像表示 |
| 熱力学 | 発熱・放熱 |
| 波動 | 振動・触覚表現 |
| 材料力学 | デバイス構造・耐久性 |
| 制御工学 | 動作検出・フィードバック制御 |
| 人間工学 | 装着性・操作性・安全性 |

<br>

## 5. システム設計方針

各デバイスは独立した機器として設計し、NEXUS WORLD本体との接続部分を共通化する。

これにより、デバイスの追加・交換・改良を容易にする。

また、ゲーム内の装備情報、地面の状態、プレイヤーの動作情報を統合し、適切な触覚フィードバックを生成する仕組みを検討する。

<br>

## 6. 開発上の優先事項

1. VR Bootsの触覚フィードバック研究
2. 身体位置・姿勢の検出
3. VR Controllerの操作性向上
4. VR Glassesの映像・視点制御
5. 複数デバイス間の同期
6. NEXUS WORLD本体との統合

<br>

## 7. 将来的な展望

将来的には、以下のアクセス方式への対応を目指す。

- PC
- Smartphone
- AR Glasses
- VR Headset
- Contact Lens Display（長期構想）

デバイスの進化に合わせて、NEXUS WORLDの体験方法も発展させていく。

---

## Project Philosophy

**NEXUS WORLD is not just a virtual world.**

人と人とのつながり、現実と仮想世界とのつながり。

そのすべてを、より自然なものにするための開発構想である。

<br>

<sub>© NEXUS WORLD Project. All Rights Reserved.</sub>

<sub>Status: Initial Development Policy / Subject to Revision</sub>
