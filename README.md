### 覆盖geoip&geosite
下载对应文件后，覆盖目录：/Applications/V2rayU.app/Contents/Resources/v2ray-core/
1. https://github.com/Loyalsoldier/v2ray-rules-dat/releases/latest/download/geoip.dat
2. https://github.com/Loyalsoldier/v2ray-rules-dat/releases/latest/download/geosite.dat

### 路由设置
请打开 V2rayU 的 **Routing（路由）** 界面，选中左侧的 **“绕过局域网和中国大陆”**，确保域名策略选择为 **`IPIfNonMatch`**，然后清空右侧三个文本框中原有的内容，按照以下分类将代码**逐行复制粘贴**进去。

#### **1. 代理 ip 或域名 (Proxy)**
这部分规则确保所有非中国大陆的流量、容易被污染的海外 DNS，以及特定的海外 App 强制走代理。

```text
geosite:geolocation-!cn
geosite:gfw
geoip:telegram
geoip:twitter
geoip:facebook
geoip:netflix
geoip:google
1.1.1.1
1.0.0.1
8.8.8.8
8.8.4.4
9.9.9.9
```

#### **2. 直连 ip 或域名 (Direct)**
这部分规则确保局域网、中国大陆的网站/IP、国内苹果服务以及常见游戏平台的国内节点不走代理，以获得最快的速度并节省服务器流量。

```text
geosite:private
geoip:private
geosite:apple-cn
geosite:category-games@cn
geosite:tld-cn
geosite:cn
geoip:cn
localhost
```

#### **3. 阻止 ip 或域名 (Block)**
这部分规则利用加强版的广告库，在底层直接拦截各大广告平台的域名。

```text
geosite:category-ads-all
```
