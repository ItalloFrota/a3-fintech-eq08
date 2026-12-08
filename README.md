# FinTech_Analise (EQ08)

Matemática Computacional Aplicada, UniFG, Prof. Ciro Chaves.

## Equipe EQ08

| Nome | RA | Curso |
|---|---|---|
| Igor Silva Perrone Domingues | 1012619237 | ADS |
| Itallo Gustavo Teixeira Gomes Frota | 1012616854 | CCP |
| Jadson Nunes de Oliveira | 1012619599 | ADS |
| José Henrique Santos Donato | 1012615178 | ADS |

Semente da equipe (soma dos RAs): 4050470868
Byte de configuração: 4050470868 mod 256 = 212 = 0xD4
Nibble de conformidade: 0x04 (4)

## O que foi feito

O trabalho analisa os dados de uma fintech fictícia para achar sinais de fraude. Os três arquivos CSV foram gerados com a semente da equipe, e o código foi escrito em Python usando Pandas e NumPy, sem `for` sobre linhas. O NetworkX e o Matplotlib foram usados apenas para desenhar o grafo da última etapa.

**Etapa 1 – Bits e conjuntos.** Em cada dispositivo pegamos os 4 bits de baixo da flag (AND com 0x0F) e comparamos com 0x04 usando XOR. Se o resultado é 0, o acesso está íntegro. Deram 5 íntegros e 90 violados. Também procuramos dispositivos usados por mais de uma conta. No arquivo de dispositivos não há nenhum, mas no histórico de transações todos os 95 aparelhos aparecem ligados a várias contas de origem (de 6 a 23), sendo o DEV_563 o mais crítico, com 23 contas.

**Etapa 2 – Joins.** Juntamos as transações com o cadastro de duas formas. O INNER JOIN ficou com 1455 linhas e o LEFT JOIN com 1500. As 45 linhas de diferença são transferências de 7 contas que não existem no cadastro (CTA_8801 a CTA_8807), num total de R$ 175.006,25. Depois comparamos o conjunto de contas cadastradas (120) com o de contas que enviaram transações (107): 20 ficaram ociosas e 7 eram clandestinas. A diferença simétrica deu 27, que bate com a união (127) menos a interseção (100).

**Etapa 3 – Combinatória e estatística.** Multiplicando os tipos de conta, regiões, faixas de horário e estar ou não acima do limite, chegamos a 96 perfis possíveis. Destes, 20 não aparecem nos dados. Na probabilidade condicional de alerta, o maior valor foi Madrugada com PF_Varejo (54,55%). Na comparação entre média e mediana por região, o Centro-Oeste tem a maior diferença (R$ 8.356,88), o que indica transações muito altas puxando a média. Como o guia não traz a fórmula do `codd_retro_idx`, adotamos |média − mediana| / mediana (18,30 no Centro-Oeste).

**Etapa 4 – Grafo.** Montamos a matriz de adjacência das contas CTA_1000 a CTA_1009 e procuramos três padrões:

- auto-transferência na CTA_1000 (diagonal da matriz);
- transferências nos dois sentidos entre CTA_1001 e CTA_1002 e entre CTA_1003 e CTA_1004;
- um triângulo CTA_1005 → CTA_1006 → CTA_1007 → CTA_1005.

O grafo com esses nós destacados foi salvo em `grafo_fintech.png`.

![Grafo da rede investigada](grafo_fintech.png)

## Arquivos

- `projeto_a3_fintech.ipynb`: notebook com as quatro etapas.
- `contas_clientes.csv`, `dispositivos_autenticados.csv` e `transacoes_financeiras.csv`: dados gerados com a semente da equipe.
- `grafo_fintech.png`: grafo da Etapa 4.

## Como executar

Instalar as bibliotecas (`pip install pandas numpy networkx matplotlib jupyter`), deixar os três CSVs na mesma pasta do notebook, abrir o `projeto_a3_fintech.ipynb` e executar todas as células em ordem (Restart & Run All).