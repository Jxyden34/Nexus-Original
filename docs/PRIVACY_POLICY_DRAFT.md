# Nexus privacy policy (DRAFT, not ready for public publication)

**Operator:** [OPERATOR NAME] | **Contact:** [CONTACT EMAIL] | **Last reviewed:** [DATE]

Nexus is an Alexa AI voice skill. Alexa processes voice input and sends transcribed text and technical identifiers to AWS Lambda. Lambda forwards selected requests through Cloudflare Access to developer-operated Hermes and Nexus services. Local models generate conversational answers. In v1.2, approved job intents can request read-only status from the operator's own four named servers.

Nexus stores limited recent conversation history and the last job reference in DynamoDB in the selected AWS region; recent dialogue is configured to expire after approximately ten minutes, but DynamoDB TTL deletion is asynchronous. Completed jobs and monitoring results may persist in the locally hosted SQLite queue. AWS CloudWatch, Cloudflare, and host services can also hold technical logs. The operator must assess and specify actual log retention, deletion process, service providers, data rights, security controls and regional compliance before publishing.

Nexus is not intended for children or public use without additional access controls. Do not speak passwords, payment information or other sensitive data to it. AI-generated answers can be inaccurate. Deleting Alexa voice history does not automatically delete developer-held records.

**This is only a template.** Verify your live deployment, contact information, retention, and applicable legal requirements before presenting this as a final privacy notice.
