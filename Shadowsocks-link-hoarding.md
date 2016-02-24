https://en.wikipedia.org/wiki/Chosen-ciphertext_attack
https://github.com/shadowsocks/shadowsocks/tree/master
https://github.com/shadowsocks/shadowsocks/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aopen+udp
https://github.com/shadowsocks/shadowsocks/issues/169
https://github.com/shadowsocks/shadowsocks/issues/410
https://github.com/shadowsocks/shadowsocks/wiki/Ban-Brute-Force-Crackers
https://github.com/breakwa11/shadowsocks-rss/wiki/Server-Setup <- **random_head** 

/etc/security/limits.conf
添加两行：
* soft nofile 32768
* hard nofile 131072

lsof -n |awk '{print $2}'|sort|uniq -c |sort -nr|more

https://github.com/shadowsocks/shadowsocks/wiki/Encryption
https://github.com/shadowsocks/shadowsocks/wiki/Manage-Multiple-Users
https://github.com/shadowsocks/shadowsocks/wiki/Configure-Multiple-Users