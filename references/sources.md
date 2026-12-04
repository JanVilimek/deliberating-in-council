# Sources

Primary references used to design this skill. Prefer measured protocols and
clear engineering write-ups over folklore prompts.

## Multi-agent deliberation

1. **Mixture-of-Agents (MoA)** - Wang et al., arXiv:2406.04692  
   https://arxiv.org/abs/2406.04692  
   Layered proposers + aggregators; strong AlpacaEval / MT-Bench / FLASK results.

2. **Multiagent Debate** - Du et al., arXiv:2305.14325  
   https://arxiv.org/abs/2305.14325  
   Independent answers then iterative peer-conditioned revision; gains on math
   and factuality; notes wrong-consensus risk.

3. **CollabEval** - multi-agent LLM-as-judge collaboration  
   https://arxiv.org/html/2603.00993  
   Independent judges → consensus check → bounded discussion → final judge.

4. **Multi-Agent Debate for LLM Judges with Adaptive Stability Detection**  
   arXiv:2510.12697 - https://arxiv.org/abs/2510.12697  
   Debate rounds with early stop on agreement / stability.

5. **LLM Council (engineering protocol)** - Karpathy `llm-council`  
   https://github.com/karpathy/llm-council  
   Stage 1 independent → Stage 2 anonymized peer rank → Stage 3 chairman.

6. **Bayesian Dialectical Argumentation for multi-LLM councils** - arXiv:2610.02005  
   https://arxiv.org/abs/2610.02005  
   Calibration and robustness under persistent unreliable members.

7. **LLMs as Meta-Judges** - arXiv:2504.17087  
   https://arxiv.org/abs/2504.17087  
   Weighted average, majority vote, and panel discussion strategies.

8. **Majority conformity / agreement ≠ correctness** - arXiv:2511.07784  
   https://arxiv.org/abs/2511.07784  
   Agents can converge on majority answers that are wrong; treat agreement as
   an efficiency signal, not proof.

9. **Conformity and social influence in multi-agent LLM settings** -
   arXiv:2509.05396  
   https://arxiv.org/abs/2509.05396  
   Majority pressure can silence grounded minorities; Chair may privilege
   evidence + external verifier over vote count.

## Skill efficacy and harm

10. **SkillsBench** - arXiv:2602.12670  
    https://arxiv.org/abs/2602.12670  
    Paired no-skill vs curated-skill; large average lifts on expertise-heavy tasks;
    focused skills outperform bloated bundles.

11. **SWE-Skills-Bench** - arXiv:2603.15401  
    https://arxiv.org/abs/2603.15401  
    Paired with/without on SWE requirements; most public skills ineffective;
    average Δ near zero; golden and harmful tails exist.

12. **HarmfulSkillBench** - arXiv:2604.15415  
    https://arxiv.org/abs/2604.15415  
    ~4.93% harmful skills in large registries; pre-installed / install-framed
    harmful skills raise harm scores vs bare harmful asks.

13. **Agent Skills in the Wild (security at scale)** - arXiv:2601.10338  
    https://arxiv.org/abs/2601.10338  
    Large-scale vulnerability patterns in published skills.

14. **Progressive disclosure of agent skills** - arXiv:2609.35692  
    https://arxiv.org/abs/2609.35692  
    Token savings and retrieval quality vs eager full-body loading.

## How this skill maps sources → protocol

| Protocol piece | Main sources |
|----------------|--------------|
| Independent first | MoA, Du debate, CollabEval, LLM Council |
| Diverse proposers when available | MoA layer-1; same-model roles = fallback |
| Anonymized peer rank + shuffled order | LLM Council; favoritism / position bias |
| Bounded rounds + early stop | Du, CollabEval, Adaptive Stability |
| Agreement ≠ correctness / Chair minority | Du wrong-consensus; arXiv:2511.07784, 2509.05396 |
| Aggregator / Chair synthesis | MoA aggregators; LLM Council Stage 3 |
| Paired skill measurement | SkillsBench, SWE-Skills-Bench |
| Harm gate + install framing | HarmfulSkillBench, Skills in the Wild |
| Keep-list / ADD bias | Portable ADD/keep-list audit practice (optional sibling authoring-skills if present) |
| Publish honesty / prior art | This file + README Prior art section |
