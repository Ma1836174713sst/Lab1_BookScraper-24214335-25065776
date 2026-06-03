```mermaid
graph LR
    %% Nodes Definition using strict standard IDs with quotes
    Sum1["Summing Junction"] -->|u| Bd["Input Matrix B_d"]
    Bd --> Add["Adding Junction"]
    Add -->|x_next| Delay["Delay Unit z^-1"]
    
    %% Branching directly from the Delay unit (outputs current state x)
    Delay -->|x| Ad["System Matrix A_d"]
    Ad --> Add
    
    Delay -->|x| Cd["Output Matrix C_d"]
    Cd --> Y["System Output y"]
    
    Delay -->|x| K["Feedback Gain -K"]
    K --> Sum1

    %% Styling
    style Delay fill:#fff9c4,stroke:#fbc02d,stroke-width:2px
    style Ad fill:#e8f5e9,stroke:#4caf50,stroke-width:1px
    style Bd fill:#e8f5e9,stroke:#4caf50,stroke-width:1px
    style K fill:#e1f5fe,stroke:#03a9f4,stroke-width:2px
    style Add fill:#f5f5f5,stroke:#333,stroke-width:1px
    style Sum1 fill:#f5f5f5,stroke:#333,stroke-width:1px
