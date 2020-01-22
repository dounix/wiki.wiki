Will my stack pass underscores(_) in http headers?

| Name  | action  | link | notes | 
|---|---|---|---|
| nginx  | depends on config | [nginx docs](http://nginx.org/en/docs/http/ngx_http_core_module.html#underscores_in_headers) | can be configured |
| haproxy  | yes | It works, beware,  
There are post that had a bad test setup | Passes without action | 
| Azure application gw  | no | [azure docs](https://docs.microsoft.com/en-us/azure/application-gateway/rewrite-http-headers)  | Currently underscore(_) not supported in header names | 
| AWS ALB  | depends on config  | [aws docs](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/application-load-balancers.html) | routing.http.drop_invalid_header_fields.enabled became the default and was reverted |

Underscores are RFC compliant, but.. **If you have the option, avoid it!**
