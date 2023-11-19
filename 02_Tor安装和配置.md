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

```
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

```
            {
                "type": "field",
                "outboundTag": "my-tor",
                "domain": ["onion"],
                "network": "tcp"
            },
```


### 参考资料

- https://cn.linux-console.net/?p=10221