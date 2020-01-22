Will my stack pass underscores(_) in http headers?

| Name  | action  | link | notes | 
|---|---|---|---|
| nginx  | depends on config | [nginx docs](http://nginx.org/en/docs/http/ngx_http_core_module.html#underscores_in_headers) | can be configured |
| haproxy  | yes | It works, beware [bad info](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=2ahUKEwjamPijvZfnAhXSJt8KHZeJDecQFjAAegQIBBAB&url=https%3A%2F%2Fserverfault.com%2Fquestions%2F855720%2Fhow-to-prevent-haproxy-from-dropping-http-headers-with-underscores&usg=AOvVaw2m5ekDMv6O55XBAI164DvM) | Passes without action | 
| Azure application gw  | no | [azure docs](https://docs.microsoft.com/en-us/azure/application-gateway/rewrite-http-headers)  | Currently underscore(_) not supported in header names | 
| AWS ALB  | depends on config  | [aws docs](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/application-load-balancers.html) | routing.http.drop_invalid_header_fields default changed(and were reverted) |
| AWS Classic LB | yes |  | Not tested, no documentation say it's not supported |
| Google load-balancing | yes | https://cloud.google.com/load-balancing/docs/ | Not tested, no documentation say it's not supported |



Underscores are RFC compliant, but.. **If you have the option, avoid it!**

Will my stack change my http headers?

In general if http/2 support is enabled it's likely your header names will be changed to lowercase per [RFC7540](https://tools.ietf.org/html/rfc7540#section-8.1.2)
