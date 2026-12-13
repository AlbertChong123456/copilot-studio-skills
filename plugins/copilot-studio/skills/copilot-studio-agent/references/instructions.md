# Instructions and descriptions

With generative orchestration, the agent picks topics, tools, knowledge and other agents by
reading their names and descriptions, then follows the agent instructions to fill inputs and
write the reply. Most "the agent did the wrong thing" bugs are description or instruction
bugs.

## Agent instructions

- Keep them short. Microsoft's own guidance says to treat instructions like code: if
  responses break, remove instructions and add them back one at a time.
- Use them for tone, format and the order of steps, not for system behaviour. Fallback
  handling and Adaptive Card behaviour belong in topics.
- Refer to tools by their exact name with a slash, for example
  `When the user has chosen a laptop, create the order with /Create Purchase Order.`
  This matters most when the agent has more than about five tools.
- Number multi-step procedures and say they run in order.
- Describe knowledge by what it contains ("the employee onboarding guide") rather than by
  file or site name.
- Say what to do when the answer isn't found, so the agent doesn't make one up.
- If the agent must not ask the user anything (for example, an autonomous trigger), say so.
- For MCP tools that search data, name the fields the agent needs. Broad requests make the
  planner call tools repeatedly.

Template:

```markdown
You help <who> with <what>.

When a user asks about <task>:
1. Get <data> with /<Tool Name>.
2. If <condition>, ask for <missing input>; otherwise continue.
3. Reply with <format: short list / table>, and cite the source.

If the answer isn't in your knowledge or tools, say you don't know and suggest <next step>.
Don't <thing it must never do>.
```

## Topic and tool descriptions

- One or two sentences: what it does and when to use it, in active voice, present tense.
- Use the user's words: keywords a user would actually type.
- Give similar topics or tools clearly different names and say what each one can't do,
  otherwise the orchestrator picks one unpredictably.
- A couple of example utterances in a description can help. Don't overdo it.

Example pair:

```text
Name: Current Weather
Description: Gives the weather right now for a city: temperature, rain, wind. Doesn't forecast.

Name: Weather Forecast
Description: Gives the forecast for the next 1 to 5 days for a city. Doesn't give current conditions.
```

## Review checklist

- [ ] Every tool or topic named in the instructions exists, spelled exactly.
- [ ] No two descriptions overlap.
- [ ] The agent knows what to do when nothing matches.
- [ ] Tested in the test panel with the activity map open.
