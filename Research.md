# Data Research

## Research on Acts

# AI Research

## Research on DeepSeek OCR vs Google Gemini Files API

### How it was done

Both workloads use an agentic workflow, which uses a map-reduce approach where
We feed each page and do the LLM ops, and then aggregate to get the final response.

### OCR Cost & Performance Comparison

| Metric | HuggingFace Hosted (DeepSeek) | Gemini Files API (2.0 Flash) |
| :--- | :--- | :--- |
| **Infrastructure** | 1xL4 NVIDIA GPU (8 vCPU, 30GB RAM) | Serverless / Managed |
| **Pricing Model** | Hourly Rental (**$0.80 / hr**) | Pay-per-token |
| **Input Tokens** | 184,500 | ~187,000 |
| **Output Tokens** | 72,923 | *Pending Calculation* |
| **Duration** | ~434 seconds (~7.2 mins) | ~20 mins <sup><a href="#fn1">[1]</a></sup> |
| **Total Cost** | **$0.36** | **$0.03** |

### Key Observations
* **Cost Efficiency:** The Gemini 2.0 Flash approach is approximately **12x cheaper** ($0.03 vs $0.36) for effectively the same workload.
* **Token Alignment:** The input token counts are nearly identical (~1.3% difference), suggesting the inputs were processed similarly by both tokenizers.
* **Accuracy:** The accuracy of Gemini 2.0 Flash was comparatively higher than that of DeepSeek OCR. Maybe more gridding on the prompt would yield better accuracy, but the costs associated with that fine-tuning would be higher. So far, we have spent **14.19 USD** to set up the environment, keep going back and forth, and make the changes required. So effectively this would still be a higher cost as we don't have access to CUDA in the local environment to offload some of the cumbersome test and development tasks away from HGF infrastructure.

### Key Takeaways

Still, if we try custom workflows, I think HGF is quite useful. 

# Engineering Research

# FootNotes

<a name="fn1">[1]</a>: The file upload time is included here. Our logic here uploads page by page, and we tried an 80-page Gazette. 