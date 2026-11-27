# 数据契约（Agent内部执行规则）

## 1. 研究对象和分析单元

在项目配置中确定市场、类目、时间、币种、样本来源和计量单位。没有完整市场覆盖时，输出标题直接称“样本内品牌份额”，不要用长篇口径解释代替准确命名。

至少区分：产品系列/父产品、具体规格或变体、卖家报价、观察时间点。一个产品可以有多个报价和多次观察，不得把每条报价都当一款独立产品。

- 销量按可验证归属层级去重。父级销量不得分配给每个子体后相加。
- 同父产品的不同功能变体可用于功能比较，但共享评分/销量不能重复作为独立观察。
- 不同来源记录可补字段，不能重复计入样本。跨平台销量仅在范围和去重可解释时合并。
- 套装与单件同时保留实际售价和可用的标准单位价；不强行把不可分配价值的赠品折算成单件价格。
- 未知品牌独立列示；不能删除后让其余品牌份额虚增。
- 关键词、榜单和用户指定样本是不同的样本入口；不要把榜单样本代表为全市场。头部抽样天然不能证明长尾或新品没有机会。

## 2. 表结构

模板字段名可扩展，不能通过扩展覆盖原始值。分析字段至少能连接到来源记录；对同一产品不同字段，可以有不同来源。长表优先支持跨类目功能。

### products.csv：产品身份
- `product_key`：研究内稳定且唯一的键。
- `platform`、`market`、`product_id`、`parent_product_id`、`brand`、`model`、`title`。
- `variant`、`pack_quantity`、`product_url`。
- `launch_date`、`launch_date_status`、`launch_source_id`。
- `sample_group`：按项目定义，允许多角色，不预设排名或新品身份。

### observations.csv：价格、销量、销售额与评价快照
- `observation_id`、`product_key`、`observed_at`、`currency`。
- `price_type`、`price`、`effective_price`、`price_conditions`、`unit_price`。
- `period_start`、`period_end`、`sales_metric`、`sales_value`、`sales_lower`、`sales_upper`、`sales_basis`、`sales_scope_key`。
- `revenue_value`、`revenue_basis`、`rating`、`rating_scale_max`、`rating_count`、`review_count`、`rating_scope_key`。
- `field_sources`：核心字段到来源ID的映射；不能仅在整行挂一个与部分字段无关的网址。

`sales_basis` 区分已确认实际值、平台近似提示、第三方估算、用户估算、模型估计和未知；不把用户提供值自动标为已确认实际值。

`revenue_basis` 区分实际收入、实际销售额、销量×代表价格估算、购买提示×价格代理；税前/含税、退款前/后按项目记录。不同性质不能无提示混合。

### tag_dictionary.csv：功能字典
- `tag_id`、`tag_name`、`dimension`、`definition`、`value_type`、`unit`。
- `allowed_values`、`synonyms`、`test_conditions_required`、`extraction_rule`。
- `user_benefit`、`priority`、`band_rule`、`version`。

类型可以是数值、区间、枚举、布尔或文本；维度可以是核心能力、适配、性能、体验、服务等，根据类目生成。数值先保留连续值，再分档，不只保存高/中/低。

### product_tags.csv：功能取值长表
- `product_key`、`variant`、`tag_id`、`raw_value`、`normalized_value`、`unit`。
- `state`、`conditions`、`basis`、`source_id`、`observed_at`、`conflict_note`。
- 布尔：`true` / `false` / `unknown` / `not_applicable`；数值：值与状态分开。
- `basis` 区分供应商规格、页面宣称、说明书、独立测试、用户反馈、推断。官网也不自动等于独立验证。

### sources.csv：内部来源索引
- `source_id`、`source_type`、`source_locator`、`accessed_at`、`published_at`、`scope`、`note`。
- 来源可以是公开链接、用户文件及页码/单元格、测试报告。保留足够定位信息，不将登录凭证或隐私令牌写入记录。

### demand_evidence.csv：需求材料
- `evidence_id`、`product_key`、`tag_id`、`evidence_type`、`segment`、`scenario`。
- `sample_frame`、`sample_size`、`mention_count`、`sentiment`、`pain_point`、`purchase_driver`、`willingness_to_pay`、`source_id`、`note`。
- 比例的分母必须一致；同一评论可以提及多个TAG，各TAG比例不要求加总为100%。没有数据时不制造百分比。

### cost_inputs.csv：成本模型输入
- `item`、`scope`、`allocation_basis`、`currency`、`low`、`base`、`high`。
- `status`、`source_id`、`as_of`、`tax_treatment`、`included_in_item`、`note`。
- `status` 区分已报价、实际费用、估算、假设、未知；`included_in_item` 用来避免到岸成本等已含项目再次计费。

## 3. 价格与销量处理

- 同时保留标价、公开到手价、会员价、券后价、限时价、套装价等条件，项目比较统一一种适用价格；用户指定价格优先用于其指定模型，但不改写观察到的实际价格。
- 如果用户说“定价”而含义会改变结论，立即问其指哪种价格，不自行来回猜。
- 不同币种先按指定或有日期的汇率转换，保留原币；税费处理须一致。
- 月销、近30天、自然月和累计销量不自动混用。不得无依据地把短期销量乘倍数年化。
- BSR、评价数量、搜索位置、页面访问量不是销量。缺少可靠映射时不能替代。
- `N+` 标签可在用户授权后用N作为统一代理值，但不假造上限或中点；标签×价格不是确定营收下限。
- 用户允许销量×价格时可做估算；没有完整成交价格历史时，当前价格×历史销量不当作实际销售额。
- 同时标记有销量、有价格、有评分、有TAG的产品数；不同分析使用不同有效子集时不能悄悄改变分母。
- 严格不把缺失、无法访问、无法解析、未披露、不适用和真实零混为一谈。

## 4. 评分与新品身份

- 区分 rating count（评分人数）和 written review count（文字评论数），字段不能互换。
- 明确评分属于某变体、父系列、地区还是跨地区聚合；共享评分只计一次独立评分单元。
- 不同评分量表保留原量表；需要标准化时明确转换，不直接平均不同满分尺度。
- 上市/首次销售日期需可定位来源。首次抓取日期、页面更新时间、少评论、新标识、换包装不证明产品新上市。
- “新品窗口”由本项目动态设定；若用户未指定且对判断重要，推荐一个适合该类目周期的窗口并请用户确认。

## 5. TAG质量检查

- 产品身份是否匹配，是否混入其他型号/不同容量/旧代图片？
- 数字的单位、测试条件、持续时间、适配限制是否可比？
- 宣称指标、实际表现和用户收益是否分开？
- 同义词能否归一，无法等价的概念是否被强行合并？
- 数值阈值来自实际用途或样本分布，而非为了制造差价？
- 缺失/稀疏TAG是否被错误归为无功能？
- 冲突是否保留？来源优先级由型号匹配度、日期、测试完整性和独立性综合决定，不固定“官网一定正确”。

未经核实的关键值不得为了让表格完整而补齐；保留缺项并只分析可支持内容。
