# farm-alpine-slow-bug

Reproduction showing that Farm builds are much slower in Docker when the base image is `oven/bun:alpine` rather than `oven/bun`.

## Reproduce

```bash
bun install
bun run docker-build-fast   # FROM oven/bun
bun run docker-build-slow   # FROM oven/bun:alpine
```

Both commands build the same React app and print the elapsed time, so the difference is visible directly.

## License

MIT
