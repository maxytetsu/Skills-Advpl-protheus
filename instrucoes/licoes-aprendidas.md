# Lições Aprendidas — AdvPL/TLPP no Protheus

Erros reais encontrados em projetos de customização Protheus e como foram resolvidos.
O objetivo é economizar horas de depuração de quem vem depois — e dar aos agentes de IA
(Claude Code, Copilot, Cursor etc.) contexto que a documentação oficial nem sempre deixa claro.

O conteúdo está dividido em duas partes:

1. **Regras gerais** — comportamento da linguagem/framework, válido em qualquer ambiente.
2. **Comportamentos observados em um build específico** (AppServer `7.00.240223P`, SQL Server) —
   foram confirmados naquele ambiente, mas **podem não se repetir no seu**. Valide antes de adotar.

> Contribuições são bem-vindas: abra um PR acrescentando o erro, a causa e a correção.

---

## Parte 1 — Regras gerais

### `Try/Catch` não existe em `.prw` (AdvPL puro)

`Try/Catch` é construção exclusiva do TLPP. Em `.prw` sem `#include "tlpp-core.th"` gera
`Invalid use of Try..Catch section in ADVPL source file`. Em AdvPL, use:

```advpl
Begin Sequence
    // bloco protegido
Recover Using oError
    FWLogMsg("ERROR", , "EP", "NOMEROTINA", , "01", oError:Description, 0, 0, {})
End Sequence
```

### Nomes de função: os 10 primeiros caracteres precisam ser únicos

O RPO considera apenas os 10 primeiros caracteres do nome da função. Duas funções com o mesmo
prefixo de 10 caracteres geram `Redefinition of function XXXXXXXXXX` na compilação — mesmo em
arquivos diferentes.

### Nunca consultar outra tabela dentro de `Begin Transaction`/`RecLock`

Funções que fazem `DbSelectArea` internamente (`PlsQuery`, `TCQuery`, rotinas de numeração,
até `UsrRetName` em alguns casos) trocam a área corrente. O `MsUnlock()` seguinte falha com
`Work area not in use`. **Resolva todas as consultas antes de abrir a transação.**

### `MSExecAuto` + gravação própria: mesma transação e retorno honesto

```advpl
cNomUsr := AllTrim(UsrRetName(RetCodUsr()))   // consultas ANTES da transação

lMsErroAuto := .F.
lOk := .F.
Begin Transaction
    MSExecAuto({|x,y| FINA050(x,y)}, aVetSE2, 3)
    If lMsErroAuto
        DisarmTransaction()
    Else
        DbSelectArea("ZZ1")
        DbSetOrder(1)
        If DbSeek(xFilial("ZZ1") + cChave) .And. RecLock("ZZ1", .F.)
            ZZ1->ZZ1_STATUS := "P"
            MsUnlock()
            lOk := .T.
        Else
            DisarmTransaction()
        EndIf
    EndIf
End Transaction
Return lOk   // nunca Return .T. fixo: o RecLock pode falhar depois do ExecAuto ter sucesso
```

- Use `xFilial("<ALIAS>")`, nunca `cFilAnt`, ao montar chaves.
- `E2_CONTA` pode ser obrigatório no `FINA050` dependendo da configuração — trate isso na tela
  antes de chamar o ExecAuto.

### `TCSetField` só depois que o cursor existe

`TCSetField` atua sobre um alias **já aberto**. Chamar antes da query gera `Alias does not exist`.

```advpl
PlsQuery(cQuery, "QRYTMP")                // 1. abre o cursor
TCSetField("QRYTMP", "DTDIGIT", "D")      // 2. ajusta o tipo
DbSelectArea("QRYTMP")
```

### `%nolock%` só é expandido por `ChangeQuery`/`BeginSQL`

`%nolock%` não é tratado por `PlsQuery()`. Para portabilidade entre bancos, monte a query e
retorne `ChangeQuery(cSql)`, ou use `BeginSQL ... EndSQL`.

### Datas `CHAR(8)` no SQL: proteja o `CONVERT`

Campos de data do Protheus (`F1_DTDIGIT`, `CT2_DATA`...) são `CHAR(8)` `AAAAMMDD`. Um `BETWEEN`
compara strings e deixa passar valores inválidos (`'20250230'`), que quebram
`CONVERT(DATE, ...)` (Msg 241). Em SQL Server antigo (sem `TRY_CONVERT`):

```sql
SELECT CONVERT(DATE, F1_DTDIGIT, 112) AS DTDIGIT
  FROM ...
 WHERE ...
   AND ISDATE(F1_DTDIGIT) = 1
```

### Mensagens dentro do Model MVC: só `Help()`

Em `ModelDef`, pré/pós-validações e commits, `MsgStop`/`MsgInfo`/`MsgYesNo`/`Alert` não
aparecem para o usuário. Use:

```advpl
Help(,, "Help",, "Mensagem para o usuário", 1, 0)
```

Em telas `MSDIALOG` comuns, os `Msg*` funcionam normalmente.

### `MPFormModel:SetBeforeCommit` não existe

Gera `Cannot find method MPFORMMODEL:SETBEFORECOMMIT`. A pós-validação (antigo `TudoOk`) é o
**3º parâmetro do construtor**:

```advpl
oModel := MPFormModel():New("ZZ1MODEL", /*bPre*/, {|oModel| PosValid(oModel)})
```

### `FWMSExcel` não tem `:Destroy()`

Chamar `:Destroy()` dá erro em runtime. Libere com `FreeObj(oExcel)`. Antes de abrir no Excel,
verifique `ApOleClient("MsExcel")`.

```advpl
oXls := FWMSExcel():New()
oXls:AddWorkSheet(cAba)
oXls:AddTable(cAba, cTitulo)
oXls:AddColumn(cAba, cTitulo, "COLUNA", 1, 1, .F.)
oXls:AddRow(cAba, cTitulo, {xValor})
oXls:Activate()
oXls:GetXMLFile(cArquivo)
FreeObj(oXls)

If ApOleClient("MsExcel")
    oApp := MsExcel():New()
    oApp:WorkBooks:Open(cArquivo)
    oApp:SetVisible(.T.)
    oApp:Destroy()     // MsExcel tem Destroy; FWMSExcel não
EndIf
```

### `FWmBrowse`: filtro por expressão é `SetFilterDefault`

- `SetPFilter` não existe.
- `SetFilter(cCampo, cTop, cBot)` é filtro de **navegação** (3 parâmetros), não de expressão.
- Use `SetFilterDefault(cExpr)` e `AllTrim()` nas comparações para evitar falha por padding:

```advpl
cExpr := ""
For nI := 1 To Len(aCCs)
    cExpr += If(Empty(cExpr), "", " .Or. ") + "AllTrim(ZZ1_CC)=='" + aCCs[nI] + "'"
Next
If !Empty(cExpr)
    oBrowse:SetFilterDefault(cExpr)
EndIf
```

### `GetMV` x `SuperGetMV`

`GetMV("MV_XXX")` para parâmetro inexistente abre popup de Help e retorna `Nil`. Prefira
`SuperGetMV("MV_XXX", .F., <valor padrão>)`.

### Sempre testar o retorno de `Pergunte()`

`If Pergunte(cPerg, .T.)` — `.F.` significa que o usuário cancelou. Sem o teste, o relatório
roda com `MV_PAR*` inválidos.

### Telas responsivas: `MsAdvSize`/`MsObjSize` em vez de pixels fixos

```advpl
aSize    := MsAdvSize(.F.)
aInfo    := {aSize[1], aSize[2], aSize[3], aSize[4], 3, 3}
aObjects := {{100, 100, .T., .T.}}
aPosObj  := MsObjSize(aInfo, aObjects, .T.)
// posicione os controles a partir de aPosObj[1,1..4]
```

### `ParamBox`: `MV_PARxx` volta com espaços — limpe antes de concatenar na query

O `ParamBox` devolve o `MV_PARxx` com o tamanho do `Space(n)` usado como valor inicial.
Concatenado direto na query, ele leva os espaços e o filtro opcional costuma ser montado
dentro de um `If !Empty(MV_PARxx)` — que só roda quando o usuário preenche, então um erro
de sintaxe nesse trecho só aparece **quando o filtro é informado** (ex.: "dá erro quando
coloca o lote"). Ao montar o trecho:

```advpl
If !Empty(MV_PAR03)
    cQry += " AND U06_LOTECT = '" + StrTran(AllTrim(MV_PAR03), "'", "''") + "' "
EndIf
```

- `AllTrim` evita depender do tamanho do `Space()` (que pode não bater com o campo).
- `StrTran(..., "'", "''")` impede que um apóstrofo digitado quebre a query (injeção de SQL).
- Teste o relatório **com e sem** cada filtro opcional preenchido.

### `D_E_L_E_T_` no `JOIN` precisa ser do alias que está sendo juntado

Em `INNER JOIN SC6 ON ... AND SB8.D_E_L_E_T_ = ' '` o filtro de exclusão aponta para a
tabela errada: a query compila e roda, mas traz itens **excluídos** da `SC6` (linhas
duplicadas ou fantasmas no relatório). Em cada `JOIN`, o `D_E_L_E_T_` é sempre do alias do
próprio `JOIN` (`... JOIN SC6 ON ... AND SC6.D_E_L_E_T_ = ' '`). Ao copiar uma linha de
`JOIN` para criar outra, revise o alias do `D_E_L_E_T_`.

### Bugs clássicos encontrados em auditoria

| Sintoma | Causa | Correção |
|---|---|---|
| SQL inválido só quando um filtro é informado | Faltou `=` na concatenação (`AND CAMPO '" + MV_PAR03 + "'`) | Revisar cada trecho condicional da query |
| `BREAK` com comportamento imprevisível | `BREAK` fora de `Begin Sequence` | Usar `Return` |
| Vazamento de memória em relatórios | Objeto `FWMSExcel` não liberado | `FreeObj()` após `GetXMLFile` |
| Variável com escopo indefinido em PE MVC | Atribuição sem `Local` | Declarar `Local` |
| Relatório traz itens excluídos / linhas duplicadas | `D_E_L_E_T_` do `JOIN` com alias de outra tabela | Usar o alias do próprio `JOIN` |
| Colisão entre usuários simultâneos | Tabela temporária com nome fixo | Sufixo de sessão/`GetNextAlias()` |
| `Sleep()` fixo antes de `Activate()` | "Gambiarra" de timing | Remover; tratar a causa real |

### Integração REST (WSRESTFUL + `MSExecAuto`) com sistemas externos: erros

Lições de uma integração real entre um sistema web (CRM) e o Protheus, com endpoints
`WSRESTFUL` próprios que gravam por `MSExecAuto` (pedido, orçamento, cliente, fornecedor).

#### Ler propriedade que não veio no JSON derruba a thread

`oJson:CAMPO` numa chave que não existe no objeto estoura `invalid property CAMPO` (THREAD
ERROR): o `ValType()` nem chega a rodar, a própria leitura já falha. Sempre teste antes:

```advpl
If AttIsMemberOf(oJson, "CAMPO")
    cCampo := AllTrim(cValToChar(oJson:CAMPO))
EndIf
```

Bônus: com todo campo novo opcional, o sistema externo pode publicar a versão que já manda o
campo **antes** de o Protheus recompilar o fonte. Os dois lados sobem em qualquer ordem.

#### `null` não é a mesma coisa que `""` no JSON

- `null` desserializa como `Nil` (`ValType() == "U"`): o teste de existência pula o campo e ele
  nem chega ao `MSExecAuto`.
- `""` desserializa como caractere de verdade: o campo entra no vetor com valor vazio e a
  validação do Protheus recusa (exemplo real: tabela de preço vazia virou "Tabela Inativa").

Combine com o outro lado: **sem valor = `null`**, nunca string vazia, a não ser que o fonte
trate `Empty()` de propósito.

#### `RpcSetEnv`/`RpcClearEnv` por requisição num job REST que já abre ambiente

Abrir e fechar ambiente em cada `WSMETHOD` (`RpcSetType(3)`, `Reset Environment`,
`RpcSetEnv(...)`, `RpcClearEnv()`) deu THREAD ERROR
`Chamada indevida de encerramento de ambiente on RPCCLEARENV` quando o job do REST já sobe com o
ambiente configurado (`Environment=` no INI). O `RpcClearEnv()` roda mesmo quando o `RpcSetEnv()`
não abriu nada. Correção: não abrir nem fechar ambiente no método quando o job já entrega o
ambiente pronto, e montar o filtro de filial pelo valor recebido na requisição. Confira como o
job do seu AppServer sobe antes de copiar um fonte de outro ambiente: cada um pede um padrão.

#### Número da rotina (`GetSxeNum`) e cabeçalho órfão quando o `MSExecAuto` falha

Com `GetSxeNum` + `MSExecAuto` + `RollBackSX8()` no erro, uma falha de regra de negócio (TES
bloqueada, item inconsistente) **deixou o cabeçalho gravado** sem os itens, pois a rotina
padrão não desfez o cabeçalho naquele ambiente. O `RollBackSX8()` só devolveu a reserva: a
tentativa seguinte pegou o mesmo número e colidiu (`JAGRAVADO`). O que ajudou:
- antes de incluir, procurar se aquele documento externo já foi gravado (campo próprio com o
  id externo) e devolver o número existente (idempotência, também resolve o reenvio depois de
  tempo esgotado);
- envolver o `MSExecAuto` em `Begin Transaction` com `DisarmTransaction()` no erro, como no
  exemplo do `FINA050` acima;
- depois de falhas repetidas, conferir se ficou cabeçalho sem item.

#### Campo opcional nunca pode derrubar o documento inteiro

Exemplo real: UF e município de prestação de serviço enviados no pedido. Se o município não
existir na `CC2`, a validação do campo recusa o **pedido inteiro**. Confira antes e, se não
passar, mande o pedido sem o campo e devolva um aviso:

```advpl
cDescMun := AllTrim(Posicione("CC2", 1, xFilial("CC2") + PadR(cUf, TamSX3("CC2_EST")[1]) + ;
            PadR(cMun, TamSX3("CC2_CODMUN")[1]), "CC2_MUN"))
If Empty(cDescMun)
    cAviso += "Municipio " + cUf + "/" + cMun + " nao encontrado na CC2: nao enviado. "
Else
    aAdd(aCabec, {"C5_ESTPRES", PadR(cUf,  TamSX3("C5_ESTPRES")[1]), Nil})
    aAdd(aCabec, {"C5_MUNPRES", PadR(cMun, TamSX3("C5_MUNPRES")[1]), Nil})
EndIf
```

Devolva `aviso` separado de `erro` na resposta JSON: o pedido entra, e o outro sistema registra
o que ficou de fora.

#### Campos customizados mudam de base para base

- `SELECT` com campos customizados de outra base deu `Invalid column name`. `SELECT TABELA.*`
  "resolveu", mas levou 34 s e HTTP 500 intermitente numa SA1 com mais de 300 colunas. Use uma
  lista explícita de campos padrão e só inclua campo customizado depois de `FieldPos() > 0`.
- Para um campo cujo nome muda em cada base, uma lista de nomes candidatos ("o primeiro que
  existir") pode escolher o campo errado quando a base tem mais de um. Prefira um parâmetro com
  o nome do campo (`SuperGetMV("MV_XXXX", .F., "")`) conferido com `FieldPos`, e use a lista só
  como último recurso.
- Tamanho sempre por `TamSX3`, nunca fixo: o tamanho muda entre releases.

#### Texto em campo caractere: `Left()` corta sem avisar

Mensagens e observações vindas de fora podem ser maiores que o campo. Confira o tipo
(`GetSx3Cache(cCampo, "X3_TIPO")`): memo (`M`) recebe o texto inteiro e com quebras de linha;
caractere precisa de quebras trocadas por espaço e de corte no `TamSX3`. Quando cortar, devolva
aviso. Nunca guarde um id que precisa ser lido de volta no meio de um texto livre: use um campo
próprio para o id externo.

#### Filial: não chute se a tabela é compartilhada ou exclusiva

- Uma consulta sem filtro de filial devolveu `F4_FILIAL` vazio e "parecia" tabela compartilhada.
  Não era: faltava o filtro. Quem diz é a `SX2` (`X2_MODO`), e `xFilial(cAlias)` já resolve
  (`""` = compartilhada).
- Quando um mesmo AppServer atende várias filiais, a filial do filtro vem da requisição, mas só
  filtre se `xFilial(cAlias)` não for vazio:

```advpl
Static Function FiltroFil(cAlias, cCampo, cFilReq)
    Local cRet := ""
    If !Empty(AllTrim(xFilial(cAlias))) .And. !Empty(cFilReq)
        cRet := " AND " + cCampo + " = '" + StrTran(AllTrim(cFilReq), "'", "''") + "' "
    EndIf
Return cRet
```

- Bloqueio por filial (TES bloqueada só numa filial, erro `REGBLOQ`) não aparece numa
  sincronização feita sem contexto de filial. Sincronize por filial quando o bloqueio depender
  dela.

#### Nomes de método REST também têm 10 caracteres significativos

Dois `WSMETHOD POST` com nomes que começam igual (ex.: `conpedven` e `conpedvendas`) colidem
no nome interno `POST_CONPE...` e geram `Method ... is redefined`. Vale também para
`Static Function` no mesmo fonte (ex.: `FiltroXFilial` e `FiltroXFilialCliente`). Antes de
criar um nome, procure no fonte quem começa com os mesmos 10 caracteres.

#### Entregar o fonte sem estragar a codificação

O fonte é CP-1252. No Windows, `git show ...:FONTE.prw > arquivo` no **PowerShell** regrava o
arquivo em outra codificação e estraga os acentos. Grave pelo Git Bash (ou por `git archive`),
confira com `file` e compare o MD5 sem `\r` (`tr -d '\r' < FONTE.prw | md5sum`) com o do
repositório antes de mandar compilar.

### Integração REST (WSRESTFUL + `MSExecAuto`): o que deu certo

- **`MSExecAuto` em vez de gravar direto na tabela**: o registro passa pelas mesmas validações e
  gatilhos de quem digita na tela. É mais lento e pode recusar por regra de negócio, e isso é o
  certo.
- **Procurar duplicado antes de incluir**: cliente e fornecedor procurados pelo CNPJ/CPF antes
  do `MSExecAuto`. Se existir, devolve o código existente (HTTP 409) sem incluir outro.
- **Id externo em campo próprio** (`XX_XIDEXT`), gravado na inclusão e usado para conferir,
  reenviar e casar o documento. Nunca dependa de achar o id dentro de um texto.
- **Idempotência no reenvio**: se o mesmo id externo já tem documento, devolve o número que já
  existe. Tempo esgotado do lado de fora deixa de gerar duplicado.
- **`Begin Sequence`/`Recover` em volta da query**: o erro de SQL volta no corpo da resposta em
  vez de um HTTP 500 cego, e o diagnóstico fica muito mais rápido.
- **Resposta com `status`, `msg` e `aviso`**: erro impede o documento; aviso informa o que ficou
  de fora sem impedir.
- **Um fonte só para várias releases**: recurso que só existe numa release nova entra com
  checagem em tempo de execução e caminho alternativo, nunca dois fontes. Nada removido das
  releases novas (gravação direta no SX3, campos concatenados antigos, CTREE em temporária).
- **Mapeamento de campos sem recompilar** (desenho recomendado): o sistema externo manda
  `{"campos": {"C5_XXXX": "valor"}}`, e uma rotina genérica confere cada campo no SX3, bloqueia
  campos de sistema e do núcleo (filial, número, cliente, preço, TES), converte pelo `X3_TIPO`,
  ordena por `X3_ORDEM` e devolve o resultado campo a campo. Um parâmetro lista as tabelas
  liberadas e outro os campos proibidos, assim o TI do cliente mantém o veto. Campo customizado
  novo vira configuração. Só processo novo (outra rotina) pede compilação.


### Motor genérico de campos (de-para sem recompilar): erros que a revisão pegou

Desenho: o sistema externo manda `CAMPOS: [{"campo":"C5_XXXX","valor":"texto"}]` no cabeçalho e
nos itens, e uma rotina genérica confere cada campo e o acrescenta ao vetor do `MSExecAuto`. Uma
revisão independente, feita antes de compilar, pegou estes pontos:

- **Campos de sistema passavam.** Bloquear só `_FILIAL` e a lista do núcleo não basta:
  `XX_USERLGI`, `XX_USERLGA`, `XX_MSEXP`, `XX_HREXPO`, `XX_MSIDENT`, `XX_MSBLQL` e `XX_MSFIL`
  são reais, tipo C, não virtuais e têm o prefixo da tabela. Sem um bloqueio pelo sufixo, dava
  para forjar o log de inclusão ou mexer na marca de exportação.
- **"Gravado" sem ter gravado.** O resultado campo a campo saía como "gravado" mesmo com
  `lMsErroAuto` verdadeiro, ou quando o `MSExecAuto` nem rodou (alteração com o registro não
  encontrado). Só marque "gravado" depois de o documento entrar. Antes disso, é "aceito".
- **Um campo ainda derruba o documento inteiro.** Conferir existência, contexto, tipo, tamanho e
  `X3_CBOX` não pega a validação contra outra tabela (`X3_VALID`, `ExistCpo`, F3). Exemplo:
  código de transportadora inexistente. Nunca avalie a expressão do dicionário com um valor
  recebido (seria execução de código vindo de fora). Teste cada campo novo numa simulação sem
  gravar e num documento de teste no ambiente de desenvolvimento, antes de liberar em produção.
- **Campo só de visualização** (`X3_VISUAL = "V"`) também não pode entrar, além do virtual
  (`X3_CONTEXT = "V"`).
- **Número arredondado sem avisar.** `Round(Val(cTxt), nDec)` corta casas a mais em silêncio.
  Avise quando arredondar e reserve uma posição para o sinal de menos no limite de dígitos.
- **Texto devolvido no JSON.** `FWJsonSerialize` não escapa aspas nem quebras de linha. Limpe
  caracteres de controle e aspas de tudo que volta ao cliente, inclusive o nome do campo
  recusado e os títulos lidos do SX3.
- **A simulação tem de seguir a mesma regra da gravação.** A primeira versão simulava com o
  vetor vazio e dizia "válido" para campos que a rotina já preenche (e que seriam ignorados na
  gravação de verdade). Na simulação, use um vetor com os campos que o código monta.

O que deu certo nesse desenho:
- Sem a lista `CAMPOS` no JSON, a rotina sai antes de qualquer leitura de parâmetro ou de área,
  e o documento fica idêntico ao de antes. O motor pode ir para produção antes de alguém usar.
- Parâmetro com as tabelas liberadas e outro com os campos proibidos: o TI do cliente mantém o
  veto sem recompilar.
- Diff só com linhas acrescentadas no fonte grande. Fica fácil revisar e voltar atrás.

### Leitura para BI e sincronização: erros encontrados

- **Um token só para ler e gravar.** Se o mesmo token do REST que inclui pedidos e clientes for
  entregue ao time de BI, ele consegue gravar no ERP. Para BI, use um fonte só de leitura, com
  token próprio, lista fixa de campos, paginação e data validada no formato `AAAAMMDD`.
- **Filial concatenada duas vezes na chave.** `DbSeek(xFilial("SC5") + QRY->FILIAL + QRY->NUM)`
  nunca acha nada. A situação calculada a partir do registro posicionado fica sempre no valor
  padrão, e ninguém percebe. A chave leva a filial uma vez só.
- **`TOP 200` sem paginação.** O consumidor lê só a primeira página e "faltam" registros. Pagine
  por chave (última chave lida), com limite e indicação de que há mais.
- **Carga incremental com a premissa errada.** Pedido muda depois de criado (liberação, nota,
  eliminação de resíduo) e item de nota é apagado no cancelamento. Filtrar só por data de
  inclusão perde alterações e nunca remove o que foi apagado. Releia uma janela (30 a 60 dias),
  mande também os registros com `D_E_L_E_T_ = '*'` e marque como excluído do lado de fora, sem
  apagar.


### Espelho do ERP para BI: o que a revisão pegou no lado de fora do Protheus

Lições de um espelho de SC5/SC6 num banco externo, servido a uma ferramenta de BI por API. Não é
ADVPL, mas decide se o número que o gestor vê está certo.

- **Apagar e recriar os itens a cada leitura troca a identidade.** O BI que carrega só o que
  mudou recebe itens com código novo e passa a contar em dobro. Atualize no lugar pela chave
  natural (filial, pedido, item). Grave só quando algo mudou. Marque como excluído o item que
  sumiu, sem apagar.
- **Compare números na escala da coluna.** O Protheus manda 6 casas e a coluna guarda 4: sem
  arredondar antes de comparar, todo item parece alterado em toda leitura, e a carga de
  atualização vira carga completa.
- **"Alterado em" só em mudança real.** Uma coluna atualizada automaticamente a cada gravação
  anda a cada sincronização, mesmo sem mudança. Use uma data própria, gravada só quando um campo
  de negócio muda, quando o registro é excluído e quando volta.
- **Carga de atualização paginada por id perde alterações.** Se a leitura filtra "alterado desde"
  mas pagina por id, uma linha já lida e alterada durante a leitura nunca volta. Ordene e pagine
  por (data de alteração, id) com cursor, e oriente o consumidor a pedir a partir da maior data
  recebida menos alguns minutos, gravando por id.
- **Exclusão precisa chegar ao consumidor.** Apagar o espelho quando o pedido é excluído faz o BI
  guardar o pedido para sempre. Marque `excluido` no cabeçalho e nos itens e publique isso na
  carga de atualização. As telas internas passam a ignorar os excluídos.
- **Migration em tabela grande:** coluna nova anulável é instantânea no MySQL 8 e no MariaDB.
  Um `UPDATE` de preenchimento na tabela toda segura bloqueio de cada linha numa transação só e
  pode travar a sincronização. Prefira não preencher (a primeira carga completa cobre) ou
  preencher em lotes fora da janela.
- **Auditoria que cresce sem freio:** gravar uma linha por chamada recusada pelo limite deixa um
  cliente em laço encher o banco. Agregue as recusas por minuto e apague o histórico antigo.


---

## Parte 2 — Observado no build 7.00.240223P (validar no seu ambiente)

Estes itens foram reproduzidos em **um** ambiente. Em outros builds/configurações o
comportamento pode ser diferente — use como pista de diagnóstico, não como regra.

| Sintoma / API | O que aconteceu | Contorno usado |
|---|---|---|
| `QuotedStr()` | Não disponível | `"'" + cValor + "'"` |
| `GetSXENum` / `SXENumAut` / `SXENumDel` | Não disponíveis | Maior chave via `DbSeek(xFilial()+Replicate("Z",n))` + `DbSkip(-1)`, ou `SELECT MAX()` |
| `AxInclude()` | Não disponível | `MSDIALOG` próprio + função de gravação |
| `TMailMessage` / `TSmtpClient` | `invalid class` em runtime | `TWFProcess():New()` + `WFSendMail()`; e-mail do usuário via `UsrRetMail()` |
| Variável `cNomeUsr` | `variable does not exist` | `UsrRetName(RetCodUsr())` |
| `FWExecView(..., MODEL_OPERATION_INSERT)` via `VIEWDEF` | Compila, não dá erro e **não abre nada** (VIEW funcionava) | `MSDIALOG` próprio para inclusão |
| `User Function` chamando outra `User Function` por nome | `NOFUNCW` ("Opção não disponível"), mesmo com nome ≤ 10 caracteres e no mesmo arquivo | Compartilhar lógica via `Static Function` no mesmo fonte; `User Function` só como `Action` de `MenuDef` |
| `FWMarkBrowse` aberto como `Action` de outra rotina | Exibia o `MenuDef` da rotina pai, não o próprio | `MsNewGetDados()` com coluna `"@BMP"` de marcação |
| `WITH (NOLOCK)` literal em query de `PlsQuery()` | `Incorrect syntax near the keyword 'WHERE'` | Omitir o hint ou usar `ChangeQuery`/`BeginSQL` com `%nolock%` |
| `FWmBrowse:AddLegend` com `"CYAN"`/`"AQUA"` | Linha sem cor | Usar `"GREEN"`, `"YELLOW"`, `"BLUE"`, `"RED"` |
| `TRY_CONVERT` no SQL Server | Não suportado (nível de compatibilidade < 110) | `ISDATE()` + `CONVERT()` |
| Campos que "deveriam existir" (`E2_TIPOPAG`, `F1_USERGI`) | Não existiam no dicionário | Conferir SX3 antes; log de inclusão via tabela de auditoria |
| Parâmetro `cFilial` na lista de parâmetros de `Static Function`/`WSMETHOD` | `C2003 Syntax Error` na declaração, sempre na mesma linha, por várias compilações (como `Local` no corpo, não dava erro) | Renomear o parâmetro (`cFilQry`); `cFilial` é variável reservada |
| `.prw` só com `WSRESTFUL`/`WSMETHOD`, sem nenhuma `User Function` | Compilou sem erro e os métodos davam 404 do `HTTPREST` (suspeita, comparando com um fonte que funcionava; não confirmada isoladamente) | Incluir `User Function NOMEDOFONTE()` vazia no topo, como o fonte de referência |
| Rotina padrão de orçamento por `MSExecAuto` | Em falha de validação, o cabeçalho ficou gravado sem os itens | Idempotência pelo id externo + transação com `DisarmTransaction()` + conferência de cabeçalho sem item |

> **Lição de método**: no caso do `NOFUNCW`, a primeira hipótese (nome longo demais) parecia
> razoável e estava errada — renomear não resolveu. Teste cada hipótese isoladamente antes de
> registrá-la como causa raiz.

> **Outra lição de método (integração REST)**: a primeira hipótese para um HTTP 500 foi "o
> método não foi compilado", e estava errada. O log do console do AppServer (THREAD ERROR, com a
> função e a linha) mostrou a causa em minutos. Peça o trecho do console antes de mexer no fonte.

> **Lição de método (revisão independente)**: o código do motor genérico foi escrito por um
> agente e revisado por outro, que não viu a conclusão do primeiro, só o código e as regras deste
> repositório. A revisão achou um bloqueador (campos de sistema aceitos) e dois pontos
> importantes que os testes e a leitura de quem escreveu não pegaram. Em fonte que não dá para
> compilar no momento, peça sempre uma segunda leitura antes de mandar compilar.
