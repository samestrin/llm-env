Title: Coding plan overview - Alibaba Cloud

URL Source: https://www.alibabacloud.com/help/en/model-studio/coding-plan

Markdown Content:
Coding Plan gives you access to models including Qwen, GLM, Kimi, and MiniMax in popular AI coding tools. For a fixed monthly fee, it offers a cost-effective alternative to pay-as-you-go API billing.

## Plan details

**Note**

1.   The Lite plan stopped accepting new purchases as of 00:00:00, March 20, 2026 (UTC+08:00) (see the [announcement](https://www.alibabacloud.com/en/notice/detail?_p_lc=1&id=1781)); renewals and upgrades stopped as of 18:00:00, April 13 (UTC+08:00) (see the [announcement](https://www.alibabacloud.com/en/notice/detail?_p_lc=1&id=1837)).
2.   The Lite plan supports all plan models (including Qwen, GLM, Kimi, and MiniMax), same as the Pro plan.

**Pro Plan**

|  | **Pro Plan** |
| --- | --- |
| Supported models | Featured Models: **qwen3.7-plus** (supports image understanding), **qwen3.6-plus** (supports image understanding), **kimi-k2.5** (supports image understanding), **glm-5**, **MiniMax-M2.5** More Models: qwen3.5-plus (supports image understanding) Models not listed above are not supported. |
| Pricing | **$ 50**/Month(s) |
| Usage limits | * **6,000** requests every 5 hours * **45,000** requests per week * **90,000** requests per month |

*   **Limited-time offer**: Limited quota, first come, first served. Quotas are replenished daily at 00:00:00 (UTC+08:00); go to the [Coding Plan purchase page](https://common-buy-intl.alibabacloud.com/coding-plan/) to grab one.

*   **Quota consumption:** Each prompt deducts quota based on the actual number of "model calls". A simple task consumes about 5-10 calls, and a complex task about 10-30+ calls; actual consumption depends on task difficulty, context, and tool usage. You can view usage on the [Coding Plan page](https://modelstudio.console.alibabacloud.com/ap-southeast-1/subscription/coding-plan).

*   **Quota recovery**:

    1.   5-hour quota: rolling recovery — quota consumed 5 hours earlier is automatically released every minute. Example: 100 calls used at 10:00 → 100 calls restored at 15:00; 50 calls used at 10:30 → 50 calls restored at 15:30.
    2.   Weekly quota: resets every Monday at 00:00:00 (UTC+08:00).
    3.   Monthly quota: resets at 00:00:00 (UTC+08:00) on the subscription day of the next month.

## QuickStart

### Step 1: Subscribe to the Coding Plan

Go to the [Coding Plan purchase page](https://common-buy-intl.alibabacloud.com/coding-plan/) to select and purchase a plan based on your actual needs.

The primary account can subscribe to the service directly. RAM sub-accounts must complete the following authorization steps before subscribing.

Steps to authorize a RAM sub-account

### Step 2: Obtain the plan API Key and Base URL

You must obtain and configure the API Key and Base URL of the plan before you can use the plan correctly and have its quota deducted.

*   **API Key**: On the [Coding Plan page](https://modelstudio.console.alibabacloud.com/ap-southeast-1/subscription/coding-plan), obtain the Coding Plan API Key (in the format `sk-sp-xxxxx`).

*   **Base URL**: You then need to configure one of the following Base URLs in your AI tool (this varies by tool). For specific steps, see the documentation of the corresponding AI tool.

    *   **OpenAI-compatible protocol**: `https://coding-intl.dashscope.aliyuncs.com/v1`
    *   **Anthropic-compatible protocol**: `https://coding-intl.dashscope.aliyuncs.com/apps/anthropic`

**Note**

The Coding Plan API Key and Base URL are not interchangeable with the pay-as-you-go Model Studio API Key (`sk-xxxxx`) and Base URL (`https://{WorkspaceId}.ap-southeast-1.maas.aliyuncs.com/xxxxxx`); do not mix them up.

### Step 3: Connect an AI tool

![Image 1](https://unpkg.com/@lobehub/icons-static-svg@latest/icons/openclaw-color.svg)**[OpenClaw](https://www.alibabacloud.com/help/en/model-studio/openclaw)**
Open-source, self-hosted personal AI assistant![Image 2](https://unpkg.com/@lobehub/icons-static-svg@latest/icons/nousresearch.svg)**[Hermes Agent](https://www.alibabacloud.com/help/en/model-studio/hermes-agent)**
Open-source AI agent framework with a built-in self-learning loop![Image 3](https://unpkg.com/@lobehub/icons-static-svg@latest/icons/claude-color.svg)**[Claude Code](https://www.alibabacloud.com/help/en/model-studio/claude-code)**
Terminal AI coding assistant that supports natural language programming
![Image 4](https://unpkg.com/@lobehub/icons-static-svg@latest/icons/opencode.svg)**[OpenCode](https://www.alibabacloud.com/help/en/model-studio/opencode)**
Open-source AI coding agent tool![Image 5](https://unpkg.com/@lobehub/icons-static-svg@latest/icons/cursor.svg)**[Grok Build](https://www.alibabacloud.com/help/en/model-studio/cursor)**
AI-native code editor![Image 6](https://unpkg.com/@lobehub/icons-static-svg@latest/icons/codex.svg)**[Codex](https://www.alibabacloud.com/help/en/model-studio/codex)**
Command-line coding tool released by OpenAI
![Image 7](https://unpkg.com/@lobehub/icons-static-svg@latest/icons/qwen-color.svg)**[Qwen Code](https://www.alibabacloud.com/help/en/model-studio/qwen-code)**
Open-source command-line AI coding tool![Image 8](https://cdn.jsdelivr.net/gh/agentscope-ai/QwenPaw@main/website/public/qwenpaw-symbol.png)**[QwenPaw](https://www.alibabacloud.com/help/en/model-studio/qwenpaw)**
Open-source personal AI assistant that supports both local and cloud deployment![Image 9](https://unpkg.com/@lobehub/icons-static-svg@latest/icons/cherrystudio-color.svg)**[Cherry Studio](https://www.alibabacloud.com/help/en/model-studio/cherry-studio)**
Multi-model desktop client
![Image 10](https://cdn.jsdelivr.net/gh/chatboxai/chatbox@main/assets/icon.png)**[Chatbox](https://www.alibabacloud.com/help/model-studio/cline-tool)**
Cross-platform AI desktop client![Image 11](https://unpkg.com/@lobehub/icons-static-svg@latest/icons/cline.svg)**[Cline](https://www.alibabacloud.com/help/en/model-studio/cline)**
VS Code extension with intelligent code completion and debugging![Image 12](https://unpkg.com/@lobehub/icons-static-svg@latest/icons/qoder-color.svg)**[Qoder](https://www.alibabacloud.com/help/en/model-studio/qoder-agent)**
Agentic coding platform for real-world software development
![Image 13](https://unpkg.com/@lobehub/icons-static-svg@latest/icons/kilocode.svg)**[Kilo CLI](https://www.alibabacloud.com/help/en/model-studio/kilo-cli)**
Lightweight, high-performance command-line coding tool![Image 14](https://api.iconify.design/thesvg-color/workbuddy.svg)**[WorkBuddy](https://www.alibabacloud.com/help/en/model-studio/workbuddy)**
Desktop AI Agent Dashboard
**[More tools](https://www.alibabacloud.com/help/en/model-studio/more-tools)**
Other coding tools

### Step 4: Get Started

After the configuration is complete, start a conversation in your selected coding tool.

## Before you subscribe

The Coding Plan service is **non-refundable**. Therefore, please be aware of the following important information before subscribing:

1.   **API calls are strictly prohibited**: The plan can only be used in coding tools (such as Claude Code, Qoder, OpenClaw, and more). Using API calls for automated scripts, custom application backends, or any non-interactive batch call scenarios is prohibited. **Using the plan API Key for calls beyond the permitted scope will be considered a violation or abuse, and may result in suspension of the subscription or blocking of the API Key.**
2.   **Account usage rules**: The plan is for the exclusive use of the subscriber, and sharing is prohibited. Sharing your account may restrict your subscription benefits.

## FAQ

### Why is an overdue balance or charge still shown after I have purchased a Coding Plan?

You have used the Model Studio general API Key and Base URL by mistake, so the system identifies the usage as pay-as-you-go billing, resulting in additional charges. Please switch to the Coding Plan API Key (starting with `sk-sp-`) and the plan Base URL (containing `coding-intl.dashscope.aliyuncs.com`). For configuration instructions, see [Obtain the plan API Key and Base URL](https://www.alibabacloud.com/help/en/model-studio/coding-plan#2531c37fd64f9).

### Why has new purchase of the Lite plan been discontinued?

Due to a product upgrade, the Coding Plan Lite plan stopped accepting new orders on March 20, 2026 (see [discontinuation announcement](https://www.alibabacloud.com/en/notice/detail?id=1781)), and renewals and upgrades were discontinued on April 13, 2026 (see [renewal discontinuation announcement](https://www.alibabacloud.com/en/notice/detail?id=1837)). Existing subscribers can continue using the service until it expires.

### Are the benefits of users who have purchased the Lite plan affected?

Existing Coding Plan Lite subscribers can continue using the service until it expires. Renewals and upgrades for the Lite plan were discontinued on April 13, 2026. To continue using Coding Plan, subscribe to the Pro plan.

For more questions, refer to the [FAQ](https://www.alibabacloud.com/help/en/model-studio/coding-plan-faq).
