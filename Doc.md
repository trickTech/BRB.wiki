# 接口返回统一定义

## 正常返回
    {
    "result": data,
    "status": "success"
    }
http staus为2xx
## 异常返回
    {  
       "result": err_msg,
       "status":"fail"
    }
http status为5xx

# 数据相关接口
## get url/events/

## get url/events/id/
## post url/events/
- title
- content
- event_type (0,1)

## post url/events/id/vote
- event_id
- vote (-1, 1)

# 认证相关接口

## post auth/auth
- verify_request

## get auth/islogin
