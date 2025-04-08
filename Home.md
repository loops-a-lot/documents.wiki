Welcome to the documents wiki!

Create a mermaid diagram

graph LR
    A[1. Analyst Drafts/Updates <br> Procedure in Markdown <br> (using standard template)] --> B{2. Create GitHub <br> Pull Request};
    B --> C(3. Automated Checks Run: <br/> - Style Guide (Linting) <br/> - Broken Links <br/> - Basic Logic (Future) <br/> ***Catches errors EARLY***);
    C -- Checks Pass --> D[4. SME/Manager Reviews <br> Content & Logic <br> (Clear Diffs)];
    C -- Checks Fail --> A;
    D -- Approved --> E((5. Merge to Main Branch <br> ***Single Source of Truth***));
    E --> F[6. Automatically Publish to <br> Searchable Knowledge Base <br> ***Easy User Access***];
    D -- Changes Requested --> A;