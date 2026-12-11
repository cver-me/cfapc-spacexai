# Cosa Faccio a Piacenza

Public events in Piacenza, Italy, in your agent: concerts, exhibitions,
theatre, food festivals, family events and more, from the editors of
[cosafaccioapiacenza.it](https://cosafaccioapiacenza.it).

This plugin connects the remote MCP server
`https://mcp.cosafaccioapiacenza.it/mcp`. It is public, free and read-only:
no account, no API key, nothing to configure.

## Tools

| Tool | What it does |
|---|---|
| `recommend_events` | Recommends a few events that fit a person's interests, company, mood, things to avoid and dates. |
| `search_events` | Finds events that haven't ended by keywords, category and dates, in date order. |
| `get_event_details` | Full details of one event: venue, address, times, description and a link to its page. |

Event text is in Italian. Every result links to the event's page on the
website, which is the reference for dates and times.

## Try it

- Cosa c'è da fare a Piacenza questo weekend?
- Quali mostre ci sono a Piacenza questo mese?
- Mi piace il jazz e non amo la folla: qualche concerto nei prossimi giorni?

## Without the plugin

Add the server to any MCP client:

```json
{
  "mcpServers": {
    "cosa-faccio-a-piacenza": {
      "url": "https://mcp.cosafaccioapiacenza.it/mcp"
    }
  }
}
```

Setup for other clients: <https://mcp.cosafaccioapiacenza.it/>

## Links

- Support: <info@cosafaccioapiacenza.it>
- Privacy policy: <https://cosafaccioapiacenza.it/privacy-policy>
- Terms of use: <https://cosafaccioapiacenza.it/termini>
