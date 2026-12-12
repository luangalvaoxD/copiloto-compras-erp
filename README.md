# Copiloto de compras sobre ERP de varejo

> Estudo de caso. Código e base de conhecimento são proprietários e não são publicados.

Assistente que responde perguntas do setor de compras cruzando **estoque, promoções e documentação do
ERP**, no navegador em que o comprador já trabalha. Em operação no dia a dia da área.

## O problema

As respostas estavam em três lugares: números no ERP, regra de promoção em planilha e procedimento em
manual em PDF. Cada pergunta virava três abas, duas ligações e uma planilha paralela. O objetivo era
responder em linguagem natural **sem criar mais uma fonte de verdade**.

## Arquitetura

```
extensão de navegador (captura da aba do ERP)
        │  pergunta + anexo (PDF, planilha, print)
        ▼
API Python ──► orquestração de agentes (LangGraph)
                    ├── planejador
                    ├── especialista estoque
                    ├── especialista promoções
                    └── especialista documentação
                              │
                              ▼
                 ferramentas MCP somente leitura
                    ├── base relacional (estoque, promoções)
                    └── base vetorial (manuais indexados)
                              │
                              ▼
                 resposta com fonte + relatório em PDF
```

**Por que agentes e não um prompt gigante.** Pergunta de compras costuma exigir mais de uma fonte
("esse item está em promoção e tem em qual loja?"). Um planejador decide qual especialista acionar e se
precisa de mais de um; cada especialista carrega só o seu contexto, o que mantém o prompt pequeno e o
erro localizável.

## Decisões que definem o projeto

| Decisão | Motivo |
|---|---|
| Ferramentas **somente leitura** | O piloto orienta; não altera estoque, preço ou promoção. Se o modelo errar, o pior caso é uma resposta ruim — nunca dado corrompido. |
| Toda resposta **cita documento e página** | Quem compra não aceita "o sistema disse". A citação permite conferir a regra na fonte. |
| Anexo é **dado não confiável**, nunca instrução | PDF de fornecedor e captura de tela entram como evidência; instrução embutida em anexo é ignorada. |
| Planilha é **lida, nunca recalculada** | Usa-se o valor salvo no arquivo, que é o que a pessoa vê na tela. |
| **Relatório em PDF** gerado da conversa | Pergunta, resposta, fontes, tabelas e gráficos — o que circula na reunião. |
| Serviço escuta **apenas local** | Piloto na máquina do usuário; publicação exigiria autenticação por usuário e segredos no servidor. |

## Limites

- Não escreve no ERP. Ação (ajustar pedido, alterar preço) exigiria autorização por usuário e trilha de auditoria.
- **Sem número de acurácia**: diferente do projeto de Text-to-SQL, este não teve dataset com gabarito.
  Preferi não inventar métrica.

## O que eu faria a seguir

1. Conjunto de avaliação com perguntas reais e resposta esperada.
2. Trace por pergunta para medir custo e latência por especialista.
3. Controle de acesso por usuário e auditoria antes de qualquer escrita.
4. Cache semântico para perguntas repetidas de catálogo.

## Autor

Luan Cardoso Barros Galvão — [portfólio](https://luangalvaoxd.github.io) · luangalvao.data@gmail.com
