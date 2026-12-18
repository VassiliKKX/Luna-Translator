# Atlas Translator Phase 1 / 基础验证
Status: PoC — not runtime validated. Preserve upstream main. Use synthetic or public licensed audio only.
## macOS setup
Install Git, Docker Desktop (or approved compatible runtime), Xcode command line tools. Verify `git --version`, `docker compose version`, `swift --version`.
Clone this fork and checkout atlas/phase-1. Record git rev-parse HEAD. Review Dockerfiles and dependency lockfiles before building. Run `cp .env.example .env` only if .env does not exist. Set DEMO_MODE=true, BIND_ADDRESS=127.0.0.1, PORT=8088; leave all API keys blank. Set a unique ADMIN_PASSWORD locally (>=12 characters). Never commit .env.
Run `docker compose up --build -d --wait`; inspect `docker compose ps`. Open http://localhost:8088. Run simulation. Build native client with `swift build --package-path macos`; test with `swift test --package-path macos --filter 'LunaAudioCoreTests|LunaCommunityMacTests'`; launch `swift run --package-path macos LunaCommunityMac`. Use simulation before granting microphone/system audio permissions.
## Provider comparison
Only after reviewing outbound network destinations, set DEMO_MODE=false and configure one provider key at a time (GEMINI_API_KEY or OPENAI_API_KEY). Keep LUNA_API_KEY and DASHSCOPE_API_KEY empty and ENABLE_BAILIAN_TRANSLATE=false. Confirm model ID availability with provider before running. Restart with docker compose up -d --force-recreate --wait. Check provider selection. Never share keys or sensitive recordings. Use headphones.
## Proposed acceptance gates (not measured)
- Demo: login, subtitles, playback, stop and export; all pass.
- Live: same 16 kHz mono PCM WAV at 1x for each provider, >=30 clips per direction for zh/en, ja/zh, th/zh; record model, commit, network, TTFT/TTFA p50/p90, errors, cost and raw evidence.
- Initial targets: TTFT p90 <=3 s, TTFA p90 <=5 s, terminology >=95%, critical numeric/unit/negation errors zero in test set; no crashes in three 25-minute sessions per provider. These are provisional targets, not upstream guarantees.
- Verify final utterance, reconnect, system audio, export and retention. Ukrainian unsupported by documented adapter language lists: track as gap. Automatic multilingual return direction and meeting virtual mic are future work.
- No production approval until privacy review, dependency review and actual tests pass. Zero observed critical errors does not prove zero future errors.
## Evidence
Use phase1-results.csv; retain sanitized evidence locally. Stop with docker compose down (retains data). Delete recordings explicitly if needed; do not delete volumes without authorization.
