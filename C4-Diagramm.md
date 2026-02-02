flowchart LR
  %% --- Actors / External Systems ---
  U[User]:::actor
  W[Target Website\n(any webpage)]:::external
  LLM[LLM API\n(OpenAI Responses API)]:::external

  %% --- Your System ---
  EXT[Browser Extension\n(UI Reconstruction Tool)]:::system

  %% --- Flows ---
  U -->|select element / upload screenshot / generate| EXT
  EXT -->|injects selection overlay\nreads DOM + styles| W
  W -->|DOM structure + computed styles\n(element snapshot)| EXT
  EXT -->[Browser Extension\n(UI Reconstruction Tool)] -->|payload: DOM+styles\n(+ optional screenshot)| LLM
  LLM -->|generated code\n(HTML/CSS/JS)| EXT
  EXT -->|preview + copy output| U

  classDef actor fill:#fff,stroke:#111,stroke-width:1px;
  classDef external fill:#fff,stroke:#666,stroke-width:1px,stroke-dasharray: 4 4;
  classDef system fill:#f6f6ff,stroke:#111,stroke-width:1.5px;
