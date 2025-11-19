# Google Antigravity - AI Model Support

## Overview

Google Antigravity provides flexible AI model support, allowing developers to choose the best model for their specific tasks and preferences. While powered primarily by Google's Gemini 3 Pro, the platform supports multiple third-party models.

## Primary Model: Gemini 3 Pro

### Key Specifications

**Release Date**: November 18, 2025 (alongside Antigravity)

**Performance Benchmarks:**
- **SWE-Bench Verified**: 49.2%
- **Advanced Coding Benchmarks**: 76.2%
- **Reasoning**: Enhanced over Gemini 2.5 Pro
- **Visual Understanding**: Improved multimodal capabilities
- **Scientific Knowledge**: State-of-the-art performance

### Core Capabilities

**Advanced Reasoning**
- Multi-step problem decomposition
- Strategic planning for complex tasks
- Context-aware decision making
- Long-term dependency tracking

**Agentic Features**
- Designed specifically for agent-first workflows
- Native support for artifacts generation
- Multi-turn conversation management
- Task breakdown and orchestration

**Code Generation**
- Strong performance across multiple languages
- Framework-specific knowledge (React, Vue, Angular, etc.)
- Best practices and design patterns
- Refactoring and optimization suggestions

**Multimodal Understanding**
- Screenshot analysis and interpretation
- Visual UI validation
- Design feedback and suggestions
- Browser state comprehension

### Gemini 3 Integration Features

**Visual Layout Mode**
- Creates magazine-style, scrollable UIs
- Responsive design generation
- Custom widgets and components
- Data visualizations

**Dynamic View Mode**
- Interactive application generation from natural language
- Multi-modal output combining code and visual design
- Real-time interactive experiences

### Rate Limits (Public Preview)

- **Generous limits** for Gemini 3 Pro usage
- **Refresh Cycle**: Every 5 hours
- **Sufficient for**: Most development workflows during preview
- **Future Pricing**: To be determined post-preview period

## Third-Party Model Support

### Anthropic Claude Sonnet 4.5

**Strengths:**
- Alternative reasoning approach
- Strong performance on complex, nuanced tasks
- Excellent at understanding ambiguous requirements
- High-quality code explanations

**Use Cases:**
- Complex architectural decisions
- Refactoring legacy codebases
- Generating comprehensive documentation
- Handling ambiguous specifications

**Availability:**
- Requires Anthropic API key
- Configuration through Antigravity settings
- Usage subject to Anthropic's pricing and rate limits

### OpenAI GPT-4o (GPT-OSS)

**Characteristics:**
- Open-weight model option
- Community-driven improvements
- Flexibility for specific use cases
- Alternative perspectives on problems

**Use Cases:**
- Specialized domain tasks
- Experimentation with custom prompts
- Scenarios where open models preferred
- Cost optimization strategies

**Availability:**
- Requires OpenAI API key configuration
- Model parameters customizable
- Usage subject to OpenAI's terms and pricing

## Model Selection and Configuration

### Choosing a Model

**Per-Project Basis:**
- Set default model for each project
- Consistency across agent sessions
- Optimized for project requirements

**Per-Task Basis:**
- Switch models for specific subtasks
- Leverage strengths of different models
- Experiment to find optimal fit

**Dynamic Switching:**
- Start task with one model
- Switch mid-session if needed
- Compare outputs across models

### Configuration Interface

**In Agent Manager:**
1. Open settings/preferences
2. Navigate to Model Configuration
3. Select default model
4. Configure API keys for third-party models
5. Set model-specific parameters

**Per-Agent Configuration:**
- Specify model when creating new agent
- Override project defaults
- Test different models simultaneously with multiple agents

## Model Comparison

### Performance Characteristics

| Model | Code Quality | Reasoning | Speed | Cost (Preview) |
|-------|-------------|-----------|-------|---------------|
| Gemini 3 Pro | Excellent | Excellent | Fast | Free |
| Claude Sonnet 4.5 | Excellent | Superior | Medium | Paid (External) |
| GPT-4o | Very Good | Very Good | Medium | Paid (External) |

### Language Support

**All Models Support:**
- JavaScript/TypeScript
- Python
- Java
- C/C++
- C#
- Go
- Rust
- PHP
- Ruby
- Swift
- Kotlin

**Gemini 3 Pro Optimization:**
- Particularly strong in: JS/TS, Python, Go, Rust
- Framework expertise: React, Vue, Angular, Next.js
- Cloud-native: Docker, Kubernetes, Terraform

### Task Suitability

**Gemini 3 Pro Best For:**
- General-purpose development
- Rapid prototyping
- Browser-integrated testing (native support)
- Artifacts generation (native support)
- Cost-sensitive projects (free during preview)

**Claude Sonnet 4.5 Best For:**
- Complex architectural decisions
- Nuanced requirement interpretation
- High-quality technical writing
- Legacy code understanding

**GPT-4o Best For:**
- Specific domain expertise
- Custom fine-tuning scenarios
- Open model experimentation
- Integration with existing OpenAI workflows

## Gemini 2.5 Computer Use Model

### Specialized Browser Automation

**Purpose**: Powers browser control capabilities specifically

**Capabilities:**
- Direct browser element identification
- Automated clicking, typing, scrolling
- Screenshot capture and analysis
- Form filling and submission
- Multi-step web interaction

**Integration**:
- Works alongside Gemini 3 Pro
- Automatic activation for browser tasks
- Seamless handoff between models
- Optimized for Chrome extension

**Use Cases:**
- Web application testing
- UI validation
- User flow recording
- Frontend development verification

## Multi-Model Workflows

### Parallel Agent Sessions

**Scenario**: Compare model performance on same task

**Setup:**
1. Create multiple agents in Mission Control
2. Assign different models to each agent
3. Give identical prompts
4. Compare results and approaches
5. Select best output

**Benefits:**
- Discover model strengths for your use case
- Validate critical implementations
- Learn different approaches to same problem

### Sequential Model Usage

**Scenario**: Leverage different models for different phases

**Example Workflow:**
1. **Planning**: Use Claude Sonnet for detailed architectural planning
2. **Implementation**: Switch to Gemini 3 Pro for rapid development
3. **Documentation**: Use Claude Sonnet for comprehensive docs
4. **Testing**: Gemini 3 Pro with browser automation

**Benefits:**
- Optimize for each phase's requirements
- Balance cost and performance
- Leverage unique strengths

### Model Specialization

**Complex Projects:**
- **Backend**: GPT-4o for API design and database optimization
- **Frontend**: Gemini 3 Pro for React components with browser testing
- **DevOps**: Gemini 3 Pro for Kubernetes and infrastructure
- **Docs**: Claude Sonnet for technical writing

## API Key Management

### Configuration

**For Third-Party Models:**
1. Obtain API key from provider (Anthropic, OpenAI)
2. Navigate to Antigravity Settings → API Keys
3. Add key with appropriate label
4. Set usage permissions and limits
5. Test connection

**Security:**
- Keys stored encrypted locally
- Not transmitted to Google servers (sent directly to providers)
- Revocable at any time
- Per-project key isolation option

### Cost Monitoring

**Third-Party Usage Tracking:**
- Dashboard shows usage per model
- Cost estimates based on provider pricing
- Alert thresholds for budget management
- Monthly/weekly usage reports

**During Public Preview:**
- Gemini 3 Pro usage is free
- Third-party model costs borne by developer
- No hidden Antigravity fees for model switching

## Best Practices

### Model Selection Strategy

1. **Start with Gemini 3 Pro**: Free, optimized, native integration
2. **Experiment**: Try alternatives for challenging tasks
3. **Specialize**: Use specific models for their strengths
4. **Monitor**: Track quality and cost across models
5. **Iterate**: Refine model selection based on experience

### Prompt Engineering

**Model-Specific Considerations:**
- Gemini 3 Pro: Works well with natural, conversational prompts
- Claude Sonnet: Appreciates detailed context and constraints
- GPT-4o: Performs best with structured, clear instructions

**Universal Best Practices:**
- Be specific about requirements
- Provide relevant context
- Specify preferred technologies
- Include examples when helpful
- Iterate based on model responses

### Cost Optimization

**During Preview:**
- Maximize Gemini 3 Pro usage (free)
- Reserve third-party models for specialized tasks
- Use rate limits strategically
- Batch similar tasks together

**Post-Preview Planning:**
- Evaluate model costs vs. value
- Establish model selection guidelines
- Monitor ROI per model
- Optimize based on usage patterns

## Future Model Support

### Anticipated Additions

**Potential Future Models:**
- Additional Google models (e.g., Gemini 3 Flash for speed)
- More third-party options (Mistral, Llama, etc.)
- Specialized models (code-specific, domain-specific)
- Custom model fine-tuning options

**Community Requests:**
- Local model support (offline development)
- Open-source model integration
- Custom model hosting
- Model marketplace

## Technical Integration

### Model API Architecture

```
Antigravity Agent → Model Router → [Gemini API | Anthropic API | OpenAI API] → Response → Agent
```

**Abstraction Layer:**
- Unified interface across models
- Consistent prompt formatting
- Standardized response parsing
- Error handling and retries

**Optimization:**
- Caching for repeated queries
- Batching for efficiency
- Streaming for real-time responses
- Fallback models for availability

## Gemini 3 Ecosystem

### Availability Across Google Products

**Gemini 3 Deployment:**
- Gemini App (consumer access)
- Google Search integration
- Gemini API (developers)
- AI Studio (experimentation)
- Google Cloud Vertex AI (enterprise)
- Gemini Enterprise (business customers)

**Antigravity Benefit:**
- Same model powering multiple Google services
- Continuous improvements benefit Antigravity
- Enterprise-grade reliability
- Google-scale infrastructure

### User Base

**Gemini Ecosystem:**
- 650+ million monthly Gemini app users
- 13+ million developers using Gemini services
- Enterprise customers: Box, Cursor, Figma, Shopify, Thomson Reuters

**Implications for Antigravity:**
- Battle-tested model
- Extensive feedback loop
- Rapid iteration and improvement
- Enterprise-ready from day one

## Conclusion

Google Antigravity's multi-model support provides developers with flexibility, choice, and optimization opportunities. While Gemini 3 Pro offers native, free, and optimized performance, the platform's openness to third-party models ensures developers can choose the best tool for each job. This model-agnostic approach future-proofs development workflows and maximizes the value of AI-assisted coding.
