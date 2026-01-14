# Data Research

## Research on Acts

# AI Research

## Research on DeepSeek OCR vs Google Gemini Files API

### HuggingFace Hosted DeepSeek OCR

We have been using Hugging Face `1xL4 NVIDIA GPU: 8 vCPU; 30GB RAM; 24GB VRAM` rented at **0.80 USD** per hour. 

```json
{
  "total_duration_seconds": 433.71776700019836,
  "phase1_duration_seconds": 140.97427582740784,
  "phase2_duration_seconds": 292.7432761192322,
  "token_usage": {
    "total_input": 184500,
    "total_output": 72923
  }
}
```

The total cost for this execution was approximately **0.36 USD**

### Gemini Files API

We don't host anything, just using the Google Files API directly through Gemini. 
We used the `Gemini 2.0 Flash`. 

Input Tokens approximately 187000. Output tokens (yet to calculate through logs).

Cost **0.03 USD**


# Engineering Research