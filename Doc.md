# 约定

- 接口错误会返回4xx的http状态码。
- 接口异常会返回5xx的http状态码，请找@KIDJourney背锅。
- 分页后缀 ?page=x
- 搜索后缀 ?attr=xxx  (精确匹配）
- 排序后缀 ?order=(asc|desc)&orderby=attr
- 红: 0 黑: 1

# 数据相关接口

## 自文档：
### /events/
### /events/id/
### /events/

## 文档
### /events/id/vote/

request(post):
  
    {“vote_value”: (1|0)}

response:

    {”event“: 1, “user”: 2, 'vote_value': 1}

# 认证相关接口

### auth/auth

request(post):

    {'verify_request': 'token'}

response: 

    {
     'yiban_id': user.yiban_id,
     'nickname': user.nickname
    }

### auth/islogin

request(get)

response:

    {'is_admin': false, 'is_login': true}