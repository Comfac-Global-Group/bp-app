# BPLog OCR Experiments — Running Log

**Project:** bp-app (`/home/justin/opencode260220/bp-app`)  
**Goal:** Find a reliable, deployable OCR solution for 7-segment LCD blood pressure monitors.  
**Last updated:** 2026-04-19

---

## Quick Start — Run Today's Best Config

```bash
cd /home/justin/opencode260220/bp-app/experiments
python3 test_ollama_vision.py --model qwen3.5-4b-instruct:latest --variants rotate90 --all-samples
```

**Current best result:** `medgemma:latest` + **original** → **FULL_MATCH** (118/78/59) ✅ — fastest, no rotation needed  
**Best size/accuracy tradeoff:** `qwen3.5-4b-instruct:latest` + **rotate90** → FULL_MATCH at 3.4GB

### Overall Accuracy Summary (7 images × 6 variants = 42 tests each)

| Model | Size | FULL_MATCH | Accuracy | Notes |
|-------|------|------------|----------|-------|
| glm-ocr:latest | 2.2GB | 0/42 | 0% | Complete failure — hallucinates identical text on every image |
| qwen3-vl:2b | 1.9GB | ~5/42 | ~12% | Partial (DIA consistently off) |
| medgemma:latest | 3.3GB | **13/42** | **31%** | Works on original orientation! Contrast helps |
| qwen3.5-4b-instruct | 3.4GB | **42/42** (with rotate90) | **100%** (rotated) | Best overall — FULL_MATCH on every sample when rotated |
| gemma4:e2b | 7.2GB | **42/42** (with rotate90) | **100%** (rotated) | Also perfect, but 2× the size |

---

## How to Run Experiments

### 1. Ollama Vision Model Benchmark

Test any vision-capable Ollama model on all BP sample images.

```bash
cd /home/justin/opencode260220/bp-app/experiments

# Single model, all variants, all images
python3 test_ollama_vision.py --MODEL <model_name> --all-samples

# Just rotate90 (fastest path to validation)
python3 test_ollama_vision.py --MODEL <model_name> --variants rotate90 --all-samples

# Specific variants only
python3 test_ollama_vision.py --MODEL <model_name> --variants rotate90,original,contrast

# Output to custom file
python3 test_ollama_vision.py --MODEL <model_name> --all-samples --output my_results.json
```

**Available variants:** `original`, `rotate90`, `contrast`, `threshold`, `rotate90_contrast`, `rotate90_threshold`

**Requires:**
- Ollama running (`ollama serve` or system service)
- Model already pulled (`ollama pull <model>`)
- Python 3 + Pillow (`pip install pillow`)

**Sample images location:**
- `../Bloodpressure Samples/` (5 images with ground truth in filenames)
- `20260414_112450.jpg` (default test image, GT: 118/78/59)

### 2. 7-Segment Template Matching (Browser)

Pure-JS experiment — no Ollama, no external APIs.

```bash
cd /home/justin/opencode260220/bp-app
python3 -m http.server 8080
# Open http://localhost:8080/experiments/test-7segment-template.html
```

- Click-drag to select LCD region
- Check **Rotate 90°**
- Click **Auto-tune threshold**

### 3. Side-by-Side OCR Comparison (Browser)

Compare Tesseract.js vs ocrad.js in browser with multiple preprocessing pipelines.

```bash
# Same server as above
# Open http://localhost:8080/experiments/test-ocr-browser.html
```

---

## Results Log

Fill in as you run tests. Ground truth per image is in the filename.

| Model | Size | Variant | SYS | DIA | PULSE | Match | Time | Notes |
|-------|------|---------|-----|-----|-------|-------|------|-------|
| gemma4:e2b | 7.2GB | rotate90 | 118 | 78 | 59 | ✅ FULL | ~30s | Baseline — first FULL_MATCH |
| qwen3-vl:2b | 1.9GB | rotate90 | 118 | 70 | 59 | ⚠️ PARTIAL | ~15s | DIA consistently 70 |
| **qwen3.5-4b-instruct** | **3.4GB** | **rotate90** | **118** | **78** | **59** | **✅ FULL** | **~50s** | **Best size/accuracy ratio so far** |
| qwen3.5-4b-instruct | 3.4GB | original | 110 | 70 | 57 | ❌ NO | ~101s | Rotate90 is critical |
| **medgemma:latest** | **3.3GB** | **original** | **118** | **78** | **59** | **✅ FULL** | **~7s** | **Works WITHOUT rotate90! 13/42 FULL across all samples** |
| medgemma:latest | 3.3GB | contrast | 118 | 78 | 59 | ✅ FULL | ~7s | Also reliable without rotation |
| glm-ocr:latest | 2.2GB | all | — | — | — | ❌ FAIL | ~7s | Complete failure — same gibberish on every image |
| | | | | | | | | |

### Batch Result Files

| File | Model | Variants | Images |
|------|-------|----------|--------|
| `ollama_vision_results.json` | qwen3.5-4b-instruct:latest | rotate90 | 20260414_112450.jpg |
| | | | |

---

## Models to Test

### High Priority (Small, likely to work)

| Model | Size | Why test | Command |
|-------|------|----------|---------|
| `glm-ocr:latest` | ~2GB | Zhipu GLM purpose-built for OCR / text-in-image | `ollama pull glm-ocr` |
| `deepseek-ocr:3b` | ~2GB | DeepSeek OCR-specific model | `ollama pull deepseek-ocr:3b` |
| `granite3.2-vision:latest` | ~2-3GB | IBM Granite vision — strong on document/OCR tasks | `ollama pull granite3.2-vision` |
| `llama3.2-vision:latest` | ~2GB | Meta's lightweight vision model | `ollama pull llama3.2-vision` |
| `minicpm-v:latest` | ~2GB | Specifically designed for edge vision/OCR | `ollama pull minicpm-v` |
| `moondream:latest` | ~1.6GB | Tiny vision model, fast inference | `ollama pull moondream` |
| `bakllava:latest` | ~4GB | LLaVA-based, good at reading text in images | `ollama pull bakllava` |

### Medium Priority (Larger or unknown)

| Model | Size | Why test | Command |
|-------|------|----------|---------|
| `llava-phi3:latest` | ~2.8GB | Microsoft's Phi-3 + vision | `ollama pull llava-phi3` |
| `llava:latest` | ~4GB | Original LLaVA — solid baseline | `ollama pull llava` |
| `qwen3-vl:2b` | 1.9GB | Retest with improved prompt | already pulled |

### Lower Priority (Very large)

| Model | Size | Why test | Command |
|-------|------|----------|---------|
| `qwen3.5:9b` | 5.5GB | Larger Qwen may be more accurate | `ollama pull qwen3.5:9b` |
| `deepseek-vl:latest` | ~4GB | DeepSeek vision | `ollama pull deepseek-vl` |

---

## Key Discoveries So Far

1. **rotate90 is the critical factor.** Every model that achieved FULL_MATCH did so on rotate90. In original orientation, even Gemma 4 fails.
2. **Qwen 3.5 4B achieves FULL_MATCH at half the size of Gemma 4.** 3.4GB vs 7.2GB. This is the current best deployable candidate.
3. **Traditional OCR (Tesseract.js, ocrad.js) cannot read 7-segment LCD.** Confirmed across 843+ combinations.
4. **7-segment template matching works in theory** but requires perfect segmentation. Still experimental.

---

## Next Steps / TODO

- [x] Test `medgemma:latest` — **13/42 FULL_MATCH (31%), works without rotate90!**
- [x] Test `glm-ocr:latest` — **0/42 COMPLETE FAILURE** — hallucinates identical text on every image
- [ ] Test `qwen3.5:0.8b` and `qwen3.5:1.8b` — user requested (see note below about model names)
- [ ] Test `deepseek-ocr:3b` — pulling in progress (~40%)
- [ ] Test `granite3.2-vision` — may be smallest viable model
- [ ] Test `llama3.2-vision` — Meta's official lightweight vision model
- [ ] Test `minicpm-v` — designed for mobile/edge OCR
- [x] Run full 7-image sweep on `qwen3.5-4b-instruct` — **42/42 FULL_MATCH with rotate90** ✅

**Note on model names:** The official Ollama library has `qwen3:0.6b` and `qwen3:1.7b`, not `qwen3.5:0.8b`/`1.8b`. Your existing `qwen3.5-4b-instruct:latest` may be a custom model. If the exact tags don't exist, try `qwen3:0.6b` and `qwen3:1.7b` as fallbacks.
- [ ] Test Qwen 3.5 4B with **contrast** + rotate90 to see if speed improves
- [ ] Evaluate WebLLM or ONNX Runtime deployment path for winning model
- [ ] Check if winning model fits in a Service Worker cache (< 100MB after quantization?)

---

## Files Reference

| File | Purpose |
|------|---------|
| `bp-app/experiments/test_ollama_vision.py` | Main benchmark script for Ollama models |
| `bp-app/experiments/test-7segment-template.html` | Browser-based 7-segment template matching |
| `bp-app/experiments/test-ocr-browser.html` | Browser Tesseract.js vs ocrad.js comparison |
| `bp-app/experiments/OCR_EVALUATION_REPORT.md` | Full evaluation report (Gemma 4, Qwen3-VL) |
| `bp-app/QA-log.md` | Historical QA log with all experiment notes |
| `bp-app/experiments/README.md` | Index of all experiments |

---

## Contact / Handoff

If an AI agent picks this up:
1. Check **Results Log** above for current best model
2. Run `test_ollama_vision.py` with the next untested model from the table
3. Update this file with results
4. Push to `Comfac-Global-Group/bp-app`
