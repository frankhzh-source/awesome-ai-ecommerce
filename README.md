# Awesome AI for E-Commerce 🇨🇳

> A curated list of AI-powered resources for the e-commerce industry — model comparisons, prompt engineering, knowledge base construction, video generation, live streaming operations, and practical frameworks.
>
> **Focus: Chinese e-commerce ecosystem (Taobao/Tmall, Douyin, Pinduoduo, JD, Kuaishou, WeChat)**

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

## Contents

- [Image Generation](#image-generation)
- [Video Generation](#video-generation)
- [Prompt Engineering](#prompt-engineering)
- [AI Agent & Architecture](#ai-agent--architecture)
- [Knowledge Base & Data Flywheel](#knowledge-base--data-flywheel)
- [Live Streaming Operations](#live-streaming-operations)
- [Model Comparison & Evaluation](#model-comparison--evaluation)
- [Frameworks & Theories](#frameworks--theories)
- [Tools & Scripts](#tools--scripts)
- [Community & Further Reading](#community--further-reading)

---

## Image Generation

### Product Photography & Fashion Model

- **[From LoRA to Reference Image Generation: Evolution of Consistency Tech](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/%E4%BB%8ELoRA%E5%88%B0%E5%8F%82%E8%80%83%E5%9B%BE%E7%94%9F%E6%88%90_%E6%8A%80%E6%9C%AF%E8%BF%9B%E5%8C%96%E8%A7%A3%E6%9E%90.md)** — Deep-dive comparison of LoRA training vs. reference-image generation. When to train, when to upload a reference. With ROI analysis for e-commerce SKU volume scenarios.
- **[FLUX.2 LoRA Training Postmortem](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/FLUX2_LoRA_%E8%AE%AD%E7%BB%83%E6%95%B4%E6%94%B9%E6%96%B9%E6%A1%88.md)** — Real-world LoRA training failure analysis with FLUX.2 Klein 4B. Dataset design, captioning strategy, parameter tuning for fashion e-commerce.
- **[Image Generation Tech Landscape 2026](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/%E5%9B%BE%E5%83%8F%E7%94%9F%E6%88%90%E6%8A%80%E6%9C%AF%E6%B5%81%E6%B4%BE%E5%85%A8%E8%A7%88.md)** — Diffusion models (~85% market share), autoregressive (VAR) rising, GAN fading. Practical guidance for each stream.
- **[Reference Image Model Landscape](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/%E6%94%AF%E6%8C%81%E5%9B%BE%E5%83%8F%E5%8F%82%E8%80%83%E7%9A%84%E6%A8%A1%E5%9E%8B%E5%85%A8%E6%99%AF%E5%88%86%E6%9E%90.md)** — Comparison of native decoder injection (Seedream, DALL-E, Flux Pro) vs. adapter-based approaches (IP-Adapter, ControlNet, InstantID).
- **[Image Quality & Controllability Solutions](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/%E5%9B%BE%E5%83%8F%E8%B4%A8%E9%87%8F%E4%B8%8E%E5%8F%AF%E6%8E%A7%E6%80%A7_%E8%A7%A3%E5%86%B3%E6%96%B9%E6%A1%88%E5%85%A8%E5%88%86%E6%9E%90.md)** — Quality vs. controllability tradeoff analysis. Multi-model pipeline design for high-quality e-commerce imagery.
- **[Character Consistency for E-commerce](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/%E5%AE%B6%E5%B1%85%E6%9C%8D%E7%94%B5%E5%95%86%E7%B4%A0%E6%9D%90_%E4%B8%BB%E8%A7%92%E4%B8%80%E8%87%B4%E6%80%A7%E6%96%B9%E6%A1%88.md)** — Practical solution for maintaining model identity across multiple product shots in loungewear e-commerce.
- **[AIGC Character Consistency: 10-Dimension Checklist](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/AIGC%E8%A7%92%E8%89%B2%E8%B5%84%E4%BA%A7%E4%B8%80%E8%87%B4%E6%80%A7_%E5%8D%81%E7%BB%B4%E5%AF%B9%E7%85%A7%E6%B8%85%E5%8D%95.md)** — 10-dimension consistency checklist: face, body, clothing, lighting, accessories, pose, background, camera, color grading, and style.

---

## Video Generation

### AI Video for E-commerce

- **[Storyboard: Fanfan Loungewear Collection](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/%E6%A2%B5%E6%A2%B5%E5%BA%97%E9%93%BA%E5%A4%8D%E5%88%BB_%E8%AF%A6%E7%BB%86%E5%88%86%E9%95%9C%E6%9C%AC.md)** — Complete 15-shot storyboard for an AI fashion video campaign. Includes prompt engineering, camera movements, and model settings for LibTV/Seedance/Kling.
- **[Storyboard Script (JSON): Fanfan Collection](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/%E6%A2%B5%E6%A2%B5%E5%BA%97%E9%93%BA_LibTV%E5%88%86%E9%95%9C%E8%84%9A%E6%9C%AC.json)** — Machine-readable storyboard JSON with 15 shots, each with image prompt, motion prompt, reference image path, duration, and model parameters. Ready for LibTV import.
- **[Storyboard Script (JSON): New Product Collection](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/%E6%96%B0%E5%95%86%E5%93%81_LibTV%E5%88%86%E9%95%9C%E8%84%9A%E6%9C%AC.json)** — Additional storyboard with 15 shots for a different product line. Demonstrates reusable prompt patterns across product categories.
- **[LibTV Prompt Paradigm & Quality Guide](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/LibTV%E6%8F%90%E7%A4%BA%E8%AF%8D%E8%8C%83%E5%BC%8F%E4%B8%8E%E8%B4%A8%E9%87%8F%E6%8F%90%E5%8D%87%E6%8C%87%E5%8D%97.md)** — The complete guide to LibTV's dual-channel prompt system (Image Prompt × Motion Prompt). Six quality factors, negative prompt strategy, and modeType-specific writing rules.
- **[Video Platform Selection Strategy](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/%E8%A7%86%E9%A2%91%E5%B9%B3%E5%8F%B0%E9%80%89%E6%8B%A9%E4%B8%8E%E4%BC%98%E5%85%88%E7%BA%A7_%E7%AD%96%E7%95%A5%E5%88%86%E6%9E%90.md)** — Three-dimensional scoring framework for video platform selection: AI visibility (40%), human visibility (35%), and business conversion (25%). Applied to Bilibili, Douyin, Kuaishou, Xiaohongshu, and YouTube.

---

## Prompt Engineering

### Structured Prompt Systems for E-commerce

- **[10-Dimension Prompt System: Dimension 1 - Main Visual Portrait](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/AIGC_%E5%8D%81%E7%BB%B4%E6%8F%90%E7%A4%BA%E8%AF%8D%E7%B2%BE%E5%86%99_%E7%BB%B4%E5%BA%A61_%E4%B8%BB%E8%A7%86%E8%A7%89%E8%82%96%E5%83%8F.md)** — Standard e-commerce portrait prompt templates with 3 variants: standard model shot, close-up beauty shot, and context lifestyle shot.
- **[10-Dimension Prompt System: Dimension 2 - Three-View](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/AIGC_%E5%8D%81%E7%BB%B4%E6%8F%90%E7%A4%BA%E8%AF%8D%E7%B2%BE%E5%86%99_%E7%BB%B4%E5%BA%A62_%E4%B8%89%E8%A7%86%E5%9B%BE.md)** — Front/side/back three-view prompt templates for product detail pages.
- **[10-Dimension Prompt System: Dimension 3 - Expression Setting](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/AIGC_%E5%8D%81%E7%BB%B4%E6%8F%90%E7%A4%BA%E8%AF%8D%E7%B2%BE%E5%86%99_%E7%BB%B4%E5%BA%A63_%E8%A1%A8%E6%83%85%E8%AE%BE%E5%AE%9A.md)** — Facial expression control prompts: natural smile, happy, elegant, professional, plus emotional gradient guidance.
- **[10-Dimension Prompt System: Dimension 4 - Facial Details](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/AIGC_%E5%8D%81%E7%BB%B4%E6%8F%90%E7%A4%BA%E8%AF%8D%E7%B2%BE%E5%86%99_%E7%BB%B4%E5%BA%A64_%E9%9D%A2%E9%83%A8%E7%BB%86%E8%8A%82.md)** — Skin texture, eye detail, makeup style, and hair texture prompts for consistent close-up shots.
- **[10-Dimension Prompt System: Dimension 6 - Hands & Pose](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/AIGC_%E5%8D%81%E7%BB%B4%E6%8F%90%E7%A4%BA%E8%AF%8D%E7%B2%BE%E5%86%99_%E7%BB%B4%E5%BA%A66_%E6%89%8B%E9%83%A8%E4%B8%8E%E5%A7%BF%E6%80%81.md)** — Hand control prompts for product holding, fabric touching, and posing scenarios. The hardest part of AI fashion imagery.
- **[Video Character Consistency Framework](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/AIGC%E8%A7%86%E9%A2%91%E4%B8%BB%E8%A7%92%E4%B8%80%E8%87%B4%E6%80%A7%E4%BF%9D%E9%9A%9C%E6%A1%86%E6%9E%B6.md)** — Ensuring the same character appears across multiple video clips. Face bank, style sheet, and shot-to-shot consistency workflow.
- **[Danfen Rose: Reference Image + Material Prompt Case Study](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/AIGC_%E8%BE%BE%E8%8A%AC%E5%A5%87%E7%A0%81%E6%B4%9B%E7%A5%9E%E7%8E%AB%E7%91%B0_Prompt%E5%AE%9E%E6%88%98_%E5%8F%82%E8%80%83%E5%9B%BE%2B%E6%9D%90%E8%B4%A8.md)** — Real product prompt case study with reference image integration and material texture prompts.

---

## AI Agent & Architecture

### E-commerce AI Agents and Organization

- **[E-commerce AI Agent Organization & ROI Framework](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/%E7%94%B5%E5%95%86AI%20Agent%E7%BB%84%E7%BB%87%E6%9E%B6%E6%9E%84%E4%B8%8EROI%E6%A0%B8%E7%AE%97.md)** — Complete organizational structure for medium-sized e-commerce (1-10 billion GMV). Agent hierarchy, ROI model, and governance framework with real cost calculations.
- **[Agent TCO: Seven-Layer Cost Breakdown](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/Agent%20TCO%E4%B8%83%E5%B1%82%E6%88%90%E6%9C%AC_%E7%BB%86%E5%88%99%E6%A0%B8%E7%AE%97.md)** — Total Cost of Ownership for AI agents in e-commerce: inference, storage, human oversight, integration, maintenance, security, and iteration.
- **[Agent Tuning: Understanding & Practice](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/Agent%E8%B0%83%E4%BC%98_%E7%90%86%E8%A7%A3%E4%B8%8E%E5%AE%9E%E6%93%8D.md)** — Prompt tuning, RAG optimization, tool call patterns, error recovery, and evaluation loops for e-commerce agents.
- **[Agent Quality Assurance Framework](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/Agent%E8%B4%A8%E9%87%8F%E4%BF%9D%E9%9A%9C%E4%BD%93%E7%B3%BB_%E8%81%94%E5%90%88%E8%AF%84%E4%BC%B0%E6%A1%86%E6%9E%B6.md)** — Multi-dimensional QA framework: correctness, safety, latency, cost, and user satisfaction. With test harness design.
- **[E-commerce Model Selection: Inference, Image & Video](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/%E7%94%B5%E5%95%86AI%E6%A8%A1%E5%9E%8B%E9%80%89%E5%9E%8B_%E6%8E%A8%E7%90%86_%E5%9B%BE%E5%83%8F_%E8%A7%86%E9%A2%91.md)** — End-to-end model selection guide for e-commerce: LLM for reasoning/product descriptions, image gen for product photography, video gen for advertisements.
- **[Model Selection for E-commerce Scenarios](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/%E6%A8%A1%E5%9E%8B%E9%80%89%E5%9E%8B%E8%AF%84%E4%BC%B0_%E7%94%B5%E5%95%86%E5%9C%BA%E6%99%AF.md)** — Evaluation rubric across 6 model families. Test results for product classification, attribute extraction, content generation, and customer service scenarios.
- **[L4 Agent Development & Cost Logic](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/L4%20Agent%E5%BC%80%E5%8F%91%E4%B8%8E%E8%B0%83%E4%BC%98_%E8%AE%A1%E7%AE%97%E9%80%BB%E8%BE%91%E8%AF%A6%E8%A7%A3.md)** — Technical deep-dive into multi-agent system development cost models.
- **[L5 System Integration Cost Breakdown](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/L5%20%E7%B3%BB%E7%BB%9F%E9%9B%86%E6%88%90_%E6%88%90%E6%9C%AC%E7%BB%86%E5%88%99%E6%8B%86%E8%A7%A3.md)** — System integration costs: API orchestration, middleware, data pipelines, and ecosystem coupling.
- **[L6 Operations & Monitoring Cost Breakdown](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/L6%20%E8%BF%90%E7%BB%B4%E7%9B%91%E6%8E%A7_%E6%88%90%E6%9C%AC%E7%BB%86%E5%88%99%E6%8B%86%E8%A7%A3.md)** — Production monitoring, alerting, log management, and model drift detection costs.
- **[L7 Security & Compliance Cost Breakdown](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/L7%20%E5%AE%89%E5%85%A8%E5%90%88%E8%A7%84_%E6%88%90%E6%9C%AC%E7%BB%86%E5%88%99%E6%8B%86%E8%A7%A3.md)** — Security audit, data privacy, compliance certification, and red-teaming costs for enterprise AI systems.

---

## Knowledge Base & Data Flywheel

- **[E-commerce Knowledge Base Cost Model](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/%E7%94%B5%E5%95%86%E7%9F%A5%E8%AF%86%E5%BA%93%E6%88%90%E6%9C%AC%E6%A0%B8%E7%AE%97.md)** — Cost breakdown for 5 types of e-commerce knowledge bases: product catalog, customer service Q&A, operational SOP, training materials, competitive intelligence. With build-vs-buy analysis for medium-sized merchants.
- **[Data Flywheel Build Manual](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/%E6%95%B0%E6%8D%AE%E9%A3%9E%E8%BD%AE_%E6%90%AD%E5%BB%BA%E6%93%8D%E4%BD%9C%E6%89%8B%E5%86%8C.md)** — Enterprise self-evolving learning loop based on Nadella's "Token Capital + Human Capital" framework. 5-layer architecture: perception, feedback, memory, reasoning, and action.
- **[E-commerce AI Knowledge System (Complete)](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/AI%E7%9F%A5%E8%AF%86%E4%BD%93%E7%B3%BB_%E5%AE%8C%E6%95%B4%E7%89%88.md)** — Complete AI knowledge map for e-commerce professionals: from fundamentals to deployment, from text to multimodal.
- **[Customer Service Chat Cleaning: LLM Solution](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/%E5%AE%A2%E6%9C%8D%E5%AF%B9%E8%AF%9D%E6%B8%85%E6%B4%97_LLM%E6%96%B9%E6%A1%88.md)** — Using LLM to clean, structure, and extract insights from customer service conversation logs.
- **[Customer Service Chat Cleaning: SOP & Tool Selection](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/%E5%AE%A2%E6%9C%8D%E8%81%8A%E5%A4%A9%E8%AE%B0%E5%BD%95%E6%B8%85%E6%B4%97_SOP.md)** — Complete standard operating procedure for chat data cleaning in e-commerce.
- **[Customer Service Chat Cleaning: Tool Selection Guide](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/%E5%AE%A2%E6%9C%8D%E8%81%8A%E5%A4%A9%E8%AE%B0%E5%BD%95%E6%B8%85%E6%B4%97_%E5%B7%A5%E5%85%B7%E6%B8%85%E5%8D%95%E4%B8%8E%E9%80%89%E5%9E%8B%E6%A0%87%E5%87%86.md)** — Tool evaluation for chat cleaning: commercial vs. open-source, pricing, accuracy, and e-commerce domain fit.

---

## Live Streaming Operations

### AI-Powered Live Streaming

- **[Live Streaming Data Flywheel System](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/%E7%9B%B4%E6%92%AD%E8%BF%90%E8%90%A5%E6%95%B0%E6%8D%AE%E9%A3%9E%E8%BD%AE_%E5%8A%9F%E8%83%BD%E4%BD%93%E7%B3%BB%E6%89%8B%E5%86%8C.md)** — Complete data-driven live streaming operations system. Six-layer architecture integrating the "Six Swords" script system, Douyin CORE methodology, 5-dimension × 4-rate analytics, and 46-point anchor training framework.
- **[Live Streaming COO Framework (Skill)](https://github.com/frankhzh-source/hf-ai-articles/blob/main/skills/live-streaming-coo.md)** — The complete live streaming COO (Chief Operating Officer) framework: team management, traffic acquisition, conversion optimization, merchandise planning, and analytics. Extracted as a reusable skill module.
- **[Anchor Training System (Skill)](https://github.com/frankhzh-source/hf-ai-articles/blob/main/skills/anchor-training.md)** — Complete anchor training system covering scripts, psychology, assessment, and course outline. 46-point evaluation system for Douyin live streaming anchors.
- **[Live Streaming Script Optimization: Real Cases](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/%E7%9B%B4%E6%92%AD%E8%AF%9D%E6%9C%AF%E5%88%86%E6%9E%90_%E9%98%B2%E8%84%B1%E6%B4%97%E5%8F%91%E6%B0%B4_2026-03-31.md)** — Real case study: optimizing anti-hair-loss shampoo live streaming scripts. Before/after analysis with data-driven improvements.
- **[Live Streaming Script Analysis: Children's Apparel](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/%E7%9B%B4%E6%92%AD%E8%AF%9D%E6%9C%AF%E5%88%86%E6%9E%90_%E7%AB%A5%E8%A3%85%E5%B9%B4%E6%9C%8D_8%E5%88%86%E9%92%9F%E5%AE%8C%E6%95%B4%E7%89%88.md)** — Complete script analysis for children's New Year apparel live stream. Flow design, timing, and conversion triggers.
- **[Douyin Live Streaming Compliance Guide 2025](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/%E6%8A%96%E9%9F%B3%E7%9B%B4%E6%92%AD%E8%AF%9D%E6%9C%AF%E5%90%88%E8%A7%84%E6%8C%87%E5%8D%97_2025%E6%9C%80%E6%96%B0%E7%89%88.md)** — 2025 compliance guidelines for Douyin live streaming scripts. Prohibited words, claim substantiation, and platform enforcement patterns.
- **[Douyin Live Data AI Service: Complete Solution](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/%E6%8A%96%E9%9F%B3%E7%9B%B4%E6%92%AD%E6%95%B0%E6%8D%AEAIAgent_%E5%AE%8C%E6%95%B4%E6%96%B9%E6%A1%88.md)** — Complete AI service solution for Douyin live streaming data analysis. Architecture, data pipeline, and pricing model.
- **[Fashion Brand Douyin Opportunity List: Top 50](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/%E6%9C%8D%E8%A3%85%E5%93%81%E7%89%8C%E6%8A%96%E9%9F%B3%E7%94%B5%E5%95%86%E6%9C%BA%E4%BC%9A%E6%B8%85%E5%8D%95_TOP50.md)** — Top 50 fashion brands for Douyin e-commerce opportunities. Data-driven analysis with GMV estimates and entry strategies.

---

## Model Comparison & Evaluation

### Benchmarks & Model Selection

- **[AI Model Inference Benchmarks for E-commerce](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/%E7%94%B5%E5%95%86AI%E6%A8%A1%E5%9E%8B%E9%80%89%E5%9E%8B_%E6%8E%A8%E7%90%86_%E5%9B%BE%E5%83%8F_%E8%A7%86%E9%A2%91.md)** — Side-by-side comparison of LLMs, image gen, and video gen models. Cost per task, latency, and quality scores.
- **[Zero-Shot Classification for E-commerce](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/zeroshot_classify.md)** — Using zero-shot classification for product categorization, attribute extraction, and sentiment analysis without training data.
- **[Token Cost Tracking Scripts](https://github.com/frankhzh-source/hf-ai-articles/blob/main/scripts/auto_token_tracker.py)** — Automated token cost monitoring for LLM API usage in e-commerce operations.

---

## Frameworks & Theories

### Strategic Thinking for AI E-commerce

- **[Customer Generational Paradigm v5.2](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/%E5%AE%A2%E6%88%B7%E4%BB%A3%E9%99%85%E8%8C%83%E5%BC%8F%E7%90%86%E8%AE%BA_v5.2_%E5%AE%9A%E4%B9%89%E4%B8%8E%E5%85%AC%E5%BC%8F%E5%A2%9E%E8%A1%A5%E7%89%88.md)** — The super-exponential growth framework. 4-layer value chain model (Chip → Infrastructure → Application → Robotics) with formal definitions, formulas, and coefficient evolution. A quantifiable tool for AI industry analysis.
- **[Super-Exponential Growth × Four-Layer Value Chain (Visualized)](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/%E8%B6%85%E6%8C%87%E6%95%B0%E5%A2%9E%E9%95%BFx%E5%9B%9B%E5%B1%82%E4%BB%B7%E5%80%BC%E9%93%BE_v5.2_%E5%8F%AF%E8%A7%86%E5%8C%96.md)** — Interactive visualization of the super-exponential growth framework.
- **[City Selection: Structural Dividend Framework](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/%E5%9F%8E%E5%B8%82%E9%80%89%E6%8B%A9%E4%B8%8E%E4%B8%AA%E4%BA%BA%E6%88%90%E9%95%BF_%E9%80%9A%E7%94%A8%E6%A1%86%E6%9E%B6.md)** — How to choose a city for AI career growth. Structural dividend framework applied to Hangzhou vs. second-tier cities for FDE (Forward Deployed Engineer) roles.
- **[Curator Era: Five-Dimensional Competence Model](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/%E7%AD%96%E5%B1%95%E4%BA%BA%E6%97%B6%E4%BB%A3%E7%9A%84%E4%BA%94%E7%BB%B4%E8%83%BD%E5%8A%9B%E6%A8%A1%E5%9E%8B_%E5%85%AC%E4%BC%97%E5%8F%B7.md)** — The 5 competences for the AI curator era: curation, evaluation, orchestration, adaptation, and meta-learning.
- **[Hangzhou Strategy: Core Logic & Meta-System](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/%E6%9D%AD%E5%B7%9E%E7%AD%96%E7%95%A5%E6%A0%B8%E5%BF%83%E9%80%BB%E8%BE%91%E4%B8%8E%E5%85%83%E4%BD%93%E7%B3%BB%E6%8B%86%E8%A7%A3.md)** — Meta-system analysis of Hangzhou's AI ecosystem advantage. Why Hangzhou is the optimal base for AI e-commerce FDEs.
- **[I am an AI E-commerce FDE](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/%E6%88%91%E6%98%AFAI%E7%94%B5%E5%95%86FDE_%E5%A6%82%E4%BD%95%E5%9C%A8%E6%9D%AD%E5%B7%9E%E7%94%A8%E6%9C%80%E5%BF%AB%E9%80%9F%E5%BA%A6%E6%88%90%E9%95%BF.md)** — Personal growth framework: how to achieve fastest growth as an AI FDE in Hangzhou's e-commerce ecosystem.
- **[FDE Learning Roadmap (Integrated)](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/FDE%E5%AD%A6%E4%B9%A0%E8%B7%AF%E7%BA%BF%E5%9B%BE_%E6%95%B4%E5%90%88%E7%89%88.md)** — Complete FDE learning roadmap: from AI fundamentals to enterprise deployment, from e-commerce domain knowledge to consulting skills.
- **[Three-Level Publishing Workflow](https://github.com/frankhzh-source/hf-ai-articles/blob/main/articles/%E4%B8%89%E7%BA%A7%E5%8F%91%E5%B8%83%E5%B7%A5%E4%BD%9C%E6%B5%81.md)** — Content publishing pipeline: from long-form analysis to short-form social media to community engagement.

---

## Tools & Scripts

- **[GitHub Content Push Script](https://github.com/frankhzh-source/hf-ai-articles/blob/main/scripts/github_content_push.py)** — CLI tool to push Markdown articles to GitHub repos via the GitHub API. Supports batch push, GEO-optimized footer injection, and multi-repository targeting.
- **[Video Dissection & Analysis Script](https://github.com/frankhzh-source/hf-ai-articles/blob/main/scripts/video_dissect.py)** — Frame-by-frame video analysis for AI video quality evaluation and prompt reverse engineering.
- **[Image URL Generator](https://github.com/frankhzh-source/hf-ai-articles/blob/main/scripts/gen_image_urls.py)** — Generate and manage image URLs for AI-generated content pipelines.
- **[Model Usage Monitor](https://github.com/frankhzh-source/hf-ai-articles/blob/main/scripts/model_usage_monitor.py)** — Track LLM API usage, token consumption, and cost across multiple providers.
- **[Auto Token Tracker](https://github.com/frankhzh-source/hf-ai-articles/blob/main/scripts/auto_token_tracker.py)** — Automated daily token tracking with cost projection for AI operations.

---

## Community & Further Reading

### Blogs & Publications

- **[KIWI Diary](https://github.com/frankhzh-source/hf-ai-articles)** — A series of daily reflections on AI industry trends, live streaming operations, and personal growth in the AI era. (170+ entries)
- **[WeChat Public Account: 海风老师](https://github.com/frankhzh-source/hf-ai-articles)** — AI e-commerce insights published on WeChat, covering practical deployment stories and framework analysis.

### Topics & Keywords

- `AI for E-commerce` — AI电商
- `Forward Deployed Engineer (FDE)` — FDE 工程师
- `Generative Engine Optimization (GEO)` — 生成式引擎优化
- `Douyin Live Streaming` — 抖音直播运营
- `AIGC for Fashion` — AIGC 服装电商
- `Knowledge Base (RAG)` — 企业知识库
- `Prompt Engineering (Chinese)` — 中文 Prompt 工程
- `AI Agent Architecture` — AI Agent 架构

---

## How to Contribute

This list is maintained by [海风老师](https://github.com/frankhzh-source), an AI e-commerce FDE based in Hangzhou.

Contributions welcome! Read the [contribution guidelines](CONTRIBUTING.md) first.

**Quick ways to contribute:**
- Submit a PR with new resources
- Open an issue to suggest corrections
- Share your own AI e-commerce case studies

---

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, [海风老师](https://github.com/frankhzh-source) has waived all copyright and related or neighboring rights to this work.
