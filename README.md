# Chat Memo: Auto-save AI chats. Share memory across every AI.

Chat Memo automatically saves your conversations from **ChatGPT, Claude, DeepSeek, Codex**, and other supported AI tools on your computer. Search your chat history offline or export it as Markdown.

With Chat Memo Pro, you can ask Claude to pick up where you left off in ChatGPT, or have Codex find a decision you made in another AI chat.

[Website](https://chatmemo.ai) · [Download](https://chatmemo.ai/downloads) · [Chrome Web Store](https://chromewebstore.google.com/detail/chat-memo-auto-save-ai-ch/memnnheiikbfdcobfkghhfihnegkfici) · [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/cfmmkmfimmmfikomegalpmgookideojo) · [简体中文](#简体中文)

**Featured on the Chrome Web Store** · [Watch the 81-second introduction](https://chatmemo.ai/blog/auto-save-ai-chats-shared-memory)

> [!NOTE]
> This repository contains public documentation and privacy policies. Chat Memo Desktop and the browser extension are proprietary software.
> - **Free forever:** Save, read, search, import, and export chats on your computer with no chat limit.
> - **Chat Memo Pro:** Let connected AI assistants search and read your saved chats while Chat Memo Desktop is running. [See pricing](https://chatmemo.ai/pricing)

---

## Product Previews

**Desktop App & Cross-AI Memory**

<a href="assets/desktop-overview-en.png"><img src="assets/desktop-overview-en.png" width="49%" alt="Chat Memo Desktop overview showing saved AI chats, cross-AI context requests, and recent activity" align="top"></a>
<a href="assets/desktop-offline-search-en.png"><img src="assets/desktop-offline-search-en.png" width="49%" alt="Offline full-text search across saved conversations from ChatGPT, Claude Code, Gemini, and DeepSeek" align="top"></a>

<a href="assets/desktop-connections-en.png"><img src="assets/desktop-connections-en.png" width="49%" alt="One-click local backup for Codex, Claude Code, Antigravity, Grok Bot, and the paired browser extension" align="top"></a>
<a href="assets/cross-ai-mcp-handoff-en.png"><img src="assets/cross-ai-mcp-handoff-en.png" width="49%" alt="Cross-AI shared memory via MCP recalling earlier discussions from multiple AIs in one workflow" align="top"></a>

**Browser Extension**

<a href="assets/browser-extension-en.png"><img src="assets/browser-extension-en.png" width="100%" alt="Chat Memo Chrome and Edge extension auto-saving a ChatGPT conversation with images, LaTeX equations, and tables" align="top"></a>

---

## Getting Started

1. **Save browser chats.** Install the [Chrome](https://chromewebstore.google.com/detail/chat-memo-auto-save-ai-ch/memnnheiikbfdcobfkghhfihnegkfici) or [Edge](https://microsoftedge.microsoft.com/addons/detail/cfmmkmfimmmfikomegalpmgookideojo) extension. It saves new conversations on supported AI websites as you chat, including code blocks, tables, equations, and images.
2. **Save desktop conversations.** Install [Chat Memo Desktop](https://chatmemo.ai/downloads) for macOS or Windows. Pair the extension and turn on saving for local coding tools such as Codex and Claude Code.
3. **Connect an AI assistant (Pro, optional).** Open **Connections → Cross-AI context** in Chat Memo Desktop. Choose the assistant you want to connect and follow the setup instructions.

Already have chat history? Import files exported from ChatGPT, DeepSeek, or Gemini to search older conversations alongside new ones.

---

## Cross-AI Memory via MCP

Chat Memo uses the Model Context Protocol (MCP) to let connected AI assistants search and read saved conversations while Chat Memo Desktop is running. Its MCP tools cannot edit or delete chats.

| Tool | What it does |
| --- | --- |
| `recall` | Finds relevant excerpts from your original conversations by topic, with optional date and source filters. |
| `list_conversations` | Lists chat titles, sources, and active dates for a period of up to 31 days. |

**Example prompt in Codex**

> Use Chat Memo to find what I decided about pricing in my Claude chats last week. Summarize the decision and explain why I chose it.

*(If you run multiple memory tools and the assistant does not search automatically, mention `"use Chat Memo"` in your prompt.)*

---

## FAQ

### How is Chat Memo different from ChatGPT or Claude memory?

Chat Memo keeps a searchable copy of conversations from multiple AI tools on your computer. With Pro, a connected assistant can look up earlier discussions from another AI service or account.

### Where are my chats stored?

Chat Memo keeps your saved conversations on your computer and does not use them to train AI models.

If you authorize a remote AI assistant, matching excerpts or conversation lists are sent to that assistant on request. Chat Memo does not retain them on its relay servers. The receiving service's own privacy policy applies.

---

## Privacy & Links

- [Browser Extension Privacy Policy](PRIVACY_POLICY.md)
- [Desktop & AI Integration Privacy Policy](https://chatmemo.ai/desktop/privacy)
- [Blog](https://chatmemo.ai/blog) · [Updates](https://chatmemo.ai/updates) · [Pricing](https://chatmemo.ai/pricing) · [Feedback](https://chatmemo.ai/feedback)

---

## 简体中文

**Chat Memo：自动保存 AI 对话，让所有 AI 共享记忆**

Chat Memo 会把你在 **ChatGPT、Claude、DeepSeek、Codex** 等工具里的对话自动保存到电脑。即使断网，也能搜索过去的聊天记录，查看代码、表格、公式和图片，或导出为 Markdown。

比如，你可以让 Claude 接着上周在 ChatGPT 里讨论的方案继续聊，也可以让 Codex 找出你之前做过的技术决定。

[中文官网](https://chatmemo.ai/zh-CN/) · [下载桌面端与插件](https://chatmemo.ai/zh-CN/downloads) · [官方博客](https://chatmemo.ai/zh-CN/blog) · [定价说明](https://chatmemo.ai/zh-CN/pricing)

- **永久免费**：保存、阅读、搜索、导入和导出对话，不限条数。
- **Chat Memo Pro**：桌面端运行时，已连接的 AI 可以查找和读取相关历史对话。

[浏览器插件隐私政策](PRIVACY_POLICY.md) · [桌面端与 AI 互通隐私政策](https://chatmemo.ai/zh-CN/desktop/privacy) · [更新日志](https://chatmemo.ai/zh-CN/updates) · [反馈](https://chatmemo.ai/feedback)

Maintained by [Eze](https://github.com/eze-is) · [X (@eze_is_1)](https://x.com/eze_is_1)
