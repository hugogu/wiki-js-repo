---
title: ElasticSearch参考
description: 
published: true
date: 2023-03-13T02:28:05.535Z
tags: 
editor: markdown
dateCreated: 2023-03-07T01:11:56.063Z
---

# 常见查询
## 简单查询

```
GET /git/_search?q=author_name:"Hugo Gu"
```

 也可以把参数放在Body当中：
 
```json
 GET /git/_search
{
  "size": 0,
  "query" : {
    "term" : { "author_name" : "Hugo Gu" }
  },
  "aggregations" : {
    "avg_files" : {
      "avg" : { "field" : "files" }
    }
  }
}
```

## 聚合查询

```json
GET /git/_search
{
    "aggs": {
        "2": {
            "date_histogram": {
                "field": "grimoire_creation_date",
                "interval": "30d",
                "time_zone": "Asia/Shanghai",
                "min_doc_count": 1
            },
            "aggs": {
                "1": {
                    "cardinality": {
                        "field": "author_uuid",
                        "precision_threshold": 3000
                    }
                }
            }
        }
    },
    "size": 1,
    "_source": {
        "excludes": []
    },
    "stored_fields": [
        "*"
    ],
    "script_fields": {
        "painless_inverted_lines_removed_git": {
            "script": {
                "source": "return doc['lines_removed'].value * -1",
                "lang": "painless"
            }
        }
    },
    "docvalue_fields": [
        {
            "field": "author_date",
            "format": "date_time"
        },
        {
            "field": "commit_date",
            "format": "date_time"
        },
        {
            "field": "demography_max_date",
            "format": "date_time"
        },
        {
            "field": "demography_min_date",
            "format": "date_time"
        },
        {
            "field": "grimoire_creation_date",
            "format": "date_time"
        },
        {
            "field": "metadata__enriched_on",
            "format": "date_time"
        },
        {
            "field": "metadata__timestamp",
            "format": "date_time"
        },
        {
            "field": "metadata__updated_on",
            "format": "date_time"
        },
        {
            "field": "utc_author",
            "format": "date_time"
        },
        {
            "field": "utc_commit",
            "format": "date_time"
        }
    ],
    "query": {
        "bool": {
            "must": [
                {
                    "query_string": {
                        "query": "*",
                        "analyze_wildcard": true,
                        "default_field": "*"
                    }
                },
                {
                    "query_string": {
                        "query": "*",
                        "analyze_wildcard": true,
                        "default_field": "*"
                    }
                },
                {
                    "range": {
                        "grimoire_creation_date": {
                            "gte": 1457269906712,
                            "lte": 1678108306712,
                            "format": "epoch_millis"
                        }
                    }
                }
            ],
            "filter": [],
            "should": [],
            "must_not": []
        }
    },
    "timeout": "30000ms"
}
```