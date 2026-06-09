# loomglass

A research observability dashboard. Point it at a [timemachine](https://github.com/danielbusnz-lgtm/timemachine) database and see every research job your agents run: the query, the as-of date, which sources got hit, how many results came back, cache hits, how long it took, and what it cost.

timemachine collects the data (it logs every job to SQLite). loomglass is the screen you read it on: a filterable job list, cost and latency charts, and a trace viewer for any single job.

Early days. Built with Next.js and Tailwind.

## Develop

```bash
npm install
npm run dev
```

Open http://localhost:3000.

## License

MIT
