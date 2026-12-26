# Purvansh Arora

Machine learning engineer with 3+ years in production computer vision and MLOps. MS in Computer Engineering at NYU, graduating May 2027.

At Cashify I owned five segmentation and classification models running in 200+ retail stores, serving 10M+ inference requests on 500K+ device images. Most of my time went into the unglamorous half of ML: dataset curation, retraining pipelines, and keeping models reliable in production. The pipeline I built cut the model development cycle from two weeks to one or two days.

At NYU I am a teaching assistant for High Performance ML and Intro to ML.

## Selected work

- **[toolslip](https://github.com/purvansh17/toolslip)**: tests how AI agents go wrong when they call tools, across 30 tasks and 26 tools. Qwen models from 0.5B to 3B guessed IDs instead of looking them up and finished none of the multi-step tasks. Claude Haiku, Sonnet and Opus passed everything.
- **[Teaching a 0.5B language model arithmetic](https://github.com/purvansh17/dl-fa26-lora-challenge)** (with Ricardo Diaz): LoRA and GRPO took Qwen2.5-0.5B from 46.3% to 99.3% on validation with under 1M trainable parameters. The write-up covers 28 seeds and shows where GRPO stopped helping.
- **[Library Claim Agent](https://github.com/purvansh17/library-claim-agent)**: a voice-guided camera agent that reads book spines with Gemini, checks each title against Open Library, and sends uncertain items to a review queue. Every model call is traced and can be replayed.
- **[Do investor purchases predict NYC rents?](https://github.com/purvansh17/nyc-real-estate-ml)**: I expected yes. Across 415,827 home sales the answer is no, and I wrote down the tests before running them.
- **[ChatSentry](https://github.com/purvansh17/Zulip-Moderation-AI-Bot)** (team project): AI moderation for a Zulip community on Kubernetes. I worked on the inference service and wrote the monitor that promotes new models and rolls back on drift.
- **[Token Merging and FlashAttention](https://github.com/purvansh17/ToMe-Flash)** (team project): FlashAttention-2 alone made ViT inference 59% faster with no measurable accuracy loss. Adding Token Merging on top made it slower.

## Contact

[LinkedIn](https://linkedin.com/in/purvansharora) · purvansharora@gmail.com
