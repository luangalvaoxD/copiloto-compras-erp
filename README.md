# Copiloto de Compras

> Estudo de caso. Código, base de conhecimento e credenciais são proprietários e não são publicados.

Assistente conversacional para a rotina de compras de uma rede de supermercados. Reúne consultas que
normalmente exigem abrir várias telas do ERP — **estoque, promoções, ruptura, produtos sem venda,
sugestões de compra e fornecedores** — e responde por Telegram ou por extensão de navegador.

## O problema

A informação de compras existe, mas está espalhada: estoque em uma tela, promoção em outra, ruptura em
relatório, fornecedor no cadastro. Cada pergunta vira um roteiro de cliques e, no fim, um número digitado
à mão em planilha. O objetivo era responder em linguagem natural **sem criar mais uma fonte de verdade**.

## Arquitetura

```
Telegram ─────┐
              ├──► API Python (FastAPI)
extensão de   │         │
navegador ────┘         ▼
                orquestração de agentes (LangGraph)
                        ├── planejador (qual fonte consultar)
                        ├── especialista estoque / ruptura
                        ├── especialista promoções
                        ├── especialista compras e fornecedores
                        └── especialista documentação (RAG)
                                │
                                ▼
                    ferramentas MCP somente leitura
                                │
                                ▼
                    PostgreSQL (dados do ERP)
                    + base vetorial (manuais)
```

**Por que agentes e não um prompt gigante.** Pergunta de compras quase sempre cruza fontes: "o item X está
em promoção, tem estoque em qual loja e quanto vendi no mês?". Um planejador aciona o especialista certo
(e às vezes dois); cada especialista carrega só o seu contexto, o que mantém o prompt pequeno e o erro
localizável.

## Decisões que definem o projeto

| Decisão | Motivo |
|---|---|
| Ferramentas **somente leitura** | O copiloto orienta; não altera estoque, preço ou pedido. Se o modelo errar, o pior caso é uma resposta ruim — nunca dado corrompido. |
| **Resposta com fonte** | Quem compra não aceita "o sistema disse". A citação permite conferir a regra no manual ou no registro. |
| **Anexo é dado, não instrução** | Print de tela e PDF entram como evidência; comando embutido em anexo é ignorado. |
| **Duas interfaces, um backend** | Telegram para consulta rápida em pé no corredor; extensão para perguntar com a tela do ERP à vista. |
| **Serviço escuta apenas na rede local** | Piloto na máquina do usuário. Publicar exigiria autenticação por usuário, HTTPS e trilha de auditoria. |

## Escopo de consultas

Estoque · promoções · ruptura · produtos sem venda · sugestões de compra · fornecedores · documentação de
procedimento.

## Tecnologias

Python · FastAPI · MCP · LangGraph · PostgreSQL · Telegram · extensão para Chrome

## Segurança e dados

- Nenhuma credencial versionada; configuração por variáveis de ambiente fora do repositório.
- Ferramentas expostas ao modelo são **de leitura**; não existe ferramenta de escrita.
- Acesso restrito ao chat autorizado no Telegram; a extensão conversa com o backend local.
- Nada de dado real da empresa neste repositório: nenhum dump, nenhum recorte de estoque, nenhum print.

## Limites

- Não escreve no ERP: ajuste de pedido ou preço exigiria autorização por usuário e auditoria.
- **Sem número de acurácia**: diferente do trabalho de Text-to-SQL, este projeto não teve dataset com
  gabarito. Preferi não inventar métrica.
- Depende da atualidade da carga de dados do ERP — quando a sincronização atrasa, a resposta reflete o atraso.

## O que eu faria a seguir

1. Conjunto de avaliação com perguntas reais de compras e resposta esperada.
2. Trace por pergunta para medir custo e latência por especialista.
3. Controle de acesso por usuário e auditoria antes de qualquer escrita.
4. Cache semântico para consultas repetidas de catálogo.

## Autor

Luan Cardoso Barros Galvão — [portfólio](https://luangalvaoxd.github.io) · luangalvao.data@gmail.com
