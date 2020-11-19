> 根域名 https://api.sunanzhi.com

> `Content-Type` 使用 `x-www-form-urlencoded`

> 路由属于 `/api` 组 为开放性接口，其他组则 `header` 都需要 `Authorization` 值

---- 

### 返回格式

**请求返回格式 `json`**

```json
{
    "code": 0,
    "data": null,
    "message": "success"
}
```

**code说明**

value | desc
----- | ----
0 | 正常
100 | 逻辑异常

----

### 分页规范

> 返回字段说明

key | type | desc
--- | ---- | ----
current | int | 当前页
totalCount | int | 总数量
totalPage | int | 总页数
perPage | int | 每页限制
item | array | 数据项

> 返回完整示例

```json
{
    "code": 0,
    "message": "success",
    "data": {
        "current": 1,
        "totalCount": 100,
        "totalPage": 10,
        "perPage": 20,
        "item": {},
    }
}
```

----
