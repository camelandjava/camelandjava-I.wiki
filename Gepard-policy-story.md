To address your story card requirement, the flow indicates that after successful party (role) creation in GEPARD, the system should send the created policyID back to PolicyCenter (PC) via Integration Gateway (IG). The PolicyCenter must expose an endpoint and have an entity to store this incoming policyID for further process orchestration.[1]

### Story Card Overview

**Title:**  
"PolicyCenter should receive policyID from GEPARD via IG after successful party role creation, and persist it using a new endpoint and entity."

### Description
- After all party roles are created successfully in GEPARD, the service sends the generated policyID back to PolicyCenter via IG.
- PolicyCenter must expose a dedicated endpoint to accept the policyID from IG.
- A new entity/table needs to be defined in PolicyCenter for storing the received policyID, associated with the relevant quote or policy.
- On receiving the policyID, PolicyCenter persists it and triggers any downstream orchestration or workflow as required by the flow.[1]

### Acceptance Criteria

- GEPARD sends policyID after completing party role creation.
- IG relays the policyID to PolicyCenter using a REST endpoint.
- PolicyCenter exposes a new API endpoint to receive and persist policyID.
- A new entity (e.g., `GepardPolicyLink`) can store policyID with reference to quote/policy context.
- Entity updates are visible/auditable for later flow stages.

### Technical Tasks

- Define REST endpoint in PolicyCenter for policyID intake (e.g., POST `/api/gepard/policyid`).
- Create domain/entity model (e.g., `GepardPolicyLink`) to store `policyID`, `quoteId`/`policyReference`, timestamp, and any additional metadata.
- Implement IG logic to POST policyID to PolicyCenter endpoint.
- Add logic in PolicyCenter to persist incoming policyID using new entity.
- Test with mocked GEPARD/IG payloads for successful policyID round-trip.

This story card ensures seamless handoff of policyID from GEPARD to PC as outlined in your integration flow, with actionable steps for endpoint creation and persistent storage.[1]

Sources
[1] image.jpeg https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/images/89287651/6c8e338b-d7ec-494b-871d-ac059d05c4f6/image.jpeg?AWSAccessKeyId=ASIA2F3EMEYEVCC4XPRX&Signature=EvhMsDvTeTO4Shrl9PSkOjqAEdI%3D&x-amz-security-token=IQoJb3JpZ2luX2VjEKn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLWVhc3QtMSJIMEYCIQCxH8zRgO07G7xsEr8%2FR8wJG%2B975w4K5HHzF1hP78w%2B3QIhANNZpc%2BJtBOEiO3UbEHnN0onh3h4GmtR6Ogeatm7IetpKvEECEIQARoMNjk5NzUzMzA5NzA1Igygfidbv9f5FnZpr8oqzgRqgK7%2Feq8d%2F6eFBZwguiQK1Rw9iM99YW4oOhhb2LoQ0FBnfMTNMB%2FRwd16o0bXSgf861EdhYg6aKzqg4cw6aj2eDrMQR%2FNv6VXYyyYgKqFIHxtbCsZPJffxDztVyfxe3Bzv4Cea5gwoW3ESLMjnQPWs36dOIwATOszs1zWHiTWttA755CYOZbDU%2BU8D9s7xjjsw1UxQraTgrKLpzdJ0Vycj2N2kYC26U8TC6xn2CEtJ665%2BUTENgdLVhOteBhL7vViXfcFtm4jcc6S9WH2JxQjXZL%2F0ll8bM7TUaIwyYyD9sEW0iZPtBoS2h8SmF4CpBVdZ0%2F5FSfv%2FTWImpDrc%2Bcnu2aONq9xbHxhYxB3iM6x4CmMrVby9VF1NrQFnaKwTJq2tXvk9tZLIT1YQ644TVM8%2B8rptxwelnjOupNyqlY4t1I%2BnwqSEXxiyUOPn9rP7YT6QajunX3SpFr0MQYkkL1GhzpL07RsEqZko0BZh6k9xZUkTX1ArAgeQEViu6tXOU028YHbj%2FZwf0l6Nnc4WPGJbHxPoqjNTTO9V8jvzwQDjcxU0PoAdho8RU5MXOUm3kLgI3H2PeqvDG%2FXk4TwmHRGP4IwVmsEvviBsQQEQUdz0GDxizGTT%2FhhBUv8XDFCqgC0kwcKC7vGTKP9%2FzfpRKMyMgNqG5NWuXnsUGNobYpWIuZpH0loeYcUtvM%2BWgmdr%2FjJCehBd%2BCm1e%2BoVAkto9g7caSKOaZA4l3C9d%2FAm843%2FoEC9M35dT9igMkFoBt2J87%2FAcLDEClkoTexQaSC4DC%2Fkv7GBjqZAc4PA%2BByBg71qhpxjG0gZxlAPJx0lemJtL7SQIFfKsXy9pP8WAuV40eOnLJGgFSi88bYkqjfvnvbRN9BqwT8gMgjfMAf7YNwdUOMhBv3voNQpvbpxpzASzZUPZhLjYiQrZUFXkRUAeICwDE87pTMIYk7DkdyroogvHwP%2BzswFPr8zB82X%2FYD%2BdW1C8ZWdBehqkg6G2Sp0zYFjg%3D%3D&Expires=1759483225
