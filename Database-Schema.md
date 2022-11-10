```mermaid
erDiagram
    Leads {
        int lead_id
        string full_text
        int project_id
        int authoring_org_id FK
        int publishing_org_id FK
        int confidentiality
        string source_url
        datetime imported_at
        int imported_by
    }
    Organizations {
        int org_id
        string org_name
        string org_short_name
        string org_long_name
        datetime created_at
        int created_by
    }
    Projects {
        int project_id
        string location
        string description
        int af_id FK
    }
    Entries {
        int entry_id
        int lead_id
        int project_id
        int af_id
        arr original_af_tags
        arr nlp_af_tags
    
        string original_lang
        string excerpt_en
        string excerpt_es
        string excerpt_fr
        string excerpt_pt
        string model_version

        datetime craeted_at
        int created_by
    }
    Mapping {
        int af_id
        arr original_af_tags
        arr nlp_tags
        bool mapped_manually
        datetime created_at
        int created_by
    }
    Classification_Predictions {
        int entry_id
        int af_id
        int project_id
        string model_version
        arr preds_en_original_af
        arr preds_es_original_af
        arr preds_fr_original_af
        arr preds_pt_original_af
        arr preds_en_nlp_af
        arr preds_es_nlp_af
        arr preds_fr_nlp_af
        arr prds_pt_nlp_af
        datetime created_at
    }

    Organizations ||--|{ Leads : ""
    Projects ||--|{ Leads : ""
    Mapping ||--|{ Leads: ""
    Leads ||--|{ Entries: ""
    Entries ||--|{ Classification_Predictions :  ""
```
