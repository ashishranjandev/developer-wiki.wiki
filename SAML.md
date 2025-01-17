```mermaid
sequenceDiagram
    participant User
    participant SP
    participant IdP

    User->>SP: Requests protected resource
    activate SP
    SP->>User: Redirects to IdP with AuthnRequest
    note right of SP: AuthnRequest (Signed)<br>Example (Simplified):<br>`<AuthnRequest ...><br><Signature>...</Signature><br></AuthnRequest><br>`
    User->>IdP: User's Browser forwards AuthnRequest
    activate IdP
    IdP->>User: Authentication prompt (e.g., login form)
    User->>IdP: User submits credentials
    alt Successful Authentication
        IdP->>IdP: Creates SAML Assertion
        note right of IdP: Assertion (Example - Simplified):<br>`<Assertion ...><br><Subject><br><NameID>user123</NameID><br></Subject><br><AttributeStatement><br><Attribute Name="email"><br><AttributeValue>user@example.com</AttributeValue><br></Attribute><br></AttributeStatement><br><Signature>...</Signature><br></Assertion><br>`
        IdP->>IdP: Encrypts SAML Assertion with SP's public key
        note right of IdP: Encrypted Assertion (Simplified):<br>`<EncryptedData ...><br><CipherData><br><CipherValue>...</CipherValue></CipherData><br></EncryptedData>`
        IdP->>IdP: Creates SAML Response
        note right of IdP: Response (Signed, contains encrypted Assertion) (Simplified):<br>`<Response ...><br><EncryptedAssertion>...</EncryptedAssertion><br><Signature>...</Signature><br></Response>`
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