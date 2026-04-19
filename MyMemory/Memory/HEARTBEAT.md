# Heartbeat Configuration

## Monitoring Sources

### ServiceNow
- ServiceNow Community — AI/ML section (community.servicenow.com/t5/AI-ML/ct-p/ai) — focus: AI Control Tower
- ServiceNow Community — Security section (community.servicenow.com/t5/Security/ct-p/security) — focus: platform security
- ServiceNow Blog (www.servicenow.com/blogs/) — product announcements, AI Control Tower updates
- ServiceNow Release Notes — for current release cycle

### AI Security
- NIST AI updates (airc.nist.gov)
- Anthropic blog and safety research (anthropic.com/news)
- Google DeepMind security research (deepmind.google/research)
- OWASP LLM Top 10 updates (owasp.org/www-project-top-10-for-large-language-model-applications)
- LLM security community (llm-security.org, NeMo Guardrails, Garak project)

### Personal Channels
- Gmail: monitor for messages requiring reply (see USER.md drafting criteria)
- Slack: mysecondbrain-dbo8713.slack.com — monitor #servicenow, #ai-security for direct mentions and domain-relevant shared links (handle: dhruv.mait@gmail.com)

## Heartbeat Behaviour
- Run on schedule (Phase 6 configures the cron)
- Ingest new sources → update wiki pages → append to wiki/log.md
- Draft replies for review → save to drafts/active/
- Drafts expire after 24h → move to drafts/expired/

## Notification Triggers
- New ServiceNow AI feature announced
- CVE or security advisory affecting AI/LLM systems
- Direct message requiring a reply
- New source in a monitored domain
