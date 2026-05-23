# loomglass

An LLM observability dashboard. Point it at a [threadsmith](https://github.com/danielbusnz-lgtm/threadsmith) database and see every LLM call your apps make: what was sent, what came back, how many tokens, how long it took, and what it cost.

threadsmith collects the data (it logs every proxied request to SQLite). loomglass is the screen you read it on: a filterable request list, cost and latency charts, and a trace viewer for any single call.

Early days. Built with Next.js and Tailwind.

## Develop

```bash
npm install
npm run dev
```

Open http://localhost:3000.

## License

MIT
