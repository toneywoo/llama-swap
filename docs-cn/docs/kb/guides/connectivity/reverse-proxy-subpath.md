---
title: 在反向代理子路径下提供 llama-swap
summary: 让代理剥掉前缀并改写掉它，从而在 https://host/some/path/ 上运行 llama-swap。
category: guides
tags: [reverse-proxy, base-path, subpath, nginx, caddy, prefix, ui]
updated: 2026-11-14
---

> 译自 [docs/kb/guides/connectivity/reverse-proxy-subpath.md](../../../../../docs/kb/guides/connectivity/reverse-proxy-subpath.md)｜基线 commit `a0fe8ed`｜2026-12-12 译｜[索引与约定](../../../../INDEX.md)

# 在反向代理子路径下提供 llama-swap

llama-swap 从它自己的根（`/ui`、`/v1`、`/api`……）提供一切，没有 base-path 设置。要在 `https://host/asubpath/llama-swap/` 上访问它，把代理配置成在转发前**剥掉**前缀。UI 相对页面请求它的资产与 API 端点，所以它会自动跟随这个前缀。

## nginx

```nginx
location /asubpath/llama-swap/ {
    proxy_pass http://127.0.0.1:8080/;   # 末尾的斜杠剥掉前缀
    proxy_read_timeout 3600s;            # 流式应答是长连接的
}
```

`proxy_pass` 末尾的斜杠就是做改写的东西；没有它，llama-swap 收到的是 `/asubpath/llama-swap/...` 并回答 404。

## Caddy

```caddy
handle_path /asubpath/llama-swap/* {
    reverse_proxy localhost:8080
}
```

`handle_path` 剥掉匹配到的前缀；普通的 `handle` 不剥。

## 不剥掉前缀会坏在哪

如果前缀被转发而不是被剥掉，llama-swap 对一切都回答 404，因为它只在自己的根上注册路由。不要试图"修复"它——把 `/ui` 和 `/api` 也路由到代理根上；前缀必须在进来时被剥掉、由浏览器在回去时加回来，这正是剥前缀改写做的事。

另外，客户端 URL 里永远要带上末尾的斜杠（`https://host/asubpath/llama-swap/`，而不是 `.../llama-swap`）：服务器应答上的重定向是相对那个 URL 发出的，少了斜杠会让浏览器把它们解析到上一级目录。