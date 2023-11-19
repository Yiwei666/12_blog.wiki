# 1. ubuntu安装tor

```
$ sudo apt update
$ sudo apt install tor
$ ss -nlt                                                # 查看9050端口上tor是否运行
$ tor --version

$ wget -qO - https://api.ipify.org; echo                 # 查看真实ip

$ torsocks wget -qO - https://api.ipify.org; echo        # 查看代理ip
```

- outbounds

```json
        {
            "tag":"my-tor",
            "protocol": "socks",
            "settings": {
                "servers": [
                     {
                        "address": "127.0.0.1",
                        "port": 9050
                    }
                ]
            }
        }
```

- 路由规则

```json
            {
                "type": "field",
                "outboundTag": "my-tor",
                "domain": ["onion"],
                "network": "tcp"
            },
```

- 出站协议和路由规则示例

```json
 "outbounds": [
        {
            "tag": "default",
            "protocol": "freedom"
        },
        {
            "tag":"socks_out",
            "protocol": "socks",
            "settings": {
                "servers": [
                     {
                        "address": "127.0.0.1",
                        "port": 40000
                    }
                ]
            }
        },
        {
            "tag":"my-tor",
            "protocol": "socks",
            "settings": {
                "servers": [
                     {
                        "address": "127.0.0.1",
                        "port": 9050
                    }
                ]
            }
        }
    ],
    "routing": {
        "rules": [
            {
                "type": "field",
                "outboundTag": "socks_out",
                "domain": [
                  "openai.com",
                  "api.openai.com",
                  "beta.openai.com",
                  "blog.openai.com",
                  "cdn.openai.com",
                  "s3-us-west-2.amazonaws.com",
                  "chat.openai.com",
                  "ip138.com",
                  "bing.com",
                  "scholar.google.com",
                  "whoer.net",
                  "phind.com",
                  "github.com"
                    ]
            },
            {
                "type": "field",
                "outboundTag": "my-tor",
                "domain": ["onion"],
                "network": "tcp"
            },
            {
                "type": "field",
                "outboundTag": "default",
                "network": "udp,tcp"
            }
        ]
    }
```



### 参考资料

- https://cn.linux-console.net/?p=10221