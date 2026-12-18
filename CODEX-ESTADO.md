# CODEX-ESTADO

> Ultima resposta processada: **17/12/2026 23:17** · publicado em **17/12/2026 23:18** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 17/12 23:17 · sessao 90b11c9bbd6c · UI-SETAS-CLASSE · verificador · origem=Code

RESUMO: bloqueia 1 | fila 6 | proximo: completar a prova da heranca nas setas sem empresa | onde: app/templates/ponto/fechamento.html:39

## BLOQUEIO

1. **A herança da origem nas setas de competência ainda tem um ramo sem prova.** O teste troca competência com empresa selecionada. O caso de todas as empresas confere a volta imediata do Retrato, sem trocar competência. Um mutante que retire `herdar=True` exclusivamente das linhas 39 ou 40 perderá a origem nesse percurso, sem atingir as asserções atuais. Falta percorrer ambas as setas sem empresa e seguir a volta. Resultado integrado desse mutante [nao verificado]. `app/templates/ponto/fechamento.html:35-40`, `app/folha/tests/test_volta_do_fechamento.py:164`, `app/folha/tests/test_volta_do_fechamento.py:250`

O primeiro bloqueio da s9 está curado. O segundo avançou com as provas do trio do POST e os mutantes descritos, mas permanece incompleto pelo ramo acima. `app/core/respostas.py:115`, `app/folha/tests/test_volta_do_fechamento.py:116`

## 1. Redução e restos

A redução determinada no x_4 foi cumprida no código.

- `_selecao_competencia`, `periodo_escolhido` e o contexto de pré-seleção das duas telas desapareceram. `app/folha/views.py:86`, `app/folha/views.py:433`, `app/templates/folha/index.html:19`
- `origem_fechamento` permanece legitimamente no Retrato, com escritor e leitor. `app/folha/views_retrato.py:343`, `app/templates/folha/_retrato_barra.html:93`
- O `empresa_id` conferido no teste pertence ao Fechamento. O trio da Prévia pertence à ida e ao formulário do TXT. Os filtros já presentes na URL do pai são preservados na volta. `app/folha/tests/test_volta_do_fechamento.py:204`, `app/folha/tests/test_volta_do_fechamento.py:208`, `app/folha/tests/test_volta_do_fechamento.py:271`
- A lista legada do DP ficou fora do diff. A rota efetivamente utilizada renderiza `matriz_dp.html`. `app/holerite/views.py:95`

## 2. Folha, Exportar e TXT

**Equivalência com a main do x_1 confirmada por leitura estática**, considerando 25/12/2026.

| GET de entrada | Empresa inicial | Mês/ano inicial |
|---|---|---|
| Vazio | Vazia | 12/2026 |
| Só empresa | Vazia | 12/2026 |
| Só mês ou só ano | Vazia | 12/2026 |
| Empresa e metade do período | Vazia | 12/2026 |
| Par completo, com ou sem empresa | Vazia | 12/2026 |
| Empresa inválida | Vazia | 12/2026 |

As duas views ignoram o GET para o preenchimento inicial. Os templates consomem o mês e ano civis. `app/folha/views.py:92`, `app/folha/views.py:444`, `app/templates/folha/index.html:75`, `app/templates/folha/exportar.html:26`

O formulário da Folha conserva o trio dos seletores. A Prévia conserva os três campos ocultos derivados do GET efetivamente recebido. Para um mesmo POST, permanecem os saneadores, a recusa de campos inválidos, a consulta da empresa e o portão de exportação. `app/templates/folha/index.html:76`, `app/folha/views.py:306`, `app/folha/views.py:419`, `app/folha/views.py:104`

A s10 passou a conferir os valores dentro dos formulários por cardinalidade. A geração efetiva do TXT em produção fica [nao verificado]. `app/folha/tests/test_volta_do_fechamento.py:116`, `app/folha/tests/test_volta_do_fechamento.py:204`

## 3. Folha → Fechamento → Folha

Em 25/12/2026, com E representando uma empresa visível, a tabela resulta da leitura do atalho e do juiz da competência. Toda ida leva o envelope com destino `/folha/`. `app/templates/folha/index.html:17`, `app/templates/folha/index.html:38`, `app/ponto/views.py:1128`, `app/ponto/janelas.py:36`

| Entrada ou ação | Ida sem JS | Ida com JS | Volta |
|---|---|---|---|
| Qualquer GET da tabela anterior, sem alterar seletores | 01/2027 | 01/2027 | Folha limpa |
| Escolhe E | 01/2027 | E, 12/2026 | Folha limpa |
| Altera período com E | 01/2027 | E, 08/2025 | Folha limpa |
| Limpa E | 01/2027 | 01/2027 | Folha limpa |
| Altera período sem E | 01/2027 | 01/2027 | Folha limpa |
| Reescolhe E | 01/2027 | E, 07/2024 | Folha limpa |

A volta limpa significa empresa vazia e período civil 12/2026. A sequência JS agora inclui a reescolha e confere a seta e a página reaberta em cada etapa. Sem JS, o servidor fornece sempre o mesmo `href` inicial. `app/core/tests/test_setas_voltar_origem.py:149`, `app/core/tests/test_setas_voltar_origem.py:207`, `app/core/tests/test_setas_voltar_origem.py:226`

## 4. Juiz do destino

**O defeito funcional da s9 está curado.** A checagem alcança a query efetiva depois da mescla e o caminho sem mescla. O padrão devolvido também passa pela mesma condição. `app/core/respostas.py:93-119`

| Último `partial` efetivo | Resultado |
|---|---|
| Ausente ou vazio | Preserva destino |
| `0`, `1` ou outro texto preenchido | Usa padrão permitido |
| Padrão também com valor preenchido | `/` |
| Repetido | Decide pelo último valor |

A precedência de `filtros` sobre a query original coincide com o consumo da Busca. As chamadas sem `recusar_fragmento` conservam o retorno cedo e a mescla da main. `app/core/respostas.py:73`, `app/core/respostas.py:94`, `app/core/respostas.py:100`, `app/holerite/views.py:1136`

Destino externo direto é recusado pelo juiz existente. Autorretorno interno continua possível no juiz genérico. O mapa do Holerite exclui o próprio visualizador. Laço automático nos percursos fornecidos [nao verificado]. `app/core/respostas.py:51`, `app/holerite/views.py:1345`

## 5. Holerite por perfil

| Perfil admitido | Destinos acessíveis |
|---|---|
| Titular sem `ver_folha` | Meus |
| Titular com `ver_folha` | Meus, Matriz, Busca inteira |
| Gestor sem cadastro de colaborador | Matriz, Busca inteira |
| Gestor com cadastro de colaborador | Meus, Matriz, Busca inteira |

As condições do mapa correspondem às guardas das três views. A abertura sem titularidade e sem `ver_folha` recebe 404. A origem inválida cai em Meus para documento próprio e Matriz para documento alheio. `app/holerite/views.py:51`, `app/holerite/views.py:1110`, `app/holerite/views.py:1218`, `app/holerite/views.py:1236`, `app/holerite/views.py:1340`

Busca inteira, busca parcial e célula têm provas de `href` de volta. Há provas adicionais que seguem os destinos, conferem filtros, permissões e a casca app simulada. Aparelho real [nao verificado]. `app/core/tests/test_setas_voltar_origem.py:326`, `app/core/tests/test_setas_voltar_origem.py:354`, `app/core/tests/test_setas_voltar_origem.py:397`, `app/core/tests/test_setas_voltar_origem.py:421`

## 6. Asserções, REDs e mutantes

| Percurso | Asserção que acusa a perda |
|---|---|
| Padrão com fragmento | Igualdade com `/` ou padrão inteiro. `app/core/tests/test_destino_volta.py:47` |
| Folha sem JS e com JS | Envelope, competência, seta e reabertura. `app/core/tests/test_setas_voltar_origem.py:149`, `:226` |
| Histórico | Destino, HTTP 200 e template por permissão. `app/core/tests/test_setas_voltar_origem.py:237` |
| Inteligência, alerta e tabela | URL filtrada exata em cada subcaso. `app/core/tests/test_setas_voltar_origem.py:266`, `:281` |
| Retrato inteiro e OOB | Volta ao template inteiro e filtros exatos. `app/folha/tests/test_volta_do_fechamento.py:148`, `:164` |
| Prévia e Raio-X | Trio na ida e URL do pai na volta. `app/folha/tests/test_volta_do_fechamento.py:195`, `:219`, `:227` |
| Holerite | `href` exato, acesso ao destino e `partial` efetivo. `app/core/tests/test_setas_voltar_origem.py:310`, `:372` |

O x_9 fornecido registra 3.440 testes verdes e quatro falhas no teste do padrão. A causa detalhada dessas falhas, a execução dos demais mutantes do x_7 e a vinculação da suíte ao hash solicitado ficam [nao verificado]. [nao verificado]

**Mutantes adicionais que faltam conferir:**

- Retirar herança de cada seta exclusivamente no ramo sem empresa. É o bloqueio acima. `app/templates/ponto/fechamento.html:39`
- Acrescentar um campo de texto com `name="mes"` ao formulário do TXT. O leitor novo captura somente `select` e `input hidden`, permitindo que esse controle adicional escape da comparação de cardinalidade. `app/folha/tests/test_volta_do_fechamento.py:36`, `app/folha/tests/test_volta_do_fechamento.py:116`
- Acrescentar um segundo atalho ao Fechamento, com outro rótulo, apenas no parcial do Retrato. A contagem de rotas renderizadas cobre a página inicial. O parcial verifica o atalho por rótulo. `app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:369`, `app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:374`

**Houve estreitamento além da pré-seleção.** O leitor estrutural O48 passou de rota para rótulo. A checagem renderizada compensa essa mudança no caso completo exercitado. No parcial falta a contagem equivalente. `app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:94`, `:219`, `:369`, `:374`

A caracterização dos seletores civis deve passar também na main. O selo de includes e o leitor de PDF têm contraexemplos próprios. `app/folha/tests/test_volta_do_fechamento.py:125`, `app/core/tests/test_setas_voltar_origem.py:48`, `app/holerite/tests/test_selo_ha_download_attachment.py:77`

## 7. Classes de regressão e leis de UI

- **Juiz duplicado.** A validação de destino continua concentrada em `destino_volta`. O Holerite consome o juiz e declara as permissões dos destinos. `app/core/respostas.py:80`, `app/holerite/views.py:1345`
- **Derivação paralela.** O Retrato reutiliza a mesma query do recorte para PDF, Raio-X e volta. A Folha reutiliza os valores dos seletores. `app/folha/views_retrato.py:321`, `app/templates/folha/index.html:25`
- **Relógio.** As duas views passaram a ler o instante civil uma vez cada, na borda. `app/folha/views.py:92`, `app/folha/views.py:444`
- **Selo sem mordida.** Existe a lacuna concreta descrita no bloqueio. `app/folha/tests/test_volta_do_fechamento.py:250`
- **Leis de UI.** Os PDFs tocados continuam consumindo o componente único de L9. A Busca repete a leitura de `partial` no template e na view, com semântica coincidente. Outra violação nova de L2 demonstrada [nao verificado]. `app/templates/holerite/_busca_resultado.html:7`, `:29`, `app/holerite/views.py:1136`, `app/templates/holerite/_celula_lista.html:148`

## FILA

1. Ausência de `Referer` válido cai no padrão Folha ou Matriz. `app/core/respostas.py:82`, `app/templates/holerite/_celula_lista.html:11`
2. O formulário Filtrar do Fechamento perde o envelope. `app/templates/ponto/fechamento.html:48`
3. L4 na exportação legada. Gerar TXT e Exportar aparecem para perfil de consulta. Exportar mantém a volta para Rubricas. `app/templates/folha/index.html:120`, `app/templates/ponto/fechamento.html:86`, `app/templates/folha/exportar.html:6`
4. Inteligência mantém interpolação de células em HTML, filtro de fim do período e permissão de Detalhe separada. `app/templates/inteligencia/index.html:255`, `:315`, `app/colaboradores/views.py:502`
5. Holerite recompõe a página pai. A reabertura do drawer, o PDF legado de Meus e os emojis permanecem na fila. `app/templates/holerite/matriz_dp.html:29`, `app/templates/holerite/meus.html:22`, `app/templates/folha/index.html:21`
6. K8 permanece aberto. A escolha manual da empresa envia o período civil exibido, conforme a main. `app/core/juizes.py:837`, `app/folha/views.py:92`, `app/templates/folha/index.html:38`

**Identidade e limite da verificação.** Os 18 hashes de conteúdo dos arquivos alterados coincidem com os identificadores finais do x_1. A identidade Git do commit fica [nao verificado]. A verificação foi em somente leitura. Três janelas de leitura excederam aproximadamente 120 linhas, em `app/folha/tests/test_volta_do_fechamento.py:1`, `:143` e `app/core/tests/test_setas_voltar_origem.py:100`.

## 17/12 23:14 · sessao 63d8aea2a50f · PORTA-DO-EXPORT-SEM-BECO · construtor · origem=Code

RESUMO: verde 42 (local) | proximo: Code certificar RED e VOLTA | onde: app/ponto/tests/test_resolver_passa_na_frente.py:476

**Causa confirmada.** O parâmetro `apos_lavra` provocava um `TypeError` nas duas chamadas, deixando a lista vazia. `app/ponto/registro_batida.py:262-264`.

**Cura:** o dublê aceita o parâmetro nomeado e verifica a entrega de `relavrar_colaborador` nas duas batidas. Todas as asserções anteriores foram preservadas. A fronteira de importação também foi dublada para garantir o isolamento do teste. `app/ponto/tests/test_resolver_passa_na_frente.py:457-479`.

**RED-CERTO:** removi em memória `apos_lavra=relavrar_colaborador` da chamada. O teste falhou na nova asserção, recebendo `[None, None]`. `app/ponto/tests/test_resolver_passa_na_frente.py:476`.

**Censo:** nenhum outro dublê com a mesma assinatura antiga encontrado. Os vizinhos usam `Mock` ou já aceitam `apos_lavra`. `app/ponto/tests/test_resolver_f1a.py:79,268`, `app/ponto/tests/test_e4b_c5_sem_banco.py:990`, `app/ponto/tests/test_feriado_l097_c11.py:376`.

**FILA:** sim, em produção o `TypeError` também é engolido perante o chamador. Há emissão de `warning` com `exc_info=True`. Ocorrência efetiva em produção [nao verificado]. `app/ponto/registro_batida.py:244-251`.

Diagnóstico local com 42 testes aprovados. VOLTA pós-cura [nao verificado]. [nao verificado]

Diff de arquivo único, com a mensagem preparada para o commit pela porta, conforme a proibição inicial de executar `git commit`. [nao verificado]

LEI-AKITA: origem=app/ponto/registro_batida.py:264, testemunha=app/ponto/tests/test_resolver_passa_na_frente.py:476, RED=remover apos_lavra derruba a asserção, quem-mais-le=app/ponto/services/fechamento.py:2145, juizes novos=0, padrao=n/a (instrumento)

## 17/12 23:14 · sessao fee5fb75a010 · O317 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED, mutantes e suite | onde: app/ponto/portas/regen_exportada.py:303

**B6 implementada.** A REGEN dá baixa no pedido coberto dentro da transação da lavra, utilizando o escritor único também chamado pelo consumidor. [celula.py:1516](ponto/portas/celula.py#L1516)

R5 conserva sua exigência de lavra única. R13 verifica a baixa anterior ao commit e a reapuração de um novo pedido após a alteração da CCT. [test_o317_b1_lavra_unica.py:568](chamados/tests/test_o317_b1_lavra_unica.py#L568)

O [r.md](/home/ronald/wt-codex-o317-225919/app/r.md) contém os seis mutantes, os REDs esperados e a linha LEI-AKITA.

Sintaxe e aplicabilidade dos diffs conferidas. Suite, RED efetivo e morte dos mutantes [nao verificado]. [nao verificado]

O commit fica para o Code, conforme a proibição expressa no brief. [nao verificado]

## 17/12 23:10 · sessao e0c73b0a8781 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado | proximo: Code certificar recorte, mutantes e volta | onde: app/ponto/motor_calculo_v2.py:2059

### Quatro curas entregues

| Falha | Cura |
|---|---|
| Mypy | Dois dicionários anotados e `_intervalo_preparado` declarado `Optional`. `motor_calculo_v2.py:2767,2868,2922` |
| Juíza da escala | A geradora alimenta `vinculo_do_dia`, que decide sua vigência. Censo externo medido em zero. `motor_calculo_v2.py:2080` |
| Catraca | Registradas três funções legitimamente incorporadas pela c53. Composição de 54 para 57 funções, com contadores mantidos em 9 e 54. `core/tests/test_medida_turno_do_par.py:147` |
| API | Foto gravada de 11,0 para 10,0. A célula respondeu 11,0 na volta c56 devido ao desconto de 60 minutos. Preservadas as duas asserções exatas. `api/tests/test_espelho_app_fonte_e_geometria.py:96,121,124` |

A regra dos 240 minutos permanece idêntica à c56, conferida por AST. `ponto/motor_calculo_v2.py:2128`

### RED-CERTO

Sete testes passaram localmente com dublês, sem banco. O teste novo apresentou duas falhas na base e duas com o mutante que restaura a seleção direta da geradora, ambas por aceitar vínculo fora da vigência. `ponto/tests/test_intervalo_pre_assinalado.py:295`

**Mutante `c57_geradora_sem_juiza`:**

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2074,17 +2074,10 @@
             else:
                 celula = celulas.get((cid, dia))
             geradora = getattr(celula, 'escala_geradora_id', None)
             if geradora is not None:
-                # Alimenta a candidata nomeada pela célula, reaproveitando a que já veio na mão.
-                # A juíza decide se o carimbo vale para o dia, inclusive em vínculo hoje encerrado.
-                vinculo = vinculo_do_dia(
-                    cid, dia,
-                    [vinculo] if geradora == getattr(vinculo, 'pk', None) else (
-                        EscalaColaborador.objects.filter(colaborador_id=cid, pk=geradora)
-                        .select_related('tipo_escala')
-                    ),
-                    celulas={(cid, dia): celula},
+                vinculo = (
+                    EscalaColaborador.objects.filter(colaborador_id=cid, pk=geradora)
+                    .select_related('tipo_escala').first()
                 )
                 if vinculo is None:
                     raise ValueError(f'Vínculo gerador indisponível para a pausa de {cid} em {dia}.')
```

Mypy, execução Django da API, volta inteira e correspondência com a lista m01–m14 [nao verificado]. Os hunks dessa lista não vieram no anexo.

### Mensagem para o commit único pelo Code [nao verificado]

```text
INTERVALO-PRE-ASSINALADO-CONTRATO c57: cura os quatro vermelhos da volta c56

LEI-AKITA: origem=app/ponto/motor_calculo_v2.py::_cadastro_intervalo_da_jornada, testemunha=escala/alimentacao.py::vinculo_do_dia, RED=test_cadastro_da_pausa_obedece_ao_vinculo_julgado, quem-mais-le=test_contract_juiz_escala e test_medida_turno_do_par, juizes novos=0, padrao=Single Writer Principle
```

Patch entregue na cópia, sujeito à certificação do Code e à verificação final do Opus. Nenhum commit executado, conforme a restrição do construtor. [nao verificado]

## 17/12 23:04 · sessao b12e1cff6883 · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: achado | proximo: rodar decomp_c3 na sombra | onde: app/ponto/registro_batida.py:185-230

**Preparo:** a fotografia imediatamente anterior a cada batida está [nao verificado]. O `--rodar` utiliza a sombra existente (`bin/sombra.sh:618-628`). Os efeitos das batidas já estão materializados pelo núcleo, cartório e reconciliador (`app/ponto/signals.py:45-62,167-176,245-276`).

O preparo alternativo estaciona temporariamente a batida original em outro instante e a marca como retratada, mediante `update()` dentro do atomic. Preserva sua PK e a FK protegida. A mudança do instante é necessária porque a porta também deduplica batidas retratadas pela chave exata (`app/chamados/models.py:2957-2962`, `app/ponto/models.py:107-113`, `app/ponto/registro_batida.py:185-201`). A equivalência histórica desse preparo permanece [nao verificado].

**Porta real:** sim. O roteiro chama diretamente `registrar_batida`, a mesma função utilizada pela API (`app/api/views.py:658-674`, `app/ponto/registro_batida.py:171-230`). Os argumentos são recuperados da batida persistida. A correspondência integral com a requisição HTTP original está [nao verificado].

**Amostra:** a v1 abrangeu 15 e 16/12 e encontrou 70 medições lentas (`app/docs/RELATO.md:9556,9590,9592`). A lista integral está [nao verificado]. O roteiro procura `/sombra/x_1_fases.tsv` e aceita também `/sombra/decomp_c3_lentas.json`, contendo uma lista de IDs internos ou um objeto com `lentas`, `medicoes_lentas` e, opcionalmente, `rapidas`. Na ausência desses dados, utiliza os três IDs recuperáveis e declara a cobertura incompleta. O diretório `/sombra` corresponde a `logs/sombra` (`bin/sombra.sh:182-192`).

A execução do roteiro abaixo, seu custo efetivo e o hash Git da cópia estão [nao verificado].

```python
# PILHA-DA-BATIDA-RECALCULO-INLINE
# decomp_c3.py
#
# Sombra exclusivamente. Uma transacao desfeita por medida.
# Executabilidade e duracao efetiva: [nao verificado].
#
# bin/sombra.sh:618-628
# bin/sombra.sh --rodar decomp_c3.py decomp_c3

import ast
import csv
import io
import os
import sys
import json
import math
import signal
import inspect
import logging
import django

from pathlib import Path
from collections import Counter, defaultdict
from contextlib import (
    contextmanager, ExitStack, redirect_stdout, redirect_stderr,
)
from datetime import date, datetime, time, timedelta
from functools import wraps, lru_cache
from time import perf_counter
from unittest.mock import patch
from zoneinfo import ZoneInfo

INICIO = perf_counter()
TETO = 1500
ATE_MEDIR = INICIO + 1470

from django.conf import settings
from django.db import connection, transaction

from colaboradores.models import Colaborador
from ponto.models import Batida, FechamentoMensal
from escala.models import CelulaDia, EventoCelula
from chamados.models import ChamadoColaborador, PerguntaDisputa

from ponto import registro_batida as registro, turnos, supra_juiz
from ponto.services import fechamento, dia_pago, cartorio, cluster_espurio
from ponto.services.efeito_mensal import EfeitoMensalDeUmDia
from ponto.portas import celula
from ponto.janelas import janela_fechamento
from ponto.management.commands.detectar_ausencias import Command
from escala import utils as escala_utils
from folha import export
from chamados.services import disputa_emissao, fabrica_da_celula
from chamados.services.trava_do_colaborador import _TravaDoColaborador
from chamados import push_utils, fcm_utils [nao verificado]

DIA = date(2026, 12, 16)
FUSO = ZoneInfo("America/Sao_Paulo")
NV = "[nao verificado]"
LIMIAR_S = 5.0

# app/docs/RELATO.md:9592
ESPERADAS_LENTAS_V1 = 70

# x_1 fornecido: x_1_fases.tsv:283,287,408.
# Disponibilidade da lista integral: [nao verificado].
CONHECIDAS_V1 = {183393, 183395, 183456}

TSV_V1 = Path("/sombra/x_1_fases.tsv")
MANIFESTO_V1 = Path("/sombra/decomp_c3_lentas.json")

# Referencia conservadora inicial, antes das medidas do novo preparo.
# x_1_saida_c2.md:78 (reproduzido no anexo x_3).
CUSTO_INICIAL_S = 1470.0927230808884 / 43
MAX_CONTROLES = 70

FASES = (
    "trava_empresa", "mensal", "dia_pago", "cartorio_celula",
    "emissao", "push_mock", "resto", [nao verificado]
)

ESTADOS_VALIDOS = {"ok", "recusa_oraculo"}
SENTINELAS = (export._TravaDaEntrega, _TravaDoColaborador)

SAIDA = sys.stdout
ATUAL = None
EMPRESAS = {}

TEMPLATE_RECUSA = (
    "dia_pago oraculo: lavratura falhou colab=%s "
    "%02d/%s total_recusas=%d motivo=%s"
)


class Prazo(BaseException):
    pass


class FalhaInstrumento(BaseException):
    def __init__(self, mensagem, original=None):
        super().__init__(mensagem)
        self.original = original


class ErroCallbackReal(Exception):
    def __init__(self, original):
        super().__init__("callback real propagou excecao")
        self.original = original


def expirar(*args):
    raise Prazo()


def conferir_prazo():
    if perf_counter() >= ATE_MEDIR:
        raise Prazo()


@contextmanager
def instrumentacao():
    try:
        yield
    except Exception as exc:
        raise FalhaInstrumento(
            "falha na instrumentacao", exc
        ) from exc


def serializar(valor):
    if isinstance(valor, (date, datetime)):
        return valor.isoformat()
    raise TypeError("tipo inesperado na saida JSON")


def emitir(tipo, **dados):
    print(json.dumps(
        {"registro": tipo, **dados},
        ensure_ascii=True,
        default=serializar,
    ), file=SAIDA, flush=True)


class Descarte(io.TextIOBase):
    def write(self, texto):
        return len(texto)


def caminho_fonte(arquivo):
    if arquivo == "<string>":
        return "decomp_c3.py"
    if arquivo.startswith("/app/"):
        return "app/" + arquivo[len("/app/"):]
    if "/site-packages/" in arquivo:
        return arquivo.split("/site-packages/", 1)[1]
    if arquivo.startswith("app/"):
        return arquivo
    return os.path.basename(arquivo)


def localizacao(exc):
    tb = exc.__traceback__
    ultimo = None

    while tb is not None:
        ultimo = tb
        tb = tb.tb_next

    if ultimo is None:
        return NV

    return (
        caminho_fonte(ultimo.tb_frame.f_code.co_filename)
        + ":" + str(ultimo.tb_lineno)
    )


def erro_seguro(exc):
    # Texto livre de excecoes pode conter nomes, documentos,
    # coordenadas ou representacoes de objetos do aplicativo.
    # app/ponto/models.py:115-116
    # app/ponto/services/fechamento.py:1533-1534

    if isinstance(exc, (FalhaInstrumento, ErroCallbackReal)):
        if exc.original is not None:
            return erro_seguro(exc.original)

    if isinstance(exc, FalhaInstrumento):
        mensagem = str(exc)
    elif isinstance(exc, Prazo):
        mensagem = "orcamento temporal atingido"
    elif type(exc).__name__ == "ProtectedError":
        mensagem = "referencia protegida impediu operacao"
    elif type(exc).__name__ == "IntegrityError":
        mensagem = "restricao de integridade"
    elif type(exc).__name__ == "OperationalError":
        mensagem = "falha operacional do banco"
    elif type(exc).__name__ == "TypeError":
        mensagem = "argumento ou tipo incompativel"
    else:
        mensagem = "[texto livre suprimido por privacidade]"

    return {
        "classe": type(exc).__name__,
        "mensagem": mensagem,
        "arquivo_linha": localizacao(exc),
    }


def recusa_segura(exc):
    # app/ponto/services/dia_pago.py:34-40,345-353
    # Extrai apenas os nomes declarados no codigo.
    # O texto livre original nunca sai na resposta.

    permitidos = set(dia_pago.CAMPOS_DIA)
    campos = None
    dia = None
    tb = exc.__traceback__

    while tb is not None:
        frame = tb.tb_frame

        if (
            frame.f_globals.get("__name__") == dia_pago.__name__
            and frame.f_code.co_name == "lavrar"
        ):
            valores = frame.f_locals.get("_sem_dono")
            data = frame.f_locals.get("_d")

            if isinstance(valores, (set, frozenset)):
                campos = sorted(valores & permitidos)

            if type(data) is date:
                dia = data.isoformat()

        tb = tb.tb_next

    # Alternativa para uma excecao sem traceback disponivel.
    if campos is None:
        marcador = " com campos sem dono declarado: "
        texto = str(exc)

        if texto.startswith("lavrar(rubricas=...): ") and marcador in texto:
            try:
                lista = ast.literal_eval(
                    texto.split(marcador, 1)[1]
                )
                if isinstance(lista, list):
                    campos = sorted(
                        x for x in lista
                        if isinstance(x, str) and x in permitidos
                    )
            except (ValueError, SyntaxError):
                pass

    return {
        "classe": "RecusaDeProcedencia",
        "mensagem": (
            "lavrar(rubricas=...): "
            + (dia or "[dia suprimido]")
            + " com campos sem dono declarado: "
            + (repr(campos) if campos is not None else NV)
        ),
        "campos_sem_dono": campos if campos is not None else NV,
        "arquivo_linha": "app/ponto/services/dia_pago.py:352",
        "captura": "app/ponto/services/fechamento.py:1510-1514",
    }


def exigir_sombra():
    # app/config/settings/sombra.py:47-63
    # app/ponto/registro_batida.py:458-470
    registro.exigir_banco_de_ensaio("decomp_c3")

    condicoes = (
        os.environ.get("DJANGO_SETTINGS_MODULE") == "config.settings.sombra"
        and settings.HASNER_SOMBRA
        and settings.BANCO_DE_ENSAIO
        and connection.settings_dict["NAME"] == "sombra"
        and connection.settings_dict["HOST"] == "sombra_db"
        and connection.schema_name == "juliani"
        and not connection.in_atomic_block
        and connection.get_autocommit()
        and not connection.run_on_commit
    )

    if not condicoes:
        raise FalhaInstrumento("guarda da sombra recusou o ensaio")

    with connection.cursor() as cursor:
        cursor.execute("SELECT current_database(), current_schema()")
        if cursor.fetchone() != ("sombra", "juliani"):
            raise FalhaInstrumento("banco ou schema inesperado")


def macro_fases(valores):
    return {
        "trava_empresa": valores.get("trava_empresa", 0),
        "mensal": valores.get("mensal", 0),
        "dia_pago": valores.get("dia_pago", 0),
        "cartorio_celula": valores.get("cartorio_celula", 0),
        "demais": sum(
            valores.get(f, 0)
            for f in ("emissao", "push_mock", "resto") [nao verificado]
        ),
    }


class Medidor:
    def __init__(self, cid=None):
        self.cid = cid
        self.segundos = Counter()
        self.queries = Counter()
        self.chamadas = Counter()
        self.pilha = []

        self.cartorio_exclusivo = Counter()
        self.cartorio_inclusivo = Counter()
        self.cartorio_queries = Counter()
        self.cartorio_chamadas = Counter()

        self.competencia = None
        self.competencias = []
        self.execucoes = Counter()
        self.eventos = []
        self.eventos_ato = []

        self.dias_salvamento = set()
        self.dias_cartorio = set()
        self.dias_ato = set()
        self.dias_cartorio_ato = set()

        self.travas = []
        self.sql_trava = []
        self.inicio_posse = {}
        self.escopos_mensais = []

        self.push = Counter() [nao verificado]
        self.erros = Counter()
        self.erros_registrados = []
        self.recusas = []
        self.avisos = 0

        self.callbacks = []
        self.callback_atual = None
        self.callbacks_restantes = 0
        self.callbacks_guardados_atomic = 0
        self.drenagem_completa = False

    @contextmanager
    def fase(self, nome, funcao=None):
        with instrumentacao():
            inicio = perf_counter()
            quadro = [nome, funcao, 0.0]
            competencia = self.competencia

            self.pilha.append(quadro)
            self.chamadas[nome] += 1

            if nome == "cartorio_celula":
                self.cartorio_chamadas[funcao] += 1

        try:
            yield
        finally:
            with instrumentacao():
                duracao = perf_counter() - inicio
                exclusivo = max(0.0, duracao - quadro[2])
                self.pilha.pop()
                self.segundos[nome] += exclusivo

                if nome == "cartorio_celula":
                    self.cartorio_exclusivo[funcao] += exclusivo
                    self.cartorio_inclusivo[funcao] += duracao

                if competencia is not None:
                    competencia["segundos_fases"][nome] += exclusivo

                if self.pilha:
                    self.pilha[-1][2] += duracao

    def executar_sql(self, execute, sql, params, many, context):
        conferir_prazo()

        with instrumentacao():
            fase, funcao, _ = (
                self.pilha[-1] if self.pilha
                else ("resto", None, 0)
            )

            self.queries[fase] += 1

            if fase == "cartorio_celula":
                self.cartorio_queries[funcao] += 1

            if self.competencia is not None:
                self.competencia["queries_fases"][fase] += 1

            # app/folha/export.py:612-613
            aquisicao = (
                fase == "trava_empresa"
                and "FOR NO KEY UPDATE" in str(sql).upper()
            )

            inicio = perf_counter()

        try:
            resultado = execute(sql, params, many, context)
        except Exception as exc:
            self.erros[type(exc).__name__] += 1
            raise

        if aquisicao:
            fim = perf_counter()
            self.sql_trava.append((fim - inicio, fim))

        return resultado

    def repeticoes(self):
        return [
            {
                "empresa_id": emp,
                "ano": ano,
                "mes": mes,
                "colaborador_id": cid,
                "execucoes": n,
            }
            for (emp, ano, mes, cid), n in self.execucoes.items()
            if n > 1
        ]

    def funcoes_cartorio(self):
        return [
            {
                "funcao": nome,
                "exclusivo_s": segundos,
                "inclusivo_s": self.cartorio_inclusivo[nome],
                "queries": self.cartorio_queries[nome],
                "chamadas": self.cartorio_chamadas[nome],
            }
            for nome, segundos in sorted(
                self.cartorio_exclusivo.items(),
                key=lambda item: (-item[1], item[0]),
            )
        ]

    def resultado(self):
        return {
            "total_s": sum(self.segundos.values()),
            "segundos_fases": {
                f: self.segundos[f] for f in FASES
            },
            "queries_fases": {
                f: self.queries[f] for f in FASES
            },
            "segundos_macro_fases": macro_fases(self.segundos),
            "queries_macro_fases": macro_fases(self.queries),
            "queries_total": sum(self.queries.values()),
            "chamadas_fases": dict(self.chamadas),

            "cartorio_funcoes": self.funcoes_cartorio(),
            "cartorio_exclusivos_conferem": math.isclose(
                sum(self.cartorio_exclusivo.values()),
                self.segundos["cartorio_celula"],
                abs_tol=0.000001,
            ),
            "cartorio_queries_conferem": (
                sum(self.cartorio_queries.values())
                == self.queries["cartorio_celula"]
            ),

            "competencias": self.competencias,
            "execucoes_mensais_por_competencia": [
                {
                    "empresa_id": emp,
                    "ano": ano,
                    "mes": mes,
                    "colaborador_id": cid,
                    "execucoes": n,
                }
                for (emp, ano, mes, cid), n in self.execucoes.items()
            ],
            "repeticoes_mensais": self.repeticoes(),
            "eventos_mensais": self.eventos,
            "eventos_ato": self.eventos_ato,
            "dias_julgados": len(self.dias_ato),
            "dias_julgados_cartorio": len(self.dias_cartorio_ato),

            "travas": self.travas,
            "escopos_mensais": self.escopos_mensais,
            "aquisicao_sql_empresa_s": sum(
                s for s, _ in self.sql_trava
            ),

            "push_mock": dict(self.push), [nao verificado]
            "erros": sum(self.erros.values()),
            "classes_erro": dict(self.erros),
            "erros_registrados": self.erros_registrados,
            "recusas_oraculo": self.recusas,
            "avisos": self.avisos,

            "callbacks": self.callbacks,
            "callbacks_total": len(self.callbacks),
            "callbacks_mensais": sum(
                c["mensal"] for c in self.callbacks
            ),
            "callbacks_restantes": self.callbacks_restantes,
            "callbacks_guardados_atomic": self.callbacks_guardados_atomic,
            "drenagem_completa": self.drenagem_completa,
        }


def cronometrar(funcao, fase, nome=None, somente_interno=False):
    @wraps(funcao)
    def executar(*args, **kwargs):
        m = ATUAL

        if m is None:
            return funcao(*args, **kwargs)

        if somente_interno and (
            not m.pilha or m.pilha[-1][0] != "cartorio_celula"
        ):
            return funcao(*args, **kwargs)

        with m.fase(fase, nome):
            return funcao(*args, **kwargs)

    return executar


def instalar_wraps(patches):
    def instalar(objeto, nome, fase, rotulo=None, interno=False):
        original = getattr(objeto, nome)

        patches.enter_context(patch.object(
            objeto, nome,
            cronometrar(original, fase, rotulo, interno),
        ))

    # app/folha/export.py:599-627
    original_trava = export.travar_entrega

    @wraps(original_trava)
    def travar_empresa(empresa_id):
        m = ATUAL
        if m is None:
            return original_trava(empresa_id)

        with instrumentacao():
            reentrada = empresa_id in export.entregas_travadas()
            indice = len(m.sql_trava)
            inicio = perf_counter()

        with m.fase("trava_empresa"):
            resultado = original_trava(empresa_id)

        with instrumentacao():
            fim = perf_counter()
            sqls = m.sql_trava[indice:]

            if not reentrada:
                m.inicio_posse[empresa_id] = (
                    sqls[-1][1] if sqls else fim
                )

            m.travas.append({
                "empresa_id": empresa_id,
                "reentrada": reentrada,
                "aquisicao_s": fim - inicio,
                "select_for_update_s": sum(s for s, _ in sqls),
                "selects": len(sqls),
            })

        return resultado

    patches.enter_context(patch.object(
        export, "travar_entrega", travar_empresa
    ))

    # app/ponto/services/fechamento.py:2243-2263
    original_escopo = fechamento._colaborador_do_evento_travado

    @contextmanager
    def escopo_mensal(cid):
        m = ATUAL
        inicio = perf_counter()
        indice = len(m.sql_trava) if m is not None else 0
        entrada = None

        try:
            with original_escopo(cid) as colab:
                entrada = perf_counter()
                EMPRESAS[colab.pk] = colab.empresa_id
                yield colab
        finally:
            if m is not None:
                fim = perf_counter()
                sqls = m.sql_trava[indice:]

                m.escopos_mensais.append({
                    "colaborador_id": cid,
                    "escopo_total_s": fim - inicio,
                    "posse_ate_sair_escopo_s": (
                        fim - sqls[0][1] if sqls else NV
                    ),
                    "depois_entrada_contexto_s": (
                        fim - entrada if entrada is not None else NV
                    ),
                })

    patches.enter_context(patch.object(
        fec

[truncado em 20000 de 71224 caracteres]

## 17/12 23:02 · sessao cdee66fa2987 · O122-ETAPA-2 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED, m15 e suite | onde: app/escala/views.py:98

- **Cura aplicada.** A busca lê `rotulo_escala_texto(tipo)`. `app/escala/views.py:98`
- **RED escrito primeiro**, cobrindo lista, fragmento e JSON. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:413`
- **Mutante m15** restaura `tipo.nome_canonico()`. A sonda em memória reproduziu o `IndexError`. `app/escala/models.py:434`
- A busca preserva dias e horários. O trecho contínuo `Equipe · Semanal` deixa de casar quando o rótulo passa a `Semanal · Equipe`. `app/core/templatetags/hasner_filters.py:218`
- A filha já utiliza o rótulo protegido na cópia c7. `app/templates/escala/_tipos_resultado.html:36`

O [r.md](./r.md) contém os diffs dos mutantes m15 e m09, a conferência textual e a mensagem de commit com LEI-AKITA.

Suíte Django e reaplicação integral de m01–m14 [nao verificado]. Commit reservado ao Code, conforme o brief. [nao verificado]

## 17/12 22:57 · sessao 2e3567b9d8c2 · O122-ETAPA-2 · leitura · origem=Code

RESUMO: achado | proximo: continuar | onde: app/escala/views.py:95

## 1. JÁ FAZ?

**A main já quebra para uma filha inválida. A c7 amplia o defeito para raízes, busca textual e JSON.**

- **Origem:** a main exige que o CSV semanal esteja preenchido, permitindo `'7'`. `nome_canonico()` chega a `_WD[7]` e lança `IndexError`. `app/escala/models.py:842` · `app/escala/models.py:434` · `app/escala/models.py:473`
- **Main, raiz:** o rótulo visual captura a exceção e apresenta o nome cadastrado ou a descrição. `app/templates/escala/tipos_lista.html:89` · `app/core/templatetags/hasner_filters.py:79`
- **Main, filha:** o atributo `data-nome` chama `f.nome_canonico` diretamente durante a renderização. O erro antecede o filtro `default` e o próprio gesto de busca. `app/templates/escala/tipos_lista.html:116`
- **Main, JSON:** consulta vínculos diretamente, sem chamar o nome canônico. `app/escala/views.py:134`
- **c7:** a busca textual chama o nome canônico de todo o catálogo, inclusive tipos sem uso. O JSON também passa pelo agrupador, avaliando os tipos presentes no recorte. Uma única raiz inválida pode derrubar a busca por outra escala válida. **Essa ampliação é regressão da obra.** `app/escala/views.py:95` · `app/escala/views.py:151` · `app/escala/views.py:277` (c7)

## 2. QUANTO AFETA?

**Quantidade atual de tipos com dias fora de 0..6: [nao verificado].** O x_4 registra cinco pessoas e cinco tipos com contagem alterada por outra medida da obra. `x_4_medida.txt:3`

Efeito direto do GET sobre a folha e exportação: **zero minutos por competência e zero gravações de folha**. Existência de dinheiro anteriormente exportado errado por esse cadastro [nao verificado]. `app/escala/views.py:190` · `app/escala/views.py:277` (c7)

**Sonda avulsa para o shell Django**, somente leitura. Conta separadamente o defeito cadastral e as exceções da função real, inclusive porque índices negativos podem produzir rótulos incorretos sem lançar exceção. Usa a mesma juíza diária da candidata para quantificar colaboradores vinculados. `app/escala/models.py:410` · `app/escala/models.py:434` · `app/escala/alimentacao.py:332`

```python
from django.utils import timezone
from colaboradores.models import Colaborador
from escala.models import TipoEscala
from escala.alimentacao import vinculos_do_dia_carregado

tipos = list(TipoEscala.objects.prefetch_related(
    'blocos_ciclo'
).order_by('pk'))

fora = set()
ilegiveis = set()
indexerror = set()
outros_erros = set()

for tipo in tipos:
    for trecho in (tipo.dias_trabalho_semana or '').split(','):
        if not trecho.strip():
            continue
        try:
            dia = int(trecho)
        except ValueError:
            ilegiveis.add(tipo.pk)
            continue
        if not 0 <= dia <= 6:
            fora.add(tipo.pk)

    try:
        tipo.nome_canonico()
    except IndexError:
        indexerror.add(tipo.pk)
    except Exception:
        outros_erros.add(tipo.pk)

vinculos = vinculos_do_dia_carregado(
    Colaborador.objects.values_list('pk', flat=True),
    timezone.localdate(),
)

erros = indexerror | outros_erros

def resumo(ids):
    return {
        'total': len(ids),
        'ids': sorted(ids),
        'colabs_hoje': sum(
            v is not None and v.tipo_escala_id in ids
            for v in vinculos.values()
        ),
    }

print({
    'total_catalogo': len(tipos),
    'dias_fora_0_6': resumo(fora),
    'csv_ilegivel': resumo(ilegiveis),
    'nome_canonico_indexerror': resumo(indexerror),
    'nome_canonico_outros_erros': resumo(outros_erros),
    'nome_canonico_erros_total': resumo(erros),
    'erros_em_raizes': resumo({
        t.pk for t in tipos
        if t.pk in erros and t.template_pai_id is None
    }),
})
```

Resultado da execução [nao verificado].

## 3. DECIDIDO PELA LEI 7b: continuar | contestavel

O PRINCÍPIO bloqueia regressões criadas pela volta e determina que dúvida bloqueia. A MENOS-E-MAIS exige trava na origem e aviso simples. A c7 já acrescentou essa validação cadastral. `CLAUDE.md:162` · `CLAUDE.md:167` · `CLAUDE.md:175` · `app/escala/models.py:837` (c7)

O aval LACO-MEDE-IMPACTO exige medida real antes de aplicar o corte de menos de dez colaboradores. A exposição específica continua [nao verificado]. Portanto, cabe a cura local na c8. `app/docs/CORTES.md:706` · `CLAUDE.md:233`

**Se a sonda retornar zero**, e estiver demonstrada a ausência de produtor nas portas pertinentes da candidata, o caso cai em saldo pela exceção expressa do PRINCÍPIO. Zero isoladamente, com dúvida remanescente sobre a produção do cadastro inválido, ainda bloqueia. Os cadastros defeituosos eventualmente encontrados pertencem à lista do admin pela L-099. `CLAUDE.md:166` · `app/docs/LEIS.md:124`

## 4. Cura de uma linha

**Existe.** Substituir `tipo.nome_canonico()` por `rotulo_escala_texto(tipo)` em `_texto_busca_tipo`, com o respectivo import. Esse leitor existente já usa as mesmas partes do rótulo visual e captura a exceção, recorrendo ao nome cadastrado ou à descrição. A substituição alcança lista, fragmento e JSON pelo agrupador compartilhado. `app/core/templatetags/hasner_filters.py:209` · `app/escala/views.py:95` · `app/escala/views.py:151` · `app/escala/views.py:277` (c7)

A cura conserva a validação na origem e dispensa mecanismo novo. Sua execução e os selos da c8 estão [nao verificado].

Conferência exclusivamente em leitura. Identidade independente do HEAD [nao verificado].

## 17/12 22:56 · sessao 78ca6ecd7c49 · - · - · origem=Ronald (tmux)

- A recusa do oráculo deve ser identificada no registro específico de `fechamento.py:1510-1514`, verificando `RecusaDeProcedencia` no argumento da mensagem. A lista de campos pode ser extraída de `_sem_dono` em `dia_pago.py:349-353`, validada contra `CAMPOS_DIA` em `dia_pago.py:34-40`. O mensal continua em `fechamento.py:1522-1527`.
- As subfases do cartório devem usar tempos exclusivos na mesma pilha de fases da v2. Instrumentar `julgar_celula`, `julgar_colab`, `_julgar_colab_corpo`, `chamados_que_falam_de_batida`, `ata_do_dia`, `lampadas_do_dia`, `impressao_insumos`, `dispensar_por_ausencia`, `insumos_da_ata`, `_reescrita_da_folga_cobrada` e `aplicar_precedencia_na_celula`. (`app/ponto/services/cartorio.py:2397,1006,1271,133,763,630,500,851,888,2506,2372`).
- Convém medir também montagem de grade, classificação, carregamento de cadastro, encerramentos, fábrica e reconciliação de cluster, quando chamadas dentro da fase cartório. (`app/ponto/services/cartorio.py:1160-1172,1318,1329,1370-1374`).
- Os aliases importados estaticamente para `carimbar` e `carimbar_precedencia` exigem instrumentação nas duas referências, com o mesmo nome de função no agregado. (`app/ponto/services/cartorio.py:32`, `app/ponto/portas/celula.py:1786,1810`).
- O callback `julgar_apos_commit` possui guarda explícita contra execução no atomic. Conservar a indicação de drenagem parcial quando aparecer. (`app/ponto/services/cartorio.py:2429-2435`).
- O runner executa a sonda com `exec(open(...).read())`. Mapear `<string>` do traceback para `decomp_c3.py`. (`bin/sombra.sh:618-627`).

Execução da proposta [nao verificado]. Nenhum arquivo alterado.

## 17/12 22:56 · sessao 4d8887aa4b6a · - · - · origem=Ronald (tmux)

- A porta real é `registrar_batida` (`app/ponto/registro_batida.py:171-230`), chamada pela API em `app/api/views.py:658-674`. A reprodução dos argumentos originais HTTP permanece [nao verificado].
- O preparo alternativo consiste em carregar a batida original, reservar um timestamp anterior ao mínimo daquele colaborador por três dias e executar `QuerySet.update(timestamp=..., retratada_em=b.timestamp, aprovada=False)`, preservando a PK e as FKs, dentro do atomic. Retratar isoladamente não permite recriação, pois a porta deduplica pela chave exata independentemente da retratação (`app/ponto/registro_batida.py:185-201`, `app/ponto/models.py:107-113`). A execução do preparo permanece [nao verificado].
- A equivalência à fotografia anterior não pode ser demonstrada. Existem efeitos persistidos anteriormente pelos receivers (`app/ponto/signals.py:45-62,167-176,245-276`) e relações de episódio que permanecem vinculadas à PK original (`app/chamados/models.py:2957-2962`). O roteiro deve registrar a aproximação e seu limite.
- O timestamp de estacionamento deve evitar expansão excessiva do histórico, pois as marcas cruas reapresentam retratadas e podem ampliar a carga temporal (`app/ponto/turnos.py:3117-3137,3185-3225,3239-3243`).
- `--rodar` executa o roteiro no banco sombra existente após importar a lavra atual, conforme `bin/sombra.sh:136-167,618-627`. Uma fotografia imediatamente anterior a cada batida permanece [nao verificado].

## 17/12 22:55 · sessao 5bb073a91f20 · - · - · origem=Ronald (tmux)

- V1 mediu o conjunto de 15–16/12 e encontrou 70 medidas lentas. Inclua prioritariamente os IDs de ambos os dias, com controles exclusivamente de 16/12. `app/docs/RELATO.md:9556,9590,9592`.
- A lista integral e o cabeçalho de `x_1_fases.tsv` estão [nao verificado]. Os três IDs recuperáveis são 183393, 183395 e 183456, citados no anexo x_1. Aceitar manifesto de IDs internos em `/sombra/decomp_c3_lentas.json`, registrar explicitamente a cobertura incompleta quando ausente.
- `bin/sombra.sh:618-628` executa o script em `logs/sombra/`, montado em `/sombra` conforme `bin/sombra.sh:182-192`. O mecanismo disponível restaura o dump atual ou último backup, sem fotografia individual por batida. `bin/sombra.sh:327-351`.
- Estimar capacidade após piloto contabilizando preparo, porta, drenagem, rollback e atributos. Priorizar todas as lentas e selecionar controles cada k-ésima posição por `criado_em,pk`, com teto de 1470 segundos e reserva de 30 segundos. O custo integral do novo preparo permanece [nao verificado].

## 17/12 22:55 · sessao f9df1d16322b · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: achado | proximo: cadeia t5 | onde: app/ponto/tests/test_teto_vira_aviso.py:84

As quatro falhas eram de fixture.

- **Comercial:** corrigi o cadastro dominical e a geração do DNA pelo produtor real. [test_teto_vira_aviso.py:191](/home/ronald/wt-codex-motor-le-o-turno-224710/app/ponto/tests/test_teto_vira_aviso.py:191)
- **O95:** a batida posterior era absorvida como volta de pausa. Corrigi seu horário para exercitar o fecho de 26 h. Ambos os subtestes passaram no ensaio isolado. [test_teto_vira_aviso.py:84](/home/ronald/wt-codex-motor-le-o-turno-224710/app/ponto/tests/test_teto_vira_aviso.py:84)

**Entrega:** [r.md](/home/ronald/wt-codex-motor-le-o-turno-224710/app/r.md), com causas, evidências, três mutantes aplicáveis e mensagem de commit LEI-AKITA. As 43 asserções foram preservadas. [r.md:17](/home/ronald/wt-codex-motor-le-o-turno-224710/app/r.md:17) [nao verificado]

Django integrado e execução dos M1–M12 herdados [nao verificado].

O diff está na cópia. O commit ficou pendente pela proibição expressa de `git commit` e escrita em `.git*`. [nao verificado]

## 17/12 22:54 · sessao bbbd4b70a073 · O122-ETAPA-2 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 8 | proximo: proteger a busca textual contra cadastro legado inválido e selar as três leituras | onde: app/escala/views.py:95

## BLOQUEIO

**A c7 resolveu integralmente o bloqueio específico da c6.** Resta uma regressão da obra diante de cadastro legado. `app/escala/views.py:130` · `app/escala/models.py:433`

Uma escala semanal antiga com `dias_trabalho_semana='7'` e horário de 08:00 a 12:00 fornece um contraexemplo:

- A validação anterior permitia esse CSV preenchido. A nova validação impede sua gravação, mas os registros anteriores continuam possíveis. `x_1_diff.txt:7` · `app/escala/models.py:837`
- A busca textual chama `nome_canonico()` de todo o catálogo, que tenta acessar `_WD[7]` e lança `IndexError`. Uma escala inválida pode derrubar a busca por outra escala válida. `app/escala/views.py:151` · `app/escala/models.py:433` · `app/escala/models.py:471`
- O JSON também passou a ter esse caminho de erro. O rótulo visual da base já possuía tratamento de exceção para cadastro ilegível. Portanto, existe regressão de leitura além do defeito cadastral preexistente. `app/escala/views.py:277` · `app/core/templatetags/hasner_filters.py:79` · `x_1_diff.txt:1`

O mutante m13 registra inclusive um erro no teste que aceita uma escala válida e tenta buscar depois da gravação inválida. O traceback completo e a existência desse cadastro na frota estão [nao verificado]. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:376` · `x_9_red.txt:53`

## Conferência específica da c7

| Pergunta | Veredito |
|---|---|
| Exclusão concorrente com texto | Curada. O tipo ausente sai da população antes da montagem de `textos`. `app/escala/views.py:130` |
| Painel do tipo excluído | Curado. O grupo ausente jamais chega a `por_id[pk]`. `app/escala/views.py:132` · `app/escala/views.py:203` |
| Total sem busca | Curado. `total`, `uso` e painel derivam da população já filtrada. `app/escala/views.py:162` · `app/escala/views.py:200` |
| Catálogo avaliado duas vezes | Uma avaliação SQL. As iterações posteriores reutilizam o cache do mesmo `QuerySet`. `app/escala/views.py:131` · `app/escala/views.py:194` |
| Consulta adicional | Zero introduzidas pela c7. `app/escala/views.py:130` |
| Criação concorrente | Continua protegida pela avaliação do catálogo depois dos vínculos. `app/escala/views.py:116` · `app/escala/views.py:131` |
| JSON fora do filtro do catálogo | Continua usando os tipos carregados pelos próprios vínculos. Pode devolver o retrato anterior à exclusão numa requisição concorrente. Comportamento preservado pelo brief. `app/escala/views.py:140` · `app/escala/views.py:277` |
| Praça e posto sem pessoa | Possível. Os mapas de opções são montados antes da retirada da pessoa. Se ela era a única daquele posto e praça, ambos continuam oferecidos com zero pessoas. **FILA 7.** `app/escala/views.py:117` · `app/escala/views.py:132` · `app/escala/views.py:162` |

Uma eventual exclusão do posto entre as leituras também produziria `KeyError` em `postos[vinculo.posto_id]`. Contudo, o posto tem referências protegidas e seu admin é somente leitura. Porta normal que permita concretizar essa exclusão [nao verificado]. `app/escala/views.py:125` · `app/escala/models.py:1009` · `app/colaboradores/admin.py:33` · `app/core/admin.py:65`

## Conferência dos 11 pontos

**1. Escritores e leitores.** `_pessoas_por_tipo` produz os grupos em memória. A lista deriva `uso`, o fragmento reutiliza a lista e o JSON serializa o mesmo agrupador. O painel lê `grupos_painel`. A lixeira lê `editavel`, `tem_vinculo` e `tem_filha`. A exclusão efetiva reconsulta as referências e grava por `excluir_tipo()`. Permanecem duas contagens cadastrais na exclusão e uma consulta de vigência no quadro DP, para perguntas distintas do uso diário. `app/escala/views.py:158` · `app/escala/views.py:194` · `app/escala/views.py:262` · `app/escala/views.py:275` · `app/escala/views.py:317` · `app/escala/services/cadastro_tipo.py:415` · `app/templates/escala/_tipos_resultado.html:49`

**2. Universo de pessoas.**

| Caso | Resultado |
|---|---|
| Desligado ou afastado | Conta se a juíza ainda devolver vínculo para o dia. `app/escala/views.py:115` |
| Sem vínculo decidido | Fica fora. `app/escala/views.py:123` |
| Dois vínculos sem geradora | Vence o maior par `(ativa, data_inicio)` entre os vigentes. `app/escala/alimentacao.py:294` |
| Célula com geradora de outro tipo | Conta na escala da geradora válida. `app/escala/alimentacao.py:281` |
| Geradora de outra pessoa | Fica fora, mesmo havendo vínculo concorrente. `app/escala/alimentacao.py:150` · `app/escala/alimentacao.py:290` |
| Futuro ou encerrado antes de hoje | Fica fora, inclusive se apontado pela célula. `app/escala/alimentacao.py:292` |
| Encerrado hoje | Conta, pois o fim é inclusivo. `app/escala/alimentacao.py:224` |

O desligamento fecha vínculos ativos já iniciados e preserva os futuros existentes para correção cadastral. `app/colaboradores/services/desligamento.py:185` · `app/colaboradores/services/vinculo.py:853`

**3. Filtro.** Praça E posto do vínculo decidido E `q`. Posto inválido resulta em zero pessoas. Espaços são descartados, aspas são literais e a querystring é codificada. O texto usa trecho contínuo em maiúsculas, preservando acentos. A busca antiga dobrava acentos e aceitava termos separados. A busca de um ou dois dígitos até 23 continua usando a faixa da hora inicial, conforme a decisão da c3. `app/core/filtro.py:68` · `app/core/filtro.py:181` · `app/core/filtro.py:200` · `app/core/filtro.py:208` · `app/escala/views.py:100` · `app/static/js/hasner-filter.js:4`

**4. Partial compartilhado.** Três consumidores encontrados:

- Plano de Escalas — `app/templates/escala/tipos_lista.html:71`
- Drawer do Holerite — `app/templates/holerite/_drawer_celula.html:49`
- Retrato da Folha — `app/templates/folha/retrato_folha.html:50`

Somente o Plano fornece as novas chaves. As demais telas seguem com faixa, escala, rótulo e placeholder padrão. Comparação do HTML renderizado [nao verificado]. `app/templates/core/_filtro_universal.html:22` · `app/templates/core/_filtro_campos.html:56` · `app/templates/core/_filtro_campos.html:91` · `app/escala/views.py:229`

**5. JS e IDs retirados.** A busca na árvore não encontrou outro leitor executável das funções removidas. Os testes anteriores que usam `form-raiz-*` e `filho-row-*` continuam atendidos. A memória dos grupos e a busca por horário permanecem. Desapareceram a busca dentro do grupo, a dica visível de horários e o clique genérico na linha. A retirada da busca interna foi expressamente decidida na c3. `app/escala/tests/test_ui_editar_raiz.py:30` · `app/escala/tests/test_o74_pilula_le_desenho.py:27` · `app/templates/escala/tipos_lista.html:89` · `app/templates/escala/_tipos_resultado.html:31` · `x_2_brief.md:20`

**6. Gestos.** O contador tem prova em Chromium de preservação dos grupos, inclusive antes do *settle*. Lápis e `+` dentro do `summary` interrompem a propagação. A lixeira fica fora do `summary`. Sem JS, `details` funciona nativamente, contador e lápis navegam pelo `href`, `+` fica inerte e a lixeira navega diretamente ao GET de exclusão. Prova em navegador dos gestos sem JS, lápis, `+` e lixeira [nao verificado]. `app/templates/escala/_tipos_resultado.html:7` · `app/templates/escala/_tipos_resultado.html:20` · `app/templates/escala/_tipos_resultado.html:27` · `app/templates/escala/_tipos_resultado.html:50` · `app/escala/tests/test_o122_etapa2_clique.py:194`

**7. Permissão e dados pessoais.** Para autenticado sem `ver_escalas`, lista e JSON comuns recusam com 302, fragmento com 204 e aviso. O JSON acrescenta o posto do vínculo. O painel entrega ID, nome, matrícula, empresa e posto. O CPF cadastrado serve à busca, podendo o valor digitado em `q` reaparecer no campo, chip e URL. `app/escala/views.py:187` · `app/escala/views.py:274` · `app/colaboradores/mixins.py:334` · `app/core/respostas.py:159` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:532` · `app/templates/core/_filtro_campos.html:107`

**8. Custo e ciclo.**

| Leitura | Consultas de dados, fora da casca |
|---|---:|
| Lista ou fragmento | Até 7 |
| Lista DP | Até 8 |
| JSON | Até 5 |
| JSON textual | Até 6 |

Os tetos vêm do carregamento em lote e dos testes de crescimento. A memória cresce linearmente com colaboradores, células do dia, vínculos candidatos, postos, tipos e blocos. Mesmo o JSON de um tipo carrega toda a população. SQL efetivo, memória em bytes e tamanho da frota [nao verificado]. `app/escala/alimentacao.py:332` · `app/escala/views.py:114` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:452` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:504`

Um ciclo em `template_pai` é inalcançável pela recursão iniciada nas raízes de pai nulo. Ele pode, contudo, esconder tipos que contribuem para `fu.n`. **FILA 8.** `app/escala/views.py:167` · `app/escala/views.py:231`

## 9. Selos e mutantes

As três provas novas da c7 mordem exatamente os sintomas da c6, nas duas rotas.

| Teste | Mutantes derrubados | [nao verificado]
|---|---|
| `test_busca_textual_omite_tipo_excluido...` | c7_1. Dois erros registrados. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:213` |
| `test_painel_de_tipo_excluido...` | c7_1 e c7_2. Dois erros por mutante. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:223` |
| `test_total_sem_busca_nem_painel...` | c7_1, c7_2 e c7_3. Duas falhas por mutante. Também exige os números íntegros antes da exclusão. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:233` |

O registro confirma a distribuição esperada. A correspondência com `KeyError` e total divergente é demonstrável pelo código anterior. Tracebacks integrais [nao verificado]. `x_9_red.txt:2` · `x_6_delta_c7.txt:1`

Os demais grupos de mutantes registrados cobrem:

- m01–m05: clique, grupo aberto e fechado, recarga, filtro e ausência de painel sem clique. `app/escala/tests/test_o122_etapa2_clique.py:194`
- m06–m09: faixa horária, prioridade numérica e nome canônico. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:309`
- m10–m12: praça cumulativa e virada local. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:413`
- m13–m15: validação dos dias e consultas de blocos. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:36` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:504`
- m16–m17: ordem das leituras e descarte silencioso dos tipos criados e excluídos. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:148` · `x_9_red.txt:1`

Os demais testes possuem asserts específicos de vigência, geradora, paridade, lixeira, permissão, consultas e URLs. Seus REDs isolados pelo motivo pretendido estão [nao verificado]. `app/escala/tests/test_escala_roster.py:49` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:118` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:435`

**Mutante que falta:** usar uma escala legada com dia fora do domínio, já existente antes da validação nova, e buscar outra escala válida. Também falta a exclusão concorrente da única pessoa de um posto e praça distintos. Os três testes da c7 usam o mesmo posto para ambas as pessoas. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:190` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:376`

## 10. Classes de falha e FILA

A nova contagem diária usa a juíza existente, lê o relógio local na borda e centraliza lista, painel e JSON. L1 fica atendida na exclusão concorrente corrigida pela c7. L6 usa o aplicador universal e contempla a interpretação horária aprovada. L8 usa o diálogo da casa. A duração necessária para avaliar L5 está [nao verificado]. `app/escala/alimentacao.py:332` · `app/escala/views.py:134` · `app/escala/views.py:190` · `app/escala/views.py:277` · `app/templates/core/_dialogo.html:223`

Os oito itens de FILA são:

1. **Juiz duplicado, L2 e L4.** Elegibilidade da lixeira calculada na apresentação e na porta. Leitores sem edição ainda veem controles de escrita, e filha de sistema oferece lápis que recebe 400. `app/escala/views.py:195` · `app/escala/views.py:308` · `app/escala/views_wizard.py:65` · `app/templates/escala/_tipos_resultado.html:37`
2. **Sem JS.** `+` inerte e exclusão direta por GET, herdados. `app/templates/escala/_tipos_resultado.html:27` · `app/templates/escala/_tipos_resultado.html:50` · `x_1_diff.txt:1`
3. **L7 e L10.** Legenda embarcada e emojis de lua, cópia e lixeira, herdados. `app/docs/LEIS-UI.md:77` · `app/docs/LEIS-UI.md:120` · `app/templates/escala/_tipos_resultado.html:42`
4. **Relógio legado.** O desvínculo ainda usa `datetime.date.today()`. `app/escala/views.py:421`
5. **CSV com dois leitores.** Cadastro e rótulo aceitam vírgula sobrando, enquanto `eh_dia_trabalho()` pode lançar `ValueError`. `app/escala/models.py:410` · `app/escala/models.py:969`
6. **Derivação paralela de rótulo.** Personalizada legada sem blocos pode exibir `horarios_por_dia`, mas omiti-los em `nome_canonico()`. `app/escala/models.py:449` · `app/escala/models.py:517`
7. **Opções fora da população final.** Praça e posto podem sobreviver à exclusão do último tipo que lhes fornecia pessoa. `app/escala/views.py:120` · `app/escala/views.py:132`
8. **Hierarquia legada cíclica.** Tipo invisível na árvore pode contribuir para o total. Existência na frota [nao verificado]. `app/escala/views.py:167` · `app/escala/views.py:231`

## 11. Portas de gravação de TipoEscala

| Porta | Caminho |
|---|---|
| Wizard, criação e edição | `app/escala/views_wizard.py:108` → `app/escala/services/cadastro_tipo.py:309` |
| Correção de folgas pelo chamado | `app/chamados/services/limbo_folgas.py:92` |
| Admin | `app/escala/admin.py:24` → `app/escala/services/cadastro_tipo.py:379` |
| Cópia | `app/escala/services/cadastro_tipo.py:393` |
| Derivação automática | `app/escala/services/escala_auto_executor.py:84` → `app/escala/services/cadastro_tipo.py:440` |
| Reclassificação | `app/escala/services/cadastro_tipo.py:136` |

Todas essas gravações chegam a `save()`, `full_clean()` e `_validar_semanal()`, inclusive com `update_fields`. `app/escala/models.py:899` · `app/escala/models.py:934` · `app/escala/models.py:356`

- Espaços e vírgula final com dias válidos são aceitos.
- Campo vazio em ciclo não semanal é aceito.
- Campo herdado com dias válidos é aceito em qualquer ciclo.
- CSV inválido legado pode barrar edição, cópia e reclassificação, mesmo quando o ciclo já deixou de usar o campo. `app/escala/models.py:410` · `app/escala/models.py:837` · `app/escala/services/cadastro_tipo.py:264` · `app/escala/services/cadastro_tipo.py:406`

`update`, `bulk_update`, `bulk_create` e fixtures brutas podem contornar `save()`. Não localizei porta normal que grave esse CSV por tais caminhos. Fixture, semente ou cadastro legítimo atingido na frota [nao verificado]. `app/escala/models.py:934` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:438`

---

A medida fornecida registra **5 pessoas e 5 tipos com contagem alterada**. A candidata registra **1.591 testes verdes**. Causas individuais, ocorrências reais de 500 e reexecução independente [nao verificado]. `x_4_medida.txt:3` · `x_9_red.txt:1` [nao verificado]

Conferência realizada somente em leitura, sem subagentes. Houve releitura de uma janela de `tipos_lista.html` após saída truncada. A cópia contém o filtro e os três testes da c7. Confirmação independente do HEAD [nao verificado], pois a cópia não contém metadados Git. `app/escala/views.py:130` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:213`

## 17/12 22:54 · sessao effe966516cb · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: vermelho | proximo: corrigir o preparo e repetir a medida estratificada | onde: app/ponto/registro_batida.py:483-489

## 1. Validade da medida v2

**A v2 confirma a falha de drenagem da v1, mas ainda é inconclusiva quanto à causa da lentidão em produção.** Executou 43 de 931 batidas planejadas (4,62%), com apenas 22 classificáveis pelo critério principal. (`x_1_saida_c2.md:3-4,75-78`, numeração do anexo fornecido).

### Origem dos erros

| Ocorrência | Quantidade | Classificação |
|---|---:|---|
| `RecusaDeProcedencia` | 18 | Guarda do aplicativo acionada durante o ensaio |
| `ProtectedError` | 2 | Falha do preparo instrumental |
| `falha_preparacao` | 1 | Causa específica [nao verificado] |
| `ok` | 22 | Execução completa pelo critério do roteiro |

Fonte: `x_1_saida_c2.md:5-47`.

**RecusaDeProcedencia.** O texto definido pelo aplicativo é:

```python
f'lavrar(rubricas=...): {_d} com campos sem dono declarado: {sorted(_sem_dono)}'
```

A exceção é levantada em `app/ponto/services/dia_pago.py:352-353`. Os campos concretos e a data de cada recusa são [nao verificado].

O fechamento captura essa exceção dentro do savepoint do oráculo, contabiliza a recusa, registra o erro e prossegue. Nas 18 ocorrências, o mensal retornou `processados=1`, com drenagem completa e `tempo_classificavel=true`. (`app/ponto/services/fechamento.py:1477-1527`, `x_1_saida_c2.md:5-47`).

O roteiro transforma esse registro de erro em `estado=erro` por meio de `log_numerico` e `medir_batida`. Existe, portanto, uma guarda real do aplicativo e um problema na classificação instrumental do resultado da batida. Sua ocorrência em produção é [nao verificado].

**ProtectedError.** A origem provável é a exclusão preparatória em `apagar_em_ensaio`, que executa `queryset.delete()`. Existe uma FK protegida em `PerguntaDisputa.batida_origem`. As duas ocorrências apresentam tempo medido zero. (`app/ponto/registro_batida.py:483-489`, `app/chamados/models.py:2961`, `x_1_saida_c2.md:28,39`).

O texto integral da exceção e a confirmação da relação que bloqueou cada exclusão são [nao verificado].

### O que corrigir no roteiro

- Preservar a classe, mensagem sanitizada e origem das exceções, inclusive durante o preparo. Distinguir sucesso da porta, recusa do oráculo e falha instrumental. (`app/ponto/services/fechamento.py:1509-1527`).
- Usar uma fotografia anterior à batida para evitar exclusões protegidas e alterações produzidas pelos signals de exclusão. (`app/chamados/models.py:2961`, `app/ponto/signals.py:60-62,174-176`).
- Validar a execução dos callbacks com commit efetivo em uma sombra descartável. A drenagem manual dentro do atomic altera as condições transacionais dos callbacks. (`app/ponto/services/cartorio.py:2429-2435`).
- Dimensionar o ensaio contando também o preparo. Ele consumiu aproximadamente **1.404,25 dos 1.470,09 segundos**, ou **95,5%** do tempo disponível. (`x_1_saida_c2.md:5-47,78`).

## 2. Hipótese da recomposição das tuplas

**Confirmada experimentalmente quanto ao mecanismo do Django.** (`x_1_saida_c2.md:3`).

| Campo | Resultado |
|---|---:|
| `mesma_funcao` | true |
| `mesma_tupla` | false |
| `hipotese_recomposicao_confirmada` | true |
| `callbacks_executados` na prova | 4 |
| `prova_drenagem` | ok |

Fonte: `x_1_saida_c2.md:3`.

O rollback recompõe as tuplas sobreviventes de `run_on_commit`, preservando as funções. A drenagem antiga por identidade da tupla podia reconhecer novamente um efeito já executado. (`django/utils/asyncio.py:416-419`, conforme fonte capturada no anexo).

**Nas 22 batidas ok:**

| Campo | Resultado |
|---|---:|
| `repeticoes_mensais` | 0 |
| `execucoes_mensais_por_competencia` | 22 |
| `callbacks_mensais` | 22 |
| `callbacks_total` | 67 |
| `callbacks_guardados_atomic` | 0 |
| `callbacks_restantes` | 0 |
| `drenagem_completa=true` | 22/22 |
| `competencias_tocadas=1` | 22/22 |

Fonte: `x_1_saida_c2.md:5-47,76`.

As três batidas destacadas na v1 também passaram de 101 callbacks mensais contabilizados para uma execução mensal cada, embora todas tenham apresentado `RecusaDeProcedencia` na v2. (`x_1_saida_c2.md:5-7`, referências da v1 reproduzidas em `x_3_leitura_c1.md`, `x_1_fases.tsv:283,287,408`).

A evidência sustenta fortemente a hipótese de inflação instrumental da v1. A atribuição de todas as 70 medições lentas antigas ao mesmo mecanismo permanece [nao verificado].

## 3. Quanto custa cada fase

Considerando exclusivamente as 22 batidas ok:

| Fase | Total | Média por batida | Participação |
|---|---:|---:|---:|
| Mensal | 12,766 s | 0,580 s | 33,85% |
| DiaPago | 0,295 s | 0,013 s | 0,78% |
| Cartório/célula | 18,230 s | 0,829 s | **48,34%** |
| Demais fases | 6,418 s | 0,292 s | 17,02% |
| **Total** | **37,710 s** | **1,714 s** | **100%** |

Fonte: `x_1_saida_c2.md:76`.

Considerando todo o agregado executado, que inclui os erros, o mensal responde por 37,29% e o cartório/célula por 43,66%. (`x_1_saida_c2.md:75`).

**A Transactional Outbox continua candidata estrutural, mas perdeu a primazia quantitativa demonstrada pela v1.** Retirar o mensal e DiaPago da pilha poderia alcançar aproximadamente 34,64% do tempo observado nas 22 batidas ok. O cartório/célula representa uma parcela maior, de 48,34%. (`x_1_saida_c2.md:76`, `app/docs/BACKLOG.md:819`).

O ganho efetivo da Outbox, a possibilidade de reduzir o custo do cartório e o efeito sobre a fila de travas em produção são [nao verificado]. A sombra já possuía as travas de Empresa desde o preparo, favorecendo reentradas. (`x_1_saida_c2.md:5-47`, `app/folha/export.py:599-627`).

## 4. Matriz do melhor filtro

Filtro selecionado pelo roteiro: `eventos_janelas_tocadas <= 24`.

| Métrica | Resultado |
|---|---:|
| TP | 0 |
| FP | 1 |
| FN | 0 |
| TN | 21 |
| Lentas classificáveis | 0 |
| Indeterminadas | 21 |
| Duas classes | false |

Fonte: `x_1_saida_c2.md:77`.

O filtro assinalou uma batida rápida como lenta. A sensibilidade é indefinida porque não existe nenhum positivo observado. Mesmo a matriz diagnóstica com 40 tempos completos apresenta zero positivos. (`x_1_saida_c2.md:77`).

**FOLHA-ESTRATIFICA permanece aberta.** Restam 888 batidas sequer medidas, além das 21 indeterminadas. A conferência da competência anterior também está pendente. O corte exige validação integral e conferência anterior sem ajuste. (`x_1_saida_c2.md:77-78`, `app/docs/CORTES.md:713`).

## Decisão da obra

Repetir primeiro os casos lentos identificados na v1 e controles rápidos, com preparo corrigido, classificação das recusas separada e orçamento baseado no custo integral do ensaio. A escolha da cura de maior efeito permanece pendente. (`app/docs/BACKLOG.md:819`, `app/docs/CORTES.md:713`).

Leitura somente, sem alterações de arquivos. Hash Git da cópia [nao verificado].

## 17/12 22:42 · sessao 44b6503752e8 · O317 · construtor · origem=Code

**O317 b5 — cura entregue na cópia.**

- O pedido durável passa pela apuração financeira, conforme a escolha conservadora. [fechamento.py:741](ponto/services/fechamento.py:741)
- R13 exige a atualização da rubrica após alteração da CCT pela tela. [test_o317_b1_lavra_unica.py:504](chamados/tests/test_o317_b1_lavra_unica.py:504)
- O mutante restaura a baixa antecipada da b4. Está documentado com a linha LEI-AKITA no [r.md](r.md:19).

O despacho direto ainda utiliza a comparação parcial dos insumos. [fechamento.py:2230](ponto/services/fechamento.py:2230)

Validação estática concluída. RED, mutante e suíte aguardam certificação pelo Code [nao verificado]. [nao verificado]

Commit pendente devido à proibição expressa de `git commit` no rito. [nao verificado]

## 17/12 22:36 · sessao 961df2ea3c26 · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: achado | proximo: cadeia t4 | onde: app/ponto/turnos.py:1487

Candidata t4 construída na cópia.

- **B1.** Carimbo único pelo dia atribuído pelo juiz, com RED escrito antes da cura. [turnos.py:172](ponto/turnos.py#L172)
- **B2.** Ajuda e resumo da lavra corrigidos. [lavrar_teto_do_dia.py:19](ponto/management/commands/lavrar_teto_do_dia.py#L19)
- **B3.** Caso Comercial com DNA noturno, exigindo o MotorComercial real. [test_teto_vira_aviso.py:306](ponto/tests/test_teto_vira_aviso.py#L306)
- **B4.** Doze mutantes independentes, todos conferidos com `git apply --check`. [r.md:48](r.md#L48)

**Certificação:** Django indisponível. RED comportamental, suíte e execução dos mutantes [nao verificado]. [nao verificado]

O diff está na cópia. O commit ficou pendente pela proibição de `git commit` no cabeçalho do brief. [nao verificado]

[Relatório completo com causas, testes, mutantes e linha LEI-AKITA](/home/ronald/wt-codex-motor-le-o-turno-222652/app/r.md) [nao verificado]

## 17/12 22:36 · sessao 7dc752851b43 · O317 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 7 | proximo: corrigir a validade da cobertura diante dos demais insumos financeiros | onde: app/ponto/services/fechamento.py:636

## BLOQUEIO

### B1 — A cobertura continua válida quando mudam outros insumos do dinheiro

A b4 resolveu os exemplos de alteração do corte e do cadastro de feriados do laudo b3. Entretanto, a confirmação da lavra continua restrita à identidade da chave, aos limites da janela e às linhas do calendário. `app/ponto/services/fechamento.py:636` · `app/ponto/services/fechamento.py:749`

Existe um produtor real do defeito remanescente pela tela da CCT.

1. O passivo lavra uma competência e publica um pedido durável coberto. `app/ponto/portas/regen_exportada.py:296` · `app/ponto/portas/celula.py:1533`
2. O administrador altera a prorrogação noturna da CCT vigente. A tela persiste a regra e sua trilha. `app/core/views_config.py:300` · `app/core/views_config.py:323`
3. Uma nova apuração leria a regra alterada e a entregaria ao motor. `app/core/regua_cct.py:374` · `app/core/regua_cct.py:461` · `app/ponto/services/fechamento.py:981`
4. O consumidor encontra a chave, a janela e os feriados iguais. Retorna um processado sem apurar e grava `recalculado_em`. `app/ponto/services/fechamento.py:750` · `app/chamados/reconciliador.py:1655`

A base executaria a apuração solicitada. A candidata pode perder essa oportunidade de corrigir as rubricas de dinheiro. O produtor está presente nas portas de produção. A ocorrência e o valor financeiro em produção estão [nao verificado].

## 1. Os dois bloqueios da b3

| Bloqueio anterior | Veredito |
|---|---|
| B1 — corte 21→20 conservando a competência | **Resolvido.** A janela divergente invalida a cobertura. `app/ponto/services/fechamento.py:641` |
| B1 — feriado retroativo cadastrado | **Resolvido para a alteração das linhas do calendário.** A comparação inclui data, abrangência, UF e município. `app/ponto/services/fechamento.py:632` · `app/ponto/services/fechamento.py:645` |
| B1 — pedido durável anterior | **Resolvido quanto à apropriação pela nova REGEN.** A prova acompanha somente o INSERT do próprio ato. Um pedido antigo com prova própria ainda pode receber baixa pelo predicado insuficiente. `app/ponto/portas/celula.py:1533` · `app/ponto/services/fechamento.py:750` |
| B2 — chave publicada após falha do oráculo | **Resolvido.** A exceção marca `falhou_oraculo`, impedindo a publicação da cobertura. `app/ponto/services/fechamento.py:1546` · `app/ponto/services/fechamento.py:1563` · `app/ponto/portas/regen_exportada.py:296` |

A recuperação mediante recusa de procedência tem a ressalva da fila 7. `app/ponto/services/fechamento.py:1547`

## 2. Insumos e laço

| Mudança posterior à lavra | Comportamento da b4 |
|---|---|
| Template da escala | Pode conservar a cobertura mesmo após alteração do template e invalidação do mensal. `app/escala/services/cadastro_tipo.py:310` · `app/escala/services/cadastro_tipo.py:353` · `app/ponto/services/fechamento.py:636` |
| Vínculo, vigência e âncora | A identidade do vínculo fica fora da comparação. Existem rotas próprias de regeneração e invalidação, cujo efeito depende dos dias atingidos. `app/escala/signals.py:73` · `app/escala/signals.py:145` |
| Abono e ausência parcial | A porta pode invalidar a projeção. O pedido coberto ignora inclusive `derivado_em=None`. `app/ponto/services/ausencia.py:1285` · `app/ponto/services/fechamento.py:2051` · `app/ponto/services/fechamento.py:750` |
| Justificativa aprovada | A aprovação invalida o mensal. A cobertura permanece elegível mesmo com a mudança da justificativa. `app/ponto/services/justificativa.py:235` · `app/ponto/services/fechamento.py:906` |
| CCT, aplicação da convenção e regime da empresa | Podem alterar a régua financeira conservando integralmente a cobertura. `app/core/views_config.py:323` · `app/core/services/aplicacao_convencao.py:132` · `app/colaboradores/views.py:564` · `app/core/regua_cct.py:366` |
| Transferência de empresa | A troca efetiva de `empresa_id` invalida a chave anterior. Uma ida e volta à empresa original pode restabelecer a igualdade, mesmo com outros insumos alterados. `app/colaboradores/views.py:1503` · `app/ponto/services/fechamento.py:747` |
| Passagem do tempo | O encerramento do turno pode mudar os furos afirmáveis enquanto a cobertura continua igual. `app/ponto/services/fechamento.py:500` · `app/ponto/services/fechamento.py:859` · `app/ponto/services/fechamento.py:1150` |

Essas são manifestações da mesma insuficiência de validade da cobertura. O bloqueio possui prova independente pela porta da CCT. A reprodução financeira de cada uma das demais manifestações está [nao verificado].

**Laço:** uma divergência legítima da cobertura provoca reapuração. Se esta concluir, o consumidor carimba a baixa financeira no mesmo atomic. Uma falha posterior na reconciliação conserva essa baixa. Não identifiquei laço de relavratura infinita produzido pela comparação. `app/chamados/reconciliador.py:1591` · `app/chamados/reconciliador.py:1643` · `app/chamados/reconciliador.py:1655`

## 3. Feriados, abrangência e bordas

- **Calendário comparado.** São todas as linhas de feriado no intervalo ampliado. O modelo possui abrangência nacional, estadual e municipal, sem FK de empresa ou posto. Um feriado de município alheio também invalida a cobertura. `app/core/models.py:5` · `app/core/feriados.py:27` · `app/ponto/services/fechamento.py:632`
- **Calendário efetivamente usado.** O escritor resolve os feriados de cada colaborador pelo posto do vínculo de cada dia. O juiz usa UF e município normalizado. `app/ponto/services/fechamento.py:894` · `app/core/feriados.py:57` · `app/core/feriados.py:124` · `app/core/feriados.py:135`
- **Mudança do município do posto.** A tela grava a FK e reavalia os vínculos a partir de hoje. O calendário histórico aplicável pode mudar mesmo com todas as linhas de `Feriado` intactas. É outra manifestação do bloqueio B1. `app/colaboradores/services/estrutura.py:77` · `app/colaboradores/services/vinculo.py:932` · `app/core/feriados.py:166`
- **Fuso.** A configuração é `America/Sao_Paulo`, com `USE_TZ=True`. O adaptador de competência localiza timestamps conscientes antes de extrair a data. `app/config/settings/base.py:94` · `app/ponto/services/fechamento.py:1935`
- **Bordas.** Com corte 21, julho apura 21/06–20/07 e busca batidas de 20/06–21/07. A cobertura inclui precisamente essa margem de um dia. A atribuição da jornada usa o dia resolvido pelo motor, com exclusão das jornadas pertencentes às competências adjacentes. `app/ponto/janelas.py:9` · `app/ponto/janelas.py:22` · `app/ponto/services/fechamento.py:633` · `app/ponto/motor_calculo_v2.py:2663` · `app/ponto/motor_calculo_v2.py:2713`
- A classificação da HE de feriado recebe o dia da jornada. Há também consulta ao calendário pelo vínculo em `feriado_vira_folga`. Logo, as linhas capturadas no carregamento representam parte dos insumos efetivamente usados pelo escritor. `app/ponto/motor_calculo_v2.py:3107` · `app/ponto/calculador/regras.py:406` · `app/escala/models.py:1534`

## 4. Falha ou recusa do oráculo

| Situação | Persistência e recuperação |
|---|---|
| Falha técnica durante a REGEN | Mensal e `DiaPago motor` podem permanecer gravados. O savepoint do oráculo volta. A REGEN deixa a chave ausente. `app/ponto/services/fechamento.py:1513` · `app/ponto/services/fechamento.py:1546` · `app/ponto/portas/regen_exportada.py:296` |
| Falha técnica no consumidor durável | A exceção sobe com `propagar_falha=True`, o atomic financeiro volta e `recalculado_em` permanece vazio. `app/ponto/services/fechamento.py:1557` · `app/ponto/services/fechamento.py:1572` · `app/chamados/reconciliador.py:1643` |
| Recusa de procedência | A chave fica ausente na REGEN. Entretanto, na recuperação o escritor contabiliza a recusa, mantém `falha_lavra=None` e retorna processado. O consumidor pode baixar o pedido com o oráculo ainda incompleto. `app/ponto/services/fechamento.py:1547` · `app/ponto/services/fechamento.py:1561` · `app/chamados/reconciliador.py:1655` |
| GUARDA | O veto definitivo `competencia_entregue` possui trilha e permite baixa pelo contrato existente. `app/ponto/services/fechamento.py:1604` · `app/chamados/reconciliador.py:1654` |

Quem tenta novamente é o consumidor agendado a cada minuto. Após cinco tentativas malsucedidas, o evento fica morto, visível ao vigia e fora da seleção automática. `app/config/crons.py:429` · `app/chamados/reconciliador.py:1433` · `app/chamados/reconciliador.py:1473`

No despacho direto sem cobrança viva, a recuperação depende dos callbacks existentes. A falha persistente pode terminar sem pedido financeiro durável. Essa limitação vem da base. `app/ponto/portas/celula.py:278` · `app/ponto/services/fechamento.py:2254`

## 5. FILA — sete itens

| Item | Avaliação |
|---|---|
| 1. Despachos anteriores fora do filtro | Permanece. Limpeza futura e lavra independente da célula ainda podem agendar o mensal. `app/ponto/portas/celula.py:360` · `app/ponto/portas/celula.py:1567` |
| 2. Travas e relógio | Permanecem as ordens preexistentes e leituras independentes do instante. O envelhecimento temporal da cobertura integra o bloqueio B1. `app/chamados/services/passivo_validado.py:432` · `app/ponto/portas/celula.py:274` · `app/ponto/services/fechamento.py:859` |
| 3. Agrupamento | Continua havendo um representante por competência. Uma alteração posterior de corte pode redistribuir vários dias originalmente agrupados. O alcance dessa redistribuição no lote real está [nao verificado]. `app/ponto/portas/celula.py:1524` |
| 4. Contrato amplo do retorno antecipado | Permanece. O retorno precede filtros, coleta de furos e modos de escrita. O único chamador de produção localizado com `pedido_regen` usa a combinação financeira esperada. `app/ponto/services/fechamento.py:752` · `app/chamados/reconciliador.py:1650` |
| 5. Grade parcial ou legitimamente ausente | Permanece. A grade parcial pode receber cobertura, enquanto uma lavra legitimamente sem grade deixa a chave ausente. `app/ponto/services/fechamento.py:1326` · `app/ponto/services/fechamento.py:1375` · `app/ponto/portas/regen_exportada.py:296` |
| 6. Invalidação excessiva por feriado | Nova fila. Alterações de feriados alheios provocam reapuração desnecessária. Há uma consulta adicional por conferência de cobertura. Custo medido [nao verificado]. `app/ponto/services/fechamento.py:644` |
| 7. Recusa do oráculo e recuperação direta | A recusa pode concluir a etapa financeira com oráculo incompleto. A rota direta continua sem reentrega durável garantida. São comportamentos preexistentes, preservados pela b4. `app/ponto/services/fechamento.py:1547` · `app/ponto/services/fechamento.py:2254` |

## 6. Chamadores fora do lote

| Entrada | Conferência contra o diff fornecido |
|---|---|
| Batida de chão | Continua por `registrar_batida`. O atributo da cobertura nasce exclusivamente no par do passivo. `app/api/views_core.py:649` · `app/ponto/registro_batida.py:274` · `app/chamados/services/passivo_validado.py:534` |
| HE | Decisão e revogação chamam o mensal sem cobertura da REGEN. `app/ponto/portas/he.py:250` · `app/ponto/portas/he.py:549` |
| Escala | Conserva os padrões da porta, inclusive a emissão imediata do pedido durável. `app/escala/signals.py:73` · `app/ponto/portas/celula.py:412` |
| Feriado | Conserva o recorte futuro de regeneração e o despacho preexistente. `app/ponto/services/cadastro_futuro.py:78` · `app/ponto/services/cadastro_futuro.py:95` |
| Retratação | Passa por `anotar`, com `criada=False` por padrão. `app/ponto/registro_batida.py:267` · `app/ponto/registro_batida.py:387` · `app/ponto/registro_batida.py:398` |
| POST de recálculo | Continua chamando diretamente o escritor. `app/ponto/views.py:1276` |
| Reconciliador | Pedidos sem cobertura válida continuam pela apuração habitual. Pedidos cobertos têm o retorno antecipado novo, sujeito ao bloqueio B1. `app/chamados/reconciliador.py:1650` · `app/ponto/services/fechamento.py:740` |

## 7. R1 a R12 e mutantes

O resultado fornecido registra **1.092 testes aprovados na candidata**. O RED da volta anterior registra 14 testes, três falhas e os nomes de R10, R11 e R12. `x_9_red.txt:1` · `x_9_red.txt:2` · `x_9_red.txt:3` · `x_9_red.txt:4` · `x_9_red.txt:5` [nao verificado]

| RED | Asserção semântica localizada |
|---|---|
| R1 | Uma lavra mensal e diária. `app/chamados/tests/test_o317_b1_lavra_unica.py:136` |
| R2 | Sobrevivência do retrato. `app/chamados/tests/test_o317_b1_lavra_unica.py:143` |
| R3 | Uma única Pauta. `app/chamados/tests/test_o317_b1_lavra_unica.py:160` |
| R4 | Uma lavra com hash igual. `app/chamados/tests/test_o317_b1_lavra_unica.py:170` |
| R5 | Lavra direta e durável da vizinha. `app/chamados/tests/test_o317_b1_lavra_unica.py:197` · `app/chamados/tests/test_o317_b1_lavra_unica.py:224` |
| R6 | Rollback e reaplicação. `app/chamados/tests/test_o317_b1_lavra_unica.py:258` · `app/chamados/tests/test_o317_b1_lavra_unica.py:263` |
| R7 | Recuperação dos minutos da grade. `app/chamados/tests/test_o317_b1_lavra_unica.py:295` |
| R8 | Preservação da pergunta e reapuração da competência relida. `app/chamados/tests/test_o317_b1_lavra_unica.py:336` · `app/chamados/tests/test_o317_b1_lavra_unica.py:352` |
| R9 | Próxima batida pela própria instância. `app/chamados/tests/test_o317_b1_lavra_unica.py:370` |
| R10 | Pedido anterior intacto e nova apuração do feriado. `app/chamados/tests/test_o317_b1_lavra_unica.py:418` · `app/chamados/tests/test_o317_b1_lavra_unica.py:427` |
| R11 | Nova janela e remoção da diária antiga. `app/chamados/tests/test_o317_b1_lavra_unica.py:452` · `app/chamados/tests/test_o317_b1_lavra_unica.py:453` |
| R12 | Pedido pendente durante falha técnica e recuperação posterior. `app/chamados/tests/test_o317_b1_lavra_unica.py:482` · `app/chamados/tests/test_o317_b1_lavra_unica.py:501` |

As fronteiras entre fixture e asserção do defeito estão explícitas. O dado fornecido omite os tracebacks completos dos três REDs novos. A causa efetiva de cada vermelho está [nao verificado]. A bateria de mutantes fica para o corte posterior solicitado.

**Mutante que falta:** aceitar a cobertura antiga após mudança da régua financeira, conservando empresa, colaborador, competência, janela e feriados. O RED necessário deve alterar a CCT pela porta real entre o commit da REGEN e o consumo do pedido, exigindo nova apuração da rubrica. `app/core/views_config.py:323` · `app/ponto/services/fechamento.py:750`

Também falta caracterizar expressamente a recusa `RecusaDeProcedencia`, pois R12 injeta somente `ValueError`. `app/ponto/services/fechamento.py:1547` · `app/chamados/tests/test_o317_b1_lavra_unica.py:468`

## 8. Censo dos campos do diff

| Campo ou estado | Quem escreve | Quem lê |
|---|---|---|
| `_lavras_regen_do_plantio` | Contexto do par, com restauração pelo `ExitStack`. `app/ponto/registro_batida.py:255` | REGEN e batida recém-criada. `app/ponto/portas/regen_exportada.py:266` · `app/ponto/registro_batida.py:274` |
| `lavras_completas`, `janela`, `feriados` | Escritor mensal. `app/ponto/services/fechamento.py:1563` | REGEN. `app/ponto/portas/regen_exportada.py:296` |
| `falhou_oraculo` | Inicialização e tratamento da exceção. `app/ponto/services/fechamento.py:1110` · `app/ponto/services/fechamento.py:1546` | Publicação da lavra completa. `app/ponto/services/fechamento.py:1563` |
| `pedidos_duraveis` | Porta da célula acrescenta a emissão adiada. `app/ponto/portas/celula.py:419` | REGEN executa as emissões. `app/ponto/portas/regen_exportada.py:302` |
| `lavras_regen` | REGEN publica o mapa. `app/ponto/portas/regen_exportada.py:301` | Emissor durável e callback direto. `app/ponto/portas/celula.py:1534` · `app/ponto/services/fechamento.py:2239` |
| `pedido_recalculo.chave_lavrada`, `insumos_lavrados` | INSERT da porta da célula. `app/ponto/portas/celula.py:1533` | Escritor mensal. `app/ponto/services/fechamento.py:743` · `app/ponto/services/fechamento.py:750` |
| `pedido_recalculo.autor_id`, `motivo`, `ator` | Emissor durável. `app/ponto/portas/celula.py:1526` | Escritor mensal e trilha do veto. `app/ponto/services/fechamento.py:742` · `app/ponto/services/fechamento.py:1604` |
| `EventoCelula.celula_id`, `colaborador_id`, `data` | Porta única de emissão. `app/ponto/portas/celula.py:1513` | Agrupamento e derivação financeira do consumidor. `app/chamados/reconciliador.py:1586` · `app/chamados/reconciliador.py:1648` |
| `recalculado_em`, `processado_em`, `tentativas`, `erro` | Consumidor. `app/chamados/reconciliador.py:1615` · `app/chamados/reconciliador.py:1655` | Seleção, reentrega, vigia e retenção. `app/chamados/reconciliador.py:1473` · `app/chamados/reconciliador.py:1591` · `app/chamados/reconciliador.py:1631` |
| `empresa_id`, `dia_inicio_competencia`, `mes`, `ano` | Cadastro e escritor mensal. `app/colaboradores/views.py:564` · `app/colaboradores/views.py:1503` · `app/ponto/services/fechamento.py:1405` | Juiz da janela, escritor, emissor e consumidor. `app/ponto/janelas.py:66` · `app/ponto/portas/celula.py:1528` · `app/ponto/services/fechamento.py:746` |
| `Feriado.data`, `abrangencia`, `uf`, `municipio` | Cadastro de feriados. `app/core/views_config.py:70` · `app/core/views_config.py:83` · `app/core/views_config.py:201` | Carregador e juiz de alcance, comparação da cobertura. `app/core/feriados.py:57` · `app/core/feriados.py:96` · `app/ponto/services/fechamento.py:632` |
| `minutos_previstos`, `minutos_abonados`, `minutos_realizados` | Escritor mensal e lavra/retrato de `DiaPago`. `app/ponto/services/fechamento.py:1442` · `app/ponto/services/dia_pago.py:571` | REGEN, confirmação de cobertura e grade. `app/ponto/portas/regen_exportada.py:77` · `app/ponto/portas/regen_exportada.py:296` |
| `regen['chave_lavrada']`, `regen['mudou']` | Retorno da REGEN. `app/ponto/portas/regen_exportada.py:329` | Recibo do comando e decisão de Pauta. `app/chamados/services/passivo_validado.py:472` · `app/chamados/services/passivo_validado.py:547` · `app/chamados/management/commands/materializar_passivo_validado.py:119` |

## 9. Classes que já reprovaram obra

- **Escritor fora da porta e juiz duplicado:** o diff conserva o escritor financeiro e o juiz da competência. `app/ponto/portas/regen_exportada.py:282` · `app/ponto/services/fechamento.py:1969`
- **Estado em memória sobrevivendo ao ato:** o atributo é restaurado ou removido. O mapa capturado pelos callbacks continua disponível conforme a finalidade do despacho. `app/ponto/registro_batida.py:259` · `app/ponto/services/fechamento.py:2264`
- **Relógio fora da borda:** a REGEN recebe `hoje` do ato. A apuração continua dependente do instante da própria passada. `app/chamados/services/passivo_validado.py:543` · `app/ponto/services/fechamento.py:859`
- **Except que engole:** a falha técnica do oráculo impede a cobertura. A recusa e o despacho direto conservam os limites da fila 7. `app/ponto/services/fechamento.py:1546` · `app/ponto/services/fechamento.py:2254`
- **Campo com dois significados:** `mudou` permanece destinado à decisão de Pauta. A chave publicada representa confirmação da lavra. `app/chamados/services/passivo_validado.py:547` · `app/ponto/portas/regen_exportada.py:296`
- **Selo sem mordida e dinheiro:** o bloqueio remanescente está na baixa de pedido cujo efeito financeiro já envelheceu, apesar da igualdade dos insumos hoje comparados. `app/ponto/services/fechamento.py:636` · `app/ponto/services/fechamento.py:750`

**LEI-AKITA padrao=Single Writer Principle | bloqueia pela validade insuficiente da cobertura | onde: app/ponto/services/fechamento.py:636**

Verificação em série, somente leitura. A janela de `app/ponto/portas/celula.py:479` a `:626` excedeu o limite solicitado sem justificativa prévia. Identidade Git, execução independente dos testes, mutantes e efeitos em produção [nao verificado].

## 17/12 22:29 · sessao 1b2669136722 · BO-[nome]-DESTRAVA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | proximo: bateria de mutantes e opus final | onde: app/folha/retrato_folha.py:1184

**Parecer:** a c11 atende ao recorte B. O aviso nasce na lavra, usa os juízes existentes e chega à gaveta por data, preservando as portas do C19. Não identifiquei regressão bloqueante no diff. `app/folha/retrato_folha.py:1184–1216,1258,1306,1052–1055`

### 1. Autoridade cadastral

| Caso | Resultado na nova lavra |
|---|---|
| 6x1 indefinida, sem folga fixa nem `FolgaDia` no mês civil | Publica o aviso. `app/escala/models.py:1380–1389` |
| Vínculo trocado durante o mês | Consulta o vínculo da data, respeitando a geradora e sua vigência. `app/escala/alimentacao.py:282–299` |
| Desligado | Não produz dias de retenção para alimentar o aviso. `app/folha/export.py:1338–1344` |
| Afastado | Continua sujeito ao retentor. Se houver indefinida retida e defeito cadastral confirmado, recebe o aviso. `app/folha/export.py:1333–1345,1377–1384` |
| Dia sem vínculo | Não recebe o aviso de folga, embora a ausência de vínculo também possa ter dono CADASTRO. `app/folha/retrato_folha.py:1200–1202` `app/ponto/management/commands/e6_oraculo.py:98` |
| Outra causa de retenção | Fica fora da seleção. `app/folha/retrato_folha.py:1188–1190` |

Há uma particularidade preexistente: a geradora explicitamente nomeada pela célula pode vencer mesmo com vínculo inativo sem data final. Esse comportamento está selado na própria suíte da autoridade. `app/escala/alimentacao.py:282–299` `app/escala/tests/test_o142_morto_sem_fim_nao_e_dono.py:152–157`

### 2. Dono da divergência

Com os argumentos fornecidos, o juiz devolve necessariamente `CADASTRO` na implementação atual. A chamada consagra a classificação pela autoridade existente, e a condição seguinte respeita sua eventual mudança. O teste inclusive força outra resposta e exige a retirada do aviso. `app/ponto/management/commands/e6_oraculo.py:98–110` `app/folha/tests/test_bo_deise_destrava.py:134–138`

A importação dentro do laço acrescenta acoplamento ao módulo do comando, mas o padrão já existe em serviços de produção. O ramo chamado termina antes de qualquer processamento do oráculo. Dependência indevida ou ciclo de importação demonstrado: zero. `app/escala/services/previsto_cego.py:121,155` `app/ponto/management/commands/e6_oraculo.py:98–99`

### 3. Identidade da data

**Compatível.** Os motivos e as publicações usam strings ISO. O aviso converte temporariamente para `date` ao consultar o cadastro e volta para ISO antes de gravar. As chaves diárias correspondentes continuam sendo strings na gaveta. `app/folha/portas_retencao.py:309,191–244` `app/folha/retrato_folha.py:1188,1212`

O `setdefault` reaproveita o dia existente. Se faltar estado diário para aquela data, cria sua representação visual. O rótulo anterior, quando presente, é preservado. `app/folha/retrato_folha.py:1052–1055`

### 4. Censo de escritores e leitores

| Campo ou insumo | Escritor | Leitores pertinentes |
|---|---|---|
| `tipo_ciclo`, `folga_dia_semana` | `app/escala/services/cadastro_tipo.py:156–180,263,309` | `app/escala/models.py:1380–1389` |
| `FolgaDia`, vínculo e data | `app/escala/folgas.py:210–213,356–357` | `app/escala/models.py:1388–1389` |
| Vínculo, vigência, ativa | `app/colaboradores/services/vinculo.py:289,639,841–842` | `app/escala/alimentacao.py:150–162,282–299` |
| `escala_geradora`, `veredito` | `app/ponto/portas/celula.py:344–350,1696` | `app/escala/alimentacao.py:282–299` `app/folha/export.py:1415–1441` |
| `colab`, `datas`, `motivos_por_dia` | `app/folha/fora_da_folha.py:251–279` `app/folha/retrato_folha.py:1282–1304` | União, aviso, recorte, PDF, lista, raio-X e portas. `app/folha/retrato_folha.py:101–121,970–984,1188,1353` `app/folha/portas_retencao.py:136–159` |
| `dias_sem_leitura`, `dias_sem_porta` | `app/folha/fora_da_folha.py:256–272` `app/folha/retrato_folha.py:1289–1290` | `app/folha/portas_retencao.py:174–188` `app/folha/vigia_retido_calado.py:84–87` |
| `tarefas_retencao` | `app/folha/portas_retencao.py:285–314` `app/folha/retrato_folha.py:1295` | `app/folha/portas_retencao.py:130–244` `app/folha/retrato_folha.py:1033–1065,1113–1116` |
| `avisos_cadastrais.{data,dono,texto}` | `app/folha/retrato_folha.py:1211–1215,1305–1306` | União e apresentação diária. `app/folha/retrato_folha.py:979–984,1052–1055` |
| Rótulo diário | `app/folha/portas_retencao.py:266–269` `app/folha/retrato_folha.py:1055` | `app/colaboradores/views.py:1090` `app/templates/folha/_retrato_o_que_fazer.html:92–95` |

O escritor persistente dos campos da foto continua sendo `app/folha/management/commands/lavrar_retrato_folha.py:77–79`.

**Efeito nos demais leitores:**

- PDF, lista e raio-X continuam lendo os motivos diários, sem incorporar o aviso. `app/folha/views_retrato.py:294,442–455,537`
- O pacote de testes do PDF exercita essas mesmas portas HTTP. `app/folha/tests/test_retrato_pdf_pacote.py:160,169`
- A sonda retorna antes da composição do aviso, preservando inclusive a comparação literal de rótulo. `app/folha/retrato_folha.py:1049–1055` `app/folha/management/commands/sondar_botoes_do_retrato.py:69–82`
- Vigia, contador e legenda conservam suas fontes. `app/folha/vigia_retido_calado.py:77–87` `app/folha/retrato_folha.py:153–156,1141`
- A API de prontidão da folha usa `classificar_export`. Consumo do aviso por aplicativo externo [nao verificado]. `app/api/views_mensageria.py:166–181`

### 5. Dinheiro, TXT e foto

A chave é acrescentada ao JSON do Retrato após a classificação. O TXT continua lendo `classificar_export` e os fechamentos. Seu hash é calculado sobre o conteúdo do arquivo. `app/folha/retrato_folha.py:1256–1306` `app/folha/export.py:802–851,568–579`

A relavra atualiza a mesma foto, inclusive quando apenas o aviso muda. A unicidade permanece por empresa, mês e ano. Uma competência exportada pode ter sua foto informativa relavrada pela operação existente, sem alteração do registro financeiro pelo código novo. `app/folha/models.py:350–369` `app/folha/management/commands/lavrar_retrato_folha.py:77–79`

Foto antiga sem a chave continua abrindo. O comparativo de fotos verifica a existência de mais de um retrato, sem comparar seu conteúdo. `app/folha/retrato_folha.py:1052,761–791`

Igualdade efetiva dos hashes e valores exportados em produção [nao verificado].

### 6. Frescor da gaveta

O aviso permanece como publicado até a próxima relavra bem-sucedida daquela competência. Registrar uma folga corrige o cadastro e relavra células. A atualização do Retrato ocorre pelo lavrador próprio, encadeado após `vigiar_txt_dominio` e `processar_cartorio`. `app/escala/folgas.py:350–361` `app/config/crons.py:1769–1771`

A rodada automática cobre a competência atual e a anterior. Competências mais antigas exigem lavra explícita. O intervalo efetivo de atualização em produção [nao verificado]. `app/folha/retrato_folha.py:1425–1440` `app/folha/management/commands/lavrar_retrato_folha.py:57–65`

### 7. Custo

Por empresa e competência:

- Sem candidatas, zero consultas novas.
- Com candidatas, duas consultas de carga em lote, mais uma eventual para geradoras faltantes.
- Uma consulta `exists()` por vínculo e mês civil distintos que sejam 6x1 sem folga semanal.

`app/folha/retrato_folha.py:1188–1207` `app/escala/alimentacao.py:75–79,150–162,364–370` `app/escala/models.py:1385–1389`

Portanto, há custo proporcional aos vínculos-mês candidatos, com memoização eliminando a repetição por dia. Total de consultas e tempo adicional na frota inteira [nao verificado].

### 8. RED, mutantes e delta c11

O anexo x9 registra candidata verde com 1.378 testes e RED com duas falhas, ambas nos novos testes. As mensagens completas das asserções que falharam estão [nao verificado]. `x_9_red.txt:1–4` [nao verificado]

| Teste | O que efetivamente exige | [nao verificado]
|---|---|
| Lavra e gaveta | Datas exatas, vínculo histórico, mês civil, exclusão de outro motivo e de ausência de vínculo, independência de LIMBO, memoização e leitura do aviso gravado. `app/folha/tests/test_bo_deise_destrava.py:92–138` |
| Foto unida | Preservação da segunda linha, texto por perfil, resposta devida, portão, rótulo anterior, foto legada e estados da sonda. `app/folha/tests/test_bo_deise_destrava.py:140–191` |

**Delta c11 aprovado.** O e3 extrai a função adicional para executar a lavra real em memória. Sua fixture não contém `motivos_por_dia`, portanto percorre a saída vazia do auxiliar e mantém as asserções originais de publicações e URLs. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:934–976` `app/folha/retrato_folha.py:1188–1192`

Os lambdas passam a fixar o vínculo da iteração. As asserções de fio, destino, botão e alcance continuam presentes. `app/folha/tests/test_os6_fio_unico_sem_banco.py:480–510,534–560`

**Mutante adicional a conferir:** reaproveitamento do cache cadastral entre lavras. O cenário necessário é lavrar, cadastrar uma `FolgaDia` no mês, abrir a foto antiga e relavrar. O teste atual altera a resposta do dono, sem alterar realmente a folga. `app/folha/tests/test_bo_deise_destrava.py:134–138` `app/folha/retrato_folha.py:1197–1207`

Os dublês do C19 isolam a apresentação do aviso, mas limitam a prova sobre o caminho integral de revalidação das portas no GET. `app/folha/tests/test_bo_deise_destrava.py:97–105,145–154`

### 9. Classes de reprovação e fila

Juízes novos = 0. Derivação nova de retenção = 0. O dono cadastral ocupa campo próprio, enquanto o dono mensal conserva o significado de fio. O texto do aviso corresponde literalmente ao brief e é conferido no HTML. `app/folha/retrato_folha.py:1184–1216,1256–1258,1293,1306` `app/folha/tests/test_bo_deise_destrava.py:26–27,88–90`

**Fila 2, ambas preexistentes:**

1. **Relógio da classificação.** `dias_que_seguram` recebe o dia da borda, mas `classificar_export` ainda pode consultar outro instante próximo da meia-noite. A obra não acrescenta leitura de relógio. `app/folha/fora_da_folha.py:147–154,218`
2. **Revalidação viva no GET.** O caminho anterior de destinos pode alcançar C19, Resolver e calendário. A leitura do aviso ocorre depois dessa revalidação e não acrescenta chamada ao motor. `app/folha/portas_retencao.py:247–263` `app/chamados/services/tarefa_do_dia.py:758–767` `app/colaboradores/services/calendario.py:685` `app/folha/retrato_folha.py:1037–1055`

**Despacho:** liberar para a bateria de mutantes conforme MUTANTE-SO-NO-FIM-1712-1745, antes do opus final. Resultado dessa bateria [nao verificado]. `app/docs/CORTES.md:706`

## 17/12 22:26 · sessao 5aa8a932184f · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: bloqueia 4 | fila 2 | proximo: corrigir o dia do aviso e completar a certificação dos REDs | onde: app/ponto/turnos.py:1473

## BLOQUEIOS

### B1 — O aviso pode utilizar o cadastro do dia errado

O fecho em fluxo consulta os marcos pela data civil da entrada. Os pós-passes O68b e O95 consultam pelo `data_turno`. O leitor do carimbo publica o dia atribuído pelo juiz, mesmo quando os marcos pertencem a outro dia. `app/ponto/turnos.py:1062`, `:1158`, `:1473`, `:205`.

Contraexemplo derivado pela regra:

| Insumo | Valor |
|---|---|
| Cadastro D | 21:30–05:42 |
| Cadastro D+1 | 04:00–06:00 |
| Batidas em D+1 | 00:00–08:00 |
| Dia atribuído pelo juiz | D |
| Duração registrada | 480 min |
| Teto correto de D | 732 min |
| Teto consultado no fecho | 360 min |

O juiz atribui o turno à véspera porque a saída cabe até 09:42. A candidata publica um C9 de 480 contra 360 minutos no dia D, embora o teto desse dia seja 732. `app/ponto/turnos.py:85`, `:225`, `:290`, `:1473`.

Na base, o corte inicial separaria as pontas, mas a O68b poderia fechá-las pelo teto correto de D. O leitor antigo então excluiria o par da lavra. A mudança introduz uma possibilidade de aviso indevido. `x_1_diff.patch:1`, `app/ponto/turnos.py:1062`.

**Falta um RED para essa divergência entre dia civil e dia do turno.** Execução do contraexemplo [nao verificado].

### B2 — A ajuda do comando descreve a regra revogada

`lavrar_teto_do_dia` continua anunciando pares separados pelo teto e nomeando o leitor removido. Sua execução já chama a lavra nova. O comentário do cron também descreve a separação antiga. `app/ponto/management/commands/lavrar_teto_do_dia.py:2`, `:7`, `:20`, `:27`, `app/config/crons.py:557`.

### B3 — A fixture perdeu a cobertura financeira do Comercial

A troca para `TIPO_BASE_TURNO_PARTIDO` resolve a validação do cadastro, que proíbe Comercial atravessando meia-noite. Entretanto, sem intervalo separando blocos, o motor escolhido para essa fixture noturna é `Motor12x36ComEscala`. `app/ponto/tests/test_teto_vira_aviso.py:128`, `app/escala/models.py:370`, `app/escala/servico_jornada.py:153`, `app/ponto/motor_calculo_v2.py:3989`.

Os dez domingos continuam exercitando o teto do pareador comum. A certificação financeira pelo `MotorComercial` ficou descoberta nessa fixture. O A6b cobre Comercial diurno com janela desligada. `app/ponto/turnos.py:1938`, `app/ponto/tests/test_o280_bateria_da_lei.py:2264`.

O tipo-base efetivamente gravado nos colaboradores da HJ026 [nao verificado]. Para certificar o Comercial exigido na pergunta 7, falta representar o cadastro legado correspondente.

### B4 — O RED informado não certifica a causa das falhas

O dado informa candidata verde com 9.875 testes. Entretanto, a rodada sem cura contém quatro erros de carregamento de módulos e um erro no A6. A remoção da cura também remove símbolos que os testes novos importam. `x_9_red.txt:1`, `:2`, `:3`, `app/ponto/tests/test_teto_vira_aviso.py:9`, `app/ponto/tests/test_o280_bateria_da_lei.py:2250`.

A geometria esperada pode ser conferida estaticamente. A mordida individual exige mutantes que conservem a interface nova e restaurem apenas o comportamento defeituoso. A execução dessa lista permanece [nao verificado].

## 1. Os três fechos

| Caminho | Resultado da conferência |
|---|---|
| Fluxo E→S | Corta acima de 26 h. Carimba o excesso após as guardas de pausa deslocada e degeneração. `app/ponto/turnos.py:1434`, `:1469`, `:1476` |
| O68b, inclusive L-115 posicional | Aceita acima do teto declarado, respeitando a próxima entrada. Conserva o limite sem marcos e uma exceção para candidatas recusadas na absorção. `app/ponto/turnos.py:1044`, `:1072` |
| O95 | Aceita acima do teto declarado quando existe fato posterior à pausa. Conserva o limite sem marcos. `app/ponto/turnos.py:1151`, `:1165` |
| Fecho por segmento de vínculo | Chama o mesmo pareador sobre cópias e filtra pelo dia do turno. `app/ponto/turnos.py:1929`, `:1938` |

**O teto diário ainda participa de um veto em O68b**, quando a candidata foi previamente recusada pela absorção. Essa exceção conserva o comportamento anterior dessa classe, expressamente preservada pelo brief. `app/ponto/turnos.py:1362`, `:1071`, `x_4_brief.md:1`.

O limite superior comum é `dur_s > 26 * 3600`. Assim, 1.560 minutos passam pela guarda e 1.561 são recusados nos três fechos, sujeitos às demais condições de aceitação. `app/ponto/turnos.py:377`, `:380`, `:1072`, `:1165`, `:1434`.

A igualdade nas três portas individualmente ainda carece de prova executada. Os controles novos cobrem o fluxo sem marcos e o cadastro de 23 horas. `app/ponto/tests/test_teto_vira_aviso.py:39`, `:49`.

## 2. Leitores e efeitos

| Leitor | O que lê | Antes | Depois |
|---|---|---|---|
| Lavra C9 | Carimbo do pareador | Aberto + saída órfã | Par fechado acima do teto. `app/ponto/services/teto_na_lista.py:56` |
| Cadastro x Realidade | Snapshot, dia e dono | Par separado | Excesso para conferência, com significado histórico preservado. `app/escala/services/cadastro_realidade.py:427` |
| Espelho | Turnos, grade, ata, resultado e DiaPago | Entrada potencialmente ausente | Pode recuperar a entrada e apresentar as duas pontas. `app/ponto/services/espelho.py:462`, `:632`, `:746`, `:784` |
| Gestão de HE | Pontas do espelho e decisão vigente | Pendência incompleta quando faltava a borda | Pendência pelos minutos das duas pontas. `app/ponto/services/he_pendente_lavrado.py:96`, `app/ponto/services/gestao_he.py:295` |
| Motor | Geometria do par e cadastro da janela | Turno aberto ou órfão | Período fechado submetido às regras vigentes de apuração. `app/ponto/motor_calculo_v2.py:551`, `:1950`, `:3053` |
| Vigia do fio | Dia e dono da lista | Divergência do par separado | Dia e dono do aviso lavrado. `app/chamados/services/vigia_fio.py:197` |

Nenhum desses leitores converte diretamente `_excesso_do_teto` em HE, desconto ou falta. O único consumidor de produção do carimbo novo encontrado é o leitor de C9. A geometria alterada, por sua vez, chega ao cálculo financeiro existente. `app/ponto/turnos.py:186`, `app/ponto/services/teto_na_lista.py:56`, `app/ponto/motor_calculo_v2.py:1830`, `:1945`.

## 3. Escritores e leitores dos campos alterados

| Campo | Quem escreve | Quem lê |
|---|---|---|
| `timestamp`, `tipo`, identidade da batida | Registro de batida e modelo | Pareador, atribuição de papel e leitor do carimbo. `app/ponto/registro_batida.py:223`, `app/ponto/models.py:28`, `app/ponto/turnos.py:190`, `:1392` |
| `marcos_por_dia`, `hi`, `hf` | Provedor do DNA | Teto e fechos. `app/escala/utils.py:85`, `app/ponto/turnos.py:73`, `:1938` |
| `papel_por_minuto` | Leitor da ata | Pareador e saída posicional. `app/ponto/turnos.py:1542`, `:974`, `:1291` |
| `entrada`, `saida`, `batidas`, `aberto`, `cross_meianoite`, `data_turno` | `_mk` e pós-passes | Motor, grade, espelho e C9. `app/ponto/turnos.py:306`, `:1077`, `:1170`, `:1938` |
| `separadas_na_absorcao` | Ramo de absorção, por identidade das instâncias | Exclusivamente O68b. `app/ponto/turnos.py:1211`, `:1362`, `:1071` |
| `_excesso_do_teto` | `_declara_excesso_do_teto`, chamado pelos três fechos | `pares_acima_do_teto`. `app/ponto/turnos.py:172`, `:196`, `:1076`, `:1169`, `:1476` |
| `teto_min`, `vao_min` | Leitor do carimbo, convertendo segundos em minutos | Lavra e detalhe C9. `app/ponto/turnos.py:205`, `app/ponto/services/teto_na_lista.py:70`, `app/escala/services/cadastro_realidade.py:439` |
| `colab`, `empresa`, `data`, `competencia`, `entrada`, `saida`, `hi`, `hf`, `ec`, `template_id`, `dono` | `medir`, com vínculo do dia e dono do E6 | Agregação, lista C9 e respectivas ações. `app/ponto/services/teto_na_lista.py:65`, `:83`, `app/escala/services/cadastro_realidade.py:434`, `:1094` |
| `pares_fechados`, `rotulo`, `onde_olha`, `itens`, totais e erros | `medir` | Lavra, comando e lista. Outros consumidores dos metadados [nao verificado]. `app/ponto/services/teto_na_lista.py:85`, `:96`, `app/ponto/management/commands/lavrar_teto_do_dia.py:28`, `app/escala/services/cadastro_realidade.py:431` |
| `chave`, `escopo`, `escopo_id`, `data_ref`, `data_ini`, `numerador`, `denominador`, `valor`, `detalhe` | `lavrar` | `ultimo_lavrado`, pela chave histórica e ordenação do snapshot. `app/ponto/services/teto_na_lista.py:96`, `:106` |
| `codigo`, `ec_do_dia`, `template_do_dia`, `dono_do_dia`, `detalhe` da assinatura | `_teto_do_dia` | Lista, ação por dono e vigia. `app/escala/services/cadastro_realidade.py:434`, `:1090`, `:1290` |

O carimbo conserva duração e teto em segundos, fazendo uma única conversão para minutos na publicação. A inconsistência encontrada está na associação dos marcos ao dia, descrita em B1. `app/ponto/turnos.py:183`, `:205`.

## 4. Snapshot histórico e competências

- **Snapshot antigo.** A chave `par_separado_pelo_teto` permanece. Ausência do marcador `pares_fechados` produz o texto «par separado na apuração da época». O teste cobre a leitura sem marcador e sem dono. `app/ponto/services/teto_na_lista.py:13`, `:106`, `app/escala/services/cadastro_realidade.py:431`, `app/ponto/tests/test_col129_teto_vira_lista.py:140`.
- **09 guardada.** A guarda continua cadastrada exclusivamente para 09/2026, condicionada à entrega da empresa, com veto no escritor financeiro. A integridade efetiva dos valores gravados e do TXT [nao verificado]. `app/ponto/services/fechamento.py:39`, `:747`, `:769`, `:1085`.
- **10, 11 e 12.** A geometria nova independe da competência. O recálculo por evento permanece sujeito à L-113 e à guarda preexistente. Isso atende à emenda COMP11-SEM-TRAVA. `app/ponto/turnos.py:1434`, `app/ponto/services/fechamento.py:2145`, `app/docs/LEIS.md:161`.

A lista financeira nominal ao DP, exigida antes do pouso, permanece [nao verificado]. [nao verificado]

## 5. Delta t3 e feriado

**A expectativa de 432 minutos está correta pela regra e pelo cadastro da fixture.** A L-086 emendada determina a dobra conforme o ciclo. O ciclo cadastrado é 6x1, com trabalho em feriado, jornada 21:30–05:42 e ausência de pausa batida. `app/docs/LEIS.md:120`, `app/ponto/tests/test_teto_vira_aviso.py:128`, `:139`, `:153`.

A conta é:

| Componente | Minutos |
|---|---:|
| Vão real | 780 |
| Antecipação pendente | 240 |
| Prorrogação pendente | 48 |
| Base da HE | 492 |
| Intrajornada suprimida indenizada | −60 |
| **Dobra prevista** | **432** |

A janela existente limita a base da HE aos marcos, preservando a cauda noturna no trabalhado. O escritor da dobra desconta o suprimido da base. `app/ponto/motor_calculo_v2.py:1945`, `:1994`, `:2011`, `:3057`, `:3076`.

A asserção t3 cobra `(432, 0, 432, 432)` nas quatro rubricas de extra. A decomposição específica da intrajornada e da base da HE poderia receber asserções próprias. `app/ponto/tests/test_teto_vira_aviso.py:219`.

### A lavra pelo cartório esvazia o RED do teto?

**Não.** O cartório monta a grade que consome o turno do juiz e grava as lâmpadas. A ata realimentará o pareador com os papéis das batidas. Mesmo quando a ata declara E e S, o fecho em fluxo continua sujeito à guarda de duração. `app/ponto/services/cartorio.py:1370`, `app/escala/utils.py:2084`, `app/ponto/turnos.py:1542`, `:1434`.

A fixture exige diretamente o par fechado e o C9 com teto 732 e vão real. Portanto, restaurar o corte diário deve derrubar essas asserções independentemente de a ata conseguir alimentar o cálculo financeiro. `app/ponto/tests/test_teto_vira_aviso.py:188`, `:194`. Execução desse mutante [nao verificado].

## 6. Selos e mutantes

| Teste novo ou invertido | Mordida esperada pela leitura estática | [nao verificado]
|---|---|
| Col129 A e col638 E | Fecho acima do teto, com aviso. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:36`, `:69` |
| F, cópias por PK | Uma única publicação do par. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:84` |
| Col879 | Par de 1.287 min com papel válido explicitamente fornecido. `app/ponto/tests/test_h_portao_teto_do_dia.py:23` |
| A6 | Par de 1.020 min, aviso sobre 960 e trabalhado preservado. `app/ponto/tests/test_o280_bateria_da_lei.py:2248` |
| A6b e v3 | Conservação da expectativa financeira com janela desligada. `app/ponto/tests/test_o280_bateria_da_lei.py:2264`, `:3854` |
| L-115 | Candidata posicional de 752 min fecha acima de 720. `app/ponto/tests/test_saida_pela_posicao_entre_turnos.py:249` |
| Pausa deslocada | Somente a saída definitiva recebe o carimbo. `app/ponto/tests/test_teto_vira_aviso.py:81` |
| O95 | A candidata entra como pausa, há fato posterior e o fecho supera o teto. `app/ponto/tests/test_teto_vira_aviso.py:93` |
| 23 h previstas | 26 h + 1 min é recusado apesar do teto diário maior. `app/ponto/tests/test_teto_vira_aviso.py:49` |
| Lista C9, dono e correção cadastral | Publicação, ação pelo dono e retirada do aviso após correção. `app/ponto/tests/test_col129_teto_vira_lista.py:71`, `:212`, `:250` |
| Domingos e feriado | Par, C9, entrada do espelho, pendência e rubricas. `app/ponto/tests/test_teto_vira_aviso.py:224`, `:227` |

Os controles de degeneração, L-084, nova entrada, 39 horas, absorção e plantão com pausa conservam suas expectativas geométricas. A inclusão de uma terceira batida nos testes de dono BATIDA preserva um furo real para o juiz existente. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:50`, `:96`, `app/ponto/tests/test_o68b_fecha_aberto_com_saida_seguinte.py:133`, `app/ponto/tests/test_teto_vira_aviso.py:57`, `:67`, `app/ponto/tests/test_col129_teto_vira_lista.py:212`.

Além da lista prevista no brief, faltam estes mutantes ou contraexemplos:

- Selecionar os marcos pela data civil quando o par pertence à véspera, conforme B1. `app/ponto/turnos.py:1473`.
- Retirar a limpeza de `_excesso_do_teto` e reaproveitar as mesmas instâncias com cadastro corrigido. `app/ponto/turnos.py:1294`.
- Retirar isoladamente o limite de 26 h da O95, com candidata interna e fato posterior. `app/ponto/turnos.py:1165`.
- Exercitar o Comercial legado nas três portas com janela ativa. `app/ponto/motor_calculo_v2.py:3484`, `:3898`.

A execução individual permanece [nao verificado].

## 7. Vazamento do relógio

A correção com `enterClassContext` registra a limpeza mesmo quando o setup da classe falha. `app/ponto/tests/test_teto_vira_aviso.py:107`.

A hipótese do vazamento é compatível com as duas falhas anteriores:

- `regen_previsto_exato:321` compara hashes cuja representação depende de `repr`, sensível à representação dos datetimes. `app/ponto/management/commands/lavrar_dias_pagos.py:79`.
- `o140:123` exige avanço de `lavrado_em`. Um relógio congelado pode deixar os dois carimbos iguais. `app/ponto/tests/test_o140_apurar_furo_da_exportada.py:123`, `app/ponto/services/dia_pago.py:708`.

A causalidade efetiva das duas falhas [nao verificado]. O relato t2 informa reprodução isolada do hash, mas não execução integrada conclusiva do O140.

## FILA

1. **Substituição de geometria pela ata no motor.** O caminho preexistente pode inserir o período reconhecido pela ata sem consultar o novo limite comum. A prova integrada para uma ata com par acima de 26 h permanece [nao verificado]. `app/ponto/motor_calculo_v2.py:678`, `:717`, `:736`.
2. **HE fora da vigência da janela.** O cálculo existente pode admitir as pontas cruas quando a janela não se aplica. O C9 é informativo. A incidência financeira disso na frota permanece [nao verificado]. `app/ponto/motor_calculo_v2.py:1830`, `:1927`.

O laudo foi feito por leitura estática da cópia e dos anexos. A confirmação independente do hash Git, a execução dos mutantes e os valores de produção permanecem [nao verificado].

## 17/12 22:25 · sessao 86c0d95a5d74 · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: achado | proximo: executar prova do savepoint e medir com a drenagem corrigida | onde: app/ponto/services/fechamento.py:1476

### 1. Hipótese

O requirements fixa **Django 5.2.14**. A implementação instalada de `django/db/backends/base/base.py` estava indisponível na cópia. A tentativa de leitura pelo Docker encontrou uma restrição de acesso e a solicitação de execução externa foi rejeitada. A recomposição das tuplas permanece [nao verificado]. (`app/requirements.txt:13`)

A hipótese continua prioritária. O mensal executa a lavratura do oráculo dentro de um savepoint e captura suas exceções. O instrumento anterior conserva as entradas executadas na fila, permitindo que uma eventual reconstrução das tuplas provoque novas execuções da mesma função. (`app/ponto/services/fechamento.py:1476-1519`, `x_1_roteiro_c1.md`, função `executar_mensais`, linha [nao verificado])

O roteiro abaixo inclui uma prova executável desse mecanismo e imprime o arquivo e as linhas da implementação efetivamente instalada na sombra.

### 2. Recorte

Em 16/12 foram observados 1.143 POSTs, conforme o anexo. Aplicando o p50 de 1,24 s, uma passagem por 1.143 batidas demandaria aproximadamente **1.417 segundos**. Duas passagens demandariam 2.835 segundos. O número efetivo de batidas persistidas e o custo corrigido permanecem [nao verificado]. (`x_3_sonda_c1.md:7-29`, `x_1_fases.tsv:4-426`)

O roteiro calcula o universo na sombra e adota:

- Duas modalidades se a estimativa couber no orçamento.
- Uma passagem integral por `registrar` se couber. Nesse caso, **k=1**.
- Caso contrário, todas as batidas dos colaboradores lentos identificáveis e uma amostra sistemática do complemento, ordenado por `criado_em, pk`, com `k` calculado e publicado. [nao verificado]

**Limitação do dado recebido:** das 37 batidas lentas, somente três IDs estão disponíveis no texto. A identificação integral dos 28 colaboradores lentos e das batidas rápidas do x_2 permanece [nao verificado]. O roteiro declara essa limitação caso precise recorrer à amostragem. (`x_1_fases.tsv:283,287,408`)

### 3. Roteiro completo

Compatível por leitura com a porta `--rodar`. Executabilidade na sombra [nao verificado]. (`bin/sombra.sh:618-628`)

```python
# PILHA-DA-BATIDA-RECALCULO-INLINE
# Segunda medida: drenagem destrutiva dos callbacks.
# Somente sombra. Cada batida termina em rollback.
# Executabilidade anterior ao ensaio: [nao verificado].

import io
import os
import sys
import json
import math
import signal
import inspect
import logging
import django

from collections import Counter, defaultdict
from contextlib import (
    contextmanager, ExitStack, redirect_stdout, redirect_stderr,
)
from datetime import date, datetime, time, timedelta
from functools import wraps, lru_cache
from time import perf_counter
from unittest.mock import patch
from zoneinfo import ZoneInfo

INICIO = perf_counter()
TETO = 1500
ATE_MEDIR = INICIO + 1470

from django.conf import settings
from django.db import connection, transaction
from django.db.models.signals import post_save

from colaboradores.models import Colaborador
from ponto.models import Batida, FechamentoMensal
from escala.models import CelulaDia, EventoCelula
from chamados.models import ChamadoColaborador, PerguntaDisputa

from ponto import registro_batida as registro, turnos
from ponto.services import fechamento, dia_pago, cartorio
from ponto.services.efeito_mensal import EfeitoMensalDeUmDia
from ponto.portas import celula
from ponto.janelas import janela_fechamento
from ponto.management.commands.detectar_ausencias import Command
from folha import export
from chamados.services import disputa_emissao
from chamados.services.trava_do_colaborador import _TravaDoColaborador
from chamados import push_utils, fcm_utils [nao verificado]

DIA = date(2026, 12, 16)
FUSO = ZoneInfo("America/Sao_Paulo")
P50_X2 = 1.24
LIMIAR_S = 5.0
NV = "[nao verificado]"

# IDs efetivamente presentes no anexo x_2.
# x_1_fases.tsv:283,287,408
BATIDAS_LENTAS_X2 = {183393, 183395, 183456}

# Pode receber a lista integral se disponibilizada posteriormente.
COLABS_LENTOS_X2 = set()

FASES = (
    "trava_empresa", "mensal", "dia_pago", "cartorio_celula",
    "emissao", "push_mock", "resto", [nao verificado]
)

SENTINELAS = (export._TravaDaEntrega, _TravaDoColaborador)
SAIDA = sys.stdout
ATUAL = None
EMPRESAS = {}


class Prazo(BaseException):
    pass


def expirar(*args):
    raise Prazo()


def conferir_prazo():
    if perf_counter() >= ATE_MEDIR:
        raise Prazo()


def emitir(tipo, **dados):
    print(json.dumps(
        {"registro": tipo, **dados},
        ensure_ascii=True,
        default=str,
    ), file=SAIDA, flush=True)


class Descarte(io.TextIOBase):
    def write(self, texto):
        return len(texto)


def exigir_sombra():
    # app/config/settings/sombra.py:47-65
    assert os.environ.get("DJANGO_SETTINGS_MODULE") == "config.settings.sombra"
    assert settings.HASNER_SOMBRA
    assert settings.BANCO_DE_ENSAIO
    assert connection.settings_dict["NAME"] == "sombra"
    assert connection.settings_dict["HOST"] == "sombra_db"
    assert connection.schema_name == "juliani"
    assert not connection.in_atomic_block
    assert connection.get_autocommit()
    assert not connection.run_on_commit

    with connection.cursor() as cursor:
        cursor.execute("SELECT current_database(), current_schema()")
        assert cursor.fetchone() == ("sombra", "juliani")


class Medidor:
    def __init__(self, colaborador_id=None):
        self.cid = colaborador_id
        self.segundos = Counter()
        self.queries = Counter()
        self.chamadas = Counter()
        self.pilha = []
        self.competencia = None
        self.competencias = []
        self.execucoes = Counter()
        self.eventos = []
        self.dias_salvamento = set()
        self.dias_cartorio = set()
        self.dias_ato = set()
        self.dias_cartorio_ato = set()
        self.eventos_ato = []
        self.travas = []
        self.sql_trava = []
        self.inicio_posse = {}
        self.escopos_mensais = []
        self.push = Counter() [nao verificado]
        self.erros = Counter()
        self.avisos = 0
        self.callbacks = []
        self.callback_atual = None
        self.callbacks_restantes = 0
        self.callbacks_guardados_atomic = 0
        self.drenagem_completa = False

    @contextmanager
    def fase(self, nome):
        inicio = perf_counter()
        quadro = [nome, 0.0]
        competencia = self.competencia

        self.pilha.append(quadro)
        self.chamadas[nome] += 1
        try:
            yield
        finally:
            duracao = perf_counter() - inicio
            exclusivo = duracao - quadro[1]
            self.pilha.pop()
            self.segundos[nome] += exclusivo

            if competencia is not None:
                competencia["segundos_fases"][nome] += exclusivo
            if self.pilha:
                self.pilha[-1][1] += duracao

    def executar_sql(self, execute, sql, params, many, context):
        conferir_prazo()
        fase = self.pilha[-1][0] if self.pilha else "resto"
        self.queries[fase] += 1

        if self.competencia is not None:
            self.competencia["queries_fases"][fase] += 1

        # app/folha/export.py:612-613
        aquisicao = (
            fase == "trava_empresa"
            and "FOR NO KEY UPDATE" in str(sql).upper()
        )
        inicio = perf_counter()

        try:
            resultado = execute(sql, params, many, context)
        except Exception as exc:
            self.erros[type(exc).__name__] += 1
            raise

        if aquisicao:
            fim = perf_counter()
            self.sql_trava.append((fim - inicio, fim))

        return resultado

    def repeticoes(self):
        return [
            {"empresa_id": emp, "ano": ano, "mes": mes,
             "colaborador_id": cid, "execucoes": n}
            for (emp, ano, mes, cid), n in self.execucoes.items()
            if n > 1
        ]

    def resultado(self):
        return {
            "total_s": sum(self.segundos.values()),
            "segundos_fases": {f: self.segundos[f] for f in FASES},
            "queries_fases": {f: self.queries[f] for f in FASES},
            "queries_total": sum(self.queries.values()),
            "chamadas_fases": dict(self.chamadas),
            "competencias": self.competencias,
            "execucoes_mensais_por_competencia": [
                {"empresa_id": emp, "ano": ano, "mes": mes,
                 "colaborador_id": cid, "execucoes": n}
                for (emp, ano, mes, cid), n in self.execucoes.items()
            ],
            "repeticoes_mensais": self.repeticoes(),
            "eventos_mensais": self.eventos,
            "eventos_ato": self.eventos_ato,
            "dias_julgados": len(self.dias_ato),
            "dias_julgados_cartorio": len(self.dias_cartorio_ato),
            "travas": self.travas,
            "escopos_mensais": self.escopos_mensais,
            "aquisicao_sql_empresa_s": sum(s for s, _ in self.sql_trava),
            "push_mock": dict(self.push), [nao verificado]
            "erros": sum(self.erros.values()),
            "classes_erro": dict(self.erros),
            "avisos": self.avisos,
            "callbacks": self.callbacks,
            "callbacks_total": len(self.callbacks),
            "callbacks_mensais": sum(c["mensal"] for c in self.callbacks),
            "callbacks_restantes": self.callbacks_restantes,
            "callbacks_guardados_atomic": self.callbacks_guardados_atomic,
            "drenagem_completa": self.drenagem_completa,
        }


def cronometrar(funcao, fase):
    @wraps(funcao)
    def executar(*args, **kwargs):
        m = ATUAL
        if m is None:
            return funcao(*args, **kwargs)

        with m.fase(fase):
            return funcao(*args, **kwargs)

    return executar


def instalar_wraps(patches):
    def instalar(objeto, nome, fase):
        patches.enter_context(patch.object(
            objeto, nome, cronometrar(getattr(objeto, nome), fase)
        ))

    # app/folha/export.py:599-627
    original_trava = export.travar_entrega

    @wraps(original_trava)
    def travar_empresa(empresa_id):
        m = ATUAL
        if m is None:
            return original_trava(empresa_id)

        reentrada = empresa_id in export.entregas_travadas()
        indice = len(m.sql_trava)
        inicio = perf_counter()

        with m.fase("trava_empresa"):
            resultado = original_trava(empresa_id)

        fim = perf_counter()
        sqls = m.sql_trava[indice:]

        if not reentrada:
            m.inicio_posse[empresa_id] = sqls[-1][1] if sqls else fim

        m.travas.append({
            "empresa_id": empresa_id,
            "reentrada": reentrada,
            "aquisicao_s": fim - inicio,
            "select_for_update_s": sum(s for s, _ in sqls),
            "selects": len(sqls),
        })
        return resultado

    patches.enter_context(patch.object(
        export, "travar_entrega", travar_empresa
    ))

    # app/ponto/services/fechamento.py:2243-2263
    original_escopo = fechamento._colaborador_do_evento_travado

    @contextmanager
    def escopo_mensal(cid):
        m = ATUAL
        inicio = perf_counter()
        indice = len(m.sql_trava) if m is not None else 0
        entrada = None

        try:
            with original_escopo(cid) as colab:
                entrada = perf_counter()
                EMPRESAS[colab.pk] = colab.empresa_id
                yield colab
        finally:
            if m is not None:
                fim = perf_counter()
                sqls = m.sql_trava[indice:]
                m.escopos_mensais.append({
                    "colaborador_id": cid,
                    "escopo_total_s": fim - inicio,
                    "posse_ate_sair_escopo_s": (
                        fim - sqls[0][1] if sqls else NV
                    ),
                    "depois_entrada_contexto_s": (
                        fim - entrada if entrada is not None else NV
                    ),
                })

    patches.enter_context(patch.object(
        fechamento, "_colaborador_do_evento_travado", escopo_mensal
    ))

    # app/ponto/services/fechamento.py:627,697-728,2195-2197
    original_mensal = fechamento.recalcular_fechamento_mes

    @wraps(original_mensal)
    def mensal(mes, ano, empresa_id=None, colaborador_ids=None,
               *args, **kwargs):
        m = ATUAL
        if m is None:
            return original_mensal(
                mes, ano, empresa_id, colaborador_ids, *args, **kwargs
            )

        if colaborador_ids is not None:
            colaborador_ids = list(colaborador_ids)

        item = {
            "mes": mes,
            "ano": ano,
            "callback": m.callback_atual,
            "colaborador_ids": colaborador_ids,
            "processados": NV,
            "segundos_fases": Counter(),
            "queries_fases": Counter(),
        }

        anterior = m.competencia
        m.competencia = item
        m.competencias.append(item)
        inicio = perf_counter()

        try:
            with m.fase("mensal"):
                # O caminho da batida nomeia um colaborador.
                # Para eventual escopo amplo, usa o universo canonico.
                if colaborador_ids is None:
                    qs = fechamento.universo_da_competencia(
                        mes, ano, empresa_id
                    )
                    lote = kwargs.get("_empresas_do_lote")
                    if lote is not None:
                        qs = qs.filter(empresa_id__in=lote)

                    donos = list(qs.values_list("pk", "empresa_id"))
                    item["consulta_instrumentacao_escopo"] = True
                else:
                    donos = [
                        (cid, EMPRESAS.get(cid))
                        for cid in dict.fromkeys(colaborador_ids)
                    ]
                    item["consulta_instrumentacao_escopo"] = False

                chaves = []
                for cid, emp in donos:
                    if emp is None:
                        m.erros["empresa_desconhecida"] += 1
                    chave = (emp, ano, mes, cid)
                    chaves.append(chave)
                    m.execucoes[chave] += 1

                    if m.execucoes[chave] > 1:
                        m.erros["repeticao_mensal"] += 1

                item["chaves"] = chaves

                resultado = original_mensal(
                    mes, ano, empresa_id, colaborador_ids,
                    *args, **kwargs
                )

            if isinstance(resultado, int):
                item["processados"] = resultado
            elif isinstance(resultado, tuple) and isinstance(resultado[0], int):
                item["processados"] = resultado[0]

            return resultado
        finally:
            item["total_inclusivo_s"] = perf_counter() - inicio
            m.competencia = anterior

    patches.enter_context(patch.object(
        fechamento, "recalcular_fechamento_mes", mensal
    ))

    # app/ponto/registro_batida.py:254-262
    original_evento = fechamento.recalcular_por_evento

    @wraps(original_evento)
    def evento(colaborador, quando, **kwargs):
        if ATUAL is not None:
            dias = kwargs.get("dias_da_jornada")
            ATUAL.eventos.append({
                "colaborador_id": getattr(colaborador, "pk", colaborador),
                "dias": [
                    fechamento._so_a_data(d)
                    for d in ((quando,) if dias is None else dias)
                ],
                "motivo_batida": kwargs.get("motivo") in (
                    "batida", "batida com conflito revisado"
                ),
                "serializar": bool(kwargs.get("serializar")),
            })

        return original_evento(colaborador, quando, **kwargs)

    patches.enter_context(patch.object(
        fechamento, "recalcular_por_evento", evento
    ))

    # app/ponto/turnos.py:3281-3293
    original_julgamento = turnos.julgamento_do_salvamento

    @wraps(original_julgamento)
    def julgamento(batida, *args, **kwargs):
        resultado = original_julgamento(batida, *args, **kwargs)
        if ATUAL is not None:
            ATUAL.dias_salvamento.update(
                (batida.colaborador_id, d) for d in resultado.dias
            )
        return resultado

    patches.enter_context(patch.object(
        turnos, "julgamento_do_salvamento", julgamento
    ))

    # app/ponto/services/cartorio.py:2397-2503
    original_julgar = cartorio.julgar_celula

    @wraps(original_julgar)
    def julgar(colaborador, data, *args, **kwargs):
        m = ATUAL
        if m is None:
            return original_julgar(colaborador, data, *args, **kwargs)

        with m.fase("cartorio_celula"):
            resultado = original_julgar(
                colaborador, data, *args, **kwargs
            )

        if resultado is not None:
            m.dias_cartorio.add((colaborador.pk, data))
        return resultado

    patches.enter_context(patch.object(cartorio, "julgar_celula", julgar))
    instalar(cartorio, "julgar_colab", "cartorio_celula")

    # app/ponto/services/fechamento.py:1425-1519
    instalar(dia_pago, "lavrar", "dia_pago")

    # app/ponto/portas/celula.py:1488-1547,1615,1786-1821
    for nome in (
        "lavrar_veredito", "carimbar", "carimbar_precedencia",
        "salvar_e_emitir", "emitir_evento_celula",
    ):
        instalar(celula, nome, "cartorio_celula")

    # app/ponto/services/cartorio.py:32
    instalar(cartorio, "carimbar", "cartorio_celula")
    instalar(cartorio, "carimbar_precedencia", "cartorio_celula")

    # app/ponto/management/commands/detectar_ausencias.py:574,822
    instalar(Command, "_abrir_chamado", "emissao")
    instalar(Command, "_repassar_sem_par", "emissao")

    # app/chamados/services/disputa_emissao.py:301,649,1046,1347
    for nome in (
        "gerar_perguntas_disputa", "criar_ou_atualizar_disputa",
        "criar_disputa_a_partir_de_chamados_orfaos",
        "criar_disputa_ancora_de_chamado",
    ):
        instalar(disputa_emissao, nome, "emissao")

    # app/chamados/models.py:899-900,1120-1121,3313
    for classe, nome in (
        (ChamadoColaborador, "abrir"),
        (ChamadoColaborador, "criar"),
        (PerguntaDisputa, "abrir"),
    ):
        original = classe.__dict__[nome].__func__
        patches.enter_context(patch.object(
            classe, nome, classmethod(cronometrar(original, "emissao"))
        ))

    # app/chamados/push_utils.py:12-120
    # app/chamados/fcm_utils.py:49-106
    def mock_push(nome, retorno):
        def executar(*args, **kwargs):
            if ATUAL is not None:
                with ATUAL.fase("push_mock"): [nao verificado]
                    ATUAL.push[nome] += 1 [nao verificado]
            return retorno
        return executar

    for nome in ("push_dp", "push_supervisao"): [nao verificado]
        patches.enter_context(patch.object(
            push_utils, nome, mock_push(nome, None) [nao verificado]
        ))

    for nome in ("push_colaborador", "_enviar_push_usuario"): [nao verificado]
        patches.enter_context(patch.object(
            push_utils, nome, mock_push(nome, { [nao verificado]
                "ok": False, "motivo": "sombra",
                "enviadas": 0, "expiradas": 0, "falhas": 0,
            })
        ))

    for nome in ("push_fcm", "push_fcm_colaborador"): [nao verificado]
        patches.enter_context(patch.object(
            fcm_utils, nome, mock_push(nome, {
                "ok": False, "motivo": "sombra",
                "token_invalido": False,
            })
        ))

    def log_numerico(logger, record):
        m = ATUAL
        if m is None:
            return

        if record.levelno >= logging.WARNING:
            m.avisos += 1

        if record.exc_info and record.exc_info[0]:
            m.erros[record.exc_info[0].__name__] += 1
            return

        mensagem = str(re

[truncado em 20000 de 47885 caracteres]

## 17/12 22:15 · sessao dc952c1bf03b · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: achado | proximo: corrigir a drenagem dos callbacks e repetir a medida estratificada | onde: app/ponto/services/fechamento.py:1477

**O mensal responde por 96,94% do tempo lento medido. Entretanto, todas as medições lentas atingiram o limite artificial de callbacks do instrumento.** Isso compromete a atribuição causal dos 527 POSTs lentos de produção. (`x_1_fases.tsv:4-426`, x_2, função `executar_mensais`, linha original [nao verificado]).

## 1. Distribuição dos tempos

O TSV entregue contém **423 medições de 212 batidas distintas**, envolvendo 158 colaboradores. São 212 reapresentações e 211 registros. Todas pertencem à recepção de 16/12. A conferência de 15/12 ficou pendente. (`x_1_fases.tsv:1-426`, numeração do anexo recebido).

Percentis calculados por interpolação linear, em segundos, sobre as 423 linhas, inclusive falhas. A participação usa exclusivamente as 70 linhas com `total_s > 5`. (`x_1_fases.tsv:4-426`).

| Fase | p50 | p90 | p99 | Max | Segundos nas lentas | Participação |
|---|---:|---:|---:|---:|---:|---:|
| Total | 1,240 | 50,853 | 104,981 | 126,022 | 4.602,257 | 100% |
| Mensal | 0,488 | 49,185 | 102,312 | 123,040 | 4.461,408 | **96,94%** |
| Trava Empresa | 0,001 | 0,061 | 0,067 | 0,073 | 4,362 | 0,09% |
| DiaPago | 0,013 | 0,693 | 0,949 | 1,035 | 53,385 | 1,16% |
| Cartório/célula | 0,433 | 0,890 | 1,324 | 1,916 | 38,639 | 0,84% |
| Emissão | 0 | 0 | 0,047 | 0,731 | 0 | 0% |
| Push mock | 0 | 0 | 0 | 0 | 0 | 0% | [nao verificado]
| Resto | 0,110 | 0,624 | 1,260 | 1,796 | 44,462 | 0,97% |

Há uma diferença residual de arredondamento entre a soma das fases e o total. O tempo foi contabilizado de maneira exclusiva pelo `Medidor.fase` do x_2.

### Estratificação

As 70 medições lentas correspondem a 37 batidas e 28 colaboradores distintos. Todas apresentam `estado=falha`, 101 callbacks mensais contabilizados, 100 avisos e 500 queries de DiaPago. (`x_1_fases.tsv:4-426`).

| Marcador diagnóstico | TP | FP | FN | TN |
|---|---:|---:|---:|---:|
| `q_mensal >= 1000` | 70 | 0 | 0 | 353 |
| `callbacks_mensais >= 100` | 70 | 0 | 0 | 353 |
| `q_mensal >= 1000`, reapresentar | 37 | 0 | 0 | 175 |
| `q_mensal >= 1000`, registrar | 33 | 0 | 0 | 178 |

Fonte da matriz: `x_1_fases.tsv:4-426`.

As rápidas têm até 486 queries mensais e as lentas começam em 15.501. Há uma separação perfeita pelo **volume de trabalho executado**, cuja causa ainda precisa ser identificada.

- `competencias_abertas_empresa` apresenta os mesmos valores de 3, 4 e 30 em rápidas e lentas. (`x_1_fases.tsv:4-426`).
- As listas de `competencias`, `eventos_mensais` e `escopos_mensais` estão truncadas. Suas cardinalidades completas e os atributos de pendências por colaborador permanecem [nao verificado].
- IDs foram utilizados exclusivamente para contar batidas e colaboradores.

**FOLHA-ESTRATIFICA ainda aberta.** Queries e callbacks são marcadores do trabalho realizado. O atributo antecedente que explica esse trabalho permanece [nao verificado]. Faltam também o universo integral e a conferência sem ajuste da competência anterior. (`app/docs/CORTES.md:710`).

## 2. O que roda dentro do mensal

### Disparo e custo

1. A API chama `registrar_batida`, que cria a batida e chama `_fechamento_por_evento`. (`app/api/views.py:660`, `app/ponto/registro_batida.py:222-229`).
2. A porta reúne os dias julgados e lavrados, acrescidos da data do turno quando disponível, e chama `recalcular_por_evento(serializar=True)`. (`app/ponto/registro_batida.py:254-262`).
3. `_rodar` determina as competências pela janela da empresa, deduplica as chaves empresa/competência e chama `recalcular_fechamento_mes` para aquele colaborador. (`app/ponto/services/fechamento.py:1926-1929,2178-2216`).
4. O escritor carrega os insumos da janela inteira, processa as fatias do período, atualiza o fechamento e lavra DiaPago motor e oráculo. (`app/ponto/services/fechamento.py:828-855,935-967,1386,1425-1508`).

A unidade de reconstrução é a competência do colaborador. Dois dias pertencentes a janelas distintas podem provocar dois recálculos. (`app/ponto/services/fechamento.py:2185-2205`).

A razão histórica está documentada na própria porta. O gravado ficava defasado em relação ao cálculo ao vivo. A escolha do mensal inline apoiou-se numa medida antiga de p50 de 122 ms e p95 de 243 ms. (`app/ponto/registro_batida.py:232-241`, `app/ponto/services/fechamento.py:2134-2140`).

### Achado central — as 100 passagens

| Batida de ensaio | Mensal acumulado | Primeiro escopo mensal | Queries mensal | Callbacks |
|---|---:|---:|---:|---:|
| 183393, registrar | 42,358 s | 0,427 s | 15.801 | 101 |
| 183395, registrar | 123,040 s | 1,309 s | 22.802 | 101 |
| 183456, reapresentar | 33,332 s | 0,350 s | 16.401 | 101 |

Fonte: `x_1_fases.tsv:283,287,408`.

A primeira competência visível nesses registros é 12/2026. A quantidade de competências distintas permanece [nao verificado].

O x_2 mantém as entradas executadas em `run_on_commit` e identifica uma entrada nova pela identidade da tupla, `entrada is antiga`. Seu contador chega a 101 e aborta antes de executar a 101ª entrada. O código também contém savepoints no processamento mensal e captura falhas do oráculo. (`app/ponto/services/fechamento.py:1477-1519`, x_2, função `executar_mensais`, linha original [nao verificado]).

**Hipótese prioritária:** o rollback de um savepoint recompõe as tuplas sobreviventes, fazendo o instrumento reconhecer novamente a mesma função como pendente. A implementação do Django responsável por essa recomposição e a exceção concreta de cada passagem permanecem [nao verificado].

Os 500 acessos de DiaPago, os 100 avisos e o primeiro escopo inferior a 1,4 s sustentam investigar essa hipótese antes de interpretar os 42 s como custo de uma única lavratura. (`x_1_fases.tsv:10-11,283,287,408`).

## 3. O que a sombra reproduz da produção

A trava de Empresa usa `select_for_update(no_key=True)` e permanece até o fim da transação. O mensal serializado adquire Empresa e Colaborador antes de carregar os insumos. (`app/folha/export.py:599-627`, `app/ponto/services/fechamento.py:2243-2263`).

Na sombra, `travar_entrega` consumiu apenas 4,362 s somados nas 70 medições lentas. A transação externa de ensaio prolonga a posse até o rollback e favorece reentradas. (`x_1_fases.tsv:4-426`, `app/folha/export.py:599-627`).

Em produção, POSTs de colaboradores da mesma empresa podem disputar a trava enquanto outra transação executa o mensal. A duração dessa fila permanece [nao verificado].

O x_3 registra:

| Recepção | POSTs > 5 s | POSTs rápidos com mensal |
|---|---:|---:|
| 16/12 | 260 | 678/883 (76,78%) |
| 15/12 | 267 | 716/852 (84,04%) |
| Total | 527 | 1.394/1.735 |

Fonte: `x_3_sonda_c1.md:7-29`.

**O custo intrínseco de uma execução mensal ainda não explica comprovadamente os 527 POSTs.** A repetição observada na sombra poderia inflar o custo medido, enquanto a concorrência de produção poderia inflar a espera. A atribuição dos 8.029,737 s de produção permanece [nao verificado]. (`x_3_sonda_c1.md:43-49`).

## 4. ENTRADA-DE-OBRA

### (1) Já faz?

**Parcialmente.** A obra já está registrada no BACKLOG. A arquitetura de consumidor financeiro existe para regenerações, com pedido persistido, execução idempotente e baixa após lavra ou veto reconhecido. A batida continua agendando o mensal inline. (`app/docs/BACKLOG.md:819`, `app/chamados/reconciliador.py:1635-1661`, `app/ponto/registro_batida.py:261-262`).

### (2) Quanto afeta?

| Unidade | Medida |
|---|---:|
| Colaboradores medidos | 158 |
| Colaboradores com medição lenta | 28 |
| Batidas distintas medidas | 212 |
| Batidas distintas lentas | 37 |
| Dia de recepção e fato | 16/12 |
| POSTs lentos em produção, 15 e 16/12 | 527 |

Fontes: `x_1_fases.tsv:4-426`, `x_3_sonda_c1.md:7-29`.

Os 28 colaboradores ultrapassam o limiar quantitativo da ENTRADA-DE-OBRA, mas a classe causal ainda precisa ser confirmada pelo instrumento corrigido. (`CLAUDE.md:233-239`, `app/docs/CORTES.md:710`).

### (3) Cabe na origem?

**A menor cura candidata no aplicativo é o Transactional Outbox**, já previsto para esta obra. (`app/docs/BACKLOG.md:819`, `app/docs/GLOSSARIO.md:17`, `app/docs/PLANO-PADROES.md:10,15-22`).

Confirmado o custo relevante do mensal real, a porta da batida deve persistir o pedido de recálculo por competência afetada no atomic do fato. O consumidor financeiro existente executa o mesmo escritor mensal, com identidade do fato, idempotência e guardas transacionais.

Há infraestrutura aproveitável em `emitir_evento_celula`, `_emitir_pedido_recalculo` e `_consumir_recalculo_da_regen`. A representação deve cobrir também batidas sem célula materializada ou sem mudança de ata. (`app/ponto/portas/celula.py:1488-1546`, `app/escala/models.py:1987-2017`, `app/chamados/reconciliador.py:1635-1661`).

**Leitores afetados pelo momento da atualização:**

- Exportação e suas guardas (`app/folha/export.py:832,900`, `app/folha/porta_export.py:290,624`).
- Tela de fechamento e retrato da folha (`app/ponto/views.py:1158-1159`, `app/folha/retrato_folha.py:1171,1427`).
- DiaPago, espelho e calendário do aplicativo (`app/ponto/services/dia_pago.py:831-853`, `app/api/views.py:1508,1637`).

O RED proposto é uma batida pela porta real, com commit efetivo, que prove: [nao verificado]

- Pedido financeiro durável por competência atingida e zero recálculo mensal executado na pilha do POST.
- Após consumo, igualdade das lavras com o escritor mensal atual.
- Rollback sem pedido persistido, idempotência, preservação do pedido em falha e respeito às guardas financeiras.

Existe precedente para o RED do consumidor em `app/ponto/tests/test_e4b_c42_recalculo_regen.py:87-121`. O selo atual conta o agendamento do callback. (`app/ponto/tests/test_selo_chokepoint_escrita.py:301-319,344-347`).

**Leis lidas:** L-030, L-095, L-113, o corte do O-OUTBOX e ESPELHO-ONLINE. Trabalho longo deve ir para job. O prazo máximo admissível de defasagem financeira da batida permanece [nao verificado]. O contrato do consumidor de célula estabelece um minuto, e a norma de frescor exige atualização quando muda o cálculo. (`app/docs/LEIS.md:78,115,160`, `app/docs/INFRA.md:40`, `app/docs/CORTES.md:524,685`).

## 5. Recorte para decidir em menos de 30 minutos

A próxima sombra deve resolver **a origem das 100 passagens**.

1. Corrigir `executar_mensais` para identificar a função agendada por identidade estável, preservando sentinelas e distinguindo callbacks do preparo. Há precedente em `app/chamados/tests/_ato_da_fixture.py:22-26` e `app/chamados/services/foto_e4b.py:70-92`.
2. Selecionar três casos do estrato lento, um por empresa observada, e três controles rápidos. Executar os dois modos do x_2.
3. Imprimir as competências completas, a identidade ordinal de cada função, novos agendamentos, duração por execução e classe sanitizada da exceção.
4. Comparar a primeira execução com o acumulado, verificando se as 100 passagens desaparecem.

Com o máximo observado de 126,022 s, as 12 medições caberiam em aproximadamente 25,2 minutos antes do preparo. Tempo efetivo [nao verificado]. Aplicar teto de 1.800 s. (`x_1_fases.tsv:287`).

**Decisão de entrada: medida pendente.** Confirmar a repetição instrumental precede a escolha da cura do aplicativo. O contrato O-OUTBOX oferece a candidata estrutural para trabalho mensal comprovadamente longo. A estratificação causal e seu impacto em produção ainda estão abertos. (`app/docs/CORTES.md:710`, `app/ponto/services/fechamento.py:2137-2139`).

Leitura somente. Nenhum arquivo criado, editado ou apagado. Hash Git da cópia [nao verificado].

_4007 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
