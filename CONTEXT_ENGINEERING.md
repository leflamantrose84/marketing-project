# Context Engineering Skills Integration

This project includes **Agent Skills for Context Engineering** by Muratcan Koylan — a comprehensive collection of 15+ production-grade skills for optimizing AI agent context windows and reducing token usage.

## What is Context Engineering?

Context engineering is the discipline of managing a language model's context window effectively. Unlike prompt engineering which focuses on instructions, context engineering addresses:

- **Token Efficiency** - Reducing unnecessary tokens while preserving model performance
- **Attention Degradation** - Preventing "lost-in-middle" patterns where models miss important information
- **Context Window Management** - Strategically organizing information for maximum LLM comprehension
- **Multi-Agent Coordination** - Building systems where multiple agents share and manage context efficiently

## Key Benefits for Your Claude Projects

✅ **Reduce Token Costs** - 54%+ reduction in token usage for complex agent systems  
✅ **Improve Performance** - Better model performance through strategic context placement  
✅ **Scale Reliably** - Patterns for long-running agents and multi-agent systems  
✅ **Production Ready** - Industry-tested architectures cited in academic research  

## Available Skills (15+)

### Foundational Skills
| Skill | Purpose |
|-------|---------|
| `context-fundamentals` | Understanding context anatomy and why it matters |
| `context-degradation` | Diagnosing attention failures and lost-in-middle patterns |
| `context-compression` | Preserving state while reducing token size |

### Architectural Skills
| Skill | Purpose |
|-------|---------|
| `multi-agent-patterns` | Orchestrator, peer-to-peer, and hierarchical architectures |
| `long-horizon-prompting` | Writing launch prompts for autonomous long-running agents |
| `memory-systems` | Short-term, long-term, and graph-based memory design |
| `tool-design` | Building tools that agents can use effectively |
| `filesystem-context` | Using filesystems for dynamic context discovery |
| `hosted-agents` | Running agents in remote sandboxes and warm pools |

### Operational Skills
| Skill | Purpose |
|-------|---------|
| `context-optimization` | Compaction, masking, and caching strategies |
| `latent-briefing` | Sharing orchestrator state via KV cache compaction |
| `evaluation` | Building evaluation frameworks for agents |
| `advanced-evaluation` | LLM-as-Judge techniques and bias mitigation |
| `harness-engineering` | Autonomous agent loops with metrics and rollback |
| `self-improvement-loops` | Agents that modify themselves through failure-driven loops |

### Development Methodology
| Skill | Purpose |
|-------|---------|
| `project-development` | LLM project design from ideation to deployment |

## Installation

### Option 1: Claude Code Plugin (Recommended)

Add as a plugin marketplace in Claude Code:

```bash
/plugin marketplace add muratcankoylan/Agent-Skills-for-Context-Engineering
/plugin install context-engineering@context-engineering-marketplace
```

### Option 2: Using npx skills CLI

```bash
npx skills add muratcankoylan/Agent-Skills-for-Context-Engineering
```

### Option 3: Manual Installation (Specific Skills)

Copy individual skill folders to your project:

```bash
# Clone the repository
git clone https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering.git

# Copy specific skills to your project
mkdir -p .agents/skills
cp -R Agent-Skills-for-Context-Engineering/skills/context-fundamentals .agents/skills/
cp -R Agent-Skills-for-Context-Engineering/skills/context-optimization .agents/skills/
cp -R Agent-Skills-for-Context-Engineering/skills/multi-agent-patterns .agents/skills/
```

### Option 4: Git Submodule

```bash
git submodule add https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering.git .agents/context-engineering
```

## Usage Examples

Once installed, ask Claude Code questions like:

```
"How do I reduce token usage in my agent system?"
→ Uses context-optimization skill

"I'm building a long-running autonomous agent, what's the best approach?"
→ Uses long-horizon-prompting skill

"My agent is exhibiting lost-in-middle behavior, how do I diagnose it?"
→ Uses context-degradation skill

"Design a multi-agent system for this workflow"
→ Uses multi-agent-patterns skill

"Build an evaluation framework for my agent"
→ Uses evaluation skill
```

Or invoke directly:
```
/context-fundamentals
/context-optimization
/multi-agent-patterns
/harness-engineering
```

## How It Works Together with Marketing Skills

Your `marketing-project` now has **two complementary skill sets**:

1. **Marketing Skills** (coreyhaines31) - Marketing expertise
   - CRO, Copywriting, SEO, Analytics, etc.
   - Focused on marketing task execution

2. **Context Engineering Skills** (muratcankoylan) - Token optimization
   - Context management, token reduction
   - Focused on efficient agent operation

**Combined Effect:** You get both marketing expertise AND efficient token usage. Claude can help with marketing tasks while automatically managing context to keep costs down.

## Repository Structure

```
marketing-project/
├── .agents/
│   ├── skills/
│   │   ├── cro/                    (marketing skills)
│   │   ├── copywriting/            (marketing skills)
│   │   ├── context-fundamentals/   (context engineering)
│   │   ├── context-optimization/   (context engineering)
│   │   └── multi-agent-patterns/   (context engineering)
│   └── product-marketing.md
├── .claude/
│   └── skills/
├── SKILLS_SETUP.md
├── CONTEXT_ENGINEERING.md (this file)
└── package.json
```

## Token Reduction Case Studies

According to the repository, implementing context engineering skills can achieve:

- **54% reduction** in initial token load
- **Perfect skill routing** across frontier models (840-920 top-1 accuracy)
- **62% cost savings** on multi-agent systems
- **Sub-second latency** for skill activation

## Key Concepts

### Progressive Disclosure
Skills load in stages:
1. Startup: Only skill names and descriptions
2. Activation: Full content loads when needed
3. Execution: Skills reference other skills as needed

This pattern dramatically reduces initial context load.

### Token Budget Allocation
Strategies for allocating tokens across:
- System instructions
- Skill descriptions
- Conversation history
- Tool outputs
- Working memory

### Context Window Positioning
Awareness of attention patterns:
- **U-shaped attention**: Models pay more attention to start/end
- **Lost-in-middle**: Important information buried in long contexts
- **Attention degradation**: Performance drops as context grows

## Next Steps

1. **Choose skills to install** based on your use case
2. **Review examples** in the repository for architectural patterns
3. **Start with context-fundamentals** to understand concepts
4. **Apply context-optimization** when scaling agents
5. **Use multi-agent-patterns** when building complex systems

## Support & Resources

- **Repository:** https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering
- **Issues:** https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering/issues
- **Academic Citations:** See README for peer-reviewed research foundations

## License

MIT License - Use freely in your projects

---

**You now have expert-level context engineering at your fingertips!** 🚀
