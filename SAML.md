```mermaid
sequenceDiagram
    participant User
    participant SP (Service Provider)
    participant IdP (Identity Provider)

    User->>SP: Requests protected resource
    activate SP
    SP->>User: Redirects to IdP with AuthnRequest
    note right of SP: AuthnRequest (Signed)<br>Example (Simplified):<br>`<AuthnRequest ...><Signature>...</Signature></AuthnRequest>`
    User->>IdP: User's Browser forwards AuthnRequest
    activate IdP
    IdP->>User: Authentication prompt (e.g., login form)
    User->>IdP: User submits credentials
    alt Successful Authentication
        IdP->>IdP: Creates SAML Assertion
        note right of IdP: Assertion (Example - Simplified):<br>`<Assertion ...><Subject><NameID>user123</NameID></Subject><AttributeStatement><Attribute Name="email"><AttributeValue>user@example.com</AttributeValue></Attribute></AttributeStatement><Signature>...</Signature></Assertion>`
        IdP->>IdP: Encrypts SAML Assertion with SP's public key
        note right of IdP: Encrypted Assertion (Simplified):<br>`<EncryptedData ...><CipherData><CipherValue>...</CipherValue></CipherData></EncryptedData>`
        IdP->>IdP: Creates SAML Response
        note right of IdP: Response (Signed, contains encrypted Assertion) (Simplified):<br>`<Response ...><EncryptedAssertion>...</EncryptedAssertion><Signature>...</Signature></Response>`
        IdP->>User: Redirects to SP with SAML Response (via HTTP POST)
        User->>SP: User's Browser forwards SAML Response
        SP->>SP: Validates IdP's signature on the Response
        alt Signature Valid
            SP->>SP: Decrypts SAML Assertion with SP's private key
            SP->>SP: Extracts user attributes from the Assertion
            note right of SP: Decrypted Assertion (Same as original Assertion)
            SP->>User: Grants access to the protected resource
        else Signature Invalid
            SP->>User: Displays error message (Invalid SAML Response)
        end
    else Authentication Failed
        IdP->>User: Displays authentication error
    end
    deactivate IdP
    deactivate SP
```