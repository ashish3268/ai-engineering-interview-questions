 Answer Format Strategy                                                                                                                             
                        
  Three types of questions need different answer styles:
                                                                                                                                                     
  ┌────────────────────────────────────────────────────────────┬─────────────────────────────────────────────────┬───────────────────────────────┐   
  │                            Type                            │                     Format                      │            Example            │   
  ├────────────────────────────────────────────────────────────┼─────────────────────────────────────────────────┼───────────────────────────────┤   
  │ Conceptual ("What is X?", "How does X work?")              │ 3-5 sentence explanation + key points/diagram   │ "What is Flash Attention?"    │   
  │                                                            │ in text                                         │                               │   
  ├────────────────────────────────────────────────────────────┼─────────────────────────────────────────────────┼───────────────────────────────┤   
  │ Scenario/Troubleshooting ("Your system does X. How do you  │ Problem → Root cause → Solution steps           │ "Your RAG is                  │   
  │ fix it?")                                                  │                                                 │ hallucinating..."             │   
  ├────────────────────────────────────────────────────────────┼─────────────────────────────────────────────────┼───────────────────────────────┤   
  │ Design ("Design an X system")                              │ Components → Architecture → Trade-offs →        │ "Design a document Q&A        │
  │                                                            │ Considerations                                  │ system"                       │   
  ├────────────────────────────────────────────────────────────┼─────────────────────────────────────────────────┼───────────────────────────────┤
  │ Coding ("Implement X")                                     │ Brief explanation + code snippet in Python      │ "Implement a basic RAG        │   
  │                                                            │                                                 │ pipeline"                     │   
  └────────────────────────────────────────────────────────────┴─────────────────────────────────────────────────┴───────────────────────────────┘
                                                                                                                                                     
  ---             
  Proposed Phases (Priority Order)
                                  
  Phase 1 — LLM Fundamentals (28 unanswered)
  Why first: These are foundational — asked in every AI interview. Completing them also unlocks understanding for all other sections.                
                                                                                                                                                     
  Key unanswered questions to tackle:                                                                                                                
  - Transformer architecture & components                                                                                                            
  - WordPiece / SentencePiece            
  - Multi-head attention — why multiple heads?
  - Top-p vs Top-k sampling                                                                                                                          
  - Flash Attention, GQA, RoPE
  - Autoregressive vs masked LM                                                                                                                      
  - Model distillation, dense vs sparse models
  - Scenario questions (context window overflow, repetition, hallucination, etc.)                                                                    
                                                                                                                                                     
  ---                                                                                                                                                
  Phase 2 — Prompt Engineering (29 unanswered)                                                                                                       
  Why second: Heavily tested, and answers are relatively concise. High ROI.                                                                          
                                                                           
  Key clusters:                                                                                                                                      
  - CoT, self-consistency, tree-of-thought, ReAct                                                                                                    
  - System prompts, role prompting, prompt chaining                                                                                                  
  - Prompt injection defense, jailbreaking                                                                                                           
  - Prompt templates, meta-prompts, output parsers                                                                                                   
  - "Lost in the middle" problem                  
  - Scenario questions (inconsistent few-shot, sensitivity, multilingual)                                                                            
                  
  ---                                                                                                                                                
  Phase 3 — RAG (32 unanswered)
  Why third: RAG is the most common AI engineering pattern in production.                                                                            
                  
  Key clusters:                                                                                                                                      
  - Chunking strategies (fixed, semantic, recursive, parent-child)
  - Hybrid search, re-ranking, query transformation (HyDE, decomposition)                                                                            
  - Graph RAG, Self-RAG                                                  
  - Evaluation (faithfulness, relevance, context precision/recall)                                                                                   
  - Handling structured data, multi-hop questions, citations                                                                                         
  - Scenario questions (hallucination despite context, slow retrieval, duplicates, access control)                                                   
                                                                                                                                                     
  ---                                                                                                                                                
  Phase 4 — AI Agents (26 unanswered)                                                                                                                
  Key clusters:                                                                                                                                      
  - ReAct, Plan-and-Execute patterns
  - Agent memory types, agent loop, stopping criteria                                                                                                
  - Tool design, error recovery, state management    
  - Security risks, guardrails, human-in-the-loop                                                                                                    
  - Multi-agent orchestration                                                                                                                        
                                                                                                                                                     
  ---                                                                                                                                                
  Phase 5 — Fine-Tuning (20 unanswered)
  Key clusters:                                                                                                                                      
  - RLHF, instruction tuning, SFT vs alignment
  - Prefix tuning vs prompt tuning vs LoRA    
  - Data preparation, hyperparameters                                                                                                                
  - Catastrophic forgetting, overfitting, domain fine-tuning                                                                                         
                                                                                                                                                     
  ---                                                                                                                                                
  Phase 6 — Vector Databases & Embeddings (21 unanswered)
  Key clusters:                                                                                                                                      
  - Sparse vs dense embeddings
  - Cosine similarity, dot product, Euclidean distance                                                                                               
  - Dimensionality, quantization, multi-modal embeddings
  - Multi-tenant indexing, embedding drift                                                                                                           
                                                                                                                                                     
  ---                                                                                                                                                
  Phase 7 — LLMOps & Production AI (37 unanswered)                                                                                                   
  Key clusters:                                                                                                                                      
  - AI product lifecycle, LLMOps vs MLOps
  - Serving, monitoring, observability, guardrails
  - Cost optimization, A/B testing, CI/CD for AI                                                                                                     
  - Prompt versioning, rate limiting, PII handling                                                                                                   
  - Streaming, structured output, semantic routing                                                                                                   
                                                                                                                                                     
  ---                                                                                                                                                
  Phase 8 — AI Infrastructure (19 unanswered)                                                                                                        
  Key clusters:                                                                                                                                      
  - GPU selection, model/tensor/pipeline parallelism
  - Continuous batching, speculative decoding       
  - FSDP vs DeepSpeed ZeRO                                                                                                                           
  - Profiling (TTFT, inter-token latency, GPU utilization)                                                                                           
  - Auto-scaling, cold start, model routing                                                                                                          
                                                                                                                                                     
  ---                                                                                                                                                
  Phase 9 — Evaluation & Testing (28 unanswered)                                                                                                     
  Key clusters:                                                                                                                                      
  - Evaluation-driven development
  - BLEU, ROUGE, BERTScore, G-Eval, LLM-as-judge
  - Red teaming, adversarial testing                                                                                                                 
  - RAG evaluation end-to-end                                                                                                                        
  - Bias detection, golden datasets, regression suites                                                                                               
                                                                                                                                                     
  ---                                                                                                                                                
  Phase 10 — AI Safety, Ethics, Responsible AI (44 unanswered)
  Key clusters:                                                                                                                                      
  - Hallucination mitigation, prompt injection types
  - Bias detection/mitigation, AI alignment         
  - GDPR/CCPA, PII handling, right to be forgotten                                                                                                   
  - Explainability vs interpretability            
  - EU AI Act, NIST AI RMF, model cards                                                                                                              
  - Differential privacy, data poisoning, adversarial attacks
                                                                                                                                                     
  ---                                                                                                                                                
  Phase 11 — Multi-Modal AI (26 unanswered)                                                                                                          
  Key clusters:                                                                                                                                      
  - Vision-language models, CLIP
  - Diffusion models (DALL-E, Stable Diffusion)
  - Multi-modal RAG, embeddings, content moderation
  - TTS/STT (Whisper), VQA, document understanding                                                                                                   
  - Early vs late fusion                                                                                                                             
                                                                                                                                                     
  ---                                                                                                                                                
  Phase 12 — Coding & Practical Implementation (22 unanswered)                                                                                       
  Requires code snippets in Python                                                                                                                   
   
  Key implementations:                                                                                                                               
  - RAG pipeline, semantic search, chunking strategies
  - Agent with tool use, function calling handler                                                                                                    
  - Conversation memory (sliding window, summary, buffer)
  - Retry with exponential backoff, streaming responses                                                                                              
  - Hallucination detection, prompt injection detection                                                                                              
  - Semantic caching, re-ranker, cosine similarity from scratch                                                                                      
                                                                                                                                                     
  ---                                                                                                                                                
  Phase 13 — AI System Design (36 unanswered)                                                                                                        
  Requires architecture descriptions                                                                                                                 
                  
  Key designs:
  - Customer support chatbot, document Q&A, code generation/review
  - Content moderation, recommendation system, multi-modal search                                                                                    
  - Medical diagnosis assistant, fraud detection                 
  - Latency vs quality trade-offs, caching, rate limiting                                                                                            
                                                                                                                                                     
  ---                                                                                                                                                
  Phase 14 — Behavioral & Scenario-Based (22 unanswered)                                                                                             
  Soft-skill + strategic thinking answers                                                                                                            
                  
  ---                                                                                                                                                
  Execution Options
                                                                                                                                                     
  Option A — Sequential by phase: Work through phases 1-14 in order, fully completing each before moving on.
                                                                                                                                                     
  Option B — Breadth-first pass: Write 1-2 key answers per section first, then go deep. Gives balanced coverage faster.                              
                                                                                                                                                     
  Option C — Targeted sections: You tell me which 2-3 sections are highest priority for your specific use case (e.g., interview coming up for a      
  RAG-heavy role).
                  