# Arquitetura de rede do laboratório

Topologia conceitual para estudo isolado. Não foi implantada nem testada.

```mermaid
flowchart LR
    U[Operador autorizado] --> K[Kali Linux\nestação de análise]
    K -->|Rede interna / host-only\nsem rota externa| S[Metasploitable 2\nVM descartável]
    K -->|Rede interna / host-only\nsem rota externa| W[DVWA\nVM ou contêiner descartável]
    S -.->|Logs e observabilidade| L[Coletor local de logs]
    W -.->|Logs e observabilidade| L
    K -.->|Métricas da atividade autorizada| L
    X[Internet / rede corporativa] -.->|Sem conectividade ou port forwarding| N((Isolada))
```

## Regras de segmentação

- Use uma rede virtual interna/host-only dedicada, sem bridge para a rede corporativa ou Internet.
- Não configure encaminhamento de portas. Verifique a topologia antes de iniciar qualquer VM.
- Atribua endereços privados documentados e permita somente o tráfego necessário entre a estação de análise e as VMs.
- Use snapshots e dados fictícios; descarte ou restaure as máquinas ao final.
- Mantenha logs localmente, com acesso restrito e sem senhas, cookies ou tokens.
- Se não for possível garantir o isolamento, não execute o laboratório. Este repositório permanece útil como estudo documental.
