### 说明:用于获取验证码
### api：
```
    int({
        sendBtn:点击获取验证码的按钮(node),
        validIpts:获取验证码之前需要校验的输入框(单个node或node数组),
        //获取失败(rs.code!=0)的回调,如果不实现该回调，则会默认一个错误提示
        onError:function(rs){
            //rs:请求验证码的返回值
        },
        //获取成功(rs.code==0)的回调,非必须项。
        onSuccess:function(rs){
            //rs:请求验证码的返回值
        },
        url:请求地址(string),
        parameters:请求参数(string/function),
        method:请求方式(默认get)
    })
```
```    
    setConfig(key,value):动态修改配置(除了subBtn)
```
### 小贴士: 
```   
    关于parameters(请求参数)，有可能是静态的，比如"id=xxx",也有可能是动态的(来自输入框)，比如"mobile="+ipt.value。动态的这种情况应当按如下办法处理:
     parameters:function(){
                    return "mobile="+ipt.value;
                }
```