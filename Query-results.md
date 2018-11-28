Examples using "Email" Entity

## Query generated for find(tagged) and pagination filtering

Using an example as Emails Table class and emails table.
```sql
SELECT 
  `Emails`.`id` AS `Emails__id`, 
  `Emails`.`email` AS `Emails__email`, 
  `Emails`.`name` AS `Emails__name`, 
  `Emails`.`modified` AS `Emails__modified`, 
  `Emails`.`created` AS `Emails__created`, 
  `Tagged`.`id` AS `Tagged__id`, 
  `Tagged`.`tag_id` AS `Tagged__tag_id`, 
  `Tagged`.`fk_id` AS `Tagged__fk_id`, 
  `Tagged`.`fk_model` AS `Tagged__fk_model`, 
  `Tagged`.`created` AS `Tagged__created`, 
  `Tagged`.`modified` AS `Tagged__modified`, 
  `Tags`.`id` AS `Tags__id`, 
  `Tags`.`namespace` AS `Tags__namespace`, 
  `Tags`.`slug` AS `Tags__slug`, 
  `Tags`.`label` AS `Tags__label`, 
  `Tags`.`counter` AS `Tags__counter`, 
  `Tags`.`created` AS `Tags__created`, 
  `Tags`.`modified` AS `Tags__modified` 
FROM 
  `emails` `Emails` 
  INNER JOIN `tags_tagged` `Tagged` ON (
    `Emails`.`id` = (`Tagged`.`fk_id`) 
    AND `Tagged`.`fk_model` = 'Emails'
  ) 
  INNER JOIN `tags_tags` `Tags` ON (
    `Tags`.`slug` = 'foo-bar' 
    AND `Tags`.`id` = (`Tagged`.`tag_id`)
  ) 
ORDER BY 
  `Emails`.`created` DESC 
LIMIT 
  20 OFFSET 0
```
See https://github.com/dereuromark/cakephp-tags/tree/master/docs#searchfilter

## Query generated for find(untagged)
```sql
SELECT 
  ...
LEFT JOIN `tags_tagged` `NoTags` ON (
  `fk_model` = 'Emails' 
  AND `Emails`.`id` = (`NoTags`.`fk_id`)
) 
WHERE 
  (`NoTags`.`id`) IS NULL
```

See https://github.com/dereuromark/cakephp-tags/tree/master/docs#untagged