# Troubleshooting

## Build Fails Silently

**Symptom:** No error message, but binary not created

**Solution:** Check Docker logs
```bash
docker logs <container_id>
docker ps          # List running containers
docker images      # List available images
```

## Permission Denied (Docker)

**Symptom:** `Got permission denied while trying to connect to Docker daemon`

**Solution:** Add user to docker group
```bash
sudo usermod -aG docker $USER
newgrp docker
# Re-run the script
```

## Out of Disk Space

**Symptom:** Build fails with "No space left on device"

**Solution:** Check available space
```bash
df -h
```

**Space requirements:**
- Source code: ~1.5GB
- Docker image: ~1.4GB
- Build artifacts: ~500MB
- **Total: ~5GB**

## API Credentials Invalid

**Symptom:** Build fails with API credential error

**Solution:**
1. Verify credentials at [my.telegram.org](https://my.telegram.org)
2. Ensure no special characters in API hash
3. Confirm API ID is numeric only

## Timeout During Download

**Symptom:** Git clone fails or hangs during source download

**Solution:** Clean up and retry
```bash
rm -rf tdesktop
# Try again with better network connection
```

## Docker Image Already Exists

**Symptom:** Script says image exists but doesn't work

**Solution:** Force rebuild
```bash
docker rmi tdesktop:centos_env
# Re-run script
```

## Build Hangs Indefinitely

**Symptom:** Build runs but never completes

**Possible causes:**
```bash
free -h              # Check memory (needs 4GB+)
top                  # Check CPU usage
docker stats         # Monitor container resources
```

**Solution:** Kill hanging container
```bash
docker kill <container_id>
docker ps -a         # List stopped containers
```

## Network/Proxy Issues

**Symptom:** Can't download source or dependencies

**Solution:** Check network connectivity
```bash
ping github.com
curl -I https://github.com
```

If behind proxy, set environment variables:
```bash
export http_proxy=http://proxy.example.com:8080
export https_proxy=http://proxy.example.com:8080
```

## Still Having Issues?

1. **Check logs:**
   ```bash
   tail -f tdesktop/telegram_build_*.log
   ```

2. **Report to Telegram:** [@LightYagami28](https://t.me/LightYagami28)

3. **Open GitHub Issue:** [GitHub Issues](https://github.com/LightYagami28/TgDesktop-multi-account/issues)

Include:
- Full error message
- OS and version
- Python version
- Docker version
- Relevant log output
