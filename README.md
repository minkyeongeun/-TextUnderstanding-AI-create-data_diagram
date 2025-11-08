# -TextUnderstanding-AI-create-data_diagram

```mermaid
graph TD
    subgraph "Data Loading and Preparation"
        A[Start] --> B("Load AnnoMI-full.csv for scripts");
        B --> C("Load mi_evaluation_results.json");
        C --> D{"Filter data: Score=3, Valid 'Original', 'Goal'"};
        D --> E("Sample N entries for dialogue generation");
    end

    subgraph "Dialogue Generation Loop (For each sampled entry)"
        E --> F{"Initialize: Original Story, Goal, Belief, Initial State: Precontemplation"};
        F --> G["Summarize Original Story (Low-Cost LLM)"];
        G --> H["Extract Client's Belief (Low-Cost LLM)"];

        H --> I("Start Dialogue: Counselor Turn 0");
        I --> J_loop(Loop MAX_DIALOGUE_TURNS times);

        subgraph "Client Turn (Odd Turns)"
            J_loop --> K_client_state{"Judge Client State (Low-Cost LLM)"};
            K_client_state --> L_client_action{"Select Client Action (Low-Cost LLM)"};
            L_client_action --> M_client_utterance["Generate Client Utterance (High-Quality LLM)"];
            M_client_utterance --> N_add_client_to_history("Add Client Utterance to History");
        end

        subgraph "Counselor Turn (Even Turns)"
            N_add_client_to_history --> O_counselor_prompt["Prepare Counselor Prompt with Summary, Examples, Strategy Filter"];
            O_counselor_prompt --> P_counselor_utterance["Generate Counselor Utterance & Think (High-Quality LLM)"];
            P_counselor_utterance --> Q_extract_answer("Extract <answer> from Counselor LLM response");
            Q_extract_answer --> R_add_counselor_to_history("Add Counselor Utterance to History");
        end
        R_add_counselor_to_history --> J_loop;
        J_loop --> S{"Dialogue Completed for 1 entry"};
    end

    subgraph "Output and End"
        S --> T("Collect all generated dialogues");
        T --> U("Save dialogues to mi_multiturn_dataset_cactus_style_MODEL.jsonl");
        U --> V[End];
    end

    style K_client_state fill:#f9f,stroke:#333,stroke-width:2px;
    style L_client_action fill:#f9f,stroke:#333,stroke-width:2px;
    style G fill:#f9f,stroke:#333,stroke-width:2px;
    style H fill:#f9f,stroke:#333,stroke-width:2px;
