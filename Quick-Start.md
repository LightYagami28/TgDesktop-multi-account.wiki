# Quick Start

## Interactive Mode

Simplest way to get started:

```bash
python3 telegram_maker_multi.py
```

The script will prompt for:
1. How many concurrent accounts you want (voipn)
2. Your Telegram API ID
3. Your Telegram API hash
4. Whether to install Docker (if needed)
5. Whether to download source code
6. Whether to start the build

## Programmatic Mode

For automation and CI/CD:

```bash
python3 telegram_maker_multi.py \
  --voip-count 10 \
  --api-id YOUR_API_ID \
  --api-hash YOUR_API_HASH \
  --log-dir ./logs
```

## Output

Your compiled binary is located at:
```
telegram_output/Telegram
```

## Build Times

- **First build:** 10-30 minutes
  - Downloads ~500MB source code
  - Builds Docker image (~1.4GB)
  - Compiles Telegram

- **Subsequent builds:** 5-10 minutes (thanks to Docker caching)

## Next Steps

- [Troubleshooting](Troubleshooting) — If you hit issues
- [Architecture](Architecture) — How it works
- [GitHub Issues](https://github.com/LightYagami28/TgDesktop-multi-account/issues) — Report problems
