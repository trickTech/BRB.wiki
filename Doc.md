# 约定

- 接口错误会返回4xx的http状态码。
- 接口异常会返回5xx的http状态码，请找@KIDJourney背锅。
- 分页后缀 ?page=x

# 数据相关接口

## 自文档：
### get url/events/
### get url/events/id/
### post url/events/

## 文档
### post url/events/id/vote/

request(post):
  
    {'vote_value': (1|0)}

response:

    {'event': '1', 'user': 2, 'vote_value': 1}

# 认证相关接口

### post auth/auth

request(post):

    {'verify_request': 'token'}

response: 

    {
     'yiban_id': user.yiban_id,
     'nickname': user.nickname
    }

### get auth/islogin

request(get)

response:

    {'is_admin': False, 'is_login': True}