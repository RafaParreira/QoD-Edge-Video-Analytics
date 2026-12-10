# Versões-base dos patches

Patches experimentais para atualização dinâmica de QoS/QER.

| Componente | Commit-base |
|---|---|
| Free5GC SMF | 1c9d7662fb51de39df0591bad9c609ac85fec64d |
| Free5GC UPF | 616a4ff6cbd2e7de2bccd39399f37425f373bcc8 |
| gtp5g | 952fb419130f5fc44cac1874e8183312006b746c |

Kernel utilizado nos experimentos: 5.4.0-216-generic.

Os patches devem ser aplicados sobre os respectivos commits-base.

## PCF
- Repositório: free5GC PCF
- Commit-base: eb57557fbe21e29ffccdb994a4c18fe6a8d2aecd
- OpenAPI: github.com/free5gc/openapi v1.3.0
- Dependência OpenAPI modificada: third_party/openapi
- Patch OpenAPI: free5gc/pcf/0001-add-explicit-5qi-to-media-component.patch
- Patch PCF: free5gc/pcf/0002-pcf-app-session-dynamic-qos.patch

## Reprodução dos patches PCF

Dependências:
- PCF no commit-base `eb57557fbe21e29ffccdb994a4c18fe6a8d2aecd`.
- OpenAPI `github.com/free5gc/openapi v1.3.0`, copiada para `third_party/openapi`.

Aplicação, a partir da raiz do repositório experimental:
1. Aplicar `0001-add-explicit-5qi-to-media-component.patch` em `third_party/openapi`.
2. Aplicar `0002-pcf-app-session-dynamic-qos.patch` em `NFs/pcf`.
3. Executar `GOWORK=off go test -count=1 ./...` no diretório `NFs/pcf`.

A cópia local `third_party/openapi` é preparada durante a reprodução e não
é versionada neste repositório.

## Resultado da validação PCF

Validação realizada em 2026-12-10, em árvore temporária independente:

- Aplicação do patch OpenAPI `0001`: concluída.
- Aplicação do patch PCF `0002`: concluída.
- Resolução de `github.com/free5gc/openapi v1.3.0` pelo `replace` local: confirmada.
- `GOWORK=off go test -count=1 ./...`: todos os pacotes passaram.
- `gofmt -d` nos arquivos Go modificados: nenhuma diferença.
- A validação foi feita sem modificar a árvore Free5GC de trabalho.
