> 🚀 **free trading signals — daily picks** — [start here](https://194-242-56-10.sslip.io/m/gh)

# weixun-go

A Go SDK for the Weixun WeChat protocol API.

It covers 226 customer-available endpoints, with strong typing, built-in rate limiting, and big-integer safety, plus WebSocket real-time messaging and QR code login.

## Installation

```bash
go get github.com/wechat2ipad/weixun-go
```

## Quick Start

```go
package main

import (
    "context"
    "fmt"
    "log"

    "github.com/wechat2ipad/weixun-go"
)

func main() {
    c := weixun.NewClient("http://127.0.0.1:7006", "你的协议 license Key")

    // 发一条文本消息
    res, err := c.Message.SendText(context.Background(), &weixun.SendTextRequest{
        To:   "wxid_xxxxx",
        Text: "订单已发货，物流单号 SF1234567890",
    })
    if err != nil {
        log.Fatal(err)
    }
    if !res.OK {
        log.Printf("发送失败: %s", res.ErrorMessage)
    }
    fmt.Println("已发送")
}
```

## Core Design

This SDK is not a simple HTTP wrapper; it handles the common pitfalls that come up in real API usage:

### 1. Success is not determined by the HTTP status code

The API returns HTTP 200 in the vast majority of cases, and **success or failure is determined by the `Code` field in the response body**.
`Code` may be either the number `200` or the string `"200"`.

The SDK's `Envelope.OK()` decision order is:

1. `Code` exists and is `0` or `200` → success
2. `Code` is absent → fall back to `Success == true`
3. Neither can determine the result → failure

**Key counterexample**: `/user/SetProxy` returns `Code=200` but `Success` is missing or `false`, so **do not** use `Success == true` as the primary criterion.

### 2. 64-bit IDs are always strings

Message IDs are 64-bit integers. After exceeding 2^53, JS's `JSON.parse` silently truncates them.
Some endpoints are already stringified; the rest are still raw numbers.

At the contract layer, the SDK declares 23 64-bit fields as `string`; `Envelope` receives `Data` using `json.RawMessage`.

### 3. Built-in rate limiting (the server does not rate-limit)

The server does not rate-limit requests: sending aggressively in parallel will not produce error codes; instead, you directly take on the WeChat-side risk-control consequences.

The SDK defaults to 40 per minute (the official risk-control recommendation). You can disable this with `WithoutRateLimit()`—at your own risk.

### 4. Per-item result fields are inconsistent

Batch send endpoints return arrays, but:
- The receiver field has two spellings: `toUSerName` (14 places) and `toUserName` (9 places)
- The success flag has 7 naming variants: `isSendSuccess` / `isCommentSuccess` / `isMarkSuccess` / …
- The error message field has a

---

**📡 free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
