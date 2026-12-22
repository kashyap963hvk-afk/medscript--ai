```mermaid
flowchart TB
  subgraph L0["1 · People and screens"]
    direction LR
    clin["Clinicians<br/><small>Doctors, nurses</small>"]:::todo
    web["Review web app<br/><small>React</small>"]:::todo
    login["Login and roles<br/><small>SSO, RBAC</small>"]:::todo
    door["Front door<br/><small>FastAPI gateway</small>"]:::built
  end
  subgraph L1["2 · Business services"]
    direction LR
    cases["Discharge cases<br/><small>Case queue</small>"]:::todo
    draft["Draft request<br/><small>Service</small>"]:::todo
    review["Review and approve<br/><small>Human in the loop</small>"]:::todo
    audit["Audit diary<br/><small>Append-only log</small>"]:::todo
    portal["Send to patient<br/><small>Portal or SMS</small>"]:::todo
  end
  subgraph L2["3 · Intelligence"]
    direction LR
    router["Adapter router<br/><small>FastAPI</small>"]:::built
    vllm["Model server<br/><small>vLLM multi-LoRA</small>"]:::built
    pedu["Patient-edu adapter<br/><small>SFT + DPO</small>"]:::built
    mreason["Medreason adapter<br/><small>SFT</small>"]:::built
    omit["Omission checker<br/><small>Rules + judge</small>"]:::todo
    trainer["Trainer<br/><small>Unsloth, TRL, Colab</small>"]:::built
    gate["Eval gate<br/><small>ROUGE-L, BERTScore, judge</small>"]:::built
  end
  subgraph L3["4 · Data stores"]
    direction LR
    db["Main database<br/><small>Postgres (Aurora)</small>"]:::todo
    s3["Adapter store<br/><small>S3 + HF Hub</small>"]:::built
    hfdata["Training data<br/><small>HF datasets</small>"]:::built
    traces["Traces<br/><small>LangSmith</small>"]:::built
  end
  subgraph L4["5 · Data collection"]
    direction LR
    ehr["Hospital records<br/><small>EHR, FHIR API</small>"]:::todo
    conn["FHIR connector<br/><small>Read only</small>"]:::todo
    queue["Event queue<br/><small>SQS, Kafka at scale</small>"]:::todo
    scrub["Data checker<br/><small>PHI scrubber</small>"]:::todo
    teacher["Teacher data factory<br/><small>distilabel + Groq</small>"]:::built
  end
  subgraph L5["+ · Helps every layer"]
    direction LR
    keys["Keys and secrets<br/><small>Secrets Manager, KMS</small>"]:::built
    monitor["Health monitor<br/><small>CloudWatch</small>"]:::todo
    release["Safe releases<br/><small>Terraform, GitHub Actions</small>"]:::todo
    backup["Backup<br/><small>S3 versions, DB snapshots</small>"]:::todo
    rehearse["Rehearsal cloud<br/><small>fakecloud</small>"]:::built
  end
  ehr --> conn
  conn --> queue
  queue --> scrub
  scrub --> cases
  cases --> draft
  draft --> router
  router --> vllm
  vllm --> omit
  omit --> db
  db --> review
  review --> audit
  audit --> portal
  clin --> web
  web --> login
  login --> door
  door --> router
  omit --> traces
  traces --> review
  teacher --> hfdata
  hfdata --> trainer
  trainer --> gate
  gate --> s3
  s3 --> release
  release --> vllm
  vllm --> monitor
  classDef built stroke-width:2px
  classDef todo stroke-dasharray:5 5
  ```