# Email Security Investigation Architecture

The following diagram illustrates a general workflow for investigating a suspicious email.

flowchart TD

    A[Input: Suspicious Email] --> B[Email Parsing]
    B --> C[Header and Sender Analysis]
    B --> D[Body and URL Extraction]
    B --> E[Attachment Extraction]

    C --> F[IOC Identification]
    D --> F
    E --> G[ClamAV Scanning]

    F --> H[Domain and URL Investigation]
    H --> I[Threat Intelligence Checks]
    H --> J[SSL/TLS Certificate Analysis]

    G --> K[Evidence Correlation]
    I --> K
    J --> K

    K --> L[Risk Assessment]
    L --> M[Investigation Report]

Workflow Explanation

Input: A suspicious email is submitted for investigation.

Parsing: Email components and metadata are extracted.

Analysis: Headers, URLs, domains and attachments are examined.

Intelligence: Available threat intelligence and certificate information are reviewed.

Correlation: Findings are considered together rather than in isolation.

Output: An investigation report presents the available evidence.
