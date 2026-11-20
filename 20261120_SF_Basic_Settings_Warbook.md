# コポタ SF基本設定確認 作戦書（初版）

作成日：2026-11-20

## 1. 今回の目的

图片中的任务是「SF基本設定の確認」。先聚焦权限管理、用户管理及其他基本设置，形成一份能够交付和汇报的现状初版。

第一阶段的成果名称：

**基本設定一覧・確認状況 初版**

先明确“已经取得哪些设置、规模是多少、还缺什么”，再深入每项配置的业务意义。

| 范围 | 第一版做到什么程度 |
| --- | --- |
| 权限管理 | Profile、权限集、权限集组、自定义权限的名称清单；共享设置概况 |
| 用户管理 | 用户数量及启用状态、Profile分布、Role、Queue、公开组清单 |
| 其他 | 自定义元数据类型、Tab清单 |

## 2. 工作前提

- 在公司认可的Salesforce IDE Terminal内执行。
- 以下命令按Bash终端编写，均为读取操作。
- 使用已经连接的目标Sandbox别名，所有命令明确指定组织。
- 结果保留在公司工作区或指定内部保存位置。
- 不将公司代码、Metadata、资源清单、用户资料、结果文件或完整日志上传给个人GPT或个人GitHub。
- 本文只提供通用操作步骤，不含组织实际资源和调查结果。
- 报错、空文件或只有表头时先确认原因，不直接记为0件。
- 本文为操作方案，命令尚未在目标公司组织实际执行。

## 3. 取得第一批成果

### 3.1 设置目标组织和独立目录

将占位符替换为已经连接的Sandbox别名：

```bash
export INVENTORY_ORG='替换为已连接的Sandbox别名'
export BASIC_OUT="basic-settings-$(date +%Y%m%d-%H%M%S)"
mkdir -p "$BASIC_OUT"
```

后续步骤在同一个Terminal中执行，以保留环境变量。

### 3.2 Profile一览

```bash
sf data query -o "$INVENTORY_ORG" \
  -q "SELECT Id, Name FROM Profile ORDER BY Name" \
  --result-format csv > "$BASIC_OUT/profiles.csv"
```

产出：Profile名称和ID清单。

### 3.3 权限集一览

```bash
sf data query -o "$INVENTORY_ORG" \
  -q "SELECT Id, Name, Label, NamespacePrefix FROM PermissionSet WHERE IsOwnedByProfile = false ORDER BY Name" \
  --result-format csv > "$BASIC_OUT/permission-sets.csv"
```

排除Profile对应的内部权限集，避免重复计算。

仍需另外区分标准、安装包和项目创建的权限集；不能把全部结果直接称为本项目自研权限集。

### 3.4 权限集组

```bash
sf data query -o "$INVENTORY_ORG" \
  -q "SELECT Id, DeveloperName, MasterLabel FROM PermissionSetGroup ORDER BY DeveloperName" \
  --result-format csv > "$BASIC_OUT/permission-set-groups.csv"
```

产出：权限集组名称和ID清单。组内构成可在下一轮补充。

### 3.5 用户数量及Profile分布

```bash
sf data query -o "$INVENTORY_ORG" \
  -q "SELECT Profile.Name, IsActive, COUNT(Id) userCount FROM User GROUP BY Profile.Name, IsActive" \
  --result-format csv > "$BASIC_OUT/user-summary.csv"
```

先取得用户启用状态和Profile分布，暂时不导出姓名、邮箱等个人信息。

这是分组统计结果：用户数应汇总userCount，不是统计CSV行数。

### 3.6 Role层级

```bash
sf data query -o "$INVENTORY_ORG" \
  -q "SELECT Id, Name, DeveloperName, ParentRoleId FROM UserRole ORDER BY Name" \
  --result-format csv > "$BASIC_OUT/roles.csv"
```

产出：Role名称、ID及父Role线索。

### 3.7 Queue和公开组

```bash
sf data query -o "$INVENTORY_ORG" \
  -q "SELECT Id, Name, DeveloperName, Type FROM Group WHERE Type IN ('Queue','Regular') ORDER BY Type, Name" \
  --result-format csv > "$BASIC_OUT/queues-public-groups.csv"
```

- Type = Queue：队列。
- Type = Regular：公开组。

两个类型分别统计。成员、Queue对象范围和用途可在下一轮补充。

### 3.8 自定义权限

```bash
sf data query -o "$INVENTORY_ORG" \
  -q "SELECT Id, DeveloperName, MasterLabel, NamespacePrefix FROM CustomPermission ORDER BY DeveloperName" \
  --result-format csv > "$BASIC_OUT/custom-permissions.csv"
```

产出：自定义权限名称及命名空间线索。

### 3.9 Tab一览

```bash
sf org list metadata -o "$INVENTORY_ORG" \
  --metadata-type CustomTab \
  --json > "$BASIC_OUT/tabs.json"
```

产出：Metadata API可列举的CustomTab资源。不要将它解释为所有标准Tab的完整清单。

每条命令执行后，在公司环境打开结果检查成功状态、返回内容和完整性。
失败时记录为「取得不可」或「要確認」，保留内部证据。

## 4. 通过画面补齐两块

| 设置入口 | 这轮记录内容 |
| --- | --- |
| 共有設定 / Sharing Settings | 对象、内部／外部OWD、共享规则名称及数量；详细条件可后续补查 |
| カスタムメタデータ型 / Custom Metadata Types | 类型名称、API名、说明、记录数量；第一版无需复制实际配置值 |

注意：

- 外部OWD不适用时标记「対象外」。
- 自定义元数据类型数和其记录数分别统计。
- 无权限或尚未查看时标记「未確認」，不填0。
- 本次不修改任何设置。

## 5. 进度记录模板

将下面内容复制到公司内部Markdown资料或已有管理台账中填写：

```markdown
# コポタ SF基本設定 現状調査（初版）

調査対象環境：
調査基準日：
調査担当者：

| 分類 | 確認対象 | 件数 | 確認状況 | 取得元・証跡 | 次の確認 |
| --- | --- | ---: | --- | --- | --- |
| 権限管理 | Profile |  | 未着手 | profiles.csv | 主要設定・利用者との関連 |
| 権限管理 | Permission Set |  | 未着手 | permission-sets.csv | 帰属・割当状況 |
| 権限管理 | Permission Set Group |  | 未着手 | permission-set-groups.csv | 構成する権限セット |
| 権限管理 | Custom Permission |  | 未着手 | custom-permissions.csv | 用途・付与元 |
| 権限管理 | 共有設定 |  | 未着手 | Setup画面 | OWD・共有ルール |
| ユーザ管理 | 有効／無効ユーザ |  | 未着手 | user-summary.csv | Profile別の分布 |
| ユーザ管理 | Role |  | 未着手 | roles.csv | 親子関係 |
| ユーザ管理 | Queue |  | 未着手 | queues-public-groups.csv | 対象オブジェクト・メンバー |
| ユーザ管理 | 公開グループ |  | 未着手 | queues-public-groups.csv | メンバー・共有先との関連 |
| その他 | Custom Metadata Type |  | 未着手 | Setup画面 | 用途・レコード数 |
| その他 | Custom Tab |  | 未着手 | tabs.json | 種別・関連対象 |

## 未確認事項
-

## 次の対応
-
```

确认状态建议统一为：

- 未着手。
- 一覧取得済。
- 主要設定確認済。
- 要確認。
- 取得不可。
- 対象外。

「一覧取得済」不代表详细权限、用户实际分配和业务用途已经全部确认。

## 6. 第一阶段完成标准

- [ ] 8项命令已逐项执行，成功／失败有记录。
- [ ] 已取得结果保存在公司内部位置。
- [ ] Profile、权限集、权限集组、自定义权限、Role、Queue、公开组、Tab清单已检查。
- [ ] 用户启用状态和Profile分布已整理。
- [ ] 共享设置和自定义元数据类型已确认，或已记录未确认原因。
- [ ] 进度表已填写取得范围、件数、状态和下一步。
- [ ] 没有把失败、空结果或未确认情况直接写成0件。
- [ ] 公司结果文件没有上传给个人GPT或个人GitHub。

## 7. 日文汇报用语

以下用于工作进行中，根据实际进度调整：

> SF基本設定について、権限・ユーザ管理・その他設定の一覧取得を進めています。取得済みの設定と件数、未確認事項を初版として整理し、次に主要設定と割当・所属関係を確認します。

第一阶段先做出「8项取得结果＋一张进度表」。
后续再逐项补齐主要配置、割当关系、成员关系和业务用途。

## 8. 官方参考

- [PermissionSet：IsOwnedByProfile等字段](https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-permissionset.html)
- [Permission Set中Profile内部表示的说明](https://help.salesforce.com/s/articleView?id=000387815&language=en_US&type=1)
- [Group对象参考](https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-group.html)
- [Queue与公开组成员报表](https://help.salesforce.com/s/articleView?id=sf.queues_membership_reporting.htm&type=5)
- [Sharing Settings](https://help.salesforce.com/s/articleView?id=sf.admin_sharing.htm&language=en_US&type=5)
- [Salesforce CLI：data query](https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_data_query.html)
- [Salesforce CLI：org list metadata](https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_org_list_metadata.html)
