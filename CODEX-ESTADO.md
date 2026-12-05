# CODEX-ESTADO

> Ultima resposta processada: **05/12/2026 19:24** · publicado em **05/12/2026 19:30** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 05/12 19:24 · sessao faa25249e72f · UI-RESCISAO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code executar RED, mutantes, smoke, CHECK-DE-TELA e inteira, depois opus final novo | onde: app/core/tests/test_smoke_clique_rescisao.py:108  
leis lidas: LEI-AKITA 1, 2, 5 e 9 (`CLAUDE.md:11`, `CLAUDE.md:14`, `CLAUDE.md:22`, `CLAUDE.md:31`), L-095, L-123 e L-126 (`app/docs/LEIS.md:113`, `app/docs/LEIS.md:144`, `app/docs/LEIS.md:147`).

**Arquivos tocados**

- `app/relatorios/cartao_pela_celula.py:337` publica **sem lavratura** na origem. A expressão já existe no vocabulário da casa e preserva a distinção de **sem apuracao ainda**. A posição e o PDF exibem o valor publicado. `app/relatorios/management/commands/diff_extrato_parcial.py:122`, `app/templates/folha/_rescisao_posicao.html:25`, `app/relatorios/pdf_espelho.py:541`.
- `app/core/tests/test_smoke_clique_rescisao.py:87` congela o relógio e cobre o clique em Rescisão, a seleção da fixture pelo nome na lista, o saldo gravado de `-6,75 h` e a abertura do histórico com a emissão da fixture. A seleção pela lista mantém o percurso em GET. O formulário de busca existente usa POST. `app/core/tests/test_smoke_clique_rescisao.py:43`, `app/core/tests/test_smoke_clique_rescisao.py:119`, `app/core/tests/test_smoke_clique_rescisao.py:141`, `app/templates/folha/_rescisao_drawer.html:5`.
- `app/folha/tests/test_rescisao.py:233` confere o rótulo visível no drawer e no texto extraído do PDF. `app/relatorios/tests/test_lavratura_parcial.py:75` confere o valor publicado pela autoridade. A mensagem está em `app/msg_c1y.txt:1`, com `LEI-AKITA` na linha 13.

**RED e mutantes**

- `PYTHONDONTWRITEBYTECODE=1 python3 -m unittest -v relatorios.tests.test_lavratura_parcial` teve duas falhas na base pelo motivo esperado: `sem_lavratura` em vez de `sem lavratura`. Com a cura, os seis testes passaram. Restaurar `_fonte = 'sem_lavratura'` em memória reproduziu as duas falhas. `app/relatorios/tests/test_lavratura_parcial.py:80`, `app/relatorios/tests/test_lavratura_parcial.py:96`, `app/relatorios/cartao_pela_celula.py:337`.
- Para o smoke, remover o filtro de status em `saldo_banco_da_rescisao` deve fazer aparecer `32,25 h` do fechamento aberto em vez de `-6,75 h` do aprovado. Remover o link **Emissões deste colaborador** deve fazer o smoke falhar ao iniciar a abertura do histórico. Restaurar o rótulo cru deve falhar nas verificações da posição e do PDF. `app/folha/services/rescisao.py:74`, `app/core/tests/test_smoke_clique_rescisao.py:99`, `app/core/tests/test_smoke_clique_rescisao.py:70`, `app/core/tests/test_smoke_clique_rescisao.py:141`, `app/templates/folha/_rescisao_posicao.html:3`, `app/folha/tests/test_rescisao.py:239`.
- A tentativa local do teste integrado e do smoke parou na importação do Django. RED e mutantes integrados, smoke Chromium, CHECK-DE-TELA 10×200, inteira e opus final desta volta seguem `[nao verificado]`. `app/folha/tests/test_rescisao.py:7`, `app/core/tests/test_smoke_clique_rescisao.py:8`, `app/folha/tests/test_rescisao.py:795`.

**Quem mais lê**

- Além da posição e do PDF, o censo confirmou a ficha, a API e a porta de medição do export. A leitura do saldo gravado também chega ao PDF pela mesma função usada na posição. `app/colaboradores/services/ficha.py:211`, `app/api/views.py:1655`, `app/folha/porta_export.py:269`, `app/folha/services/rescisao.py:125`, `app/relatorios/pdf_espelho.py:795`.

## 05/12 19:20 · sessao 7cac7fdcd166 · BECO-FIO-FECHADO-CELULA-ABERTA · sonda · origem=Code

RESUMO: achado | proximo: colher no RELATO e aguardar aval de mao unica para cura | onde: app/docs/RELATO.md:107  
leis lidas: LEI-AKITA 2, 7, 8 e 9 (`CLAUDE.md:14–16`, `CLAUDE.md:26–31`), mão única (`CLAUDE.md:152–160`), L-002 e L-003 (`app/docs/LEIS.md:60–61`).

`anexo:N` aponta para a linha do dado raspado, contando o cabeçalho `sonda_leitura` como linha 1 e a linha em branco como linha 2. O `c66_ler/r.md` e o fonte da `sonda.py` estão indisponíveis na cópia. A identidade byte a byte da sonda com a etapa anterior fica [nao verificado]. O despacho está em `app/docs/RELATO.md:107`.

## 1. Caso literal — col246, empresa 2, 01/11/2026

**Caminho provado: vivo com `cobrar` sem ação.** O chamado `36424`, ligado à célula `136215`, tem `status=em_analise`, `resolvido_em=null`, `fio_vivo=true`, `na_fila=true` e `verbo=cobrar`. A tarefa lê `verbos={"36424":"cobrar"}`. Os quatro marcos têm `lampada=true`, `vencido=true`, `razao=aceso`, `pergunta_id=null` e `acoes=[]`. A tarefa encerra a leitura de cada marco aceso antes de procurar a pergunta e exclui `cobrar` dos verbos residuais que dão dono. O resultado publicado é `fio=nada`, `fio_da_porta=nada`, `porta=null`, `nao_sei=false` e `resolver=false`. O `status=ok` também fica fora dos status que oferecem **Resolver dia**. (`anexo:4–5`, `anexo:16`, `app/chamados/services/tarefa_do_dia.py:299–314`, `app/chamados/services/tarefa_do_dia.py:832–851`, `app/chamados/services/tarefa_do_dia.py:879–894`, `app/colaboradores/services/calendario.py:94–104`)

| Outro caminho candidato | O que a saída prova |
|---|---|
| Chamado encerrado | `36322` e `36324` têm `status=resolvido`, `resolvido_em` preenchido e `fio_vivo=false`. O único chamado no mapa de verbos da tarefa é `36424`, em análise. (`anexo:5`, `anexo:14–16`, `app/chamados/services/tarefa_do_dia.py:804–817`) |
| Pergunta carimbada ou disputa fechada | `52482` tem `materializada_em` preenchido, `via=celula_absolveu`, `fato_no_espelho=true` e `viva_c6=false`. A disputa `7755` tem `fechada_em` preenchido e `pode_fechar_c7=false`. `52485` e `52715` seguem `viva_c6=true`, com `materializada_em=null` e `validada_em=null`. O app põe ambas no histórico e retorna `pendentes=[]`, pois exige disputa aberta para publicar pendência. `52715` também aparece em `vivas_apos_fecho` de `36424`. (`anexo:9–13`, `anexo:16`, `app/chamados/services/pergunta_no_app.py:106–118`, `app/chamados/juizes.py:1614–1621`) |
| Canal ausente ou oculto | A ausência de **porta publicada pela tarefa** está provada por `porta=null` e `nao_sei=false`. Ocultação na interface [nao verificado]. (`anexo:5`, `app/chamados/services/tarefa_do_dia.py:879–889`) |
| Retrato gravado ou legado | No retrato `10`, `gravado` e `leitura_atual` coincidem em `status=fora`, `motivo=furo_espelho`, `fio=fio_gravado=ninguem`, `dono=sem_acao_disponivel`, `acoes=[]` e `n_portas=0`. A tarefa atual também retorna sem porta. Origem legada [nao verificado]. (`anexo:5`, `anexo:7`, `app/folha/fora_da_folha.py:70–91`, `app/folha/retrato_folha.py:228–232`) |

A célula `136215` está `trancada=false`, com veredito lavrado `cobranca_indevida`, protesto `COBRANCA_SEM_FURO` e retenção `espelho_cobranca_indevida`. O `furo_espelho` é o motivo exibido no retrato. A célula 136215 está na janela **21/10–20/11** e no recorte de vereditos acusadores; o invariante estrito da O66 seleciona `furo` e `cobrado` na janela corrente. (`anexo:4`, `anexo:6–8`, `app/folha/export.py:1366–1373`, `app/folha/export.py:1426–1430`, `app/escala/models.py:1780–1781`, `app/chamados/services/furo_sem_canal.py:41`, `app/chamados/services/furo_sem_canal.py:82–89`)

## 2. Contadores em 05/12/2026

A borda da sonda é **19:16:36 −03:00**. As empresas 2, 3 e 4 estão ativas na janela **21/11–20/12/2026**. `universo` conta células por veredito no recorte; `ninguem` e `sem_rota` são os numeradores publicados e coincidem com `por_fio.nada` em todas as linhas do anexo. A soma de `por_fio` fecha com `universo` em cada linha. O código do contador O66 usa a rota publicada pela tarefa e tem esperado **0**. (`anexo:3`, `anexo:17–49`, `app/ponto/janelas.py:71–74`, `app/chamados/services/furo_sem_canal.py:82–112`)

### `o66_competencia_corrente` — células `furo` ou `cobrado` na janela corrente

| Empresa | Classe | Universo | Ninguém | Sem rota | `por_fio` | Fonte |
|---:|---|---:|---:|---:|---|---|
| 2 | `furo` | 365 | 8 | 8 | admin 99, colab 258, nada 8 | `anexo:17` |
| 2 | `cobrado` | 379 | 0 | 0 | admin 27, colab 352 | `anexo:18` |
| **2** | **total** | **744** | **8** | **8** | admin 126, colab 610, nada 8 | `anexo:19` |
| 3 | `furo` | 75 | 0 | 0 | admin 22, colab 53 | `anexo:28` |
| 3 | `cobrado` | 30 | 0 | 0 | admin 12, colab 18 | `anexo:29` |
| **3** | **total** | **105** | **0** | **0** | admin 34, colab 71 | `anexo:30` |
| 4 | `furo` | 22 | 10 | 10 | admin 8, colab 4, nada 10 | `anexo:39` |
| 4 | `cobrado` | 9 | 0 | 0 | admin 3, colab 6 | `anexo:40` |
| **4** | **total** | **31** | **10** | **10** | admin 11, colab 10, nada 10 | `anexo:41` |

**IDs do numerador** em pares `(célula, colaborador)`. Os pares de `furo` são também os pares de `total` da O66 em cada empresa. (`anexo:17–19`, `anexo:28–30`, `anexo:39–41`)

- **Empresa 2:** `(147016,970)`, `(147018,970)`, `(147020,970)`, `(147022,970)`, `(147024,970)`, `(147026,970)`, `(147028,970)`, `(148396,354)`. (`anexo:17`, `anexo:19`)
- **Empresa 3:** `[]`. (`anexo:28–30`)
- **Empresa 4:** `(158198,510)`, `(158199,510)`, `(158200,510)`, `(158201,510)`, `(158202,510)`, `(158205,510)`, `(158206,510)`, `(158207,510)`, `(158208,510)`, `(158209,510)`. (`anexo:39`, `anexo:41`)

### `acusadoras_competencia_aberta` — células dos sete `VEREDITOS_ACUSAM` na janela corrente

As sete classes abaixo são as da tupla `CelulaDia.VEREDITOS_ACUSAM`. (`app/escala/models.py:1780–1781`)

| Empresa | Classe | Universo | Ninguém | Sem rota | `por_fio` | Fonte |
|---:|---|---:|---:|---:|---|---|
| 2 | `furo` | 365 | 8 | 8 | admin 99, colab 258, nada 8 | `anexo:20` |
| 2 | `discordante` | 4 | 1 | 1 | admin 1, colab 2, nada 1 | `anexo:21` |
| 2 | `indefinida` | 181 | 0 | 0 | admin 12, colab 169 | `anexo:22` |
| 2 | `cobranca_indevida` | 3 | 1 | 1 | admin 2, nada 1 | `anexo:23` |
| 2 | `cobrado` | 379 | 0 | 0 | admin 27, colab 352 | `anexo:24` |
| 2 | `nunca_bateu` | 168 | 162 | 162 | admin 1, colab 5, nada 162 | `anexo:25` |
| 2 | `fato_em_ausencia` | 11 | 0 | 0 | admin 11 | `anexo:26` |
| **2** | **total** | **1111** | **172** | **172** | admin 153, colab 786, nada 172 | `anexo:27` |
| 3 | `furo` | 75 | 0 | 0 | admin 22, colab 53 | `anexo:31` |
| 3 | `discordante` | 6 | 1 | 1 | colab 5, nada 1 | `anexo:32` |
| 3 | `indefinida` | 22 | 0 | 0 | colab 22 | `anexo:33` |
| 3 | `cobranca_indevida` | 0 | 0 | 0 | `{}` | `anexo:34` |
| 3 | `cobrado` | 30 | 0 | 0 | admin 12, colab 18 | `anexo:35` |
| 3 | `nunca_bateu` | 8 | 8 | 8 | nada 8 | `anexo:36` |
| 3 | `fato_em_ausencia` | 0 | 0 | 0 | `{}` | `anexo:37` |
| **3** | **total** | **141** | **9** | **9** | admin 34, colab 98, nada 9 | `anexo:38` |
| 4 | `furo` | 22 | 10 | 10 | admin 8, colab 4, nada 10 | `anexo:42` |
| 4 | `discordante` | 0 | 0 | 0 | `{}` | `anexo:43` |
| 4 | `indefinida` | 0 | 0 | 0 | `{}` | `anexo:44` |
| 4 | `cobranca_indevida` | 0 | 0 | 0 | `{}` | `anexo:45` |
| 4 | `cobrado` | 9 | 0 | 0 | admin 3, colab 6 | `anexo:46` |
| 4 | `nunca_bateu` | 0 | 0 | 0 | `{}` | `anexo:47` |
| 4 | `fato_em_ausencia` | 1 | 0 | 0 | admin 1 | `anexo:48` |
| **4** | **total** | **32** | **10** | **10** | admin 12, colab 10, nada 10 | `anexo:49` |

**IDs do numerador das acusadoras**

- **Empresa 2:** os oito pares de `furo` da O66, `(152242,442)` em `discordante`, `(141956,369)` em `cobranca_indevida` e os 162 pares de `nunca_bateu` abaixo. O total é 172 pares. (`anexo:20–27`)
- **Empresa 3:** `(145182,911)` em `discordante`. Em `nunca_bateu`, `(157446,144)`, `(157448,144)`, `(157450,144)`, `(157452,144)`, `(157454,144)`, `(157456,144)`, `(157458,144)`, `(157460,144)`. (`anexo:32`, `anexo:36`, `anexo:38`)
- **Empresa 4:** os mesmos dez pares de `furo` da O66. (`anexo:39`, `anexo:42–49`)

**Empresa 2, `nunca_bateu`** — cada linha traz o ID do colaborador seguido dos IDs das células. (`anexo:25`, `anexo:27`)

```text
 574 | 96861 96862 96863 96864 96865 96866 96868 96869 96870 96871 96872 96873
 216 | 124463 124464 124465 124470 126780 126781 126782 126783
1049 | 144377 144379 144381 144383 144385 144387 144389
1033 | 145026 145027 145028 145029 145030 145031 145032 145033 145034 145035 145036 145037 145038 145039 145040
1029 | 145216 145218 145220
1027 | 145737 145739 145741 145743 145745 145747 145749
1025 | 145918 145919 145920 145921 145922 145925 145926 145927 145928 145929
1009 | 146066 146068
1016 | 146126 146128 146130 146132
 186 | 146868 146869 146870 146871 146875 146876 146877 146878
 209 | 150956 150958 150960 150962 150964 150966 150968 150970
 225 | 151707 151709 151711 151713 151715 151717 151719
 257 | 151828 151829 151830 151831 151832 151835 151836 151837 151838 151839
 291 | 151886 151888 151890 151892 151894 151896 151898
 312 | 152326 152328 152330 152332 152334 152336 152338 152340
 650 | 152417 152419 152421 152423 152425 152427 152429
 393 | 152536 152538 152540 152542 152544 152546 152548
 268 | 153886 153888 153890 153892 153894 153896 153898 153900
 298 | 154967 154976 154977 154978 154979 154980
 534 | 154996 154997 154998 154999 155000 155001 155002 155003 155004 155005 155006 155007 155008 155009 155010
1072 | 159118 159119
1073 | 159136
```

## 3. Execução da sonda

O anexo chega ao último total da empresa 4 sem erro ou traceback visível. O código de saída `rc` fica [nao verificado]. (`anexo:1–49`, `bin/sonda_leitura.sh:241–251`)

## 05/12 19:18 · sessao f6720d0dd3fc · UI-RESCISAO · leitura · origem=Code

RESUMO: achado | proximo: sessão rodar a sonda na SOMBRA, primeiro na main e depois na obra | onde: app/folha/tests/test_rescisao.py:787
leis lidas: CHECK-DE-TELA-NA-BRECHA-1911-0150 (app/docs/CORTES.md:619) | avais UI-RESCISAO-CONSTROI-0512-0020 e 0025 (app/docs/PROMPTS.md:3522–3523)

O aval 0025 substitui o 0020 e inclui `CHECK-DE-TELA 10x200` no PRONTO. Os ponteiros registram a sigla como etapa da fila. O teste da obra dá sentido aos dois números no código: compara lista e histórico com **10 e 200 pessoas**, com uma emissão por pessoa na fixture, e testa também a segunda página do histórico. [app/docs/PROMPTS.md:3522–3523] [logs/UI-RESCISAO/PROXIMO.anterior_0044.md:3] [logs/UI-RESCISAO/PROXIMO.anterior_0921.md:19] [app/folha/tests/test_rescisao.py:787–829]

[nao verificado] leitura: na SOMBRA, fazer **10 repetições por tela em cada carga de 10 e 200 colaboradores com data de desligamento registrada**. Usar as emissões já existentes desses colaboradores. A disponibilidade das duas cargas, de uma segunda página preenchida e de um PDF arquivado segue [nao verificado].

| Tela ou função | Caminho real |
|---|---|
| Índice `/folha/` e abertura do drawer | `folha.views.index` renderiza o botão. `views_rescisao.drawer` abre o painel com a primeira página de `rescisao.lista`. [app/folha/views.py:463] [app/templates/folha/index.html:14–16] [app/folha/views_rescisao.py:29–31] |
| Lista de desligamentos | `views_rescisao.lista` → `rescisao.lista` → `com_estado_do_desligamento` e `_pagina`. A lista seleciona quem tem `data_demissao` preenchida e exibe o estado do desligamento. [app/folha/views_rescisao.py:37–39] [app/folha/services/rescisao.py:35–51] [app/colaboradores/services/desligamento.py:103–117] |
| Busca por CPF ou nome completo | `views_rescisao.busca` recebe POST. A sonda chama `rescisao.buscar` diretamente e renderiza o fragmento. O serviço busca CPF normalizado ou formatado e nome completo por igualdade sem distinção de maiúsculas. [app/folha/views_rescisao.py:42–47] [app/folha/services/rescisao.py:19–32] |
| Posição | `views_rescisao.posicao` → `rescisao.posicao`, que usa a janela da competência até a data de desligamento e lê espelho, saldo gravado, faltas, ausências e férias. [app/folha/views_rescisao.py:53–57] [app/folha/services/rescisao.py:12–16, 89–137] |
| Histórico paginado e PDF arquivado | `views_rescisao.historico` → `rescisao.historico` → `rescisao.registros`, com filtros opcionais por colaborador e período. `views_rescisao.arquivo` lê o PDF já guardado. [app/folha/views_rescisao.py:63–78, 105–111] [app/folha/services/rescisao.py:54–68] |
| Prévia PDF | `views_rescisao.pdf` → `gerar_pdf_espelho_livre` → `_gerar_pdf_espelho_informacional_bytes` → `registrar_emissao_pdf`. A sonda mede a seleção, a validação e a geração em memória. O `INSERT` da emissão fica fora da medida. [app/folha/views_rescisao.py:87–102] [app/relatorios/services.py:101–116] [app/relatorios/pdf_espelho.py:783–820] [app/relatorios/pdf_base.py:92–103] |

O índice existe nas duas árvores. As rotas de rescisão, da abertura do drawer ao PDF, estão na obra e saem como `ausente na main` na comparação. O Gerar TXT ficou pendente segundo o ponteiro da obra. [app/folha/urls.py:7–14 (obra)] [app/folha/urls.py:6–30 (main)] [logs/UI-RESCISAO/PROXIMO.anterior_0044.md:2–3]

[nao verificado] A sessão pode iniciar o `sonda.py` de fora das cópias com `python -B - < /caminho/fora/sonda.py`, a partir do `app/` de cada árvore e no ambiente da SOMBRA. O arquivo abre o Django shell com os settings `config.settings.sombra`. A inicialização suprime os logs em arquivo e usa URLs de estáticos sem manifesto, pois os settings SaaS criam `/app/logs` e configuram o backend com manifesto. [app/config/settings/sombra.py:27–29, 47–51] [app/config/settings/saas.py:109–118, 136–142, 160–167]

[nao verificado] `consultas` é o máximo observado nas dez repetições e `n` é o número de repetições concluídas. O mesmo superusuário existente é usado em toda a execução. Cada coorte é um recorte por PK dos desligamentos mais recentes, aplicado sobre o seletor real de visibilidade. O índice usa seu escopo normal. A sonda e as medidas ficam [nao verificado] até a sessão executar nas duas árvores. [nao verificado]

```python
import logging
import os
import re
import sys
from contextlib import redirect_stderr, redirect_stdout, suppress
from importlib import import_module
from io import StringIO
from statistics import median
from time import perf_counter_ns
from unittest.mock import patch


REPETICOES = 10
CARGAS = (10, 200)
SETTINGS_SOMBRA = "config.settings.sombra"

ROTAS = {
    "drawer": "rescisao_drawer",
    "lista": "rescisao_lista",
    "busca_cpf": "rescisao_busca",
    "busca_nome": "rescisao_busca",
    "posicao": "rescisao_posicao",
    "historico_p1": "rescisao_historico",
    "historico_p2": "rescisao_historico",
    "preview_pdf": "rescisao_pdf",
    "pdf_arquivado": "rescisao_arquivo",
}

saida = sys.stdout
pendentes = dict.fromkeys(
    ["folha"] + [f"{tela}_{carga}" for carga in CARGAS for tela in ROTAS]
)


class RollbackSonda(Exception):
    pass


def linha(tela, consultas, mediana="-", maximo="-", n=0):
    print(f"{tela}|{consultas}|{mediana}|{maximo}|{n}", file=saida, flush=True)
    pendentes.pop(tela, None)


def sem_medida(tela, motivo):
    linha(tela, f"CHECK-DE-TELA nao medido: {motivo}")


def falha_sem_dados(tipo, _valor, _trilha):
    for tela in tuple(pendentes):
        sem_medida(tela, f"execucao interrompida ({tipo.__name__})")


def medir(conexao, tela, executar):
    from django.test.utils import CaptureQueriesContext

    consultas = []
    tempos = []
    for _ in range(REPETICOES):
        conexao.queries_log.clear()
        with CaptureQueriesContext(conexao) as captura:
            inicio = perf_counter_ns()
            resposta = executar()
            fim = perf_counter_ns()
        consultas.append(len(captura))
        conexao.queries_log.clear()
        if getattr(resposta, "status_code", 200) != 200:
            sem_medida(tela, f"HTTP {resposta.status_code}")
            return
        tempos.append((fim - inicio) / 1_000_000)

    linha(tela, max(consultas), f"{median(tempos):.3f}",
          f"{max(tempos):.3f}", len(tempos))


def telas(conexao):
    from django.contrib.auth import get_user_model
    from django.shortcuts import get_object_or_404
    from django.template.loader import render_to_string
    from django.test import RequestFactory
    from django.urls import reverse
    from django.utils import timezone
    from folha.urls import urlpatterns

    views = {rota.name: rota.callback for rota in urlpatterns}
    for carga in CARGAS:
        for tela, rota in ROTAS.items():
            if rota not in views:
                linha(f"{tela}_{carga}", "ausente na main")

    ator = (get_user_model().objects.filter(is_active=True, is_superuser=True)
           .order_by("-is_staff", "pk").first())
    if ator is None:
        for tela in tuple(pendentes):
            sem_medida(tela, "sem superusuario ativo")
        return

    fabrica = RequestFactory()

    def requisicao(rota, parametros=None, **chaves):
        caminho = reverse(f"folha:{rota}", kwargs=chaves or None)
        request = fabrica.get(
            caminho, data=parametros or {}, secure=True,
            HTTP_HOST="juliani.hasner.com.br",
        )
        request.user = ator
        return request

    def medir_get(tela, rota, parametros=None, **chaves):
        medir(conexao, tela, lambda: views[rota](
            requisicao(rota, parametros, **chaves), **chaves
        ))

    medir_get("folha", "index")
    if "rescisao_drawer" not in views:
        return

    from chamados.veredito_lavrado import _hoje
    from colaboradores.mixins import get_colaboradores_visiveis
    from folha import views_rescisao
    from folha.services import rescisao
    from relatorios.models import RegistroPDFAuditavel
    from relatorios.pdf_espelho import _gerar_pdf_espelho_informacional_bytes
    from relatorios.services import recusa_por_data_final

    agora = timezone.now()
    hoje = _hoje(agora)
    amostra = list(
        get_colaboradores_visiveis(ator)
        .filter(data_demissao__isnull=False)
        .order_by("-data_demissao", "pk")
        .values_list("pk", "data_demissao", "nome", "cpf")[:max(CARGAS)]
    )

    modelo = RegistroPDFAuditavel._meta
    with conexao.cursor() as cursor:
        cursor.execute(
            "SELECT column_name FROM information_schema.columns "
            "WHERE table_schema = current_schema() AND table_name = %s",
            [modelo.db_table],
        )
        colunas = {nome for (nome,) in cursor.fetchall()}
    historico_disponivel = {campo.column for campo in modelo.local_fields} <= colunas

    for carga in CARGAS:
        coorte = amostra[:carga]
        if len(coorte) < carga:
            for tela in ROTAS:
                sem_medida(f"{tela}_{carga}", f"carga disponivel {len(coorte)}")
            continue

        ids = [item[0] for item in coorte]
        alvo_pdf = next((item[0] for item in coorte if item[1] < hoje), None)
        alvo_posicao = alvo_pdf if alvo_pdf is not None else ids[0]
        termo_nome = next((nome for _, _, nome, _ in coorte if nome and nome.strip()), "")
        termo_cpf = next(
            (cpf for _, _, _, cpf in coorte
             if cpf and re.fullmatch(r"[0-9]{11}", cpf)),
            "",
        )

        def visiveis_da_coorte(usuario):
            return get_colaboradores_visiveis(usuario).filter(pk__in=ids)

        def busca(termo):
            encontrados = rescisao.buscar(visiveis_da_coorte(ator), termo)
            return render_to_string(
                "folha/_rescisao_busca.html", {"encontrados": encontrados},
                request=requisicao("rescisao_busca"),
            )

        def preview():
            colaborador = get_object_or_404(
                visiveis_da_coorte(ator).select_related("empresa"),
                pk=alvo_pdf, data_demissao__isnull=False,
            )
            inicio, fim, _ = rescisao.periodo_da_rescisao(colaborador)
            if recusa_por_data_final(fim, hoje):
                raise RuntimeError("periodo recusado")
            return _gerar_pdf_espelho_informacional_bytes(
                colaborador, inicio, fim, por=ator, origem=rescisao.ORIGEM_RESCISAO,
                agora=agora, hoje=hoje,
            )

        with patch.object(views_rescisao, "get_colaboradores_visiveis",
                          visiveis_da_coorte):
            medir_get(f"drawer_{carga}", "rescisao_drawer")
            medir_get(f"lista_{carga}", "rescisao_lista", {"pagina": 1})
            for tela, termo in (("busca_cpf", termo_cpf), ("busca_nome", termo_nome)):
                if termo:
                    medir(conexao, f"{tela}_{carga}", lambda: busca(termo))
                else:
                    sem_medida(f"{tela}_{carga}", "sem termo utilizavel")

            medir_get(f"posicao_{carga}", "rescisao_posicao", colaborador_id=alvo_posicao)
            if alvo_pdf is None:
                sem_medida(f"preview_pdf_{carga}", "sem desligamento ate ontem na coorte")
            else:
                medir(conexao, f"preview_pdf_{carga}", preview)

            if not historico_disponivel:
                for tela in ("historico_p1", "historico_p2", "pdf_arquivado"):
                    sem_medida(f"{tela}_{carga}", "schema de emissoes indisponivel")
                continue

            registros = list(
                rescisao.registros(visiveis_da_coorte(ator))
                .order_by("-gerado_em", "-pk")
                .values_list("pk", flat=True)[:rescisao.POR_PAGINA + 1]
            )
            medir_get(f"historico_p1_{carga}", "rescisao_historico", {"pagina": 1})
            if len(registros) > rescisao.POR_PAGINA:
                medir_get(f"historico_p2_{carga}", "rescisao_historico", {"pagina": 2})
            else:
                sem_medida(f"historico_p2_{carga}", "sem segunda pagina preenchida")
            if registros:
                medir_get(f"pdf_arquivado_{carga}", "rescisao_arquivo", registro_id=registros[0])
            else:
                sem_medida(f"pdf_arquivado_{carga}", "sem emissao arquivada na coorte")


def sondar():
    from django.conf import settings
    from django.db import connection, transaction
    from django_tenants.utils import schema_context

    banco = connection.settings_dict
    if (settings.SETTINGS_MODULE != SETTINGS_SOMBRA
            or not settings.HASNER_SOMBRA
            or (banco["NAME"], banco["HOST"]) != ("sombra", "sombra_db")
            or connection.in_atomic_block):
        raise RuntimeError("ambiente da sonda invalido")

    with suppress(RollbackSonda), schema_context("juliani"), transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute("SELECT current_database(), current_schema()")
            if cursor.fetchone() != ("sombra", "juliani"):
                raise RuntimeError("banco ou schema invalido")
        telas(connection)
        raise RollbackSonda


def iniciar_shell():
    import django
    from django.core.management import call_command

    if os.environ.setdefault("DJANGO_SETTINGS_MODULE", SETTINGS_SOMBRA) != SETTINGS_SOMBRA:
        raise RuntimeError("settings da sombra obrigatorios")
    os.environ["POSTGRES_DB"] = "sombra"

    def impedir_mkdir(caminho, *args, **kwargs):
        if os.fspath(caminho) != "/app/logs":
            raise RuntimeError("mkdir inesperado nos settings")

    with patch.object(os, "makedirs", impedir_mkdir):
        sombra = import_module(SETTINGS_SOMBRA)
    sombra.LOGGING_CONFIG = None
    sombra.ROOT_URLCONF = "config.urls"
    sombra.STORAGES = {
        **sombra.STORAGES,
        "staticfiles": {"BACKEND": "django.contrib.staticfiles.storage.StaticFilesStorage"},
    }

    django.setup()
    call_command("shell", command="from __main__ import sondar; sondar()",
                 no_imports=True, verbosity=0)


if __name__ == "__main__":
    sys.dont_write_bytecode = True
    sys.excepthook = falha_sem_dados
    logging.disable(logging.CRITICAL)
    print("tela|consultas|ms_mediana|ms_max|n", file=saida, flush=True)
    with redirect_stdout(StringIO()), redirect_stderr(StringIO()):
        iniciar_shell()
```

## 05/12 19:15 · sessao 08df96f2dad2 · BECO-FIO-FECHADO-CELULA-ABERTA · leitura · origem=Code

RESUMO: achado 1 | proximo: rodar a sonda de leitura e confrontar retrato, tarefa e trilha do chamado 36424 | onde: app/chamados/services/tarefa_do_dia.py:832
leis lidas: O66 `app/docs/BACKLOG.md:1520`, LEI-AKITA 2, 7, 8 e 9 `CLAUDE.md:14` `CLAUDE.md:26` `CLAUDE.md:29` `CLAUDE.md:31`, L1, L2 e L4 `app/docs/LEIS-UI.md:12` `app/docs/LEIS-UI.md:23` `app/docs/LEIS-UI.md:39`, LEI-C17-UM-JUIZ `app/docs/PROMPTS.md:2007`, C7 `app/chamados/models.py:2078`, L-051 `app/docs/LEIS.md:92`, L-130 `app/docs/LEIS.md:151`, protocolo de leitura `CLAUDE.md:147` e `bin/codex_pergunta.sh:21`. Literal do aval `[nome]-E-ROTA-0512-1905`, item 2, na cópia [nao verificado].

## 1. Por que a célula pode ficar sem ação

**O caminho mais bem sustentado para `246 / 2 / 01/11/2026` é uma cobrança viva que a tarefa deixou sem rota.** A leitura anterior registrou célula `136215`, motivo diário `espelho_cobranca_indevida`, chamado `36424` com verbo `cobrar` e status do dia `ok`. O retrato de 29/11 registrou `fora / furo_espelho / ninguem / acoes=[]`. Outra leitura registrou `marcos_acesos=None`, pergunta `52715` viva no C6 e recusa de fechar o chamado por `pergunta_viva_na_competencia_aberta`. Nesse registro, o fechador identificado **recusou** o ato. O estado atual dos três IDs [nao verificado]. `app/docs/RELATO.md:18046` `app/docs/RELATO.md:19819` `app/docs/RELATO.md:19989`

| Passo | Código e efeito |
|---|---|
| A célula acusa | O cartório separa chamados em `VIVOS` dos que têm `fio_vivo`. Em dia de trabalho, `_protesta` mantém o chamado na classificação quando `marcos_acesos` devolve `None`. Essa resposta ocorre, por exemplo, quando falta marco nomeado, tipo ou lâmpada correspondente. Com todos os marcos do dia casados, realizado suficiente e chamado acusador, o supra-juiz dá `COBRANCA_SEM_FURO`. O mapa dá `cobranca_indevida`, e a lavra registra os IDs acusadores. `app/ponto/services/cartorio.py:1419` `app/ponto/services/cartorio.py:1499` `app/ponto/services/lastro.py:153` `app/ponto/supra_juiz.py:476` `app/escala/models.py:1622` `app/ponto/services/cartorio.py:1906` |
| A Folha retém | `cobranca_indevida` integra `VEREDITOS_ACUSAM`. A retenção lê o veredito lavrado e pode publicar `espelho_cobranca_indevida` no dia. `classificar_export` publica `furo_espelho` na linha da pessoa. `app/escala/models.py:1780` `app/folha/export.py:1366` `app/folha/export.py:1404` `app/folha/export.py:1426` `app/folha/export.py:1086` |
| O cartório cala nova cobrança | `_cala_emissao` aceita a simples presença de um chamado vivo no dia. O outro braço é o piso da emissão automática. Os portões de abertura exigem os códigos de furo aplicáveis, além das condições de vínculo, afastamento e marcos. `COBRANCA_SEM_FURO` entra no braço de reconciliação. `app/ponto/services/cartorio.py:1619` `app/ponto/services/cartorio.py:1783` `app/ponto/services/cartorio.py:1803` `app/ponto/services/cartorio.py:1818` `app/ponto/services/cartorio.py:1869` |
| A fábrica pode ficar sem pergunta nova | `motivos_a_perguntar` lê adesão, dia de trabalho, situação, teto, veredito, parcial só lista e identidade já perguntada. `motivos_pela_ata` só oferece motivo para marco faltante e vencido. O escritor é `perguntar_pela_celula`, chamado pelo cartório no `apply_`. O repasse de um chamado existente também passa por `motivo_fora_da_fabrica`. Assim, uma célula acusadora com todos os marcos atendidos pode ter pergunta antiga e lista de motivos novos vazia. `app/chamados/services/fabrica_da_celula.py:35` `app/chamados/services/fabrica_da_celula.py:52` `app/chamados/services/fabrica_da_celula.py:92` `app/chamados/services/fabrica_da_celula.py:139` `app/chamados/services/fabrica_da_celula.py:178` `app/ponto/services/cartorio.py:1058` `app/chamados/services/disputa_emissao.py:761` |
| O juiz da tarefa deixa o dia sem rota | Marco aceso em dia de trabalho encerra o julgamento daquela instância antes de expor sua pergunta. A porta do colaborador exige ação `RESPONDER` e pendência no app. A do admin exige ação alcançável. O residual `cobrar` é excluído. O calendário só oferece Resolver dia para os status previstos no seu predicado. Para `espelho_cobranca_indevida`, o destino depende de o próprio chamado acusador aparecer na fila publicada da tarefa. `app/chamados/services/tarefa_do_dia.py:299` `app/chamados/services/tarefa_do_dia.py:817` `app/chamados/services/tarefa_do_dia.py:832` `app/chamados/services/tarefa_do_dia.py:762` `app/colaboradores/services/calendario.py:94` `app/folha/portas_retencao.py:54` `app/folha/portas_retencao.py:77` `app/folha/portas_retencao.py:112` |
| O leitor declara `ninguem` | `porta_da_tarefa` devolve `None` na ausência conhecida de rota. `_fio_da_porta` lê `nada`, `_grupo` dá D se todos os dias derem `nada`, e `_fio_cru` grava `ninguem`. O mesmo `_fio_cru` também dá `ninguem` para `furo_espelho` sem letra de grupo. `fio_da_linha` lê o gravado ou usa essa regra para o legado, e `dono_da_linha` mostra `sem_acao_disponivel` para o fio `ninguem` com dia passado. `nao_sei` tem grupo e balde próprios. `app/chamados/services/tarefa_do_dia.py:879` `app/folha/fora_da_folha.py:86` `app/folha/fora_da_folha.py:94` `app/folha/retrato_folha.py:214` `app/folha/retrato_folha.py:389` `app/folha/retrato_folha.py:474` `app/folha/retrato_folha.py:526` |

### Caminhos candidatos e como distingui-los

- **Vivo, com `cobrar`, sem ação publicada.** Procurar `36424` em `VIVOS`, `cobrar` no mapa, lâmpadas acesas na tarefa e ausência de rota. O C6 pode considerar `52715` viva enquanto a tarefa deixa de oferecer uma ação para ela. A leitura histórica registrou também que `cobranca_indevida` tirou a pergunta do seletor E2. O teste que usa o literal `246 / 01/11` verifica que `cobrar` sozinho deixa o balde sem ação e que um `decidir` de outro chamado não dá destino causal à cobrança acusadora. `app/docs/RELATO.md:19989` `app/chamados/reconciliador.py:750` `app/chamados/services/tarefa_do_dia.py:305` `app/chamados/services/tarefa_do_dia.py:832` `app/folha/tests/test_e4c_f5_instante_destinos_da_retencao.py:14`
- **Chamado realmente encerrado.** `_gravar_estado` escreve estado, instante, via e trilha. `encerrar` pela via `cascade` e `cancelar` consultam a guarda da pergunta viva. `reconciliar`, via `sistema`, consulta também a premissa e a conversa antes da guarda de reata. A premissa pode liberar por marco aceso, marco inexistente, pai vivo ou cobrança sobrevivente do dia. A trilha e `via_encerramento` distinguem esses atos da via humana e da tranca. Se houve fecho, a recusa de reabertura e a presença de um sucessor separam terminal sem reposição de deduplicação com sobrevivente. `app/chamados/models.py:214` `app/chamados/models.py:306` `app/chamados/catalogo/motor.py:87` `app/chamados/models.py:669` `app/chamados/models.py:692` `app/chamados/models.py:785` `app/chamados/models.py:841` `app/chamados/models.py:1320` `app/chamados/models.py:1386` `app/chamados/models.py:1772`
- **Pergunta carimbada ou disputa fechada.** O E2 carimba `celula_absolveu` a partir de seu seletor e do C6. A resolução por chamado pode carimbar pela via que o fato sustenta, inclusive `completude_turno` ou `chamado_encerrado`. `DisputaSupervisao.fechar` tem vias próprias, e o fecho automático de “nada a perguntar” consulta `pode_fechar`. Comparar via, materialização, validação e C6 distingue carimbo efetivo de pergunta ainda viva. `app/chamados/reconciliador.py:701` `app/chamados/reconciliador.py:750` `app/chamados/juizes.py:1565` `app/chamados/juizes.py:1974` `app/chamados/services/disputa_emissao.py:2247` `app/chamados/models.py:2078` `app/chamados/services/disputa_emissao.py:1290`
- **Canal ausente desde a emissão, ou oculto da fila.** Códigos do cartório, piso, veto de régua ou célula, parcial só lista e motivos da fábrica distinguem a ausência de emissão. `arquivo.silenciar` pode retirar um chamado da fila durante a vigência do silêncio mantendo o estado. A tranca é outra via. O arquivador Q2-JA ainda silencia chamados, e o bloco que fechava disputa por conversa parada foi removido. `app/ponto/services/cartorio.py:417` `app/ponto/services/cartorio.py:1783` `app/ponto/services/furos_vetados.py:30` `app/ponto/marcos.py:122` `app/chamados/services/arquivo.py:141` `app/chamados/services/painel.py:188` `app/chamados/models.py:1789` `app/chamados/management/commands/arquivar_competencia_encerrada.py:61` `app/chamados/management/commands/arquivar_competencia_encerrada.py:275`
- **Retrato gravado ou legado.** Se a linha gravada diz `ninguem` e a leitura atual publica rota, a diferença está entre a lavra e a leitura atual. Uma linha antiga sem `dono` válido também pode ler `ninguem` pela regra do legado. Se a leitura atual retorna `nao_sei`, há desconhecimento identificado pelo juiz. `app/folha/models.py:293` `app/folha/models.py:315` `app/folha/retrato_folha.py:474` `app/folha/retrato_folha.py:1270` `app/chamados/services/tarefa_do_dia.py:879`

## 2. Sonda só leitura

A sonda usa a competência que contém **HOJE** pelo corte de cada empresa. `o66_competencia_corrente` usa o universo do contador instalado, `furo` e `cobrado` nas empresas ativas. `sem_rota` é o numerador do O66, que pode incluir `nao_sei`. O recorte `acusadoras_competencia_aberta` cobre todas as classes de `VEREDITOS_ACUSAM`, inclusive `cobranca_indevida`, e consulta a tranca e o juiz de competência fechada para a célula. `ninguem` conta a ausência conhecida de porta. Cada total e sua distribuição saem da mesma lista de células julgadas, com os pares de IDs no numerador. O contador instalado expõe apenas o agregado da frota, sem parâmetro de empresa. `app/ponto/janelas.py:71` `app/chamados/services/furo_sem_canal.py:41` `app/chamados/services/furo_sem_canal.py:64` `app/chamados/services/furo_sem_canal.py:90` `app/escala/models.py:1780` `app/chamados/juizes.py:2304` `app/folha/export.py:702` `app/folha/fora_da_folha.py:86`

O conteúdo de `r.md` segue nesta resposta. A sessão executa o bloco pelo envelope, que usa `juliani` e monta a árvore de aplicação em leitura. A sonda mantém autocommit porque a decisão de fechamento pode pedir trava se chamada dentro de `atomic`. O ensaio do cartório usa a janela do literal em modo seco e informa os códigos da passada, enquanto a retenção lê a célula lavrada. Execução no banco e números atuais [nao verificado]. `bin/sonda_leitura.sh:232` `app/chamados/models.py:763` `app/ponto/services/cartorio.py:977` `app/ponto/services/cartorio.py:1120` `app/folha/export.py:1426`

```python
from datetime import date
import json
import logging

from django.db import connection
from django.db.models import Q
from django.utils import timezone

from chamados.catalogo.motor import decidir
from chamados.juizes import (
    FIO_SEM_PORTA, alimentar_fila, dia_do_fato, dia_em_competencia_trancada,
    dia_sem_trabalho, fato_do_marco_no_espelho, fio_vivo,
    pergunta_respondida, pergunta_viva,
)
from chamados.models import ChamadoColaborador, DecisaoPergunta, PerguntaDisputa
from chamados.reconciliador import _absolvido_pela_celula, qs_perguntas_absolviveis
from chamados.services.disputa_emissao import motivo_fora_da_fabrica
from chamados.services.fabrica_da_celula import (
    dia_nunca_bateu_sem_adesao, motivos_a_perguntar, motivos_pela_ata,
    vencidos_no_instante,
)
from chamados.services.fio import chamado_que_lista
from chamados.services.furo_sem_canal import VEREDITOS_QUE_COBRAM
from chamados.services.pergunta_no_app import consulta_do_app
from chamados.services.tarefa_do_dia import carga_da_tarefa, porta_da_tarefa, tarefa_do_dia
from colaboradores.models import Colaborador, Empresa
from colaboradores.services.calendario import resolver_dia_oferecido_nas_datas
from core.models import LogAuditoria
from escala.models import CelulaDia
from folha.export import competencia_fechada_para_celula, motivos_retencao_celula
from folha.fora_da_folha import _fio_da_porta
from folha.models import RetratoFolha
from folha.retrato_folha import (
    dono_da_linha, fio_da_linha, linha_do_colab, montar_linhas, portas_da_linha,
)
from ponto.janelas import janela_atual
from ponto.management.commands.detectar_ausencias import Command as Emissor
from ponto.marcos import celula_veta_cobranca
from ponto.services import cartorio, lastro
from ponto.services.furos_vetados import motivo_do_veto, vinculo_do_emissor
from ponto.status_dia import status_do_dia_lavrado
from ponto.supra_juiz import pode_executar_csf

EMPRESAS = (2, 3, 4)
DIA = date(2026, 11, 1)


def emitir(secao, **dados):
    print(json.dumps(dict(secao=secao, **dados), default=str, sort_keys=True))


def instante(valor):
    return timezone.localtime(valor).isoformat() if valor is not None else None


def retrato_resumo(linha, hoje):
    if linha is None:
        return None
    return dict(
        status=linha["status"], motivo=linha.get("motivo"),
        classes=linha.get("motivos_por_dia"), datas=linha.get("datas"),
        fio_gravado=linha.get("dono"), fio=fio_da_linha(linha),
        dono=dono_da_linha(linha, hoje=hoje),
        acoes=[a["acao"] for a in (linha.get("acoes") or ())],
        n_portas=len(portas_da_linha(linha, somente_com_destino=True)),
    )


def caso_literal(agora, hoje):
    col = Colaborador.objects.select_related("empresa").filter(pk=246, empresa_id=2).first()
    if col is None:
        emitir("caso", empresa=2, colaborador=246, data=DIA, encontrado=False)
        return

    emp = col.empresa
    ini, fim = janela_atual(DIA, emp)
    cels = list(CelulaDia.objects.filter(colaborador=col, data__range=(ini, fim)).order_by("data"))
    cel = next((c for c in cels if c.data == DIA), None)
    cel_id = cel.pk if cel else None
    emitir(
        "caso", empresa=emp.pk, colaborador=col.pk, data=DIA, celula=cel_id,
        janela=(ini, fim), trancada=dia_em_competencia_trancada(emp, DIA),
        fontes_fechada=competencia_fechada_para_celula(
            emp.pk, fim.month, fim.year, col.pk, fontes=True,
        ),
    )

    carga = carga_da_tarefa([col], DIA, DIA, agora)
    tarefa = tarefa_do_dia(col, DIA, agora, carga=carga)
    porta = porta_da_tarefa(tarefa)
    status = status_do_dia_lavrado(col, DIA, agora=agora)
    emitir(
        "tarefa", fio=tarefa["fio"], fio_da_porta=_fio_da_porta(porta),
        porta=porta, razao=tarefa["razao"], nao_sei=tarefa["nao_sei"],
        verbos=tarefa["verbos"], instancias=tarefa["instancias"],
        status=status["status"], fonte_status=status["fonte"],
        resolver=resolver_dia_oferecido_nas_datas(col, [DIA], agora=agora, carga=carga)[DIA],
    )

    _, retidos = motivos_retencao_celula(col, ini, fim, hoje=hoje, com_dias=True)
    emitir("retencao_do_dia", dias=[r for r in retidos if r["data"] == DIA])
    foto = RetratoFolha.objects.filter(empresa=emp, mes=fim.month, ano=fim.year).first()
    linhas_atuais = montar_linhas(emp, fim.month, fim.year, agora=agora, hoje=hoje)
    atual = next((l for l in linhas_atuais if l["colab"] == col.pk), None)
    emitir(
        "retrato", id=foto.pk if foto else None,
        lavrado_em=instante(foto.lavrado_em) if foto else None,
        gravado=retrato_resumo(linha_do_colab(foto, col.pk), hoje),
        leitura_atual=retrato_resumo(atual, hoje),
    )

    if cel is not None:
        out = cartorio.contadores()
        cartorio.julgar_colab(
            col, cels, hoje=hoje, agora=agora,
            apply_=False, emissor=Emissor(), out=out, forcar=True,
        )
        vinc = vinculo_do_emissor(col, DIA)
        vencidos = vencidos_no_instante(col, cel, hoje, agora)
        emitir(
            "celula_e_emissao", id=cel.pk, veredito=cel.veredito, via=cel.veredito_via,
            julgada_em=instante(cel.julgada_em), protestos=cel.protestos,
            acusadores=(cel.ata or {}).get("chamados_acusadores", ()),
            cods_dry=(out.get("cods") or {}).get(DIA),
            sem_trabalho=dia_sem_trabalho(cel),
            apagados=lastro.marcos_apagados(cel), pendentes=lastro.marcos_pendentes(cel),
            horizonte=cartorio.emissao_no_horizonte(DIA, emp),
            vinculo=vinc.pk if vinc else None, veto_regua=motivo_do_veto(col, vinc, DIA),
            veto_celula=celula_veta_cobranca(col.pk, DIA),
            parcial_so_lista=cartorio.parcial_so_lista(col.pk, DIA, cel.ata, cel.julgada_em, agora),
            sem_adesao=dia_nunca_bateu_sem_adesao(cel),
            vencidos=sorted(vencidos) if vencidos is not None else None,
            motivos_ata=motivos_pela_ata(col, DIA, vencidos=vencidos),
            motivos_a_perguntar=motivos_a_perguntar(cel, hoje, agora, vencidos=vencidos),
        )

    alvo_p = Q(data_evento=DIA) | Q(pk=52715)
    if cel is not None:
        alvo_p |= Q(celula_id=cel.pk)
    perguntas = list(
        PerguntaDisputa.objects.filter(alvo_p, disputa__colaborador=col)
        .select_related("disputa__colaborador", "celula", "chamado_destino")
        .prefetch_related("decisoes").order_by("pk")
    )
    ids_p = {p.pk for p in perguntas}
    app = consulta_do_app(col, agora=agora)
    absolviveis = set(
        qs_perguntas_absolviveis(col, agora=agora)
        .filter(pk__in=ids_p).values_list("pk", flat=True)
    )
    emitir(
        "perguntas", app={k: [p.pk for p in ps if p.pk in ids_p] for k, ps in app.items()},
        e2_candidatas=sorted(absolviveis),
    )
    for p in perguntas:
        ato = DecisaoPergunta.composta(p, agora=agora)
        emitir(
            "pergunta", id=p.pk, disputa=p.disputa_id, celula=p.celula_id,
            ancora=chamado_que_lista(p), motivo=p.motivo, data=p.data_evento,
            viva_c6=pergunta_viva(p, hoje=hoje, agora=agora),
            fato_no_espelho=fato_do_marco_no_espelho(p),
            respondida=pergunta_respondida(ato), via=ato.via_resolucao,
            validada_em=instante(ato.validada_em), materializada_em=instante(ato.materializada_em),
        )

    for d in {p.disputa_id: p.disputa for p in perguntas}.values():
        emitir("disputa", id=d.pk, fechada_em=instante(d.fechada_em),
               pode_fechar_c7=d.pode_fechar(agora=agora))

    ids_cartorio = {ch.pk for ch in cartorio.chamados_que_falam_de_batida(col).get(DIA.isoformat(), ())}
    ids_ch = ids_cartorio | {36424} | {chamado_que_lista(p) for p in perguntas}
    fila = alimentar_fila([cel_id], agora=agora, colab_ids=[col.pk])
    for ch in ChamadoColaborador.objects.filter(colaborador=col).order_by("pk"):
        dia_forte = dia_do_fato(ch, fortes=True)
        if ch.pk not in ids_ch and dia_forte != DIA and (cel_id is None or ch.celula_id != cel_id):
            continue
        motor = decidir(ch.status_local, "RECONCILIAR")
        vivas, reatas = (
            ch._plano_pergunta_viva(motor.novo_estado, agora=agora)
            if motor.permitido else ([], [])
        )
        decisao = ch._decisao_do_fechamento(registrar=False, agora=agora)
        trilha = LogAuditoria.objects.filter(
            modelo="ChamadoColaborador", objeto_id=ch.pk,
            acao__in=("estado_chamado", "fechamento_recusado", "arquivar_chamado"),
        )
        emitir(
            "chamado", id=ch.pk, celula=ch.celula_id, dia_forte=dia_forte,
            no_cartorio=ch.pk in ids_cartorio, status=ch.status_local, via=ch.via_encerramento,
            resolvido_em=instante(ch.resolvido_em), silenciado_ate=instante(ch.silenciado_ate),
            na_fila=ch.pk in fila["fila_ids"], verbo=fila["verbo"].get(ch.pk),
            fio_vivo=fio_vivo(ch.perguntas_que_resolvem.all(), agora=agora),
            marcos_acesos=lastro.marcos_acesos(ch, cel),
            marcos_inexistentes=lastro.marcos_inexistentes(ch, cel),
            e2_absolvido=_absolvido_pela_celula(ch) is not None,
            fora_da_fabrica=motivo_fora_da_fabrica(ch),
            premissa_regularizada=ch.premissa_regularizada(para="folha"),
            pode_executar_csf=pode_executar_csf(ch),
            motor=dict(permitido=motor.permitido, destino=motor.novo_estado),
            gate_premissa=ch._gate_premissa_do_fechamento(registrar=False),
            vivas_apos_fecho=[p.pk for p in vivas],
   

[truncado em 20000 de 23181 caracteres]

## 05/12 19:13 · sessao a74c5ed55ab1 · ROTA-PISTA-PRIMEIRO · censo · origem=Code

RESUMO: achado 1 | proximo: obter carimbos de aceite e inicio por job e historico de ocupacao para medir a fila | onde: bin/suite.sh:542  
leis lidas: LEI-AKITA 8 e 9 (`CLAUDE.md:29`, `CLAUDE.md:31`), ROTA-PISTA-PRIMEIRO (`app/docs/PROMPTS.md:3425`), DESENHO-SEIS item 2 (`app/docs/PROMPTS.md:3435`) e suite-e-pistas (`.claude/skills/suite-e-pistas/SKILL.md:15`).

**E4B `inteira_c22` e SMOKE `inteira_c30s` foram aceitas na `pista`, com estimativas de 335,5 s e 289,5 s.** Nas consultas de rota das duas, a outra pista (`pista3`) registrou `rodando=2`, `fila=0`, `vagas=2`. A espera de aproximadamente 35 min e a ociosidade da `pista3` durante essa espera ficam **[nao verificado]**. Fonte: `rota_24h_f.txt`, linhas `ROTA ESTIMATIVA` e `ROTA PISTA: host=` de `inteira_c22` às 18:52 e `inteira_c30s` às 18:55 de 05/12.

### Como a rota estima

- `bin/suite.sh` chama `_rota_pista`, que consulta `_rp_estima` na ordem `pista3`, `pista`. Por SSH, `ping` fornece o relógio do host e `estado` fornece os jobs `fim`, `rodando desde` e `na fila`. Se `rodando + fila < 2`, a rota registra vaga imediata e encerra a busca. Nos demais casos, escolhe a menor estimativa elegível. O teto é 1.800 s e pode ser reduzido por `--espera`. `bin/suite.sh:501`, `bin/suite.sh:506`, `bin/suite.sh:514`, `bin/suite.sh:553`, `bin/suite.sh:589`, `bin/suite.sh:595`, `bin/suite.sh:825`.
- `D` é o maior `fim − inicio` válido entre os últimos até cinco IDs `fim` retornados por `estado` **daquele host**. `_rp_estima` chama `espera <id>` para ler os recibos desses IDs e descarta amostras inválidas ou ambíguas. Sem duração positiva, o host fica sem estimativa elegível. `bin/suite.sh:518`, `bin/suite.sh:522`, `bin/suite.sh:529`, `bin/suite.sh:534`, `bin/suite.sh:539`.
- A conta é **`(Σ max(0, D − idade do job rodando) + jobs na fila × D) / 2`**. O job longo entra na contagem de ocupação e contribui pela sua idade. A duração esperada dele vem do mesmo `D` histórico usado para todos. Se o job já rodou por `D` ou mais, contribui **0 s** ao restante mesmo ocupando uma vaga. Na `pista`, o anexo registra `D=286 s` nas duas chamadas da queixa, com restante agregado de `385 s` para E4B e `7 s` para SMOKE. Qual job longo estava em voo e quanto lhe faltava ficam [nao verificado]. `bin/suite.sh:508`, `bin/suite.sh:540`, `bin/suite.sh:546`. `rota_24h_f.txt`, linhas `ROTA ESTIMATIVA: host=pista rodando=` dessas duas inteiras.

### Totais e cobertura

| Medida | Resultado | Fonte |
|---|---:|---|
| Tentativas identificadas como `inteira` pelo caminho do log | **137** | `rota_24h_f.txt`, linhas identificadas na tabela abaixo |
| Destino registrado | **90 `pista3`, 40 `pista`, 5 VM** | `rota_24h_f.txt`, linhas `ROTA PISTA: host=` e `ROTA VM` da tabela |
| Tentativas com destino [nao verificado] | **2** | `rota_24h_f.txt`, `inteira_c7q_abortada` e `inteira_c30r`, só com `ROTA ESTIMATIVA` |
| Aceites em pista com espera real mensurável | **0 de 130** | `rota_24h_f.txt`, linhas `ROTA PISTA: host=` da tabela e ausência de carimbos de aceite e início do mesmo job |
| Soma de minutos reais em fila de pista | **[nao verificado]** | Faltam os horários de aceite e início por job |
| Soma de minutos em que uma inteira aguardava enquanto a outra pista tinha vaga | **[nao verificado]** | Faltam os intervalos de fila e o histórico de ocupação da outra pista durante esses intervalos |
| Inteiras com sobreposição comprovada entre espera real e vaga na outra pista | **[nao verificado]** | As linhas de estimativa registram consultas pontuais anteriores ao aceite. `bin/suite.sh:595`, `bin/suite.sh:637`, `bin/suite.sh:678` |

Nas consultas da própria rota, **27** aceites têm a outra pista em `2/2` e os dois carimbos de `ping` no mesmo minuto. Em **29**, a outra pista estava `2/2` na consulta pareada e a linha `há vaga` do host escolhido veio sem carimbo. Em **5**, os carimbos caem em minutos diferentes. Nos **69** aceites restantes, o estado da outra pista fica [nao verificado]: **64** sem linha própria da outra pista e **5** com `pista fora (estado rc=124)`. Nenhuma consulta pareada de um aceite mostra `há vaga` **na pista que ficou de fora**. Fonte: `rota_24h_f.txt`, linhas `ROTA ESTIMATIVA` dos 130 aceites da tabela. `bin/suite.sh:501`, `bin/suite.sh:514`, `bin/suite.sh:546`, `bin/suite.sh:595`.

**Espera real, por linha da tabela:** [nao verificado] para todo aceite e para as duas tentativas sem destino registrado. Nas linhas `VM`, a espera em fila de pista fica sem aplicação. Para medir `início − aceite`, faltam o **horário de aceite ou entrada em fila** e o **`inicio=` do recibo do mesmo `job=`**. A linha de aceite traz host, ID e SHA. A semântica do prefixo numérico do ID como horário de aceite fica [nao verificado]. `ROTA PISTA: fim` traz status, `Ran … in …` traz duração dos testes e o prefixo do anexo é o `mtime` do arquivo. O código imprime o recibo com `inicio=` em outra linha, fora do recorte fornecido. `bin/suite.sh:375`, `bin/suite.sh:669`, `bin/suite.sh:678`, `bin/suite.sh:788`, `bin/suite.sh:793`, `bin/suite.sh:808`. `rota_24h_f.txt`, linhas `ROTA PISTA` e `Ran`.

### Censo por inteira

Cada linha da tabela localiza a fonte em `rota_24h_f.txt` pelo **`mtime` e caminho** do prefixo do anexo, seguido de `ROTA ESTIMATIVA: host=` e `ROTA PISTA: host=` ou `ROTA VM:`. Os caminhos começam em `logs/` e terminam em `/suite.log`, exceto quando a extensão já aparece. O recorte `recorte_inteira_c8.log` repete o job da inteira de OS6 e fica fora da contagem. `logs/push/0412-1828/push.log` tem `Ran 18924` e `Ran 22`, sem linha de rota. O pre-push da cópia tem caminho próprio pela trava, portanto esse log fica fora do censo de inteiras da rota. `rota_24h_f.txt`, linhas de `recorte_inteira_c8.log` às 19:17 e `push.log` às 20:06 de 04/12. `bin/pre-push.sh:142`, `bin/pre-push.sh:184`, `bin/pre-push.sh:198`.

`0v` = estimativa zero por vaga explícita. `0c` = estimativa calculada em zero com ocupação `2/2`. `Sem vaga` = a outra pista registrou `2/2` e os carimbos de `ping` caem no mesmo minuto. `*` = `2/2` na consulta pareada, coincidência de minuto [nao verificado] porque a linha do host escolhido veio sem carimbo. `†` = `2/2` no minuto indicado, estado no minuto do host escolhido [nao verificado]. `—` = estimativa ausente ou, na coluna da outra pista, sem aplicação para `VM`. `bin/suite.sh:501`, `bin/suite.sh:514`, `bin/suite.sh:540`, `bin/suite.sh:546`, `bin/suite.sh:606`.

| `mtime` dez/2026 | Caminho no anexo | Destino registrado | `pista3` (s) | `pista` (s) | Vaga na outra pista |
|---|---|---|---:|---:|---|
| 04 19:15 | OS6-BOTAO-DO-DIA/inteira_c8 | pista3 | 1165,5 | fora | [nao verificado] |
| 04 19:16 | RAZAO-DA-SOBRA/inteira_c15n | pista3 | 909 | 6106,5 | Sem vaga |
| 04 19:34 | RESOLVER-F1/inteira_c7b | pista3 | 1210,5 | 5615,5 | Sem vaga |
| 04 19:35 | GRADE-FONTE-EM-DADOS/inteira_c14b | pista3 | 909 | fora | [nao verificado] |
| 04 19:37 | DIA-DA-BATIDA-JUIZ-UNICO/inteira_f21 | pista | 1665 | 0v | Sem vaga* |
| 04 19:38 | E4C-F8-FILA-POS-POUSO/inteira_c14 | pista | 1502 | 0v | Sem vaga* | [nao verificado]
| 04 19:41 | SMOKE-CHROMIUM-ENCERRA-0/inteira_c27 | pista3 | 0v | — | [nao verificado] |
| 04 19:57 | OS6-BOTAO-DO-DIA/inteira_c9 | pista3 | 873 | fora | [nao verificado] |
| 04 20:01 | RAMO2-HERANCA-VAO/inteira_pouso | pista3 | 1638,5 | 3238,5 | Sem vaga às 19:35 † |
| 04 20:03 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c4o | VM | 1856,5 | 5590,5 | — |
| 04 20:08 | TELA-LINK-CALENDARIO/inteira_c5 | pista3 | 1086,5 | 2692 | Sem vaga às 20:04 † |
| 04 20:17 | GRADE-FONTE-EM-DADOS/inteira_c15 | pista3 | 678,5 | 3386,5 | Sem vaga |
| 04 20:23 | RAMO2-HERANCA-VAO/inteira_pouso2 | pista3 | 0v | — | [nao verificado] |
| 04 20:30 | E4C-F8-FILA-POS-POUSO/inteira_c14b | pista | 1401 | 0v | Sem vaga* | [nao verificado]
| 04 20:38 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c4p | pista3 | 1688,5 | 2647 | Sem vaga |
| 04 20:42 | DIA-DA-BATIDA-JUIZ-UNICO/inteira_f23 | pista | 1217,5 | 0v | Sem vaga* |
| 04 20:44 | TELA-LINK-CALENDARIO/inteira_c6 | pista3 | 948,5 | 1908 | Sem vaga às 20:17 † |
| 04 20:53 | SMOKE-CHROMIUM-ENCERRA-0/inteira_c28 | VM | 1856,5 | 3302 | — |
| 04 20:56 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c4q | pista | 2047,5 | 1624,5 | Sem vaga |
| 04 20:56 | OS6-BOTAO-DO-DIA/inteira_c10 | pista3 | 1465 | 1519,5 | Sem vaga |
| 04 20:58 | RAZAO-DA-SOBRA/inteira_c16 | VM | 1846 | 3331,5 | — |
| 04 21:03 | DIA-DA-BATIDA-JUIZ-UNICO/inteira_f24 | pista3 | 0v | — | [nao verificado] |
| 04 21:18 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c5 | pista | 11,5 | 0v | Sem vaga* |
| 04 21:34 | SMOKE-CHROMIUM-ENCERRA-0/inteira_c28b | pista3 | 840,5 | fora | [nao verificado] |
| 04 21:44 | GRADE-FONTE-EM-DADOS/inteira_c16b | pista | 11,5 | 0v | Sem vaga* |
| 04 21:44 | OS6-BOTAO-DO-DIA/inteira_c11 | pista3 | 97,5 | 525,5 | Sem vaga |
| 04 21:50 | E4C-F8-FILA-POS-POUSO/inteira_c14q | VM | 1945 | 3007,5 | — | [nao verificado]
| 04 21:53 | TELA-LINK-CALENDARIO/inteira_c7 | pista3 | 51 | 637,5 | Sem vaga |
| 04 22:04 | RAZAO-DA-SOBRA/inteira_c21 | pista3 | 0v | — | [nao verificado] |
| 04 22:50 | OS6-BOTAO-DO-DIA/inteira_c11b | pista | 877 | 459 | Sem vaga |
| 04 22:54 | SMOKE-CHROMIUM-ENCERRA-0/inteira_c29 | pista3 | 0v | — | [nao verificado] |
| 04 22:57 | RESOLVER-F1/inteira_c9c | pista3 | 0v | — | [nao verificado] |
| 04 23:28 | RAZAO-DA-SOBRA/inteira_c22 | pista | 21 | 0c | Sem vaga |
| 04 23:33 | SMOKE-CHROMIUM-ENCERRA-0/inteira_c29r | pista3 | 1201,5 | 1255 | Sem vaga |
| 04 23:40 | RAMO2-B-EM-TURNO-QUE-CRUZA/inteira_c4 | pista | 644 | 168 | Sem vaga |
| 04 23:58 | TELA-LINK-CALENDARIO/inteira_c8 | pista3 | 1429,5 | 1992 | Sem vaga às 23:34 † |
| 05 00:11 | RESOLVER-F1/inteira_c9d | pista | 1456 | 1071,5 | Sem vaga |
| 05 00:22 | TELA-LINK-CALENDARIO/inteira_c9 | pista3 | 0v | — | [nao verificado] |
| 05 00:37 | E4C-F8-FILA-POS-POUSO/inteira_c16 | pista | 1594 | 0v | Sem vaga* | [nao verificado]
| 05 00:56 | GRADE-FONTE-EM-DADOS/inteira_c16c | pista | 78 | 0c | Sem vaga |
| 05 01:07 | RAMO2-B-EM-TURNO-QUE-CRUZA/red_c5/inteira.log | pista3 | 0c | 1766 | Sem vaga |
| 05 01:13 | SUITE-POR-IMPACTO/inteira_c7 | pista | 774 | 0v | Sem vaga* | [nao verificado]
| 05 01:17 | UI-RESCISAO/red_c1d/inteira.log | pista3 | 0v | — | [nao verificado] |
| 05 01:27 | RESOLVER-F1/inteira_c12 | pista3 | 0v | — | [nao verificado] |
| 05 01:36 | RAMO2-B-EM-TURNO-QUE-CRUZA/red_c6/inteira.log | pista3 | 0v | — | [nao verificado] |
| 05 02:07 | SUITE-POR-IMPACTO/inteira_c7b | pista3 | 0v | — | [nao verificado] | [nao verificado]
| 05 02:07 | UI-RESCISAO/red_c1e/inteira.log | pista3 | 0v | — | [nao verificado] |
| 05 02:18 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c8 | pista | 774 | 0v | Sem vaga* |
| 05 02:21 | CRON-NAO-CABE-SOMBRA-87-MIN/inteira_c3 | pista | 774 | 0v | Sem vaga* |
| 05 02:29 | CRON-15-PRAZO-1212/inteira_c2 | pista3 | 0c | 1748,5 | Sem vaga |
| 05 02:30 | RESOLVER-F1/inteira_c13 | pista3 | 156,5 | 1621,5 | Sem vaga |
| 05 02:56 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c9 | pista3 | 0v | — | [nao verificado] |
| 05 03:11 | CRON-15-PRAZO-1212/inteira_c3 | pista | 0c | 0v | Sem vaga* |
| 05 03:11 | UI-RESCISAO/red_c1f/inteira.log | pista3 | 0v | — | [nao verificado] |
| 05 03:32 | SUITE-POR-IMPACTO/inteira_c14 | pista3 | 0v | — | [nao verificado] | [nao verificado]
| 05 03:33 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c10 | pista3 | 0v | — | [nao verificado] |
| 05 03:43 | CRON-15-PRAZO-1212/inteira_c3b | pista | 915,5 | 0v | Sem vaga* |
| 05 03:55 | UI-RESCISAO/inteira_c1g | pista3 | 0v | — | [nao verificado] |
| 05 04:12 | SUITE-POR-IMPACTO/inteira_c15b | pista3 | 0v | — | [nao verificado] | [nao verificado]
| 05 04:18 | CRON-15-PRAZO-1212/inteira_c4 | pista3 | 0v | — | [nao verificado] |
| 05 04:44 | CRON-15-PRAZO-1212/inteira_c5 | pista3 | 0v | — | [nao verificado] |
| 05 04:54 | SUITE-POR-IMPACTO/inteira_c16 | pista3 | 0v | — | [nao verificado] | [nao verificado]
| 05 05:02 | UI-RESCISAO/inteira_c1h | pista3 | 0v | — | [nao verificado] |
| 05 05:21 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c11b | pista | 732 | 0v | Sem vaga* |
| 05 05:52 | UI-RESCISAO/inteira_c1i | pista3 | 0v | — | [nao verificado] |
| 05 05:54 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c11c | pista3 | 0v | — | [nao verificado] |
| 05 06:06 | SUITE-POR-IMPACTO/inteira_c17 | pista | 681 | 0v | Sem vaga* | [nao verificado]
| 05 06:11 | UI-RESCISAO/inteira_c1j | pista3 | 0v | — | [nao verificado] |
| 05 06:57 | UI-RESCISAO/inteira_c1k | pista3 | 0v | — | [nao verificado] |
| 05 07:21 | UI-RESCISAO/inteira_c1l | pista3 | 0v | — | [nao verificado] |
| 05 08:06 | UI-RESCISAO/inteira_c1m | pista3 | 0v | — | [nao verificado] |
| 05 08:11 | SUITE-POR-IMPACTO/inteira_c18 | pista3 | 0v | — | [nao verificado] | [nao verificado]
| 05 08:24 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c12c | pista3 | 0v | — | [nao verificado] |
| 05 08:51 | UI-RESCISAO/inteira_c1n | pista3 | 0v | — | [nao verificado] |
| 05 08:56 | SUITE-POR-IMPACTO/inteira_c19 | pista3 | 0v | — | [nao verificado] | [nao verificado]
| 05 09:15 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c12e | pista3 | 0v | — | [nao verificado] |
| 05 09:45 | UI-RESCISAO/inteira_c1p | pista3 | 0v | — | [nao verificado] |
| 05 09:59 | SUITE-POR-IMPACTO/inteira_c21 | pista3 | 0v | — | [nao verificado] | [nao verificado]
| 05 10:17 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c15 | pista3 | 0v | — | [nao verificado] |
| 05 10:36 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c16 | pista3 | 0v | — | [nao verificado] |
| 05 10:52 | SUITE-POR-IMPACTO/inteira_c22 | pista3 | 0v | — | [nao verificado] | [nao verificado]
| 05 11:09 | RAMO2-B-EM-TURNO-QUE-CRUZA/inteira_pouso | pista3 | 0v | — | [nao verificado] |
| 05 11:15 | RESOLVER-F1/inteira_pouso | pista3 | 0v | — | [nao verificado] |
| 05 11:30 | TELA-LINK-CALENDARIO/inteira_pouso | pista3 | 0v | — | [nao verificado] |
| 05 11:33 | E4C-F8-FILA-POS-POUSO/inteira_pouso | pista3 | 0v | — | [nao verificado] | [nao verificado]
| 05 11:36 | CATRACA-SEM-LINHA/inteira_c2b | pista | 800,5 | 0v | Sem vaga* |
| 05 11:50 | UI-RESCISAO/inteira_c1t | pista3 | 0v | — | [nao verificado] |
| 05 11:59 | CRON-NAO-CABE-SOMBRA-87-MIN/inteira_c6 | pista3 | 0v | — | [nao verificado] |
| 05 12:16 | E4C-F8-FILA-POS-POUSO/inteira_c17 | pista | 807 | 0v | Sem vaga* | [nao verificado]
| 05 12:20 | CRON-NAO-CABE-SOMBRA-87-MIN/inteira_c7 | pista3 | 0v | — | [nao verificado] |
| 05 12:52 | CATRACA-SEM-LINHA/inteira_c2c | pista3 | 0v | — | [nao verificado] |
| 05 12:52 | CRON-NAO-CABE-SOMBRA-87-MIN/inteira_c7m | pista3 | 0v | — | [nao verificado] |
| 05 13:08 | GRADE-FONTE-EM-DADOS/inteira_c19r | pista | 996 | 0v | Sem vaga* |
| 05 13:11 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c18 | pista | 748 | 0v | Sem vaga* |
| 05 13:14 | DIA-DA-BATIDA-JUIZ-UNICO/inteira_f29 | pista3 | 622,5 | 1716 | Sem vaga |
| 05 13:14 | OS6-BOTAO-DO-DIA/inteira_c12 | pista3 | 365 | 2119 | Sem vaga |
| 05 13:31 | RAZAO-DA-SOBRA/inteira_c25 | pista3 | 1245 | 1642 | Sem vaga |
| 05 13:42 | CATRACA-SEM-LINHA/inteira_c2e | pista3 | 0v | — | [nao verificado] |
| 05 13:42 | UI-RESCISAO/inteira_c1u | pista | 748 | 0v | Sem vaga* |
| 05 13:45 | CRON-NAO-CABE-SOMBRA-87-MIN/inteira_c7n | pista | 1937,5 | 1490 | Sem vaga |
| 05 13:52 | GRADE-FONTE-EM-DADOS/inteira_c19 | pista3 | 1096 | 1350 | Sem vaga |
| 05 14:03 | OS6-BOTAO-DO-DIA/inteira_c13 | pista3 | 1440,5 | 3120 | Sem vaga |
| 05 14:13 | RAZAO-DA-SOBRA/inteira_c26 | pista3 | 1440 | 2593 | Sem vaga às 13:37 † |
| 05 14:16 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c19 | pista | 1464,5 | 1030 | Sem vaga |
| 05 14:24 | CRON-NAO-CABE-SOMBRA-87-MIN/inteira_c7o | pista3 | 0v | — | [nao verificado] |
| 05 14:29 | DIA-DA-BATIDA-JUIZ-UNICO/inteira_f30 | VM | 1953,5 | 2420 | — |
| 05 14:30 | CATRACA-SEM-LINHA/inteira_c2f | pista | 483,5 | 0v | Sem vaga* |
| 05 14:35 | OS6-BOTAO-DO-DIA/inteira_c14 | pista3 | 0v | — | [nao verificado] |
| 05 14:44 | GRADE-FONTE-EM-DADOS/inteira_c21 | pista3 | 0v | — | [nao verificado] |
| 05 14:49 | DIA-DA-BATIDA-JUIZ-UNICO/inteira_f31 | pista | 696,5 | 0v | Sem vaga* |
| 05 14:52 | CRON-NAO-CABE-SOMBRA-87-MIN/inteira_c7p | pista3 | 0v | — | [nao verificado] |
| 05 14:59 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c20 | pista | 601 | 0v | Sem vaga* |
| 05 15:13 | CRON-NAO-CABE-SOMBRA-87-MIN/inteira_c7q_abortada | [nao verificado] | 0c | — | [nao verificado] |
| 05 15:25 | OS6-BOTAO-DO-DIA/inteira_c15 | pista3 | 0v | — | [nao verificado] |
| 05 15:28 | GRADE-FONTE-EM-DADOS/inteira_c22b | pista3 | 0v | — | [nao verificado] |
| 05 15:43 | CRON-NAO-CABE-SOMBRA-87-MIN/inteira_c7q | pista | 0c | 0v | Sem vaga* |
| 05 16:54 | CRON-NAO-CABE-SOMBRA-87-MIN/inteira_c7r | pista3 | 0v | — | [nao verificado] |
| 05 16:54 | GRADE-FONTE-EM-DADOS/inteira_c22c | pista3 | 0v | — | [nao verificado] |
| 05 17:08 | OS6-BOTAO-DO-DIA/inteira_c16 | pista | 1223 | 0v | Sem vaga* |
| 05 17:17 | DIA-DA-BATIDA-JUIZ-UNICO/inteira_f33 | pista3 | 0v | — | [nao verificado] |
| 05 17:19 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c21 | pista | 1379 | 0v | Sem vaga* |
| 05 17:28 | RAZAO-DA-SOBRA/inteira_c30 | pista3 | 0v | — | [nao verificado] |
| 05 17:34 | GRADE-FONTE-EM-DADOS/inteira_c23 | pista3 | 0c | fora | [nao verificado] |
| 05 17:46 | SMOKE-CHROMIUM-ENCERRA-0/inteira_c30r | [nao verificado] | 556 | 302,5 | [nao verificado] |
| 05 17:55 | DIA-DA-BATIDA-JUIZ-UNICO/inteira_f35 | pista3 | 0v | — | [nao verificado] |
| 05 17:56 | CRON-NAO-CABE-SOMBRA-87-MIN/inteira_c7t | pista3 | 0v | — | [nao verificado] |
| 05 18:16 | OS6-BOTAO-DO-DIA/inteira_c18 | pista | 1056 | 108 | Sem vaga |
| 05 18:17 | UI-RESCISAO/inteira_c1w | pista | 814 | 0v | Sem vaga* |
| 05 18:42 | GRADE-FONTE-EM-DADOS/inteira_comboio | pista3 | 0v | — | [nao verificado] |
| 05 18:50 | UI-RESCISAO/inteira_c1x | pista3 | 0v | — | [nao verificado] |
| **05 18:52** | **E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c22** | **pista** | 774 | **335,5** | Sem vaga |
| **05 18:55** | **SMOKE-CHROMIUM-ENCERRA-0/inteira_c30s** | **pista** | 530 | **289,5** | Sem vaga |
| 05 18:57 | GRADE-FONTE-EM-DADOS/inteira_comboio2 | pista | 160 | 0v | Sem vaga* |
| 05 18:57 | RAZAO-DA-SOBRA/inteira_c32 | pista | 160 | 0v | Sem vaga* |
| 05 18:57 | SMOKE-CHROMIUM-ENCERRA-0/inteira_c30t | pista | 160 | 0v | Sem vaga* |
| 05 19:00 | CRON-NAO-CABE-SOMBRA-87-MIN/inteira_c7v | pista3 | 0v | — | [nao verificado] |
| 05 19:00 | E4B-SCA-25-COBRANCA-INDEVIDA/c23_inteira | pista3 | 0v | — | [nao verificado] |

## 05/12 19:10 · sessao 3c8bf2b46711 · - · - · origem=Ronald (tmux)

O histórico do caso literal aponta para chamado vivo sem ação publicada. A célula 136215 de col246 em 01/11 reteve por `espelho_cobranca_indevida`, com o chamado 36424 no verbo `cobrar` e tarefa `ok`. A lavra posteriormente registrou `fora/furo_espelho/dono=ninguem/acoes=[]`. A sonda de então viu o predicado de absolvição barrar o fechamento porque `cobranca_indevida` integra `VEREDITOS_ACUSAM`. O estado atual e o autor de eventual fechamento ainda exigem leitura. `app/docs/RELATO.md:18046`, `app/docs/RELATO.md:19819`, `app/docs/RELATO.md:19247`, `app/chamados/reconciliador.py:1161`, `app/escala/models.py:1780`. [nao verificado]

- **Chamado vivo e sem porta.** O cartório separa o chamado vivo da cobrança com pergunta viva. O primeiro já cala nova emissão. O cartório ignora ressuscitação se faltam perguntas ou se há resposta do colaborador, tenta reconciliar duplicatas e pode pular perguntas por marco aceso ou por C6. A tarefa exclui `cobrar` residual, enquanto `cobrar` do painel pode vir do crédito SQL sem confirmação C6. A tarefa exige `RESPONDER` em pergunta pendente no app, ação administrativa alcançável ou uma rota residual elegível. Sem essas condições, devolve `nada`, gravado como `ninguem`. `app/ponto/services/cartorio.py:1419`, `app/ponto/services/cartorio.py:1698`, `app/ponto/services/cartorio.py:1783`, `app/chamados/models.py:1530`, `app/chamados/services/raiox.py:150`, `app/chamados/services/tarefa_do_dia.py:818`, `app/chamados/services/tarefa_do_dia.py:832`, `app/folha/retrato_folha.py:222`.
- **Chamado encerrado.** `_gravar_estado` escreve o terminal, o instante e a via. `encerrar` e `cancelar` consultam a guarda da pergunta viva. `reconciliar` também consulta a premissa, a conversa e o reatamento. A premissa pode permitir fechamento por marca satisfeita ou inexistente, pai vivo ou sobrevivente C8. A via indica `admin`, `sistema`, `cascade`, `cancelado`, `superado`, `legado` ou `competencia_trancada`. A reemissão pode encontrar o chamado terminal sem renascimento por colaborador inativo, cascata, tranca, veto, premissa regularizada ou transição proibida. Verificar `silenciado_ate` também, pois `arquivo.silenciar` retira a acessibilidade sem terminal. `app/chamados/models.py:214`, `app/chamados/models.py:669`, `app/chamados/models.py:785`, `app/chamados/models.py:841`, `app/chamados/models.py:1072`, `app/chamados/models.py:1386`, `app/chamados/models.py:1772`, `app/chamados/catalogo/motor.py:88`, `app/ponto/management/commands/detectar_ausencias.py:738`, `app/chamados/services/arquivo.py:141`, `app/chamados/services/verbos.py:48`.
- **Nenhum canal nasce.** O cartório emite por `FURO_SEM_COBRANCA`, `FURO_COM_COBRANCA_MORTA`, limbo do dia no teto e `FURO_PARCIAL`, com filtros de piso, desligamento, afastamento, vínculo, horário e parcial só lista. Um código isolado de `COBRANCA_SEM_FURO` ou `COBRANCA_EM_DIA_SEM_TRABALHO` pede reconciliação. A fábrica consulta a ata para marcos apagados e vencidos, com guardas de adesão, trabalho, situação, veredito, parcial e deduplicação. A fábrica via chamado tem guardas próprias de `motivo_fora_da_fabrica` e `dia_na_lista_do_admin`. `app/ponto/services/cartorio.py:1619`, `app/ponto/services/cartorio.py:1783`, `app/ponto/services/cartorio.py:1818`, `app/ponto/services/cartorio.py:1869`, `app/chamados/services/fabrica_da_celula.py:52`, `app/chamados/services/fabrica_da_celula.py:92`, `app/chamados/services/disputa_emissao.py:761`, `app/chamados/services/disputa_emissao.py:930`, `app/chamados/services/disputa_emissao.py:1059`.

Para a sonda, são leitores reais `julgar_celula(apply_=False, forcar=True)`, `_absolvido_pela_celula`, `pode_executar_csf`, `premissa_regularizada(para='folha')`, `perguntas_puladas_na_ressuscitacao`, `recusa_da_reabertura`, `motivos_a_perguntar`, `motivo_fora_da_fabrica`, `dia_na_lista_do_admin`, `fio_vivo`, `consulta_do_app` e `porta_da_tarefa`. `reconciliaria()` é leitura fora de `transaction.atomic`, onde o carregador não trava. Em `julgar_celula`, o recorte unitário pode mudar a leitura de pares que atravessam a meia-noite em comparação ao lote. `app/ponto/services/cartorio.py:977`, `app/ponto/services/cartorio.py:2082`, `app/chamados/reconciliador.py:1161`, `app/ponto/supra_juiz.py:579`, `app/chamados/models.py:686`, `app/chamados/models.py:763`, `app/chamados/models.py:1320`, `app/chamados/models.py:1386`, `app/chamados/models.py:1530`, `app/chamados/services/fabrica_da_celula.py:92`, `app/chamados/services/disputa_emissao.py:761`, `app/chamados/services/disputa_emissao.py:930`, `app/chamados/juizes.py:1675`, `app/chamados/services/pergunta_no_app.py:70`, `app/chamados/services/tarefa_do_dia.py:879`.

O66 canônico cobre `furo` e `cobrado` na competência aberta por empresa ativa e considera ausência de rota, inclusive desconhecimento contado à parte. A classe `cobranca_indevida` pertence à retenção diária da Folha, cuja classe agregada `furo_espelho` vem de `classificar_export`. O contador por empresa pode ler as mesmas autoridades com a seleção explícita de empresas 2, 3 e 4 e relatar, separadamente, uma medida mais ampla dos `VEREDITOS_ACUSAM` para abranger o literal. `app/chamados/services/furo_sem_canal.py:22`, `app/chamados/services/furo_sem_canal.py:41`, `app/chamados/services/furo_sem_canal.py:64`, `app/chamados/services/furo_sem_canal.py:82`, `app/chamados/services/furo_sem_canal.py:96`, `app/folha/export.py:1088`, `app/folha/export.py:1366`, `app/folha/export.py:1426`.

## 05/12 19:10 · sessao 62796f9c5316 · - · - · origem=Ronald (tmux)

O caso histórico está registrado como célula `136215`, veredito `cobranca_indevida`, motivo diário `espelho_cobranca_indevida` e chamado `36424` com verbo residual `cobrar`. A oferta de Resolver dia foi negada com status `ok`. Outra sonda registrou a pergunta `52715` viva pelo C6 e a recusa do fechamento pela guarda de pergunta viva. O retrato da época gravou `furo_espelho`, fio `ninguem` e `acoes=[]`. O estado atual depende da nova sonda. [app/docs/RELATO.md:18046](/home/ronald/codex_ws/ca866df3d025932613eecd0ad814fed28605852d/app/docs/RELATO.md:18046), [app/docs/RELATO.md:19819](/home/ronald/codex_ws/ca866df3d025932613eecd0ad814fed28605852d/app/docs/RELATO.md:19819), [app/docs/RELATO.md:19989](/home/ronald/codex_ws/ca866df3d025932613eecd0ad814fed28605852d/app/docs/RELATO.md:19989)

O contador canônico O66 tem universo `furo`/`cobrado` na janela corrente de empresas ativas. A ausência de rota define seu numerador, que pode incluir `nao_sei`. Para medir por classe com cobertura do literal, a fonte é `dias_que_seguram`, agrupada por `motivo` diário, com a interpretação do fio por `_fio_da_porta`. `nada` é a falta conhecida de porta e `nao_sei` é uma resposta distinta. O relato deve explicitar o universo de cada medida. [app/chamados/services/furo_sem_canal.py:41](/home/ronald/codex_ws/ca866df3d025932613eecd0ad814fed28605852d/app/chamados/services/furo_sem_canal.py:41), [app/chamados/services/furo_sem_canal.py:90](/home/ronald/codex_ws/ca866df3d025932613eecd0ad814fed28605852d/app/chamados/services/furo_sem_canal.py:90), [app/folha/fora_da_folha.py:86](/home/ronald/codex_ws/ca866df3d025932613eecd0ad814fed28605852d/app/folha/fora_da_folha.py:86), [app/folha/fora_da_folha.py:125](/home/ronald/codex_ws/ca866df3d025932613eecd0ad814fed28605852d/app/folha/fora_da_folha.py:125)

O envelope roda `tenant_command shell --schema=juliani`, monta a árvore somente para leitura e usa a credencial `leitor`. As etapas administrativas do envelope escrevem credencial e trilha fora da árvore de aplicação. A sonda em si pode restringir-se às funções de leitura e aos caminhos explicitamente secos. [bin/sonda_leitura.sh:126](/home/ronald/codex_ws/ca866df3d025932613eecd0ad814fed28605852d/bin/sonda_leitura.sh:126), [bin/sonda_leitura.sh:235](/home/ronald/codex_ws/ca866df3d025932613eecd0ad814fed28605852d/bin/sonda_leitura.sh:235), [bin/sonda_leitura.sh:248](/home/ronald/codex_ws/ca866df3d025932613eecd0ad814fed28605852d/bin/sonda_leitura.sh:248), [app/chamados/models.py:686](/home/ronald/codex_ws/ca866df3d025932613eecd0ad814fed28605852d/app/chamados/models.py:686), [app/ponto/services/cartorio.py:2082](/home/ronald/codex_ws/ca866df3d025932613eecd0ad814fed28605852d/app/ponto/services/cartorio.py:2082)

## 05/12 19:10 · sessao a93a05be83c6 · - · - · origem=Ronald (tmux)

O histórico do literal registra célula 136215 em `cobranca_indevida`, chamado 36424 vivo com verbo `cobrar`, dia `ok` e Resolver dia indisponível. A lavra de 29/11 registrou `fora/furo_espelho/dono=ninguem`. A sonda anterior também registrou a pergunta 52715 viva e a recusa do encerramento do chamado. O estado atual depende da nova sonda. [app/docs/RELATO.md:18046] [app/docs/RELATO.md:19819] [app/docs/RELATO.md:19989] [nao verificado]

- A célula continua acusando quando o cartório inclui na lista de protestos um chamado cujo `marcos_acesos` é `None`, e o supra-juiz vê trabalho com todas as células casadas, realizado ≥ previsto e chamado vivo. O cartório grava o ID acusador. A guarda de absolvição recusa um veredito acusador e a guarda de pergunta viva recusa o fechamento terminal sem reancoragem. [app/ponto/services/cartorio.py:1499] [app/ponto/supra_juiz.py:476] [app/escala/models.py:1624] [app/ponto/services/cartorio.py:1909] [app/chamados/reconciliador.py:1161] [app/chamados/models.py:437]
- O emissor de chamados pode calar por vivo no mesmo dia, piso, desligamento, afastamento e falta de marco, entre outras guardas. A fábrica de perguntas responde separadamente por ata, teto, cobertura parcial e deduplicação de identidade. [app/ponto/services/cartorio.py:1783] [app/ponto/services/cartorio.py:1803] [app/ponto/services/cartorio.py:1818] [app/ponto/services/cartorio.py:1869] [app/chamados/services/fabrica_da_celula.py:52] [app/chamados/services/fabrica_da_celula.py:92]
- A tarefa exclui `cobrar` residual. A rota COLAB exige ação de responder vinculada a pergunta pendente no app. A porta ADMIN exige ação alcançável, inclusive Resolver dia quando o calendário oferece. A tarefa sem rota conhecida vira `nada`, o grupo D vira `ninguem`, e o retrato leva esse fio ao balde `sem_acao_disponivel` para dias passados. O teste do caso demonstra ausência de destino causal para a cobrança indevida quando o próprio acusador só tem `cobrar`. [app/chamados/services/tarefa_do_dia.py:818] [app/colaboradores/services/calendario.py:94] [app/chamados/services/tarefa_do_dia.py:879] [app/folha/fora_da_folha.py:86] [app/folha/fora_da_folha.py:94] [app/folha/retrato_folha.py:214] [app/folha/retrato_folha.py:526] [app/folha/tests/test_e4c_f5_instante_destinos_da_retencao.py:14] [nao verificado]
- O contador O66 instalado usa `furo` e `cobrado`, competência corrente de cada empresa ativa e falta de rota inclusive com `nao_sei`. O universo que abrange o literal deve explicitar o recorte mais amplo dos vereditos acusadores e ler `nada` separadamente de `nao_sei`. [app/chamados/services/furo_sem_canal.py:41] [app/chamados/services/furo_sem_canal.py:64] [app/chamados/services/furo_sem_canal.py:90] [app/escala/models.py:1780] [app/folha/fora_da_folha.py:86]

## 05/12 19:06 · sessao 034b2d8664b5 · CRON-NAO-CABE-SOMBRA-87-MIN · construtor · origem=Code

RESUMO: verde 5 | proximo: commit pela porta e verificacao pelo Code | onde: app/core/tests/test_crons_na_documentacao.py:64
leis lidas: L-001 a L-005 (app/docs/LEIS.md:59), L-123 (app/docs/LEIS.md:144), L-126 (app/docs/LEIS.md:147) e RED-CERTO (app/docs/PROMPTS.md:3225)

Corrigi os cinco horários divergentes, incluí os dois disparos semanais e atualizei o fim da segunda faixa para 08:02. Conferi as 58 linhas de horário da consulta contra 72 linhas do render. A conferência incluiu a entrada de domingo, cujo dia vem antes da hora para se adequar ao formato aceito pelo teste existente. [app/docs/CRONS.md:65] [app/docs/CRONS.md:73] [app/docs/CRONS.md:88] [app/config/crons.py:2065] [app/core/tests/test_crons_na_documentacao.py:66] [nao verificado]

O recorte `PYTHONDONTWRITEBYTECODE=1 python3 -m unittest core.tests.test_crons_na_documentacao` reproduziu as cinco falhas antes da edição. Depois, os cinco testes passaram, com `rc=0`. [app/core/tests/test_crons_na_documentacao.py:38] [nao verificado]

Cada mutante restaurou em memória um horário antigo e provocou uma falha no subteste correspondente. Usei 07:48 para `alertar_justificativas_sla`, 07:49 para `alertar_retornos`, 07:50 para `alertar_ferias_vencendo`, 07:51 para `pautas_de_ferias` e 07:53 para `vigiar_familia_ausencia`. [app/core/tests/test_crons_na_documentacao.py:75] [app/docs/CRONS.md:91]

A mensagem com a linha `LEI-AKITA` está pronta para o commit pela porta. [msg_c7w.txt](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-173339/app/msg_c7w.txt:1) [bin/codex_pergunta.sh:618] [nao verificado]

## 05/12 19:03 · sessao aabe808c752c · RAZAO-DA-SOBRA · construtor · origem=Code

RESUMO: verde | proximo: Code resolver o caminho da mensagem e certificar a c33 | onde: bin/tests/test_alarme_conta_fato.sh:60  
leis lidas: LEI-AKITA 1, 2, 5, 6, 8, 9 e 10 (`CLAUDE.md:11`), L-105 e L-126 (`app/docs/LEIS.md:131`, `app/docs/LEIS.md:147`).

O selo monta seu próprio estado com `mktemp` e chama o alarme real com `--estado DIRETORIO`. A comparação duplicada em Python saiu do selo. Sem argumento, o alarme continua lendo `/home/ronald/saas-hasner/.esteira` e importando o vigia de `/home/ronald/saas-hasner/app`. Conferi os dois caminhos passados ao Python e redirecionei a leitura para a cópia durante o ensaio local. [Selo](/home/ronald/wt-codex-razao-da-sobra-185748/bin/tests/test_alarme_conta_fato.sh:34) · [Alarme](/home/ronald/wt-codex-razao-da-sobra-185748/bin/alarme_sem_fatia.sh:38)

- **RED na base, código de saída `1`.** Na cópia sem `.esteira/`, o alarme retornou `?` e o selo acusou `o alarme nao devolveu numero`. No ensaio local, redirecionei o caminho absoluto da base em memória. A execução original da c32 registrou a mesma falha. [Registro da c32](/home/ronald/saas-hasner/logs/RAZAO-DA-SOBRA/c32_red/suite.log:2)
- **Verde com o patch, código de saída `0`.** O carimbo `rc=0` de três horas retornou `180`. O carimbo `rc=1` e a reimpressão sem carimbo retornaram `?`. [Asserções](/home/ronald/wt-codex-razao-da-sobra-185748/bin/tests/test_alarme_conta_fato.sh:60) [nao verificado]
- **Mutantes, código de saída `1` em cada ensaio.** Forcei o alarme a devolver `?` sempre, e o selo rejeitou o caso `rc=0`. Em ensaios separados, deixei `rc=1` contar como sucesso e fiz um pacote sem carimbo contar como fatia. Cada alteração derrubou a asserção correspondente. [Filtro do alarme](/home/ronald/wt-codex-razao-da-sobra-185748/bin/alarme_sem_fatia.sh:64) · [Asserções](/home/ronald/wt-codex-razao-da-sobra-185748/bin/tests/test_alarme_conta_fato.sh:60)

A mensagem ficou em `bin/msg_c33.txt`, fora do índice, conforme o brief. A porta encadeada exige `app/msg_c33.txt`, mas o brief da c33 proíbe escrever em `app/`. Esse conflito impede o commit automático nesta configuração. Suíte inteira e certificação pelo Code e pelo Opus [nao verificado]. [Mensagem](/home/ronald/wt-codex-razao-da-sobra-185748/bin/msg_c33.txt:1) · [Brief](/home/ronald/saas-hasner/logs/RAZAO-DA-SOBRA/c33/q.md:8) · [Porta](/home/ronald/wt-codex-razao-da-sobra-185748/bin/codex_pergunta.sh:620)

## 05/12 18:57 · sessao 8f16269456e3 · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

RESUMO: verde 0 | proximo: Code roda a inteira e encaminha ao Opus verificador | onde: app/ponto/services/cartorio.py:1226
leis lidas: LEI-AKITA (CLAUDE.md:8), L-126 (app/docs/LEIS.md:147), RED-CERTO (app/docs/PROMPTS.md:3224), CODEX-FAZ-TUDO-2811-1735 (app/docs/PROMPTS.md:3258), WRAPPER-JA-2811-1840 (app/docs/PROMPTS.md:3265).

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -1225,3 +1225,3 @@
-    def _classificar_com_cadastro(dia, celula, ata, **insumos):
+    def _classificar_com_cadastro(dia, celula, ata, *, cobrancas_vivas, **insumos):
         return classificar_dia(com_insumo_dia_sem_trabalho(dia, trabalha=celula.trabalha, ata=ata), marcos,
-                              **_cadastro(celula.data), **insumos)
+                              cobrancas_vivas=cobrancas_vivas, **_cadastro(celula.data), **insumos)
```

**Origem.** A chamada da linha 1226 nasceu no diff desta obra, no commit `4b785e612`. A `main` já passava `cobrancas_vivas` explicitamente nas duas chamadas diretas, em `main:app/ponto/services/cartorio.py:1302` e `:1509`. A c23 segue a forma dos dois construtores vizinhos, em `app/ponto/management/commands/supra_juiz.py:198` e `app/ponto/management/commands/emitir_furo_retroativo.py:103`. O auxiliar exige e repassa o valor que cada ramo já fornece, `0` em `app/ponto/services/cartorio.py:1324` e `len(_com_fio)` em `:1537`.

**Tripwire.** O teste procura por AST as chamadas `classificar_dia` nos módulos `.py` que importam o juiz de `ponto.supra_juiz`, excluindo testes e migrações. Exige a palavra-chave explícita porque, se o chamador omitir a contagem, o default `0` faz o juiz tratar o dia como sem cobrança viva. `app/ponto/tests/test_tripwire_o261_gate_le_o_fio.py:21`, `:40`, `:45`; `app/ponto/supra_juiz.py:218`, `:329`, `:469`.

**RED e mutante.** Antes da cura, o selo existente falhou com `{'ponto/services/cartorio.py': [1226]}`. Com a cura, os três testes do módulo passaram. O mutante retirou em memória apenas `cobrancas_vivas=cobrancas_vivas` da chamada ao juiz e reproduziu a mesma falha na mesma asserção. Como `django.test` estava indisponível, executei o módulo com `unittest.TestCase` no lugar de `SimpleTestCase`. A execução com Django e a suíte inteira da c23 ficam para o Code [nao verificado]. `app/ponto/tests/test_tripwire_o261_gate_le_o_fio.py:15`, `:61`, `:65`, `:67`, `:77`.

Mensagem de commit preparada em `app/msg_c23.txt:1`, com `LEI-AKITA` em `app/msg_c23.txt:4`.

## 05/12 18:54 · sessao 3e82cfe5b28e · GRADE-FONTE-EM-DADOS · construtor · origem=Code

RESUMO: achado 2 | proximo: colher c26 e rodar selos de host no Code | onde: app/docs/BACKLOG.md:2097  
leis lidas: LEI-AKITA (`CLAUDE.md:8`), L-126 (`app/docs/LEIS.md:147`), CODEX-FAZ-TUDO-2811-1735 e WRAPPER-JA-2811-1840 (`app/docs/PROMPTS.md:3258`, `app/docs/PROMPTS.md:3265`), RED primeiro (`.claude/skills/cura-e-selos/SKILL.md:16`).

Conferi as 65 etiquetas dos quatro inventários e corrigi 37 números de linha. A mensagem para a porta está em [msg_c26.txt](/home/ronald/wt-codex-grade-fonte-em-dados-184800/app/msg_c26.txt:1). `app/folha/tests/_inventario_bateria.py:5`, `app/folha/tests/_inventario_c3_mutantes.py:151`.

**Conferência do laudo.** ESC-04 confirmou `turnos.py:2943`. Para ESC-03, a linha sugerida `alimentacao.py:230` explica o parâmetro `prefixo` de `q_vinculo_cobre_a_data`. A função que escolhe o vínculo do dia começa em `:240`. Para CMP-03, a linha sugerida `fechamento.py:1099` comenta a preservação dos campos de aprovação. O ramo que encaminha o feriado trabalhado para a dobra começa em `:1142`. `app/ponto/turnos.py:2943`, `app/escala/alimentacao.py:227`, `app/escala/alimentacao.py:230`, `app/escala/alimentacao.py:240`, `app/ponto/services/fechamento.py:1099`, `app/ponto/services/fechamento.py:1142`, `app/docs/FILA.md:20`.

| Etiqueta | Sitio | Nascente antiga → nova | Conteúdo da linha nova |
|---|---|---|---|
| ESC-03 | `app/ponto/tests/test_inventario_escala.py:230` | `app/escala/alimentacao.py:228` → `:240` | `def vinculo_do_dia(colaborador_id, data, escalas, celulas=None):` |
| ESC-04 | `app/ponto/tests/test_inventario_escala.py:254` | `app/ponto/turnos.py:2971` → `:2943` | `def dia_das_batidas(colab, ini, fim, *, batida_reapresentada=None):` |
| CMP-03 | `app/folha/tests/test_inventario_competencia.py:223` | `app/ponto/services/fechamento.py:1082` → `:1142` | `if _ft_feriado:` |
| ESC-05 | `app/ponto/tests/test_inventario_escala.py:274` | `app/ponto/motor_calculo_v2.py:1063` → `:1089` | `def calcular_noturnas(self, entrada: datetime.datetime, saida: datetime.datetime,` |
| ESC-06 | `app/ponto/tests/test_inventario_escala.py:296` | `app/ponto/motor_calculo_v2.py:961` → `:1037` | `return bool(self.feriado_em_dobra) and self.eh_feriado(dia)` |
| ESC-08 | `app/ponto/tests/test_inventario_escala.py:330` | `app/ponto/services/dia_pago.py:239` → `:254` | `L['horas_folga_trabalhada'] += (p.minutos_trabalhados or 0) / 60` |
| ESC-10 | `app/ponto/tests/test_inventario_escala.py:390` | `app/ponto/motor_calculo_v2.py:3537` → `:1837` | `'autorizado': (getattr(self, '_he_decisoes', None) or {}).get(dia) == 'autorizado'}` |
| ESC-11 | `app/ponto/tests/test_inventario_escala.py:405` | `app/ponto/motor_calculo_v2.py:3538` → `:3713` | `ultimo.minutos_extra_100 = extra_dia - 120.0` |
| ESC-12 | `app/ponto/tests/test_inventario_escala.py:433` | `app/ponto/services/dia_pago.py:239` → `:254` | `L['horas_folga_trabalhada'] += (p.minutos_trabalhados or 0) / 60` |
| ESC-13 | `app/ponto/tests/test_inventario_escala.py:457` | `app/ponto/services/dia_pago.py:250` → `:267` | `L['horas_extras_100_feriado'] += he_dobra / 60` |
| AUS-01 | `app/ponto/tests/test_inventario_ausencia.py:37` | `app/ponto/motor_calculo_v2.py:3596` → `:3773` | `dsr_ok = not faltas` |
| AUS-02 | `app/ponto/tests/test_inventario_ausencia.py:55` | `app/ponto/services/dia_pago.py:396` → `:431` | `abono[_k] = abono.get(_k, 0.0) + (_pv - _coberto)` |
| AUS-04 | `app/ponto/tests/test_inventario_ausencia.py:92` | `app/ponto/services/dia_pago.py:193` → `:296` | `L['horas_atraso'] += max((m or 0) - usa, 0) / 60` |
| AUS-05 | `app/ponto/tests/test_inventario_ausencia.py:111` | `app/ponto/services/dia_pago.py:346` → `:378` | `detalhe=det, furo_apurado=(None if _furos is None else d in _furos),` |
| AUS-10 | `app/ponto/tests/test_inventario_ausencia.py:231` | `app/ponto/services/dia_pago.py:396` → `:431` | `abono[_k] = abono.get(_k, 0.0) + (_pv - _coberto)` |
| CMP-01 | `app/folha/tests/test_inventario_competencia.py:176` | `app/ponto/janelas.py:15` → `:26` | `corte = max(2, min(28, int(dia_corte)))` |
| CMP-02 | `app/folha/tests/test_inventario_competencia.py:195` | `app/folha/export.py:443` → `:457` | `('hora_extra_feriado_diurna', _fer_diurna),` |
| CMP-04 | `app/folha/tests/test_inventario_competencia.py:255` | `app/ponto/motor_calculo_v2.py:3603` → `:3780` | `resultado.semanas_dsr_ok += 1` |
| CMP-05 | `app/folha/tests/test_inventario_competencia.py:272` | `app/ponto/motor_calculo_v2.py:3811` → `:3925` | `CICLOS_FERIADO_SIMPLES = frozenset({'12x36'})` |
| CMP-07 | `app/folha/tests/test_inventario_competencia.py:301` | `app/ponto/motor_calculo_v2.py:961` → `:987` | `def _dia_do_turno(self, batidas, data_ini, data_fim, tipo_escala, escala_colaborador, colaborador_id, turnos=None):` |
| CMP-08 | `app/folha/tests/test_inventario_competencia.py:309` | `app/ponto/motor_calculo_v2.py:961` → `:987` | `def _dia_do_turno(self, batidas, data_ini, data_fim, tipo_escala, escala_colaborador, colaborador_id, turnos=None):` |
| CMP-09 | `app/folha/tests/test_inventario_competencia.py:318` | `app/ponto/motor_calculo_v2.py:3593` → `:3787` | `dias_trab = len({` |
| CMP-10 | `app/folha/tests/test_inventario_competencia.py:352` | `app/ponto/motor_calculo_v2.py:3593` → `:3787` | `dias_trab = len({` |
| CMP-11 | `app/folha/tests/test_inventario_competencia.py:390` | `app/ponto/motor_calculo_v2.py:3593` → `:3787` | `dias_trab = len({` |
| CMP-12 | `app/folha/tests/test_inventario_competencia.py:430` | `app/folha/export.py:875` → `:974` | `if sai_pela_rescisao(colab, _fim_cj):` |
| CMP-13 | `app/folha/tests/test_inventario_competencia.py:495` | `app/folha/export.py:875` → `:974` | `if sai_pela_rescisao(colab, _fim_cj):` |
| CMP-14 | `app/folha/tests/test_inventario_competencia.py:542` | `app/folha/export.py:875` → `:974` | `if sai_pela_rescisao(colab, _fim_cj):` |
| CMP-14-DSR | `app/folha/tests/test_inventario_competencia.py:562` | `app/ponto/motor_calculo_v2.py:3603` → `:3773` | `dsr_ok = not faltas` |
| FOL-01 | `app/folha/tests/test_inventario_folha.py:134` | `app/folha/export.py:439` → `:419` | `def eventos_do_fechamento(fech, tipo_ciclo=None, feriado_12x36_em_dobra=False):` |
| FOL-02 | `app/folha/tests/test_inventario_folha.py:150` | `app/folha/export.py:441` → `:455` | `('hora_extra_diurna', float(fech.horas_extras_50)),` |
| FOL-03 | `app/folha/tests/test_inventario_folha.py:163` | `app/folha/export.py:446` → `:460` | `('folga_trabalhada_diurna', float(getattr(fech, 'horas_folga_trabalhada', 0) or 0)),` |
| FOL-04 | `app/folha/tests/test_inventario_folha.py:179` | `app/folha/export.py:443` → `:457` | `('hora_extra_feriado_diurna', _fer_diurna),` |
| FOL-06 | `app/folha/tests/test_inventario_folha.py:208` | `app/ponto/motor_calculo_v2.py:3603` → `:3780` | `resultado.semanas_dsr_ok += 1` |
| FOL-08 | `app/folha/tests/test_inventario_folha.py:242` | `app/folha/export.py:752` → `:215` | `def montar_bloco_falta(matricula, comp, datas, cod_sistema, rub_codigo, rub_tipo):` |
| FOL-10 | `app/folha/tests/test_inventario_folha.py:271` | `app/folha/export.py:739` → `:419` | `def eventos_do_fechamento(fech, tipo_ciclo=None, feriado_12x36_em_dobra=False):` |
| FOL-11 | `app/folha/tests/test_inventario_folha.py:294` | `app/ponto/janelas.py:15` → `:26` | `corte = max(2, min(28, int(dia_corte)))` |
| FOL-13 | `app/folha/tests/test_inventario_folha.py:335` | `app/folha/export.py:525` → `:565` | `return ('\r\n'.join(linhas) + '\r\n') if linhas else ''` |

**Achados no BACKLOG.** ESC-09 (`app/ponto/tests/test_inventario_escala.py:354`) e ESC-09-HE50 (`app/ponto/tests/test_inventario_escala.py:385`) apontam para `A4-FILA-TEXTO` em `app/docs/BACKLOG.md:2097`. A entrada `INTERJORNADA-ALERTA`, nomeada pela FILA, está em `app/docs/BACKLOG.md:2118`. `app/docs/FILA.md:23`, `app/docs/FILA.md:41`.

**RED e mutante.** Na base `050071d4f`, os dois selos de host falharam pela linha em branco de ESC-04. Com o patch, os oito casos da classe `Inventario` passaram. O mutante em memória repôs somente `turnos.py:2971` em ESC-04. O censo voltou a falhar na asserção de linha não vazia e o gerador voltou a rejeitar a nascente como inválida. Os selos verificam a presença de conteúdo. A correspondência de cada trecho com o enunciado foi conferida por leitura, conforme a tabela. `app/ponto/tests/test_inventario_escala.py:254`, `app/folha/tests/_inventario_c3_mutantes.py:122`, `bin/gerar_inventario.py:253`, `bin/tests/test_grade_fonte_em_dados.py:733`, `bin/tests/test_grade_fonte_em_dados.py:835`.

Suite inteira e certificação pelo Code e pelo opus final [nao verificado]. [nao verificado]

## 05/12 18:53 · sessao 040105231d6b · RAZAO-DA-SOBRA · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: tornar o selo independente do estado da esteira | onde: bin/tests/test_alarme_conta_fato.sh:37  
leis lidas: L-001 `app/docs/LEIS.md:59`, L-003 `app/docs/LEIS.md:61`, L-105 `app/docs/LEIS.md:131`

**1. O que o selo mede e por que deu `?` na c32.** O selo exige que a primeira linha do alarme tenha `minutos_sem_fatia_fabricada=<número>`. Também procura no código a leitura de `cadeia.done`, o uso do vigia e o filtro `rc=0`. O caso temporário de três horas compara `rc=0` com `rc=1` em Python duplicado dentro do selo. Ele roda depois da chamada real e o cenário de reimpressão só confere o texto de um log simulado. `bin/tests/test_alarme_conta_fato.sh:27–40`, `bin/tests/test_alarme_conta_fato.sh:42–74`

O alarme importa o vigia e procura `.esteira/` sob `/home/ronald/saas-hasner`, caminho absoluto fixo. A bateria monta a candidata em modo somente leitura sobre esse caminho e usa um `/tmp` isolado, onde o vigia procura a trava de uma fatia viva. A cópia c32 examinada não tem `.esteira/`, que é estado de execução ignorado pelo Git. Sem fatia viva nem `cadeia.done` válido, o alarme imprime `?` e retorna `0`. A exigência de um número é que deixa o selo vermelho. `bin/suite_impacto_host.sh:26–54`, `app/core/esteira_vigia.py:690–701`, `.gitignore:56–63`, `bin/alarme_sem_fatia.sh:38–76`, `bin/tests/test_alarme_conta_fato.sh:36–40`

**2. Na main, o mesmo selo fica vermelho nas mesmas condições.** Comparei o diff da c32 contra a base e os arquivos das duas cópias. Selo, alarme, vigia e executor dos selos são idênticos, e a cópia da main também está sem `.esteira/`. O resultado da main é deduzido pela leitura. Execução na main e estado da esteira viva [nao verificado]. No anexo, o mapa ausente ou ilegível seleciona `INTEIRA`, e a falha da bateria encerra a volta antes do Django. `bin/tests/test_alarme_conta_fato.sh:23–40`, `bin/alarme_sem_fatia.sh:38–76`, `bin/suite_impacto_host.sh:36–54`, `red_suite.log:1–5`, `bin/suite_impacto.py:267–284`, `bin/suite.sh:271–277`

**3. A cura é de instrumento.** Mudar `bin/tests/test_alarme_conta_fato.sh` para chamar o alarme real com os dados temporários que o selo já prepara, cobrindo `rc=0`, `rc=1` e ausência de carimbo, com valor numérico ou `?` conforme o caso. Para permitir essa chamada, mudar `bin/alarme_sem_fatia.sh` para aceitar uma raiz de estado explícita, com o caminho operacional atual como padrão. A correção fica em `bin/`. `bin/tests/test_alarme_conta_fato.sh:36–65`, `bin/alarme_sem_fatia.sh:38–76`, `app/docs/LEIS.md:61`, `app/docs/LEIS.md:131`

## 05/12 18:48 · sessao 7abd5cfd8d51 · OS6-BOTAO-DO-DIA · construtor · origem=Code

Apaguei somente as duas linhas do docstring que registravam os números da c18. O registro da f29 e `CONTAGENS_REGISTRADAS` foram preservados. [Diff aplicado em r.md](/home/ronald/wt-codex-os6-botao-do-dia-184800/app/r.md:6) [nao verificado]

RED e mutante são n/a. A conferência local confirmou que a árvore sintática fora do docstring permaneceu idêntica. A certificação segue para o Code e o opus verificador. [r.md](/home/ronald/wt-codex-os6-botao-do-dia-184800/app/r.md:1) · [LEI-AKITA](/home/ronald/wt-codex-os6-botao-do-dia-184800/app/msg_c19.txt:4)

A mensagem para a porta está em [msg_c19.txt](/home/ronald/wt-codex-os6-botao-do-dia-184800/app/msg_c19.txt:1).

## 05/12 18:47 · sessao e5eaa52b493c · RAZAO-DA-SOBRA · construtor · origem=Code

Reapliquei a intenção da obra nos nove arquivos. Onde houve incompatibilidade, preservei o lado da main e registrei o motivo, incluindo os dias julgados da batida e o histórico completo antes do recorte. [r.md](/home/ronald/wt-codex-razao-da-sobra-183024/app/r.md:4) · [msg_c32.txt](/home/ronald/wt-codex-razao-da-sobra-183024/app/msg_c32.txt:1)

**Bloqueia 1.** O recorte de 25 testes sem banco passou. As rodadas mais amplas encontraram falhas em selos fora dos nove arquivos, incluindo dublês que não montam as travas nem aceitam o motivo do escritor. A suíte Django e os testes integrados do app ficam [nao verificado]. A certificação segue com o Code e o Opus. [r.md](/home/ronald/wt-codex-razao-da-sobra-183024/app/r.md:23) [nao verificado]

Mutantes executados em memória, com falha por asserção:

- **Grade** — retirar a ata da montagem, o corte inclusivo ou o lote de batidas da chamada ao juiz. [r.md](/home/ronald/wt-codex-razao-da-sobra-183024/app/r.md:26)
- **Mensal** — retirar as travas, trocar os dias julgados pelo dia civil, restaurar a contagem bruta ou suprimir a Pauta DP. [r.md](/home/ronald/wt-codex-razao-da-sobra-183024/app/r.md:27)
- **App e calendário** — forçar o card a fechado, desligar os recortes de HE, retirar a carga da grade viva ou zerar os abertos publicados pelo espelho. [r.md](/home/ronald/wt-codex-razao-da-sobra-183024/app/r.md:29) [nao verificado]

## 05/12 18:40 · sessao fdc592fd93a8 · TRAVA-VENCIDA-JUIZ-CEGO-UI-RESCISAO · censo · origem=Code

RESUMO: achado | bloqueia 0 | proximo: entregar o censo à TRAVA-VENCIDA-FONTE | onde: app/docs/BACKLOG.md:1511  
leis lidas: L-002, L-003, L-105, L-111 e L-119 (`app/docs/LEIS.md:60`, `:61`, `:131`, `:137`, `:140`)

## 1. Censo

**34 pousadas + 65 com linha e `fechado=False` + 31 sem linha própria = 130 obras distintas.** O censo usa as 166 entradas do anexo, numeradas a partir do primeiro hash, e o bloco OBRAS da cópia. O campo `bloqueia 0` é o veredito deste laudo de medida. A quantidade de travas efetivamente afetadas em produção é [nao verificado]. `anexo_pousos.txt:1–166` · `app/docs/BACKLOG.md:714`, `:1510–1511`, `:2828` · `bin/rc_sem_colher.py:523–536`

Executei em memória `rc_sem_colher._linhas_obras()` e, para cada linha encontrada, `rc_sem_colher.H._item_fechado()`. `paradas()` usa esse predicado no ramo `pouso da ...` e na citação de obra sem essa expressão. O predicado procura estado terminal no começo da célula `[3]` ou `~~` nas células `[2]` ou `[3]`. O histórico de commits entra por `pousos()` em `encerradas()`. `bin/rc_sem_colher.py:136`, `:320–343`, `:453–485`, `:523–536` · `bin/hook_stop_fila1.py:65–66`, `:156`, `:173–175`

Agrupei os hashes por obra, contei as obras nomeadas nos comboios e usei os nomes completos quando a cópia permitiu ligar uma abreviação à sua linha. `FLUXO 2` reúne M1–M4. As três entradas sem obra de pouso identificada no assunto são `7c6644b26` (docs do marco), `6af6081d0` (selo do anexo órfão) e `aa4fa82e1` (instrumento de paralelismo e inventário). `anexo_pousos.txt:36`, `:58–59`, `:73`, `:110–113`, `:121–127`, `:156`, `:158`, `:159–166` · `app/docs/RELATO.md:11123`, `:11139`, `:11153`, `:11519`

**Conferência da trava.** CATRACA-SEM-LINHA (`619378aa5`) e RAMO2-B-EM-TURNO-QUE-CRUZA (`60b7c7c0a`) deram `False`. Em RAMO2-B, `POUSADA` aparece no meio da célula de estado. Para uma trava escrita como `pouso da CATRACA-SEM-LINHA`, esse `False` impede que o ramo explícito acrescente `OBRA PARADA`. O registro da UI-RESCISAO na cópia relata esse mesmo resultado. `anexo_pousos.txt:2`, `:6` · `app/docs/BACKLOG.md:1510`, `:2275`, `:2458` · `bin/hook_stop_fila1.py:65`, `:175` · `bin/rc_sem_colher.py:462–469`, `:479–486` · `app/docs/RELATO.md:72`

### (a) Pousada no BACKLOG — 34 com `fechado=True`

| Obra | Linha lida |
|---|---|
| E4C-F8-FILA-POS-POUSO | `app/docs/BACKLOG.md:2400` |
| INTERVALO-PRE-ASSINALADO-CONTRATO | `app/docs/BACKLOG.md:2808` |
| FIO-DUP-BUG31-PAI | `app/docs/BACKLOG.md:2200` |
| ESCALA-NAO-DESCREVE, também C8 no comboio | `app/docs/BACKLOG.md:2781`, `:2779` |
| CUSTO-DE-COORDENACAO-B3-POR-EFEITO | `app/docs/BACKLOG.md:2370` |
| RESOLVER-PASSA-NA-FRENTE | `app/docs/BACKLOG.md:2119` |
| CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA | `app/docs/BACKLOG.md:2368` |
| INVENTARIO-PELA-REGRA | `app/docs/BACKLOG.md:2314` |
| E4C-F8 | `app/docs/BACKLOG.md:2399` |
| AUSENCIA-EFEITO-PELO-ESTADO | `app/docs/BACKLOG.md:847` |
| CODEX-CONSTROI-MOTOR | `app/docs/BACKLOG.md:2359` |
| O30-LOTE-MINIMA | `app/docs/BACKLOG.md:2358` |
| V6-LISTA-ORFAS | `app/docs/BACKLOG.md:2357` |
| SUITE-ROTEIA-F2 | `app/docs/BACKLOG.md:2356` |
| SUITE-ROTEIA-PARA-PISTA | `app/docs/BACKLOG.md:2355` |
| A-TELA-DO-DIA-LE-UM-JUIZ, também A-TELA v18 | `app/docs/BACKLOG.md:2079` · `app/docs/RELATO.md:2720` |
| GUARDA-10-B | `app/docs/BACKLOG.md:2110` |
| A4-ESPELHO-AUSENCIA-ABERTA | `app/docs/BACKLOG.md:2095` |
| SIMPLIFICA-V3-2211-1726 | `app/docs/BACKLOG.md:2157` |
| [nome]-FERIADO-PELA-TELA-2211-1612 | `app/docs/BACKLOG.md:2125` · `anexo_pousos.txt:75` |
| CRON15-PRAZO-E-FOLGA-RELOGIO | `app/docs/BACKLOG.md:2383` |
| LEI-DESLIGADO-NAO-TRAVA | `app/docs/BACKLOG.md:732` |
| ISENTO-H10 | `app/docs/BACKLOG.md:1087` |
| COBPARC-FILA-ROTULO | `app/docs/BACKLOG.md:986` |
| COBERTURA-PARCIAL-UM-JUIZ, também COBERTURA-AUSENCIA de 28/10 | `app/docs/BACKLOG.md:912` · `app/docs/RELATO.md:9582` · `anexo_pousos.txt:103`, `:115–116` |
| E4-7-SAIDA-III | `app/docs/BACKLOG.md:974` |
| E4-7-LOTE-D4 | `app/docs/BACKLOG.md:960` |
| F1C4-3-EMISSORES | `app/docs/BACKLOG.md:1084` |
| O261 | `app/docs/BACKLOG.md:1663` |
| ATA-NAO-DISPENSA-JUSTIFICADA | `app/docs/BACKLOG.md:1685` |
| BO-ATESTADO-409-MUDO | `app/docs/BACKLOG.md:1670` |
| O320 | `app/docs/BACKLOG.md:1793` |
| O322 | `app/docs/BACKLOG.md:1794` |
| O200 | `app/docs/BACKLOG.md:1624` |

### (b) Commit de pouso no anexo e linha com `fechado=False` — 65 [nao verificado]

| Obra | Hash(es) do anexo | Linha lida |
|---|---|---|
| DIA-DA-BATIDA-JUIZ-UNICO | `0747ffc92` | `app/docs/BACKLOG.md:1898` |
| **CATRACA-SEM-LINHA** | `619378aa5` | `app/docs/BACKLOG.md:2458` |
| TELA-LINK-CALENDARIO | `d316db234` | `app/docs/BACKLOG.md:2798` |
| RESOLVER-F1 | `880cabf6b` | `app/docs/BACKLOG.md:2467` |
| **RAMO2-B-EM-TURNO-QUE-CRUZA** | `60b7c7c0a` | `app/docs/BACKLOG.md:2275` |
| CRON-15-PRAZO-1212 | `9fff11652` | `app/docs/BACKLOG.md:2361` |
| ROTA-PISTA-PRIMEIRO | `e4dc3c948` | `app/docs/BACKLOG.md:2286` |
| E4C-F5-82-FALTA | `c28aaafc6` | `app/docs/BACKLOG.md:2165` |
| TELA-VOLTA-AO-CONTEXTO | `aea235ee5`, `7869d27e3` | `app/docs/BACKLOG.md:2797` |
| FIM-DE-SEMANA-JA-OS-6-DO-RETRATO | `a062568df`, `a3627cfe1`, `dc4b9867d`, `f75961342` | `app/docs/BACKLOG.md:2137` |
| FIO-DUP | `be537f593` | `app/docs/BACKLOG.md:2199` |
| SITUACAO-LEITOR-CRU | `c06ed46c7` | `app/docs/BACKLOG.md:739` |
| INSTRUMENTO-SO-COM-EFEITO | `0dc008ed3` | `app/docs/BACKLOG.md:2293` |
| PISTA3-NA-ESTEIRA | `d7c36fda1` | `app/docs/BACKLOG.md:2285` |
| C7-TELA-ADMIN-ENCERRA | `b2643bfd2` | `app/docs/BACKLOG.md:1669` |
| DASHBOARD-V2-ROTULO-A-MAO | `cd4f90648` | `app/docs/BACKLOG.md:1296` |
| FERIADO-L097-MOTOR | `b81fa076e` | `app/docs/BACKLOG.md:2282` |
| RAIZ-DA-DISPUTA-17-SEM-PORTA | `7313080f5` | `app/docs/BACKLOG.md:2129` |
| CODEX-FAZ-TUDO-WRAPPER-2 | `c8fe9d364` | `app/docs/BACKLOG.md:1997` |
| FERIADO-UM-JUIZ | `a497c0cce` | `app/docs/BACKLOG.md:2281` |
| RETRATO-PDF-CORTA-POR-QUE | `b82a5ef08` | `app/docs/BACKLOG.md:2130` |
| CODIGO-DOMINIO-VALIDO | `3545ebc07` | `app/docs/BACKLOG.md:2131` |
| FERIADO-BOTAO-CORTADO | `627303c71` | `app/docs/BACKLOG.md:2126` |
| VIGIA-DISCO | `c335fc504` | `app/docs/BACKLOG.md:2266` |
| CLEAR-NAO-PARA-A-NOITE | `b4798cbf4` | `app/docs/BACKLOG.md:2354` |
| PORTA-CONFERE-TRAVA | `eb76e7be7`, `c982a99f7` | `app/docs/BACKLOG.md:2077` |
| ABONO-X-SAIDA-ANTECIPADA | `19810f51c` | `app/docs/BACKLOG.md:2261` |
| PAR-RELAMPAGO-A-LISTA-DO-ADMIN | `e216b756a` | `app/docs/BACKLOG.md:2564` |
| PARCIAL-BORDA-SEMIABERTA, também PARCIAL-BORDA v2 | `c314c099f` | `app/docs/BACKLOG.md:2099` · `anexo_pousos.txt:56` |
| WRAPPER-N-VAGAS, pela linha sucessora CODEX-N-VAGAS-SIMPLES-2211-1724 | `a8623781e` | `app/docs/BACKLOG.md:2009` · substituição em `:2008` |
| REGUA-TICKETS-SO-PADRAO-DE-FATIA | `0f9029406` | `app/docs/BACKLOG.md:2083` |
| NOTURNO-A-JANELA-NO-DIA-DO-TURNO | `0d1e5ddf5` | `app/docs/BACKLOG.md:2082` |
| ESPURIA-TELA-RETRATAR-ORFA-ABRE | `08dc9f14a` | `app/docs/BACKLOG.md:2220` |
| CLASSE-D-NA-FRENTE-DA-E4D | `16630e80c` | `app/docs/BACKLOG.md:2428` |
| E4C-F1-B2b-F0 | `7a4e79eef` | `app/docs/BACKLOG.md:2398` |
| PISTA-CAMADAS | `051e1b5b4` | `app/docs/BACKLOG.md:2586` |
| UI-EDITAR-RAIZ | `be0bf6863` | `app/docs/BACKLOG.md:2115` |
| ESPURIAS-VAGA-2 | `335650292` | `app/docs/BACKLOG.md:2779` |
| O62 | `335650292` | `app/docs/BACKLOG.md:1516`, `:2779` |
| DIA-SEM-TRABALHO-PORTA-L1-PELA-HE, também DSTL1 no comboio | `335650292` | `app/docs/BACKLOG.md:2213` · `app/docs/RELATO.md:2627` |
| DST-L2-JZ1 | `1c4e50fce`, `c5ea4e5d7` | `app/docs/BACKLOG.md:2348` |
| E3-RESTO-R3, R3 c17 no anexo de 15/11 | `d401e7010`, `73b5207ef` | `app/docs/BACKLOG.md:772`, `:2006`, `:2421` |
| JANELA-NAO-SEGURA-POUSO | `ac431c506` | `app/docs/BACKLOG.md:758` |
| O168, O168-JUIZ-DO-VEREDITO no anexo | `d33c0a899` | `app/docs/BACKLOG.md:1591`, `:2565` · `app/docs/RELATO.md:15592` |
| HJ-090 | `31fd9faf9`, `149d43e86` | `app/docs/BACKLOG.md:2250` |
| TIPO-NA-FONTE | `4533b5ae6` | `app/docs/BACKLOG.md:2066` |
| E4-CALENDARIO-L1 | `c960973b1`, `cc0dd4df8` | `app/docs/BACKLOG.md:984` |
| NOREVERSE-UI-NO-CORE | `499b250b5` | `app/docs/BACKLOG.md:1096` |
| CODS-DO-ATO | `97b43098e` | `app/docs/BACKLOG.md:1086` |
| GRADE-FOLGA-JUIZ | `6f583cbc2` | `app/docs/BACKLOG.md:972` |
| V3-DOBRA-SEM-NOTURNA | `424632fd1` | `app/docs/BACKLOG.md:1019` |
| V3-P5-PRORROGACAO-POR-INTERVALO | `16c27de8c` | `app/docs/BACKLOG.md:1110` |
| O261-E-F1C4-LEN-VIVOS | `f9b89feaa` | `app/docs/BACKLOG.md:1034` |
| REPROVA-E-DESENHO | `e1ed614dc` | `app/docs/BACKLOG.md:957` |
| REPROVA-E-DESENHO-CODEX | `e1ed614dc` | `app/docs/BACKLOG.md:958` |
| LEI-AKITA-UNIVERSO-DO-PUSH, abreviada no comboio | `5693e4622` | `app/docs/BACKLOG.md:1122` · `app/docs/RELATO.md:8397`, `:8440` |
| CLAUDE-MD-RACIONAL | `5693e4622` | `app/docs/BACKLOG.md:1105` |
| PENDENCIA-SEM-JUIZ-3 | `511b6cada` | `app/docs/BACKLOG.md:908` |
| VIVA-DELEGA-AO-JUIZ | `051c3370d` | `app/docs/BACKLOG.md:1688` |
| BO-B-DIAPAGO-SE-CONTRADIZ | `02bcfd971` | `app/docs/BACKLOG.md:1671` · `app/docs/RELATO.md:11224` |
| O137 | `aa6d4ba7c`, `8fddf8874` | `app/docs/BACKLOG.md:1559` |
| ESCRITOR-UNICO-DE-CHAMADO | `4fdca7bfc`, `f7c6a62a0`, `9ffa5e681` | `app/docs/BACKLOG.md:837` |
| BUG-DIA-SEM-SAIDA, também DIA-SEM-SAIDA | `fd58a37db`, `3c6dab5dc`, `d9e386849` | `app/docs/BACKLOG.md:1666` |
| C7-DISPUTA-FECHA-POR-UM-JUIZ, C7 nos assuntos de 22/10 | `68a66c0be`, `10ecf54b5`, `c5b8c7ac2` | `app/docs/BACKLOG.md:1665` · `app/docs/RELATO.md:11510`, `:11530` |
| O40, correspondente a K8 | `8c3035bc9` | `app/docs/BACKLOG.md:1484` · `anexo_pousos.txt:166` |

### (c) Obra do commit sem linha própria no bloco OBRAS — 31 [nao verificado]

A ausência é no mapa produzido por `_linhas_obras()` para o bloco inteiro. A referência por item identifica a entrada do anexo. `bin/rc_sem_colher.py:523–536` · `app/docs/BACKLOG.md:714`, `:2828`

| Obra | Hash(es) e fonte |
|---|---|
| N-PELA-MEDIDA | `4c9321cdc` · `anexo_pousos.txt:32` |
| CRON-15-PRAZO-0412 | `93e305860` · `anexo_pousos.txt:42` |
| AGENTE-NO-MODELO-NA-FONTE | `78cb8aee4` · `anexo_pousos.txt:47` |
| BATERIA-4O-PARAMETRO | `558de6bd4` · `anexo_pousos.txt:55` |
| PONTA-PEQUENA-NA-BORDA | `71efa33d7`, `b8f12a692` · `anexo_pousos.txt:64–65` · `app/docs/RELATO.md:2869` |
| E4C-F5 | `ce4a9887e` · `anexo_pousos.txt:70` · `app/docs/BACKLOG.md:2119` |
| B1-30-CONSTRUTOR | `f82d53543` · `anexo_pousos.txt:72` |
| FERIADO-P4-MINIMO-V2-2211-1105 | `df7cd9d29` · `anexo_pousos.txt:76` |
| HJ-091 | `8376da7aa`, `0389cf649` · `anexo_pousos.txt:82`, `:87` |
| RMDIR-COM-GUARDA | `8dbe7db20` · `anexo_pousos.txt:83` |
| [nome]-ANDAM-JUNTO | `2b0f888d5` · `anexo_pousos.txt:85` · correspondência em `app/docs/BACKLOG.md:785` e `app/docs/RELATO.md:6343` |
| CAL09 | `9990a5d2f` · `anexo_pousos.txt:86` · fila do opus em `app/docs/BACKLOG.md:787` |
| BUG-CADASTRO-C5E | `691269ce2` · `anexo_pousos.txt:92` |
| TRANCA-VIVAS-08 | `78994522d` · `anexo_pousos.txt:93` |
| AUDITORIA | `0a747193e` · `anexo_pousos.txt:95` |
| CRON-15-NOMEADOS | `ab85e7367` · `anexo_pousos.txt:96` |
| O261-E-F2 | `a8709a532` · `anexo_pousos.txt:104` |
| CLAUDE-MD-NO-RELATO | `e0bdbc8e9` · `anexo_pousos.txt:108` |
| K6 parcial | `5dee1afda` · `anexo_pousos.txt:117` · registrado na linha conjunta `app/docs/BACKLOG.md:1676` |
| FLUXO 2, M1–M4 | `8730e310d`, `abc33bca4`, `7a1b0c346`, `ea035793c` · `anexo_pousos.txt:121–122`, `:124`, `:127` |
| CALENDARIO-MOSTRA-O-CARRO | `4bd622f74` · `anexo_pousos.txt:123` |
| BUG-CONCORDE-SEM-ENTRADA | `c97dc2051`, `6b3ef750c` · `anexo_pousos.txt:128–129` |
| VARREDURA balde 2 | `b8dab2a77` · `anexo_pousos.txt:130` |
| ORDEM-REGEN | `6033ff192` · `anexo_pousos.txt:132` |
| VARREDURA classe B | `f3459f8f8`, `8341d5391`, `50fdebbb5`, `88c074487`, `aa36219d7`, `6f189ffce` · `anexo_pousos.txt:134`, `:138`, `:140–141`, `:147–148` |
| BO-RESOLVER-DIA-MUDO, produto e instrumento da mesma raia | `c40813656`, `9fe8d7e98` · `anexo_pousos.txt:136–137` · `app/docs/RELATO.md:11262`, `:11270–11271` |
| VARREDURA balde 1 | `af5051f46`, `2c75650be` · `anexo_pousos.txt:145–146` |
| VARREDURA classe A | `3c101c231`, `da8654924` · `anexo_pousos.txt:149–150` |
| Retrato (b) | `68a66c0be` · `anexo_pousos.txt:159` · `app/docs/RELATO.md:11508` |
| Escala E2 | `c5b8c7ac2` · `anexo_pousos.txt:161` · registrado na linha conjunta `app/docs/BACKLOG.md:1676` |
| K5 | `8c3035bc9` · `anexo_pousos.txt:166` · `app/docs/RELATO.md:15260` |

## 2. Quem lê a marca no BACKLOG

| Leitor | O que faz com a marca |
|---|---|
| `bin/rc_sem_colher.py:466`, `:485`, `:545`, `:643`, `:674–685` | Em `paradas`, usa o fechamento para julgar a trava. Em `cabecas`, pula fechadas para escolher a primeira obra de cada raia que pode entrar em `OBRA OCIOSA`. Em `frescor_raias`, recebe do hook o veredito do ponteiro em duas leituras, árvore e HEAD, para validar o carimbo de RAIAS. |
| `bin/hook_stop_fila1.py:175`, `:187`, `:281`, `:306`, `:397`, `:428`, `:1723–1738`, `:1841–1849` | Aplica o predicado ao ponteiro da ORDEM VIVA e à fila andável. Usa o resultado para desconsiderar `PAREI` de item parado, tirar fechadas da lista de travas e compor o aviso de fila 1 no Stop. |
| `bin/handoff_sessao.sh:71–87`, `:139–142`, `:190–193`, `:235–238`, `:311–319`, `:333–339` | Usa o hook para publicar topo, item em curso, efeito do `PAREI`, lista travada e próximo passo. Chama `_item_fechado` também para filtrar os avais abertos do dia e as linhas abertas da raia do Contrato 20. |
| `bin/disjuntor.py:2824–2835`, `:2868–2869`, `:2935–2943`, `:3876–3885` | Lê os andáveis pelo hook. Usa essa fila para identificar a obra pelo caminho da cópia e decidir se exige censo antes da vaga, nas vias Agent e `--censo`. |
| `bin/backlog_estado.py:56–69` | Consulta o hook antes e depois da troca de estado. Imprime `FECHADO`, `PARADO` e a mudança do veredito da fila. |
| `bin/interrompidas_estado.py:89–106`, `:121–137` · `bin/gerar_estado.py:237–245` | Marca uma interrompida elegível como `VOLTOU: a obra FECHOU` e a retira das contagens de abertas e atrasadas. `gerar_estado.py` publica as linhas e as contagens devolvidas pelo medidor. |

A busca estática encontrou esses leitores operacionais em `bin/`. Em `app/`, os acessos executáveis ao BACKLOG encontrados foram os selos de existência da linha do CRON-15 e do padrão da FIO-E0-V4-E4B. Ambos verificam conteúdo específico da linha. `app/core/tests/test_marca_cron15.py:93–95` · `app/chamados/tests/e4b_c4_verificar.py:208–215`

Há três leituras paralelas de **outros** estados do BACKLOG. `gerar_backlog_topo.py` filtra obras `O<n>` por `FEITO` e `NO AR`. `fabricante_alvo.py` filtra candidatos por `livre` e, no escalonamento, exclui estados com `no ar`, `feito` ou `fechad`. `alarme_sessao_ociosa.py` conta sua fila por `☑`, `FEITO` e `FECHAD`; o uso de `_ESTADO_TERMINAL` ali ocorre sobre o topo do RELATO. `bin/gerar_backlog_topo.py:6`, `:19–31` · `bin/fabricante_alvo.py:255–280` · `bin/alarme_sessao_ociosa.py:89–116`, `:119–145`

Os selos de host exercitam a marca em fixtures para o Stop, `OBRA PARADA`, cabeça de raia e frescor da ORDEM VIVA. Foram lidos em código. `bin/tests/test_hook_stop_borda.sh:133–155` · `bin/tests/test_rc_sem_colher_trava_vencida.sh:117–131` · `bin/tests/test_rc_sem_colher.sh:405–419`, `:1175`, `:1262` · `bin/tests/test_raias_viva.sh:55–84`

## 05/12 18:38 · sessao d76d8b87379a · UI-RESCISAO · leitura · origem=Code

RESUMO: achado | proximo: repetir os dois smokes com stdout e stderr completos | onde: app/core/tests/smoke_feriado_chromium.js:58  
leis lidas: LEI-AKITA 5 (RED evidenciado, CLAUDE.md:22), LEI-AKITA 8 (medição na fonte, CLAUDE.md:29) e LEI-SO-QUANDO-NOVA (CLAUDE.md:180).

### `test_salvar_atestado_como_falta_retira_linha_do_filtro_abona`

**(a) nao toca.** Conferi as rotas de lista, painel e edição (`app/ponto/urls.py:53`, `:72`, `:78`), as views de filtro, painel e gravação (`app/ponto/views.py:2324`, `:2111`, `:2978`) e os templates de lista, formulário e casca (`app/templates/ponto/ausencias.html:1`, `:246`, `app/templates/ponto/partials/painel_ausencia.html:148`, `app/templates/base.html:399`). O GET do smoke renderiza a lista de ausências. A chamada de `calendario.py` a `folha_manda` pertence ao GET do calendário (`app/core/tests/test_smoke_clique_ausencia_efeito.py:115`, `:144`, `app/colaboradores/views.py:2020`, `app/colaboradores/services/calendario.py:722`).

**(b) INSTRUMENTO.** O POST Django já havia passado pelas checagens de HTTP 204 e de gravação como `falta` aprovada. O driver reportou `Invalid InterceptionId.` com `pronto=False`, ainda aguardando o GET. A falha ocorreu na checagem de `motivo`, antes da asserção de retirada da linha do filtro (`app/core/tests/test_smoke_clique_ausencia_efeito.py:138`, `:168`, `:186`, `app/core/tests/smoke_feriado_chromium.js:51`, `:58`, `falhas.txt:8099`). Qual requisição recebeu o ID inválido e o estado da tela após a recarga ficam [nao verificado].

### `test_MORDE_gatilho_ausente`

**(a) Toca.** O GET de calendário do teste chama `contexto_calendario`, que no caminho padrão consulta `folha_manda`. O `anexo.diff` muda a assinatura, a leitura do dia civil e o cálculo do fim do recorte nesse caminho (`app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:633`, `app/colaboradores/views.py:2020`, `app/colaboradores/services/calendario.py:698`, `:722`, hunks `app/relatorios/cartao_pela_celula.py:289`, `:313`, `:380`). O anexo não tem hunks nas URLs e views da ficha, do calendário e do painel, nem nos templates da ficha, da grade, do gatilho e de `base.html` (`app/colaboradores/urls.py:23`, `:48`, `app/colaboradores/views.py:492`, `:1029`, `:2040`, `app/templates/colaboradores/detalhe.html:1`, `app/templates/colaboradores/partials/_calendario_grade.html:97`, `app/templates/ponto/partials/_feriado_vira_trabalho.html:7`, `app/templates/base.html:409`).

**(b) INSTRUMENTO.** A falha registrada é a saída `1` do Node na checagem de `_mede`. A asserção que deveria reconhecer `Gatilho ausente no calendário` só roda depois que `_mede` retorna (`falhas.txt:8140`, `:8152`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:305`, `:574`, `:764`). A causa exata da saída e o resultado da sonda do mutante ficam [nao verificado].

A triagem foi estática. Os smokes escrevem arquivos temporários durante a execução (`app/core/tests/test_smoke_clique_ausencia_efeito.py:152`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:562`). O diff exato usado na `tri_c1w` fica [nao verificado].

## 05/12 18:37 · sessao da941c5b824c · - · - · origem=Ronald (tmux)

- O selo do app em memória passou. O mutante `if False` em `api/views.py:1387` falhou na asserção do card aberto, sem erro de fixture. `api/tests/test_espelho_app_aberto_publicado_sem_banco.py:65`
- Quatro selos de calendário passaram com a importação pendente de `leitor_celula` suprida em memória. Apagar o recorte HE, retirar a carga compartilhada da grade ou zerar os abertos publicados matou o respectivo mutante por asserção. `ponto/tests/test_razao_sobra_c11_sem_banco.py:73`, `:110`, `:370`, `:400`
- As fixtures antigas do mensal e da carga isolada precisam de atualização fora dos nove caminhos ou de testemunhas equivalentes dentro deles. A primeira devolve lista em vez de queryset. A segunda omite o carregador canônico exigido pela main. `ponto/tests/test_razao_sobra_fechamento.py:87`, `ponto/services/fechamento.py:812`, `ponto/tests/test_razao_sobra_c11_sem_banco.py:130`, `:141`
- A suíte Django e os testes ORM ficaram [não verificado]. O ambiente local apresentou apenas o namespace Django, sem `django.template`, e o import de `freezegun` falhou. `requirements.txt:43` [nao verificado]

## 05/12 18:36 · sessao 74284553f1b8 · CUSTO-DE-COORDENACAO-PROXIMO-DONO · censo · origem=Code

RESUMO: achado 10 | proximo: colher o censo | onde: app/docs/BACKLOG.md:2372  
leis lidas: LEI-AKITA 2 e 8 (`CLAUDE.md:14`, `CLAUDE.md:29`), L-096 (`app/docs/LEIS.md:114`) e PROXIMO-DONO (`app/docs/BACKLOG.md:2372`, `app/docs/PROMPTS.md:3545`).

| Pedido | Resultado no corte de 05/12/2026 às 18:30 (−03) |
|---|---|
| **(a) Obras vivas no anexo** | **58 confirmadas**. A pasta `[nome]-NA-IMPRESSAO` tem uma candidata viva no BACKLOG, mas o nome raspado deixa o vínculo [nao verificado]. Se casar, são **59**. `anexo_mtimes.tsv:7`, `app/docs/BACKLOG.md:2812` |
| **(b) `PROXIMO.md` mais velho que o último `r.rc`** | **10**. A pasta com vínculo incerto tem `PROXIMO.md` posterior ao `r.rc`, então o total permanece **10**. `anexo_mtimes.tsv:7`, `anexo_mtimes.tsv:17` a `anexo_mtimes.tsv:82` |
| **(c) Obras vivas sem `PROXIMO.md` no anexo** | **1.606** linhas vivas sem pasta confirmada, de **1.664** linhas vivas. Se o vínculo raspado for confirmado, ficam **1.605**. A ausência em produção é [nao verificado]. `app/docs/BACKLOG.md:714`, `app/docs/BACKLOG.md:2828`, `anexo_mtimes.tsv:1` a `anexo_mtimes.tsv:86` |
| **(d) Pastas sem obra correspondente no BACKLOG** | Das **86** pastas, **6** ficaram sem linha própria no arquivo inteiro e **1** ficou com vínculo [nao verificado] por causa da raspagem. No bloco OBRAS, há **7** sem linha, pois `CLAUDE-MD-ENXUTO-2` aparece fora dele. `app/docs/BACKLOG.md:2828`, `app/docs/BACKLOG.md:3189`, `anexo_mtimes.tsv:1` a `anexo_mtimes.tsv:86` |

**Regra do censo.** Contei cada linha de obra entre os marcadores em linhas próprias. Para fechamento, apliquei `_item_fechado`, que lê `celulas[3]` e reconhece `FECHADA`, `POUSADA`, `SUPERADA`, `RESPONDIDA`, seus masculinos e `NO AR` no início da célula, além de `~~` na descrição ou no estado. Também excluí congeladas e registros com instrução explícita de não construir. Para as linhas com estado deslocado, aceitei o marcador terminal no início da célula seguinte ou logo após data e hora. Título riscado ou marcado como substituído também saiu da conta. Espera, fila 2 e `PAREI` por si só preservaram a classificação da obra neste censo. `bin/hook_stop_fila1.py:65`, `bin/hook_stop_fila1.py:102`, `bin/hook_stop_fila1.py:156`, `bin/hook_stop_fila1.py:175`, `bin/hook_stop_fila1.py:187`, `app/docs/BACKLOG.md:1262`, `app/docs/BACKLOG.md:1797`, `app/docs/BACKLOG.md:2008`

`GRADE-FONTE-EM-DADOS` entrou pelo descongelamento explícito de 05/12 na própria linha. `SITUACAO-LEITOR-CRU` saiu pelo estado `03/12 19:55: POUSADA`. `DIA-DA-BATIDA-JUIZ-UNICO` entrou pelo estado no bloco OBRAS. O RELATO da cópia registra o pouso às 18:25. `app/docs/BACKLOG.md:2323`, `app/docs/BACKLOG.md:739`, `app/docs/BACKLOG.md:1898`, `app/docs/RELATO.md:56`

**Obras com `mtime(PROXIMO.md) < mtime(r.rc)`**

A idade é o tempo entre o mtime do `PROXIMO.md` e o corte, em minutos. O caminho do `r.rc` é relativo a `logs/<obra>/` e o horário está em UTC−03. `app/docs/PROMPTS.md:3545`, `anexo_mtimes.tsv:1` a `anexo_mtimes.tsv:86`

| Obra | Idade (min) | Último `r.rc` | Horário (−03) | Fonte |
|---|---:|---|---|---|
| `RAIZ-DA-DISPUTA-17-SEM-PORTA` | 9.111,90 | `pouso/inteira/r.rc` | 29/11 18:51:23 | `app/docs/BACKLOG.md:2129`, `anexo_mtimes.tsv:63` |
| `TELA-DIZ-TIPO-DO-TOQUE` | 7.412,73 | `tipo17/pouso/r.rc` | 30/11 15:37:33 | `app/docs/BACKLOG.md:2539`, `anexo_mtimes.tsv:77` |
| `CUSTO-DE-COORDENACAO` | 4.297,07 | `deploy_ba5074c/r.rc` | 02/12 22:37:06 | `app/docs/BACKLOG.md:2366`, `anexo_mtimes.tsv:20` |
| `INSTRUMENTO-SO-COM-EFEITO` | 2.937,33 | `pouso4/r.rc` | 03/12 18:10:38 | `app/docs/BACKLOG.md:2293`, `anexo_mtimes.tsv:42` |
| `TELA-VOLTA-AO-CONTEXTO` | 2.379,53 | `pouso_pc2/r.rc` | 04/12 06:01:22 | `app/docs/BACKLOG.md:2797`, `anexo_mtimes.tsv:79` |
| `OS6-BOTAO-DO-DIA` | 224,98 | `inteira_c18/r.rc` | 05/12 18:16:39 | `app/docs/BACKLOG.md:2326`, `anexo_mtimes.tsv:55` |
| `CRON-NAO-CABE-SOMBRA-87-MIN` | 196,83 | `c7u/r.rc` | 05/12 18:17:04 | `app/docs/BACKLOG.md:869`, `anexo_mtimes.tsv:17` |
| `GRADE-FONTE-EM-DADOS` | 31,37 | `pouso_c24/r.rc` | 05/12 18:00:19 | `app/docs/BACKLOG.md:2323`, `anexo_mtimes.tsv:41` |
| `UI-RESCISAO` | 22,43 | `tri_c1w/r.rc` | 05/12 18:23:35 | `app/docs/BACKLOG.md:1509`, `anexo_mtimes.tsv:82` |
| `DIA-DA-BATIDA-JUIZ-UNICO` | 13,08 | `pouso_f35/r.rc` | 05/12 18:24:01 | `app/docs/BACKLOG.md:1898`, `anexo_mtimes.tsv:22` |

No cruzamento, aceitei os vínculos documentados de `RAZAO-DA-SOBRA`, `TURNO-ABERTO-CLASSE`, `ORFAS-FOLHA-E-ALARME` e `WRAPPER-N-VAGAS`. As seis pastas sem linha própria foram `BO-[nome]-719`, `CODEX-FAZ-TUDO-WRAPPER`, `FLAKE-SMOKE-CHROMIUM`, `PUSH-0412`, `RITO-DOIS-NIVEIS` e `TRIAGEM-DAS-PENDURADAS`. Esta última é a linha do anexo com `ULTIMO_RC` vazio. `app/docs/BACKLOG.md:2008`, `app/docs/BACKLOG.md:2138`, `app/docs/BACKLOG.md:2194`, `app/docs/BACKLOG.md:2197`, `app/docs/PROMPTS.md:3141`, `anexo_mtimes.tsv:4`, `anexo_mtimes.tsv:13`, `anexo_mtimes.tsv:40`, `anexo_mtimes.tsv:60`, `anexo_mtimes.tsv:71`, `anexo_mtimes.tsv:80`

## 05/12 18:36 · sessao 0714b5fd5851 · - · - · origem=Ronald (tmux)

A margem civil da obra conflita com o recálculo pelos dias julgados na main. Uma saída noturna pode pertencer apenas à competência anterior, e uma correção pode afetar competências fora da margem. A sugestão enviada mantém os dias julgados e incorpora apenas as datas de células que efetivamente compartilharam o evento da batida. [ponto/tests/test_juiz_unico_eventos.py:305] [ponto/tests/test_juiz_unico_eventos.py:357] [ponto/tests/test_juiz_unico_eventos.py:409] [ponto/portas/celula.py:1061]

Quatro testes do mensal passaram sem banco com o dublê ajustado em memória para aceitar `select_related`. O mutante da contagem bruta falhou com `2 != 1`, e o mutante sem publicação da Pauta DP falhou com `0 != 1`. A execução direta continua bloqueada pelo dublê fora dos nove arquivos. [ponto/services/fechamento.py:812] [ponto/tests/test_razao_sobra_fechamento.py:79] [ponto/tests/test_razao_sobra_fechamento.py:124] [ponto/tests/test_razao_sobra_fechamento.py:155] [nao verificado]

_10735 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
