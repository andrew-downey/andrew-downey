# Andrew Downey

Director of Engineering by day, home-automation tinkerer the rest of it. Northern Ireland.

Most of what I build lately is for AI agents: tools that stop them wasting context on work they've already finished, plus the kind of home systems I actually use myself rather than just wire up and forget.

## better-context

[better-context](https://github.com/anooserve/better-context) is the one I'm happiest with so far. Every message gets a stable `§N§` tag. The agent drops what it's done with — whole tool arcs, not just single results — and pulls anything back with one expand. Nothing rewrites history; drops are queued, not applied.

There are two versions. A [Laravel](https://github.com/anooserve/better-context) package (middleware and tools for the [Laravel AI SDK](https://laravel.com/docs/ai), on [Packagist](https://packagist.org/packages/anooserve/better-context)), and a [Hermes Agent](https://github.com/anooserve/better-context-hermes) context-engine plugin built on the same idea. I made both myself and donated them to [Anooserve](https://anooserve.com), which hosts them now.

## The rest of it

Home automation takes up most of the evenings — Home Assistant, heating control, e-ink dashboards for the kitchen wall. Then there's the usual sprawl: ESP32s, Pis, Proxmox, TrueNAS, things on the bench that only half work.

I build in public where I can. If a repo here looks unfinished, it probably is; I tend to start things and only tidy them up once they've earned it.

## Stack

Laravel · PHP · Vue · Nuxt · Tailwind CSS · TypeScript · Python · Go · MCP · Home Assistant · ESP32 & Raspberry Pi · Cloudflare · Docker · Proxmox · TrueNAS

## Support

If any of this is useful to you, [buy me a coffee on Ko-fi ☕](https://ko-fi.com/andrewdowney). No pressure either way.
