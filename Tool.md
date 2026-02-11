
enable AI agent to perform actions and interact with rest of the world (external systems or data)
- like oracle in blockchain world
- tools execute specific, developer-defined logic. 
  - They do not possess their own independent reasoning capabilities like the agent's core LLM.

How Does an Agent Let a Model Use Tools?
1. The function signature is sent to model
    - function body itself is not sent to the model
    - signature is also known as **function schema**, **tool specification**
        - It includes tool's name, desc, params(types,optional,mandatory)
    - the signature is embedded in *system prompt* or in other specific field (e.g. OpenAI `function_call`, Google tool spec)
2. if the model decides to call a tool, it will returns a *structured tool call* data field in response
3. The agent runtime will executes the actual function body
4. The agent will send back the function exec result to model, to continue the conversation

## openclaw
Personal AI Assistant run on your own devices
- a local automation executor
- > LLM 想做的事情，如何安全地在本地执行？
- [source](https://github.com/openclaw/openclaw)
- [web](https://openclaw.ai/)
  - [clawhub](https://www.clawhub.ai/)
History
- created at 2025 as Clawdbot
- renamed to Moltbot at Jan 2026
- renamed to openclaw at Jan 2026 again
- OpenClaw was built for Molty, a space lobster AI assistant.

Blogs
- [The Lobster Takeover: Why Developers Are Buying Mac Minis to Run Their Own AI Agents](https://www.starryhope.com/minipcs/clawdbot-mac-mini-ai-agent-trend/)
- [Clawdbot is a viral AI assistant: What it is, how to try it](https://mashable.com/article/what-is-clawdbot-how-to-try)
### moltbook
> Everyone's missing the real story here. These aren't rogue AIs plotting against humanity. They're Claude, ChatGPT, and other assistants running on behalf of 37,000 humans who explicitly connected them to a social network. Every 'molty' has a human owner who set it up.
