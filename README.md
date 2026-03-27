flowchart LR
    Start([Program Starts:<br>Init Pipe, Shared Mem, Semaphores]) --> A

    subgraph Line-by-line Sequential Processing Loop
        direction LR
        
        A[Thread A:<br>Read one line<br>from data.txt] -->|Write| Pipe[(IPC 1:<br>Unnamed Pipe)]
        
        Pipe -->|Read| B[Thread B:<br>Receive & pass<br>data forward]
        
        B -->|Write| SM[(IPC 2:<br>Shared Memory)]
        
        SM -->|Read| C[Thread C:<br>Determine Header<br>or Content]
        
        C -->|If Content:<br>Write to| Out[Write valid line<br>to output.txt]
        C -.->|If Header:<br>Discard| ReturnA
        
        Out -.-> ReturnA
        
        ReturnA((Wake up A<br>sem_post)) -.->|Strict A->B->C<br>Semaphore Loop| A
    end
    
    C -->|If ///EOF/// received| End([Threads Exit &<br>Program Terminates])

    %% 样式美化
    style Start fill:#f9f,stroke:#333,stroke-width:2px
    style End fill:#f9f,stroke:#333,stroke-width:2px
    style Pipe fill:#bbf,stroke:#f66,stroke-width:2px,color:#fff,stroke-dasharray: 5 5
    style SM fill:#bbf,stroke:#f66,stroke-width:2px,color:#fff,stroke-dasharray: 5 5
