# Topics in YAML

A topic is an `AdaptiveDialog`: a trigger (`beginDialog`) followed by a list of `actions`
(nodes). The snippets below come from Microsoft's documentation. For anything else, copy the
shape from a topic that already exists in the workspace.

Microsoft notes that designing complex topics entirely in YAML isn't fully supported, and
syntax errors can break the conversation. Copy the topic before large edits, and check it
opens on the canvas after pushing.

## Minimal topic

```yaml
kind: AdaptiveDialog
beginDialog:
  kind: OnConversationStart
  id: main
  actions:
    - kind: SendActivity
      id: sendMessage_M0LuhV
      activity:
        text:
          - Hello, I'm {System.Bot.Name}. How can I help?
```

## Ask a question and store the answer

`init:` creates the variable the first time it is set.

```yaml
- kind: Question
  id: question_1
  alwaysPrompt: true
  variable: init:Topic.Continue
  prompt: Can I help with anything else?
  entity: BooleanPrebuiltEntity
```

## Branch with Power Fx

Conditions start with `=`.

```yaml
- kind: ConditionGroup
  id: condition-1
  conditions:
    - id: condition-1-item-0
      condition: =Topic.Continue = true
      actions:
        - kind: SendActivity
          id: sendMessage_4eOE6h
          activity: Go ahead. I'm listening.
```

## Call a REST API

```yaml
- kind: HttpRequestAction
  id: searchRequest
  url: = "https://api.example.com/search?q=" & System.KeywordSearchQuery
  response: Topic.searchResults
  responseSchema:
    kind: Record
    properties:
      results:
        type:
          kind: Table
          properties:
            title: String
            url: String
```

Prefer a connector or agent flow over a raw HTTP node when the API needs authentication:
connections keep credentials out of the topic.

## Custom knowledge source

A topic with the `OnKnowledgeRequested` trigger can fetch search results from your own API.
`System.KeywordSearchQuery` is the user's question already rewritten with conversation
context.

```yaml
kind: AdaptiveDialog
beginDialog:
  kind: OnKnowledgeRequested
  id: main
  intent: {}
  actions:
    # HttpRequestAction here, then map results to the format Copilot Studio expects
inputType: {}
outputType: {}
```

## Rules

- Every `id` must be unique in the topic. Rename ids on copied nodes.
- Variable scopes: `Topic.` (this topic), `Global.` (whole conversation), `System.`
  (read-only platform values).
- Topic names must not contain a period (`.`); solutions with such topics can't be exported.
- With generative orchestration, the topic's description decides when it runs. Write it
  with `references/instructions.md`.
- Generative orchestration chains at most 5 messages per topic or action chain and
  considers up to 128 topics or actions; split very large agents into child agents.
