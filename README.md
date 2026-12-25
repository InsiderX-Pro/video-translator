![video-translator header](assets/readme/header-simple.svg)

# video-translator

A skill for OpenClaw to translate/dub user videos via online service and return `preview_url`.

中文版: [README.zh-CN.md](README.zh-CN.md)

## Demo Video

https://github.com/user-attachments/assets/8f8e6307-7c09-40f1-981e-fdd118f400ef

## What It Does

- Accepts exactly one input source:
  - video file upload
  - public video URL
- Submits async job to remote service
- Polls job status until completion
- Returns final `preview_url` on success

## Workflow

![video-translator workflow](assets/readme/pipeline.svg)

1. Accept a local video file or `video_url`.
2. Run preprocessing, background separation, speaker diarization, ASR, translation, voice cloning, dubbing, subtitle rendering, and final mix/composition.
3. Submit an async job with `POST /video-trans/orchestrate`, then poll by `job_id`.
4. Return `preview_url` on success, or the API `error` on failure.

## Remote Service

- Base URL: `https://audiox-api-global.luoji.cn`
- Endpoints used:
  - `GET /video-trans/health`
  - `POST /video-trans/orchestrate`
  - `GET /video-trans/jobs/{job_id}`

## Required Credential

Set environment variable:

- `VIDEO_TRANSLATE_SERVICE_API_KEY`

The skill uses this key as:

- `Authorization: Bearer <api_key>`

## Model

`model` selects the AudioX product. Omit it to keep the original behaviour (`podcast`).

| `model` | Product | Source languages | Target languages |
| --- | --- | --- | --- |
| `podcast` (default) | 播客直译 | see direction rules below | `zh`, `en` |
| `pro` | AI 视频直译 Pro (keeps the original timbre) | `zh`, `ko`, `ja`, `en` | `zh`, `ko`, `en`, `fr`, `es`, `th`, `vi`, `lo` |
| `normal` | AI 视频直译 (similar voice) | `zh`, `ko`, `ja`, `en` | `zh`, `ko`, `en`, `fr`, `es`, `th`, `vi`, `lo` |

- Send `model=pro` when the user asks for Pro or to keep the original voice; `model=normal` for AI 视频直译.
- When the user wants a target language `podcast` cannot do (French, Thai, Vietnamese, Lao…), use `model=normal` and say so.
- `pro` / `normal` accept the same source and target (re-dub only) and require an `mp4` / `mov` / `webm` / `mkv` video.

## Translation context

Use `backgroundKnowledge` to explain character relationships or specify translations for names and terms. Both multipart and JSON accept this optional string. Use either `backgroundKnowledge` or `background_knowledge`, never both. Omit it or leave it empty for the usual translation.

Set `model` to `normal` or `pro`. Omitting `model` selects `podcast`, which rejects nonempty context with HTTP 400.

The combined limit is 1,000 CJK characters and other words. Each CJK ideograph, kana or Hangul syllable counts once. Other consecutive letters and digits count as one word. Raw input is limited to 8,000 UTF-16 code units, with an additional limit of 2,000 Unicode code points for Pro. Overlong requests return HTTP 400.

Set `VIDEO_TRANSLATE_SERVICE_API_KEY` in your environment and replace `input.mp4` with your video. This example requests English subtitles and asks the translator to use *Iris* for 小雨 and *Project Aurora* for 星河计划. Change `model=normal` to `model=pro` to keep the original voice.

```bash
curl -X POST "https://audiox-api-global.luoji.cn/video-trans/orchestrate" \
  -H "Authorization: Bearer ${VIDEO_TRANSLATE_SERVICE_API_KEY}" \
  -F "video=@input.mp4" -F "model=normal" \
  -F "sourceLanguage=zh" -F "targetLanguage=en" -F "show=true" \
  --form-string 'backgroundKnowledge=小雨是人名，统一译为 Iris。星河计划统一译为 Project Aurora。'
```

Use the returned `job_id` to [poll for the video](references/api-contract.md#get-video-transjobsjob_id). For a public video URL, see the [JSON example](references/api-contract.md#translation-context).

## Languages

Always convert language names to ISO 639-1 codes: `zh`, `en`, `ko`, `ja`, `fr`, `ru`, `es`, `de`, `th`, `vi`, `lo`.

`model=podcast` has fixed directions:

- `targetLanguage=en` requires `sourceLanguage=zh` (Chinese video to English).
- `targetLanguage=zh` requires `sourceLanguage` in `en`, `ko`, `ja`, `fr`, `ru`, `es`, `de`.
- Default `targetLanguage=en`; default source is `zh` for `en` and `en` for `zh`.
- Other combinations (e.g. Korean to English) are rejected; offer `model=normal` instead.

`model=pro` / `normal`:

- `sourceLanguage` in `zh`, `ko`, `ja`, `en` (default `zh`).
- `targetLanguage` in `zh`, `ko`, `en`, `fr`, `es`, `th`, `vi`, `lo` (default `en`).

The service validates the same rules and answers `400` with the allowed values.

## Subtitles

- `show`: whether subtitles are shown in the output video, default `false`.
- `bilingual`: whether subtitles are bilingual, default `false`.
- For bilingual subtitles, send both `show=true` and `bilingual=true`.

## Billing

Jobs are billed in AudioX credits (积分) from the account that owns the API key: `podcast` at the
播客直译 rate, `pro` / `normal` at their model rates. `error` is `INSUFFICIENT_BALANCE` when the
balance runs out.

## Error Handling

- Missing/invalid API key:
  - CN users -> `https://luoji.cn/studio/api-keys`
  - non-CN users -> `https://luoji.cn/studio/api-keys?lang=en-US`
- Credits insufficient (`INSUFFICIENT_BALANCE`):
  - CN users -> `https://luoji.cn/studio/wallet`
  - non-CN users -> `https://luoji.cn/studio/wallet?lang=en-US`
- Other failures: return API `error` text directly.

## Runtime Requirements

- `curl`
- `python3`

## Files

- `SKILL.md`: skill behavior and invocation rules
- `agents/openai.yaml`: agent metadata
- `references/api-contract.md`: API contract
- `scripts/curl_examples.sh`: quick test script
- `README.zh-CN.md`: Chinese guide with diagrams
- `assets/readme/`: README assets, including the project header, a Whisper-style video translation pipeline diagram, and English and Chinese demo videos
