### 过滤掉敏感词

> `POST` /api/sensitiveWord/filter

> `form` 表单参数说明

key | type | desc
--- | ---- | ----
content | string | 内容 示例:`操你妈傻逼东西滚你妈的逼`

> 返回示例

```json
{
    "code": 0,
    "data": "妈东西滚逼",
    "message": "success"
}
```

----

### 敏感词验证 （返回结果 以及第一个敏感词）

> `POST` /api/sensitiveWord/validate

> `form` 表单参数说明

key | type | desc
--- | ---- | ----
content | string | 内容 示例:`操你妈傻逼东西滚你妈的逼`

> 返回说明

key | type | desc
--- | ---- | ---
res | bool | false：具有敏感词 true：内容合格
word | string | 第一个敏感词

> 返回示例

```json
{
    "code": 0,
    "data": {
        "res": false,
        "word": "操你"
    },
    "message": "success"
}
```

----

###  匹配返回所有敏感词组

> `POST` /api/sensitiveWord/findAll

> `form` 表单参数说明

key | type | desc
--- | ---- | ----
content | string | 内容 示例:`操你妈傻逼东西滚你妈的逼`

> 返回示例

```json
{
    "code": 0,
    "data": [
        "操你",
        "傻逼",
        "你妈的"
    ],
    "message": "success"
}
```

----

### 敏感词替换 *

> `POST` /api/sensitiveWord/replace

> `form` 表单参数说明

key | type | desc
--- | ---- | ----
content | string | 内容 示例:`操你妈傻逼东西滚你妈的逼`

> 返回示例

```json
{
    "code": 0,
    "data": "**妈**东西滚***逼",
    "message": "success"
}
```

----

