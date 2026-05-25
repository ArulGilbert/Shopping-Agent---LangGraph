An AI agent is a system that uses a language model (LLM) plus tools and state to complete tasks more reliably than a single prompt.

Instead of asking an LLM “pick the best phone” in one shot, an agent typically:

Plans/executes steps (implicitly or explicitly)
Calls tools (web search, browsers, APIs, databases, email, etc.)
Maintains state across steps (what it found, what it decided, what to do next)
Produces a final answer grounded in tool outputs
In Shopping Agent, the “tools” are things like Tavily web search, web page loading, YouTube search, and SMTP email sending.