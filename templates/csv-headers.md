# 可复制数据表头

将表头按需建立为数据表；不需要创建本阶段用不到的表。

## products.csv

```csv
product_key,platform,market,product_id,parent_product_id,brand,model,title,variant,pack_quantity,product_url,launch_date,launch_date_status,launch_source_id,sample_group
```

## observations.csv

```csv
observation_id,product_key,observed_at,currency,price_type,price,effective_price,price_conditions,unit_price,period_start,period_end,sales_metric,sales_value,sales_lower,sales_upper,sales_basis,sales_scope_key,revenue_value,revenue_basis,rating,rating_scale_max,rating_count,review_count,rating_scope_key,field_sources
```

## tag_dictionary.csv

```csv
tag_id,tag_name,dimension,definition,value_type,unit,allowed_values,synonyms,test_conditions_required,extraction_rule,user_benefit,priority,band_rule,version
```

## product_tags.csv

```csv
product_key,variant,tag_id,raw_value,normalized_value,unit,state,conditions,basis,source_id,observed_at,conflict_note
```

## sources.csv

```csv
source_id,source_type,source_locator,accessed_at,published_at,scope,note
```

## demand_evidence.csv

```csv
evidence_id,product_key,tag_id,evidence_type,segment,scenario,sample_frame,sample_size,mention_count,sentiment,pain_point,purchase_driver,willingness_to_pay,source_id,note
```

## cost_inputs.csv

```csv
item,scope,allocation_basis,currency,low,base,high,status,source_id,as_of,tax_treatment,included_in_item,note
```
