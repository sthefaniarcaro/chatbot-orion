# Estados do Documento

```mermaid
stateDiagram-v2
    direction LR

    [*] --> enviado : enviar
    enviado --> extraindo_texto : iniciar
    extraindo_texto --> fragmentando : texto extraído
    fragmentando --> gerando_embeddings : trechos gerados
    gerando_embeddings --> disponivel : embeddings gerados

    extraindo_texto --> falha : falhar
    fragmentando --> falha : falhar
    gerando_embeddings --> falha : falhar

    falha --> enviado : reprocessar [tentativas < 3]

    disponivel --> [*] : remover
    falha --> [*] : bloquear

    classDef etapa fill:#eef3fa,stroke:#4a6fa5,color:#1f2d3d
    classDef ok fill:#eaf6ee,stroke:#3c8d5a,color:#1f3d2a
    classDef erro fill:#fbefe9,stroke:#c0622b,color:#4a2414

    class enviado, extraindo_texto, fragmentando, gerando_embeddings etapa
    class disponivel ok
    class falha erro
```