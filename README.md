# Wyloc

**What would leave your laptop?**

I wanted help with SQL without giving an AI the names of every table and column in a company database. Wyloc replaces the names locally and restores the ones you approve.

**[Preview a request](https://luke-jones.ljjones31.chatgpt.site/wyloc/)** · [View the demo code](demo/index.html)

Compare a sample request with the provider’s view, restore a reply or check a tool permission.

The SQL example swaps `client_code` for `FIELD_1` and `harbor_orders` for `TABLE_1`. The reply can use the real names again. A token stays redacted. The tool example lets the assistant read a report and blocks a delete request.

## What’s here

This walkthrough uses a fixed vocabulary of fictional names. The production design also covers a browser extension and a local gateway.

To run the example offline, download [demo/index.html](demo/index.html) and open it in a browser. Reset starts over.

Main project tools · TypeScript · AI privacy · SQL

[Luke Jones](https://github.com/lukejones3) · [All demos](https://luke-jones.ljjones31.chatgpt.site/)
