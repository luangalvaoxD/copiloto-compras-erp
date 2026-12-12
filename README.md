# CISS Copiloto de Compras

> Estudo de caso. Código, base de conhecimento e credenciais são proprietários e não são publicados.

Assistente conversacional voltado à rotina de compras. Reúne consultas sobre dados do ERP — **estoque,
promoções, ruptura, produtos sem venda, sugestões de compra e informações de fornecedores** — e oferece
acesso por interfaces como **Telegram** e **extensão de navegador**.

## O problema

A informação de compras existe, mas está espalhada: estoque em uma tela, promoção em outra, ruptura em
relatório, fornecedor no cadastro. Cada pergunta vira um roteiro de cliques e, no fim, um número digitado
à mão em planilha.

## Como funciona

```
Telegram ─────┐
              ├──► API Python (FastAPI)
extensão      │         │
de navegador ─┘         ▼
                orquestração de agentes (LangGraph)
                        ├── planejador (qual fonte consultar)
                        ├── estoque / ruptura
                        ├── promoções
                        ├── compras e fornecedores
                        └── documentação (RAG)
                                │
                                ▼
                    ferramentas MCP somente leitura
                                │
                                ▼
                    PostgreSQL (dados do sistema)
```

A arquitetura conecta um backend às ferramentas de consulta e a uma base PostgreSQL com dados do sistema.
O objetivo é facilitar o acesso a informações que normalmente exigem navegar por diferentes telas ou
relatórios.

## Tecnologias

Python · FastAPI · MCP · LangGraph · PostgreSQL · Telegram · extensão para Chrome

## Foco

Integração de dados empresariais e automação de consultas.

## Decisões que definem o projeto

| Decisão | Motivo |
|---|---|
| Ferramentas **somente leitura** | O copiloto orienta; não altera estoque, preço ou pedido. Se o modelo errar, o pior caso é uma resposta ruim. |
| **Resposta com fonte** | Quem compra não aceita "o sistema disse": a citação permite conferir o registro. |
| **Anexo é dado, não instrução** | Print e PDF entram como evidência; comando embutido em anexo é ignorado. |
| **Duas interfaces, um backend** | Telegram para consulta rápida; extensão para perguntar com a tela do ERP à vista. |
| Serviço escuta **apenas na rede local** | Publicar exigiria autenticação por usuário, HTTPS e auditoria. |

## Capturas de tela

Telas publicadas com **dados fictícios**. Enquanto as imagens não entram em `docs/`, o resumo visual está
no [portfólio](https://luangalvaoxd.github.io).

## Segurança e dados

- Nenhuma credencial versionada; configuração por variável de ambiente.
- Ferramentas expostas ao modelo são **de leitura**; não existe ferramenta de escrita.
- Acesso restrito ao chat autorizado; nada de dado real da empresa neste repositório.

## Limites

- Não escreve no ERP: ajuste de pedido ou preço exigiria autorização por usuário e auditoria.
- **Sem número de acurácia**: este projeto não teve dataset com gabarito — preferi não inventar métrica.
- Depende da atualidade da carga do ERP.

## Autor

Luan Cardoso Barros Galvão — [portfólio](https://luangalvaoxd.github.io) · luangalvao.data@gmail.com
