# Protheus 12.1.2610: referência da release

> Consolidado de documentos técnicos (DTs) do TDN e do pacote oficial "Relatórios do Legado" da TOTVS.
> Só metadados: nenhum fonte da TOTVS ou de cliente está aqui. Confira sempre no TDN do seu build
> antes de agir, porque os DTs se contradizem em alguns pontos (ver o fim deste arquivo).
> Atualizado em 16/12/2026.

## Resumo

A release 12.1.2610 do Protheus, de outubro de 2026, torna efetivas as mudanças que a 12.1.2510 anunciou. Os relatórios legados FINR, MATR, COMR, CTBR e ATFR estão bloqueados desde 01/07/2026, a comunicação bancária por API legada acabou em 30/06/2026 e o cálculo de PIS/COFINS no legado é desligado em 01/01/2027.

## Datas que importam

| Data | O quê | Módulos |
|---|---|---|
| 30/06/2026 | **Fim da comunicação bancária por API legada**. A integração antiga com os bancos foi encerrada. O caminho agora é o Boleto Híbrido, o boleto com PIX. | Financeiro |
| 01/07/2026 | **Relatórios legados bloqueados**. FINR, MATR, COMR, CTBR, ATFR e GCPR deixam de abrir. O botão Imprimir de várias rotinas passa a abrir o Smart View. | Financeiro, Compras, Estoque, Contabilidade, Ativo Fixo |
| 20/11/2026 | **Desativada a API de extratos v1 do Banco do Brasil**. A conciliação automática com o Banco do Brasil precisa estar na versão 2 da API. | Financeiro |
| 01/01/2027 | **PIS/COFINS deixa de ser calculado no legado**. O cálculo passa a depender do Configurador de Tributos (MV_DESPICO). A CBS entra no lugar do PIS e da COFINS. | Fiscal, Faturamento, Compras, Financeiro |
| Release 12.1.2710 | **FINRPIX e trava do CTBA190 e do CTBA192**. O relatório do QR Code PIX sai na próxima release. A data da trava do fechamento antigo é contraditória nos DTs. | Financeiro, Contabilidade |
| Até 2028 | **Fim gradual da desoneração da folha**. A reoneração é progressiva. A tabela S037 precisa ser atualizada a cada ano. | Gestão de Pessoas |

## Novidades por tema

### Reforma Tributária em operação (Fiscal)

IBS, CBS e IS saem da preparação e entram no dia a dia, sempre pelo Configurador de Tributos.

- Indicador de Operação, crédito presumido e compras governamentais
- Notas de Débito e Crédito: MATA600, MATA103 e a nova FINA708
- Novos lançamentos padrão 616 a 619 e 645 a 648
- Ferramenta que lê as regras da TES e ajuda a levá-las ao Configurador

### Smart View como padrão (Relatórios)

Os relatórios de impressão clássica dão lugar ao Smart View, com filtro por filial e exportação para Excel.

- Cerca de 20 relatórios do Financeiro juntam várias filiais numa consulta
- 22 correções de timeout com paginação das consultas pesadas
- Logo da empresa em cerca de 45 relatórios da Folha
- Simulação de Rescisão e DIRF Mensal no Smart View

### Novo browse SmartX (Telas)

Centenas de rotinas ganharam a nova lista de registros, com legendas e ordenação revisadas.

- 24 rotinas do Faturamento, como Pedido de Venda e Orçamento
- Cerca de 48 rotinas do Financeiro e 60 do Fiscal
- 29 telas do Ativo Fixo e 25 de Compras
- MenuDef e pontos de entrada de browse precisam de teste

### Número e série de documento maiores (Cadastros)

Os grupos de campos 018 e 094 podem ser ampliados para documento e série mais longos.

- Documento com até 15 posições e série com até 5
- Novo controle de numeração nas tabelas AZZ e SD9
- Fontes com PadR e Space de tamanho fixo precisam de TamSX3

### IRPF 2026 (Lei 15.270/2025) (Folha e Financeiro)

A nova faixa de isenção e a redução do imposto chegam à Folha, ao Financeiro, à REINF e à DIRF.

- Tabela S002 da Folha atualizada
- Dedução simplificada e cumulatividade por raiz de CNPJ
- Lucros e dividendos e a NT 02/2026 da REINF
- Conferência do IR da folha com o retorno do eSocial

### Framework mais rígido (Plataforma)

A release fecha brechas que customizações antigas usavam e muda a forma de agendar processos.

- Gravação direta no dicionário bloqueada (DB WRITE NOT ALLOWED)
- SchedDef com os novos parâmetros 7 e 8
- Custo (MATA216, MATA330 e MATA300) só com Stored Procedure
- Método PROTECTED chamado de fora da classe gera error.log

## Novidades por módulo

### Faturamento

- Notas de Crédito e de Débito pela MATA600, com Nota de Débito de juros e multa automática
- Categorias de produtos em árvore, com margem e markup por categoria
- Vários endereços de entrega no mesmo cliente
- Pedido e nota com opções para vendas a ente governamental

### Financeiro

- Controle de Alçadas no Contas a Pagar: o título fica bloqueado até a aprovação
- Conciliação bancária em lote no Novo Conciliador
- Valor acessório proporcional na antecipação de recebimento
- Gestor Financeiro com nova tela inicial e gráfico de vencidos

### Livros Fiscais e TAF

- Crédito presumido, notas só com IBS e CBS nos livros e compras governamentais
- Programa de análise das regras legadas da TES por operação e NCM
- Evento 211130 no TAF e CNPJ alfanumérico

### Compras e Estoque

- Lote informado no pedido segue até a nota de entrada, com tolerância de recebimento
- NFC com várias filiais, compra centralizada e Painel do Comprador
- Painel de Acompanhamento de Custos, com trava antes da virada de saldos

### Contabilidade e Ativo Fixo

- Fechamento Contábil CTBA960 com Correção Automática de Saldos CTBA980
- Impairment de várias filiais numa execução e estorno de inventário
- Evento de imobilização enviado ao TAF automaticamente

### Gestão de Pessoas e Ponto

- Nova tela Gestão de Cálculos (GPEM946) para fechar vários roteiros juntos
- Crédito do Trabalhador com garantia sobre verbas rescisórias (Portaria 1.115/2026)
- Arquivo AEJ no leiaute 002 da Portaria 671 e Painel de Marcações com mais filtros

## Antes e depois

| Área | Antes | Depois (2610) |
|---|---|---|
| Regra fiscal | Calculada pela TES (SF4) | Configurador de Tributos. A validação pela SF4 foi descontinuada |
| PIS/COFINS | Cálculo no legado | Desligado em 01/01/2027 (MV_DESPICO) |
| Relatórios | FINR, MATR, COMR, CTBR e ATFR de impressão clássica | Bloqueados desde 01/07/2026. O Imprimir abre o Smart View |
| Título pai | E1_TITPAI e E2_TITPAI | FK7_IDPAI |
| Movimento bancário | E5_DOCUMEN | FK1_IDCOMP e FK2_IDCOMP |
| Comissões e guias | E3_PROCCOM e F6_NUMERO | E3_IDDOC e F6_IDDOC |
| Movimento de estoque | D3_CHAVEF1 | D3_NUMDOC, D3_SERDOC e D3_NUMCQ |
| Documento e série | Tamanho fixo | Grupos 018 e 094 ampliáveis |
| Bancos | API legada de comunicação bancária | Boleto Híbrido. A API legada acabou em 30/06/2026 |
| Fechamento contábil | CTBA190 (reprocessamento de saldos) | CTBA960 com CTBA980 |
| Recálculo do custo | Com ou sem Stored Procedure | MATA216, MATA330 e MATA300 só com Stored Procedure |
| Dicionário | Gravação em SX3, SXG e SX1 por código | Bloqueada com DB WRITE NOT ALLOWED |
| Abertura de módulo | GPELOAD, GPEINITFUN, CTBLoad e ATFLoad | Funções removidas |
| Agendamento | SchedDef com 6 parâmetros | Novos parâmetros 7 e 8 |

## O que parou ou vai parar

| Item | O que acontece | O que fazer | Quando | Gravidade |
|---|---|---|---|---|
| Relatórios legados | Cerca de 340 relatórios FINR, MATR, COMR, GCPR, CTBR, ATFR, CNTR e PCOR mostram a mensagem de descontinuação e voltam ao menu. | Usar o equivalente no Smart View ou recompilar o fonte do legado como User Function. | 01/07/2026 | alta |
| Comunicação bancária legada | A integração antiga com os bancos para de responder. | Migrar a cobrança para o Boleto Híbrido e o extrato do Banco do Brasil para a API v2. | 30/06/2026 e 20/11/2026 | alta |
| PIS/COFINS no legado | O cálculo pela TES deixa de existir. | Conferir as regras no Configurador de Tributos e testar notas reais em homologação. | 01/01/2027 | alta |
| Customizações que leem campos concatenados | Fontes que usam E1_TITPAI, E2_TITPAI, E5_DOCUMEN, E3_PROCCOM, F6_NUMERO ou D3_CHAVEF1 passam a ler vazio ou errado. | Trocar pelos campos novos (FK7_IDPAI, FK1_IDCOMP, E3_IDDOC, F6_IDDOC, D3_NUMDOC). | 12.1.2610 | alta |
| Funções removidas | GPELOAD, GPEINITFUN, CTBLoad, ATFLoad, FWPutAsyncInfo e FWLsPutAsyncInfo não existem mais. | Procurar as chamadas nos fontes customizados e remover ou substituir. | 12.1.2610 | media |
| Gravação direta no dicionário | Código que grava em SX3, SXG ou SX1 em tempo de execução para com DB WRITE NOT ALLOWED. | Levar a alteração para o dicionário pelo caminho oficial (UPDDISTR ou Configurador). | 12.1.2610 | media |
| Pontos de entrada na Nota de Débito | Os pontos de entrada do documento de saída ficam desabilitados para a Nota de Débito. | Revisar os PEs que tratam regras da nota de saída e testar a emissão de ND. | 12.1.2610 | media |
| Livro do CIAP (MATR995) | A rotina foi descontinuada e movida para obsoletos, sem substituta indicada no DT. | Retirar dos menus e das chamadas customizadas e definir com o fiscal a nova emissão. | 12.1.2610 | media |
| Fechamento pelo CTBA190 | O reprocessamento de saldos dá lugar ao Fechamento Contábil. | Adotar o CTBA960 com a Correção Automática de Saldos (CTBA980). | Trava anunciada para a 12.1.2710 | media |
| Layouts TRP .bra do Faturamento | Os TRPs localizados dos Smart View FATSV010 a FATSV016 ficaram obsoletos. | Atualizar o RPO e refazer layouts customizados sobre o TRP genérico. | 12.1.2610 | media |

## Relatórios legados bloqueados (340)

Coluna **Função**: a User Function do pacote oficial "Relatórios do Legado" (fonte convertido pela TOTVS,
com a validação de bloqueio removida). Padrão `U_<código>C`; as exceções estão marcadas com ⚠.
`patch` = o relatório só tem patch .PTM no pacote, sem fonte convertido. `não` = não está no pacote.

### Financeiro (FINR): 98 relatórios

- **Status:** Bloqueado. O bloqueio já está ativo a partir da 12.1.2510
- **Substituto padrão:** Relatórios FINSV no Smart View. Os DTs remetem à página Relatórios Financeiro do TDN
- **No pacote do legado:** sim
- **DTs:** https://tdn.totvs.com/pages/viewpage.action?pageId=1040999049, https://tdn.totvs.com/pages/viewpage.action?pageId=1040983526, https://tdn.totvs.com/pages/viewpage.action?pageId=1045374903, https://tdn.totvs.com/pages/viewpage.action?pageId=1043711636, https://tdn.totvs.com/pages/viewpage.action?pageId=1043715719, https://tdn.totvs.com/pages/viewpage.action?pageId=1045011510, https://tdn.totvs.com/pages/viewpage.action?pageId=1039869812, https://tdn.totvs.com/pages/viewpage.action?pageId=1041778481
- O FINR650 continua funcionando quando chamado pelo FINA205 ou pelo FINA435.
- O FINRPIX segue liberado pelo Monitor PIX (FINA890) e sai na 12.1.2710.

| Código | Função | Substituto específico |
|---|---|---|
| FINR010 | `U_FINR010C` |  |
| FINR020 | `U_FINR020C` |  |
| FINR087 | `U_FINR087C` |  |
| FINR120 | `U_FINR120C` |  |
| FINR130 | `U_FINR130C` | Títulos a Receber. Procure a posição de títulos a receber no Smart View |
| FINR132 | `U_FINR132C` |  |
| FINR133 | `U_FINR133C` |  |
| FINR134 | `U_FINR134C` |  |
| FINR137 | `U_FINR137C` |  |
| FINR138 | `U_FINR138C` |  |
| FINR139 | `U_FINR139C` |  |
| FINR140 | `U_FINR140C` |  |
| FINR150 | `U_FINR150C` | Títulos a Pagar. Procure a posição de títulos a pagar no Smart View |
| FINR158 | `U_FINR158C` |  |
| FINR170 | `U_FINR170C` |  |
| FINR180 | `U_FINR180C` |  |
| FINR190 | `U_FINR190C` | Movimentação Bancária. Procure a movimentação bancária no Smart View |
| FINR195 | `U_FINR195C` |  |
| FINR198 | `U_FINR198C` |  |
| FINR270 | `U_FINR270C` |  |
| FINR280 | `U_FINR280C` |  |
| FINR290 | `U_FINR290C` |  |
| FINR295 | `U_FINR295C` |  |
| FINR300 | `U_FINR300C` |  |
| FINR320 | `U_FINR320C` |  |
| FINR321 | `U_FINR321C` |  |
| FINR330 | `U_FINR330C` |  |
| FINR340 | `U_FINR340C` |  |
| FINR350 | `U_FINR350C` |  |
| FINR355 | `U_FINR355C` |  |
| FINR400 | `U_FINR400C` |  |
| FINR405 | `U_FINR405C` |  |
| FINR410 | `U_FINR410C` |  |
| FINR450 | `U_FINR450C` |  |
| FINR460 | `U_FINR460C` |  |
| FINR460A | `U_FINR461C` ⚠ |  |
| FINR470 | `U_FINR470C` | Extrato Bancário. Procure o extrato bancário no Smart View |
| FINR480 | `U_FINR480C` |  |
| FINR490 | `U_FINR490C` |  |
| FINR500 | `U_FINR500C` |  |
| FINR501 | `U_FINR501C` |  |
| FINR502 | `U_FINR502C` |  |
| FINR520 | `U_FINR520C` |  |
| FINR530 | `U_FINR530C` |  |
| FINR540 | `U_FINR540C` |  |
| FINR560 | `U_FINR560C` |  |
| FINR565 | `U_FINR565C` |  |
| FINR570 | `U_FINR570C` |  |
| FINR580 | `U_FINR580C` |  |
| FINR585 | `U_FINR585C` |  |
| FINR590 | `U_FINR590C` |  |
| FINR600 | `U_FINR600C` |  |
| FINR610 | `U_FINR610C` |  |
| FINR620 | `U_FINR620C` |  |
| FINR650 | `U_FINR650C` | Continua funcionando quando chamado pelo FINA205 ou pelo FINA435 |
| FINR660 | `U_FINR660C` |  |
| FINR665 | `U_FINR665C` |  |
| FINR677 | `U_FINR677C` |  |
| FINR678 | `U_FINR678C` |  |
| FINR680 | `U_FINR680C` |  |
| FINR694 | `U_FINR694C` |  |
| FINR710 | `U_FINR710C` |  |
| FINR720 | `U_FINR720C` |  |
| FINR721 | `U_FINR721C` |  |
| FINR730 | `U_FINR730C` |  |
| FINR731 | `U_FINR731C` |  |
| FINR740 | `U_FINR740C` | Boleto em RDMAKE. Revise o boleto customizado e o Boleto Híbrido |
| FINR750 | `U_FINR750C` |  |
| FINR760 | `U_FINR760C` |  |
| FINR770 | `U_FINR770C` |  |
| FINR775 | `U_FINR775C` |  |
| FINR801 | `U_FINR801C` |  |
| FINR811 | `U_FINR811C` |  |
| FINR820 | `U_FINR820C` |  |
| FINR830 | `U_FINR830C` |  |
| FINR840 | `U_FINR840C` |  |
| FINR855 | `U_FINR855C` |  |
| FINR860 | `U_FINR860C` |  |
| FINR865 | `U_FINR865C` |  |
| FINR870 | `U_FINR870C` |  |
| FINR875 | `U_FINR875C` |  |
| FINR895 | `U_FINR895C` |  |
| FINR898 | `U_FINR898C` |  |
| FINR899 | `U_FINR899C` |  |
| FINR904 | `U_FINR904C` |  |
| FINR905 | `U_FINR905C` |  |
| FINR906 | `U_FINR906C` |  |
| FINR907 | `U_FINR907C` |  |
| FINR915 | `U_FINR915C` |  |
| FINR930 | `U_FINR930C` |  |
| FINR940 | `U_FINR940C` |  |
| FINR127 | `U_FINR127C` | Declaração de quitação anual de débitos (Lei 12.007). Consta no pacote oficial do legado |
| FINR471 | patch | Consta no pacote oficial do legado só como patch (.PTM), sem fonte |
| FINR641 | `U_FINR641C` | Conferência de rateio financeiro. Consta no pacote oficial do legado |
| FINRGPS | `U_FINRGPSC` |  |
| FINRPIX | `U_FINRPIXC` | Continua liberado quando chamado pelo Monitor PIX (FINA890). Sai na 12.1.2710. O SIGAPFS usa o JURRPIX |
| FINRSRF | `U_FINRSRFC` |  |
| MATR070 | `U_MATR070C` |  |

### Compras (COMR, MATR e GCPR): 37 relatórios

- **Status:** Bloqueado desde 01/07/2026
- **Substituto padrão:** Relatórios COMSV no Smart View
- **No pacote do legado:** sim
- **DTs:** https://tdn.totvs.com/pages/viewpage.action?pageId=1043719830, https://tdn.totvs.com/pages/viewpage.action?pageId=1045006477, https://tdn.totvs.com/pages/viewpage.action?pageId=1045006698, https://tdn.totvs.com/pages/viewpage.action?pageId=1045007275, https://tdn.totvs.com/pages/viewpage.action?pageId=1088366072, https://tdn.totvs.com/pages/viewpage.action?pageId=1075946071, https://tdn.totvs.com/pages/viewpage.action?pageId=1101885163

| Código | Função | Substituto específico |
|---|---|---|
| COMR040 | `U_COMR040C` |  |
| COMR041 | `U_COMR041C` |  |
| COMR042 | patch |  |
| COMR043 | `U_COMR043C` |  |
| COMR100 | `U_COMR100C` |  |
| COMR103 | `U_COMR103C` |  |
| GCPR001 | `U_GCPR001C` |  |
| GCPR002 | `U_GCPR002C` |  |
| GCPR003 | `U_GCPR003C` |  |
| GCPR004 | `U_GCPR004C` |  |
| MATR015 | `U_MATR015C` |  |
| MATR030 | `U_MATR030C` |  |
| MATR040 | `U_MATR040C` |  |
| MATR080 | `U_MATR080C` |  |
| MATR081 | `U_MATR081C` |  |
| MATR086 | `U_MATR086C` |  |
| MATR090 | `U_MATR090C` |  |
| MATR091 | `U_MATR091C` | Relação de compras por fornecedor. Consta no pacote oficial do legado |
| MATR110 | `U_MATR110C` |  |
| MATR110A | `U_MATR112C` ⚠ |  |
| MATR110B | `U_MATR113C` ⚠ |  |
| MATR120 | `U_MATR120C` |  |
| MATR125 | `U_MATR125C` |  |
| MATR126 | `U_MATR126C` |  |
| MATR130 | `U_MATR130C` |  |
| MATR140 | `U_MATR140C` | A impressão da Solicitação de Compras (MATA110) abre o COMSV017. O MV_SOLIMPR mantém o MATR140 só até o bloqueio total |
| MATR150 | `U_MATR150C` |  |
| MATR160 | `U_MATR160C` |  |
| MATR170 | `U_MATR170C` | O Imprimir do Documento de Entrada (MATA103 e MATA140) abre o COMSV012, Relação de Notas Fiscais. O MV_PIMPNFE ainda aceita relatório próprio |
| MATR180 | `U_MATR180C` |  |
| MATR190 | `U_MATR190C` |  |
| MATR195 | `U_MATR195C` | Amarração Grupo x Fornecedor. Consta no pacote oficial do legado |
| MATR200 | `U_MATR200C` |  |
| MATR210 | `U_MATR210C` |  |
| MATR440 | `U_MATR440C` |  |
| MATR441 | `U_MATR441C` |  |
| MATR952 | `U_MATR952C` | A impressão do Contrato de Parceria (MATA125) passa a usar o COMSV021 |

### Estoque e Custos (MATR): 58 relatórios

- **Status:** Bloqueado desde 01/07/2026
- **Substituto padrão:** Relatórios ESTSV no Smart View
- **No pacote do legado:** sim
- **DTs:** https://tdn.totvs.com/pages/viewpage.action?pageId=1046830434, https://tdn.totvs.com/pages/viewpage.action?pageId=1042926525, https://tdn.totvs.com/pages/viewpage.action?pageId=1046814704, https://tdn.totvs.com/pages/viewpage.action?pageId=1046418228, https://tdn.totvs.com/pages/viewpage.action?pageId=1046829753, https://tdn.totvs.com/pages/viewpage.action?pageId=1045396698, https://tdn.totvs.com/pages/viewpage.action?pageId=1047387697, https://tdn.totvs.com/pages/viewpage.action?pageId=1046423896, https://tdn.totvs.com/pages/viewpage.action?pageId=1046426433, https://tdn.totvs.com/pages/viewpage.action?pageId=1047371430, https://tdn.totvs.com/pages/viewpage.action?pageId=1046834220, https://tdn.totvs.com/pages/viewpage.action?pageId=1048481852, https://tdn.totvs.com/pages/viewpage.action?pageId=1095636047
- O Termo de Retirada do MATA185 passa a chamar o ESTSV026, que não pode ser personalizado.

| Código | Função | Substituto específico |
|---|---|---|
| MATR005 | `U_MATR005C` |  |
| MATR010 | `U_MATR010C` |  |
| MATR036 | `U_MATR036C` |  |
| MATR103 | `U_MATR103C` |  |
| MATR105 | `U_MATR105C` | O Imprimir da Solicitação ao Armazém (MATA105) abre o ESTSV008, Posição das Solicitações ao Armazém |
| MATR107 | `U_MATR107C` |  |
| MATR115 | `U_MATR115C` |  |
| MATR175 | `U_MATR175C` |  |
| MATR181 | `U_MATR181C` |  |
| MATR220 | `U_MATR220C` |  |
| MATR230 | `U_MATR230C` |  |
| MATR240 | `U_MATR240C` |  |
| MATR242 | `U_MATR242C` |  |
| MATR245 | `U_MATR245C` |  |
| MATR255 | `U_MATR255C` |  |
| MATR260 | `U_MATR260C` |  |
| MATR265 | `U_MATR265C` |  |
| MATR270 | `U_MATR270C` |  |
| MATR272 | patch |  |
| MATR275 | `U_MATR275C` |  |
| MATR280 | `U_MATR280C` |  |
| MATR282 | `U_MATR282C` |  |
| MATR285 | `U_MATR285C` |  |
| MATR287 | `U_MATR287C` |  |
| MATR290 | `U_MATR290C` |  |
| MATR300 | `U_MATR300C` |  |
| MATR310 | `U_MATR310C` |  |
| MATR311 | `U_MATR311C` |  |
| MATR320 | `U_MATR320C` |  |
| MATR324 | `U_MATR324C` |  |
| MATR330 | `U_MATR330C` |  |
| MATR331 | `U_MATR331C` |  |
| MATR340 | `U_MATR340C` |  |
| MATR350 | `U_MATR350C` |  |
| MATR360 | `U_MATR360C` |  |
| MATR390 | `U_MATR390C` |  |
| MATR410 | `U_MATR410C` |  |
| MATR420 | `U_MATR420C` |  |
| MATR425 | `U_MATR425C` |  |
| MATR430 | `U_MATR430C` |  |
| MATR435 | `U_MATR435C` |  |
| MATR445 | `U_MATR445C` |  |
| MATR450 | `U_MATR450C` |  |
| MATR480 | `U_MATR480C` |  |
| MATR485 | `U_MATR485C` |  |
| MATR520 | `U_MATR520C` |  |
| MATR551 | `U_MATR551C` |  |
| MATR715 | `U_MATR715C` |  |
| MATR851 | `U_MATR851C` |  |
| MATR870 | `U_MATR870C` |  |
| MATR875 | `U_MATR875C` |  |
| MATR900 | `U_MATR900C` |  |
| MATR902 | `U_MATR902C` |  |
| MATR903 | `U_MATR903C` |  |
| MATR910 | `U_MATR910C` |  |
| MATR958 | `U_MATR958C` |  |
| MATR960 | `U_MATR960C` |  |
| MATR989 | `U_MATR989C` |  |

### Contabilidade Gerencial (CTBR): 86 relatórios

- **Status:** Aviso até 30/06/2026 e bloqueio a partir de 01/07/2026
- **Substituto padrão:** Os DTs não indicam o substituto de cada relatório. Procure pelo assunto nos CTBSV do Smart View
- **No pacote do legado:** sim
- **DTs:** https://tdn.totvs.com/pages/viewpage.action?pageId=1041762632, https://tdn.totvs.com/pages/viewpage.action?pageId=1045007257, https://tdn.totvs.com/pages/viewpage.action?pageId=1045010813, https://tdn.totvs.com/pages/viewpage.action?pageId=1045390764, https://tdn.totvs.com/pages/viewpage.action?pageId=1045389688, https://tdn.totvs.com/pages/viewpage.action?pageId=1047381534, https://tdn.totvs.com/pages/viewpage.action?pageId=1045392654, https://tdn.totvs.com/pages/viewpage.action?pageId=1047383616, https://tdn.totvs.com/pages/viewpage.action?pageId=1047384251
- CTBR030, 041, 043, 112, 117, 120, 130, 260, 265 e 280 não aparecem nos DTs da 2610 que levantamos, mas constam no pacote oficial do legado.
- Na 12.1.2610 as colunas Nome Empresa e Nome Filial saíram da grade dos relatórios contábeis do Smart View.

| Código | Função | Substituto específico |
|---|---|---|
| CTBR010 | `U_CTBR010C` |  |
| CTBR015 | `U_CTBR015C` |  |
| CTBR020 | `U_CTBR020C` |  |
| CTBR025 | `U_CTBR025C` |  |
| CTBR030 | `U_CTBR030C` |  |
| CTBR041 | `U_CTBR041C` |  |
| CTBR043 | `U_CTBR043C` |  |
| CTBR044 | `U_CTBR044C` |  |
| CTBR045 | `U_CTBR045C` |  |
| CTBR046 | `U_CTBR046C` |  |
| CTBR049 | `U_CTBR049C` |  |
| CTBR051 | `U_CTBR051C` |  |
| CTBR060 | `U_CTBR060C` |  |
| CTBR065 | `U_CTBR065C` |  |
| CTBR075 | `U_CTBR075C` |  |
| CTBR076 | `U_CTBR076C` |  |
| CTBR080 | `U_CTBR080C` |  |
| CTBR085 | `U_CTBR085C` |  |
| CTBR090 | `U_CTBR090C` |  |
| CTBR095 | `U_CTBR095C` |  |
| CTBR100 | `U_CTBR100C` |  |
| CTBR112 | `U_CTBR112C` |  |
| CTBR116 | `U_CTBR116C` |  |
| CTBR117 | `U_CTBR117C` |  |
| CTBR119 | `U_CTBR119C` |  |
| CTBR120 | `U_CTBR120C` |  |
| CTBR130 | `U_CTBR130C` |  |
| CTBR140 | `U_CTBR140C` |  |
| CTBR145 | `U_CTBR145C` |  |
| CTBR150 | `U_CTBR150C` |  |
| CTBR160 | `U_CTBR160C` |  |
| CTBR165 | `U_CTBR165C` |  |
| CTBR170 | `U_CTBR170C` |  |
| CTBR180 | `U_CTBR180C` |  |
| CTBR185 | `U_CTBR185C` |  |
| CTBR190 | `U_CTBR190C` |  |
| CTBR200 | `U_CTBR200C` |  |
| CTBR210 | `U_CTBR210C` |  |
| CTBR220 | `U_CTBR220C` |  |
| CTBR230 | `U_CTBR230C` |  |
| CTBR240 | `U_CTBR240C` |  |
| CTBR245 | `U_CTBR245C` |  |
| CTBR250 | `U_CTBR250C` |  |
| CTBR255 | `U_CTBR255C` |  |
| CTBR260 | `U_CTBR260C` |  |
| CTBR265 | `U_CTBR265C` |  |
| CTBR270 | `U_CTBR270C` |  |
| CTBR280 | `U_CTBR280C` |  |
| CTBR285 | `U_CTBR285C` |  |
| CTBR290 | `U_CTBR290C` |  |
| CTBR295 | `U_CTBR295C` |  |
| CTBR300 | `U_CTBR300C` |  |
| CTBR301 | `U_CTBR302C` ⚠ |  |
| CTBR302 | `U_CTBR303C` ⚠ |  |
| CTBR303 | `U_CTBR304C` ⚠ |  |
| CTBR304 | `U_CTBR305C` ⚠ |  |
| CTBR310 | `U_CTBR310C` |  |
| CTBR320 | `U_CTBR320C` |  |
| CTBR330 | `U_CTBR330C` |  |
| CTBR340 | `U_CTBR340C` |  |
| CTBR360 | `U_CTBR360C` |  |
| CTBR370 | `U_CTBR370C` |  |
| CTBR380 | `U_CTBR380C` |  |
| CTBR390 | `U_CTBR390C` |  |
| CTBR395 | `U_CTBR395C` |  |
| CTBR403 | `U_CTBR403C` |  |
| CTBR404 | `U_CTBR404C` |  |
| CTBR410 | `U_CTBR410C` |  |
| CTBR420 | `U_CTBR420C` |  |
| CTBR430 | `U_CTBR430C` |  |
| CTBR440 | `U_CTBR440C` |  |
| CTBR480 | `U_CTBR480C` |  |
| CTBR490 | `U_CTBR490C` |  |
| CTBR520 | `U_CTBR520C` |  |
| CTBR540 | `U_CTBR540C` |  |
| CTBR541 | `U_CTBR544C` ⚠ |  |
| CTBR542 | `U_CTBR542C` |  |
| CTBR550 | `U_CTBR550C` |  |
| CTBR570 | `U_CTBR570C` |  |
| CTBR590 | `U_CTBR590C` |  |
| CTBR600 | `U_CTBR600C` |  |
| CTBR610 | `U_CTBR610C` |  |
| CTBR650 | `U_CTBR650C` |  |
| CTBR700 | `U_CTBR700C` |  |
| CTBR750 | `U_CTBR750C` |  |
| CTBR819 | patch |  |

### Ativo Fixo (ATFR): 39 relatórios

- **Status:** Aviso até 30/06/2026 e bloqueio a partir de 01/07/2026
- **Substituto padrão:** Os DTs não indicam o substituto. Procure pelo assunto nos ATFSV do Smart View
- **No pacote do legado:** sim
- **DTs:** https://tdn.totvs.com/pages/viewpage.action?pageId=1047392517, https://tdn.totvs.com/pages/viewpage.action?pageId=1048500146, https://tdn.totvs.com/pages/viewpage.action?pageId=1047392796, https://tdn.totvs.com/pages/viewpage.action?pageId=1047393482, https://tdn.totvs.com/pages/viewpage.action?pageId=1048492294

| Código | Função | Substituto específico |
|---|---|---|
| ATFR010 | `U_ATFR010C` |  |
| ATFR030 | `U_ATFR030C` |  |
| ATFR033 | `U_ATFR033C` |  |
| ATFR070 | `U_ATFR070C` |  |
| ATFR072 | `U_ATFR072C` |  |
| ATFR073 | `U_ATFR073C` |  |
| ATFR074 | `U_ATFR074C` |  |
| ATFR080 | `U_ATFR080C` |  |
| ATFR090 | `U_ATFR090C` |  |
| ATFR095 | `U_ATFR095C` |  |
| ATFR100 | `U_ATFR100C` |  |
| ATFR101 | `U_ATFR101C` |  |
| ATFR110 | `U_ATFR110C` |  |
| ATFR120 | `U_ATFR120C` |  |
| ATFR130 | `U_ATFR130C` |  |
| ATFR150 | `U_ATFR150C` |  |
| ATFR170 | `U_ATFR170C` |  |
| ATFR180 | `U_ATFR180C` |  |
| ATFR190 | `U_ATFR190C` |  |
| ATFR200 | `U_ATFR200C` |  |
| ATFR210 | `U_ATFR210C` |  |
| ATFR250 | `U_ATFR250C` |  |
| ATFR260 | `U_ATFR260C` |  |
| ATFR270 | `U_ATFR270C` |  |
| ATFR280 | `U_ATFR280C` |  |
| ATFR300 | `U_ATFR300C` |  |
| ATFR310 | `U_ATFR310C` |  |
| ATFR320 | `U_ATFR320C` |  |
| ATFR325 | `U_ATFR325C` |  |
| ATFR326 | `U_ATFR326C` |  |
| ATFR350 | `U_ATFR350C` |  |
| ATFR431 | `U_ATFR431C` |  |
| ATFR432 | `U_ATFR432C` |  |
| ATFR433 | `U_ATFR433C` |  |
| ATFR434 | `U_ATFR434C` |  |
| ATFR450 | `U_ATFR450C` |  |
| ATFR470 | `U_ATFR470C` |  |
| ATFR471 | `U_ATFR471C` |  |
| ATFR490 | `U_ATFR490C` |  |

### Gestão de Contratos (CNTR): 8 relatórios

- **Status:** Descontinuado. Consta no pacote oficial de fontes do legado
- **Substituto padrão:** Procure o equivalente no Smart View do SIGAGCT
- **No pacote do legado:** sim
- **DTs:** https://centraldeatendimento.totvs.com/hc/pt-br/articles/42976694805271

| Código | Função | Substituto específico |
|---|---|---|
| CNTR010 | `U_CNTR010C` | Relação de contratos com cauções, fornecedores, planilhas, multas e medições |
| CNTR020 | `U_CNTR020C` |  |
| CNTR030 | `U_CNTR030C` |  |
| CNTR031 | `U_CNTR031C` |  |
| CNTR040 | `U_CNTR040C` |  |
| CNTR050 | `U_CNTR050C` |  |
| CNTR121 | `U_CNTR121C` |  |
| CNTR300 | `U_CNTR300C` |  |

### Planejamento e Controle Orçamentário (PCOR): 13 relatórios

- **Status:** Descontinuado. Consta no pacote oficial de fontes do legado
- **Substituto padrão:** Procure o equivalente no Smart View do SIGAPCO
- **No pacote do legado:** sim
- **DTs:** https://tdn.totvs.com/pages/releaseview.action?pageId=1108049967

| Código | Função | Substituto específico |
|---|---|---|
| PCOR001 | `U_PCOR001C` | Cadastro do plano de contas orçamentárias |
| PCOR002 | `U_PCOR002C` |  |
| PCOR030 | `U_PCOR030C` |  |
| PCOR045 | `U_PCOR045C` |  |
| PCOR055 | `U_PCOR055C` |  |
| PCOR060 | `U_PCOR060C` |  |
| PCOR200 | `U_PCOR200C` |  |
| PCOR211 | `U_PCOR211C` |  |
| PCOR340 | `U_PCOR340C` |  |
| PCOR350 | `U_PCOR350C` |  |
| PCOR400 | `U_PCOR400C` |  |
| PCOR530 | `U_PCOR530C` |  |
| PCOR550 | `U_PCOR550C` |  |

### Livros Fiscais (MATR): 1 relatórios

- **Status:** Descontinuado e movido para obsoletos na 12.1.2610
- **Substituto padrão:** O DT não indica rotina substituta
- **No pacote do legado:** não
- **DTs:** https://tdn.totvs.com/pages/viewpage.action?pageId=1068947189

| Código | Função | Substituto específico |
|---|---|---|
| MATR995 | não | Emissão do Livro do CIAP. Retire dos menus e defina com o fiscal a nova forma de emissão |

Relatórios de PCP, DPR, SFC e OMS também foram bloqueados na 12.1.2610. Não há confirmação de que estejam no pacote de fontes do legado: verifique nas páginas específicas do TDN antes de planejar.

### Funções fora do padrão U_<código>C

| Relatório | Função |
|---|---|
| FINR460A | `U_FINR461C` |
| MATR110A | `U_MATR112C` |
| MATR110B | `U_MATR113C` |
| CTBR301 | `U_CTBR302C` |
| CTBR302 | `U_CTBR303C` |
| CTBR303 | `U_CTBR304C` |
| CTBR304 | `U_CTBR305C` |
| CTBR541 | `U_CTBR544C` |

### O pacote oficial

- Arquivo: `26-08-17-FONTE_RELATORIO_CUSTOMIZADOS_BACKOFFICE.ZIP` (17/08/2026), no Portal do Cliente TOTVS, categoria
  Programa Fonte de Relatório. Só para clientes com contrato ativo: **não redistribuir**.
- Conteúdo: 339 patches .PTM individuais, 1 patch completo, 335 fontes convertidos
  com seus .CH e arquivos de idioma .tres.
- Só patch, sem fonte: COMR042, CTBR819, FINR471, MATR272.

## Como voltar a usar um relatório bloqueado

1. **Confirme o bloqueio e procure o equivalente.** Veja se o relatório está na lista da TOTVS e se existe um equivalente no Smart View. Se ele atender, é o caminho com suporte.
2. **Baixe o fonte do legado.** No Portal do Cliente TOTVS, categoria Programa Fonte de Relatório, arquivo 26-08-17-FONTE_RELATORIO_CUSTOMIZADOS_BACKOFFICE.ZIP. Só clientes com contrato ativo têm acesso.
3. **Confira o nome da nova função.** O padrão é U_ seguido do código e da letra C: o FINR130 vira U_FINR130C. Oito relatórios fogem do padrão, como o CTBR301, cuja função é U_CTBR302C. Use a busca desta página ou o nome que está no fonte.
4. **Aplique o patch ou compile em homologação.** O caminho mais rápido é aplicar o patch .PTM do relatório (ou o patch completo). Para ajustar o código, compile o fonte junto com o include .CH e os arquivos de idioma .tres.
5. **Troque a chamada no menu.** No Configurador (SIGACFG), substitua a rotina original pela User Function, por exemplo FINR130 por U_FINR130C.
6. **Teste com dados reais.** Rode com as perguntas (SX1) e filtros do dia a dia e compare com uma emissão antiga do mesmo período.
7. **Leve para produção e registre.** Publique o mesmo fonte validado e registre no controle de versão das customizações, com responsável e prazo de troca pelo Smart View.

## Checklist de prontidão

- [ ] O ambiente de homologação já roda a 12.1.2610, com uma cópia recente da base de produção?
- [ ] Os relatórios usados no fechamento do mês já têm equivalente testado no Smart View ou fonte do legado compilado?
- [ ] As regras fiscais já estão no Configurador de Tributos, e não só na TES?
- [ ] As notas foram testadas com o cálculo legado de PIS/COFINS desligado?
- [ ] A cobrança já usa o Boleto Híbrido e o extrato do Banco do Brasil está na API v2?
- [ ] Os fontes customizados foram revisados (campos concatenados, tamanhos fixos, funções removidas, gravação em SX3)?
- [ ] Os pontos de entrada e menus das rotinas que viraram SmartX foram testados?
- [ ] A equipe sabe onde encontrar cada relatório novo e já fez um fechamento completo em homologação?

## Pontos em que os DTs se contradizem

Não assuma nenhum dos lados: confirme no TDN do seu build e em homologação.

- Tamanho final de documento e série: há DTs que citam 15 e 5 posições e outros que citam 20 e 15.
- Parâmetro de transição do PIS/COFINS: aparece como MV_FDESPIC e como MV_FDESPCF.
- Trava do CTBA190 e do CTBA192: um DT fala em 12.1.2710, outros em 12.1.2510.
- Modo de compartilhamento da tabela NUH e código do F1_TIPO para Nota de Crédito e Nota de Débito.

## Perguntas frequentes

**O que é o Protheus 12.1.2610?**

É a release do Protheus publicada em outubro de 2026. Ela torna efetivas as mudanças anunciadas na 12.1.2510: relatórios legados bloqueados, Reforma Tributária em operação pelo Configurador de Tributos, novo browse SmartX, número e série de documento maiores e um framework mais rígido para customizações.

**Quais relatórios do Protheus foram bloqueados?**

Desde 01/07/2026, cerca de 340 relatórios legados não abrem mais: FINR do Financeiro, COMR, MATR e GCPR de Compras, MATR de Estoque e Custos, CTBR da Contabilidade, ATFR do Ativo Fixo, CNTR da Gestão de Contratos e PCOR do Orçamento. Relatórios de PCP, DPR, SFC e OMS também foram bloqueados na 12.1.2610.

**Como voltar a usar um relatório legado bloqueado?**

A TOTVS não criou parâmetro para desbloquear. O caminho é baixar o pacote no Portal do Cliente, na categoria Programa Fonte de Relatório, aplicar o patch ou compilar a User Function no RPO de homologação, trocar a chamada no menu pelo Configurador e testar antes de levar para produção.

**Os fontes do legado têm suporte da TOTVS?**

Não. A TOTVS informa que não presta suporte para uso, manutenção ou adaptação desses relatórios como User Function, e o pacote não recebe atualizações. Mudanças futuras de dicionário, legislação ou framework passam a ser responsabilidade da empresa que compilou o fonte.

**O que acontece com o PIS e a COFINS em 01/01/2027?**

O cálculo de PIS/COFINS pelo legado é desligado (parâmetro MV_DESPICO). A partir daí o cálculo depende do Configurador de Tributos, e a CBS passa a ser cobrada no lugar do PIS e da COFINS. Quem ainda calcula pela TES precisa migrar e testar antes da virada do ano.

**Por que o Smart View dá timeout de 300 segundos?**

Os 300 segundos são um limite nativo do Smart View e não mudaram. A 12.1.2610 trouxe 22 correções que paginam as consultas pesadas. Aplique o pacote da release antes de mexer em configuração e, se o relatório continuar lento, reduza o volume pelos filtros de período e filial.

**Minhas customizações em ADVPL vão parar na 12.1.2610?**

Podem parar as que leem campos concatenados (E1_TITPAI, E5_DOCUMEN, D3_CHAVEF1), usam tamanho fixo em número e série, chamam funções removidas como CTBLoad, gravam no SX3 em tempo de execução ou chamam relatórios bloqueados. Uma varredura nos fontes antes da atualização evita parada em produção.

**Onde baixar os fontes dos relatórios legados do Protheus?**

No Portal do Cliente TOTVS, categoria Programa Fonte de Relatório. O pacote de 17/08/2026 se chama 26-08-17-FONTE_RELATORIO_CUSTOMIZADOS_BACKOFFICE.ZIP e traz 339 patches .PTM, um patch completo, 335 fontes convertidos com os arquivos de idioma e os includes .CH. Só clientes com contrato ativo têm acesso.

**Qual é o nome da função de cada relatório no pacote do legado?**

O padrão é U_ seguido do código e da letra C, como U_FINR130C ou U_ATFR010C. Oito relatórios fogem do padrão: CTBR301 a CTBR304 (U_CTBR302C a U_CTBR305C), CTBR541 (U_CTBR544C), FINR460A (U_FINR461C), MATR110A (U_MATR112C) e MATR110B (U_MATR113C). COMR042, CTBR819, FINR471 e MATR272 vêm só como patch.

## Fontes

- [TDN TOTVS: Release 12.1.2610, lista de documentações](https://tdn.totvs.com/pages/releaseview.action?pageId=985670037)
- [TDN TOTVS: relatórios do Backoffice descontinuados e cronograma](https://tdn.totvs.com/pages/releaseview.action?pageId=823815318)
- [TDN TOTVS: pacote Relatórios do Legado (fontes em User Function)](https://tdn.totvs.com/pages/releaseview.action?pageId=1108049967)
- [TDN TOTVS: relatórios de PCP bloqueados a partir da 12.1.2610](https://tdn.totvs.com/pages/releaseview.action?pageId=1072712727)
- [Central de Atendimento TOTVS: descontinuação de relatórios Backoffice](https://centraldeatendimento.totvs.com/hc/pt-br/articles/21731391477655)
- Guia navegável com busca por código: https://globalerp.com.br/protheus-12-1-2610

Protheus®, TOTVS® e Microsiga® são marcas registradas da TOTVS S.A.
