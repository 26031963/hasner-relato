# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 18:55** · publicado em **20/12/2026 18:56** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 18:55 · sessao e0693fb13ab3 · BO-ROTULO-FILA-DO-LAUDO-J1 · sonda · origem=Code

RESUMO: nao existe | sem_dono_gravado=0 | 2+_donos=0 | onde: app/folha/retrato_folha.py:1374

## 1. Saída literal da sonda

Transcrição do dado fornecido. Execução independente em PROD [nao verificado].

```text
retrato pk=1 comp=09/2026 lavrado=20/10 09:39 bloqueadas=1
retrato pk=3 comp=09/2026 lavrado=20/10 09:39 bloqueadas=219
retrato pk=5 comp=09/2026 lavrado=20/10 09:39 bloqueadas=46
retrato pk=7 comp=09/2026 lavrado=20/10 09:39 bloqueadas=9
retrato pk=2 comp=10/2026 lavrado=20/11 09:46 bloqueadas=3
retrato pk=4 comp=10/2026 lavrado=20/11 09:46 bloqueadas=174
retrato pk=6 comp=10/2026 lavrado=20/11 09:46 bloqueadas=26
retrato pk=8 comp=10/2026 lavrado=20/11 09:46 bloqueadas=9
retrato pk=9 comp=11/2026 lavrado=20/12 11:04 bloqueadas=3
retrato pk=10 comp=11/2026 lavrado=20/12 11:04 bloqueadas=194
retrato pk=11 comp=11/2026 lavrado=20/12 11:04 bloqueadas=42
retrato pk=12 comp=11/2026 lavrado=20/12 11:04 bloqueadas=9
retrato pk=13 comp=12/2026 lavrado=20/12 11:04 bloqueadas=1
retrato pk=14 comp=12/2026 lavrado=20/12 11:04 bloqueadas=357
retrato pk=15 comp=12/2026 lavrado=20/12 11:04 bloqueadas=66
retrato pk=16 comp=12/2026 lavrado=20/12 11:04 bloqueadas=10
TOTAL bloqueadas=1169
rd4 sonda completa = 1/1
```

Os contadores omitidos valem zero, pois a sonda imprime somente as chaves incrementadas (`sonda.py:15-30`, anexo).

- `sem_dono_gravado=0`
- `sem_dono_gravado_e_2+_donos_diarios=0`
- `dono_ninguem_e_2+_donos_diarios=0`

## 2. Invariante da lavra

**Sim. Toda linha bloqueada produzida pelo lavrador recebe um `dono` pertencente a `FIOS_GRAVADOS`.**

- `_balde` exclui quem entra e os motivos de módulo próprio. São as mesmas exclusões de `_fio_cru` (`app/folha/retrato_folha.py:126-132`, `:415-419`).
- Para bloqueados, `_fio_cru` retorna `admin`, um fio do mapa `FIO_DA_LETRA` ou `ninguem`. Todos pertencem a `FIOS_GRAVADOS` (`app/folha/retrato_folha.py:215-218`, `:417-419`).
- `montar_linhas` calcula `_fio` e grava incondicionalmente `'dono': _fio` (`app/folha/retrato_folha.py:1352`, `:1374`).
- O comando persiste essas linhas por `update_or_create` (`app/folha/management/commands/lavrar_retrato_folha.py:65`, `:77-79`).

## 3. Veredito

**Não existe na foto de PROD fornecida o estado do teste**, que constrói uma linha sem fio agregado e com dois donos diários (`app/folha/tests/test_dono_cadastral_do_dia.py:50-61`, `sonda.py:20-30`, anexo).

O caminho legado de `fio_da_linha` tem zero ocorrências entre as 1.169 linhas bloqueadas examinadas (`app/folha/retrato_folha.py:489-492`, `sonda.py:20-30`, anexo).

Para a L-111, fica demonstrada a ausência do caso legado sustentado pelo teste. A guarda antecipada está efetivamente em `app/folha/retrato_folha.py:643-644` e também pode receber `hoje` derivado de um `ninguem` gravado (`:531-537`). Sua ausência de execução em geral permanece [nao verificado].

## 20/12 18:50 · sessao 9b7b5d6fe346 · BO-ROTULO-FILA-DO-LAUDO-J1 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | proximo: resolver a equivalência do M6 e a ação vigente do Colab | onde: app/folha/retrato_folha.py:643

### Achados

**BLOQUEIA 1 — Entrega obrigatória D1, LEI-AKITA 5 e L-111.** O M6 é equivalente no universo produzido pela lavra atual:

- Zero ou um dono publicado conserva `Hoje`. [nao verificado]
- Dois donos publicados impedem o fio agregado `ninguem`. A presença de outro fio muda o grupo antes da gravação. [nao verificado]

`app/folha/retrato_folha.py:534-537,645-648,1374`, `app/folha/fora_da_folha.py:109-116,277-293`.

O teste novo fabrica uma linha com publicações diárias, mas sem dono agregado. A lavra sempre grava essa chave. O teste mata M6 pelo caminho legado, cuja ocorrência nesse formato em produção está [nao verificado]. `app/folha/tests/test_dono_cadastral_do_dia.py:46-61`, `app/folha/retrato_folha.py:489-492,1374`.

O retorno antecipado é executável, porém redundante nas fotos canônicas. Confirmada a ausência dessa combinação no acervo histórico, cabe retirar a guarda redundante e o teste que a sustenta, seguindo a finalidade da L-111. `app/docs/CONDUTAS.md:15-18`.

**BLOQUEIA 2 — Regressão de apresentação, LEI-AKITA 6.** Contraexemplo: foto com um dia Admin e outro Colab. O colaborador responde depois da lavra. A gaveta continua afirmando `Colab · Responder no app`, pois consulta o fio gravado e acrescenta essa ação incondicionalmente. O leitor vigente consulta somente datas com verbo administrativo. `app/folha/retrato_folha.py:595-600`, `app/folha/portas_retencao.py:247-256,294`, `app/chamados/services/tarefa_do_dia.py:811-813,870-877`. Reprodução em produção [nao verificado].

**FILA 1 — Apresentação.** Na gaveta, `Admin (2)\nColab (1)` perde a quebra visual porque o texto está num `span` comum. `app/templates/folha/_retrato_o_que_fazer.html:38`.

**FILA 2 — Clareza do recorte temporal.** Selecionar somente um dos três dias pode mostrar saldo de um dia ao lado de `Admin (2)\nColab (1)`. A contagem de donos considera a competência inteira. `app/folha/retrato_folha.py:622-627,1483-1485`.

### Conferência restante

- **Preservação:** dono único, foto inteiramente legada e caminho cadastral conservam os rótulos anteriores. A mudança de posição do bloco cadastral conserva suas operações e os estados anteriores. Equivalência integral dos HTMLs [nao verificado]. `app/folha/retrato_folha.py:587-648,1137-1158`.
- **Juízes:** ambos os formatadores usam `_datas_por_dono`. Filtro, LED, quadro e raio-X continuam classificando a pessoa pelo dono agregado. Uma linha `Admin (2)\nColab (1)` pertence ao grupo Colab conforme a prioridade existente. `app/folha/retrato_folha.py:587,645,705,778,822,958`, `app/folha/fora_da_folha.py:109-116`.
- **Leitores:** resumo e raio-X passam o rótulo ao `title` do LED. PDF recebe a string multilinha. A aparência efetiva desses três leitores [nao verificado]. Export, Haiku e JavaScript não apresentaram consumidores adicionais do formatador no censo. `app/templates/core/_led.html:17`, `app/templates/folha/_retrato_lista.html:47`, `app/templates/folha/_retrato_raiox.html:67`, `app/folha/views_retrato.py:444-454`, `app/folha/haiku_export.py:1`.
- **Ação Admin:** sem permissão, destino desaparecido ou formulário indisponível, o caminho novo conserva o dono publicado e apresenta o estado da oferta, sem recuperar o botão gravado. `app/folha/retrato_folha.py:595-600`, `app/folha/portas_retencao.py:139-146`.
- **RED e mutantes:** M1, M2, M2b, M3, M4, M5 e M7 têm falhas compatíveis com as respectivas asserções. O novo M6 tem a ressalva do primeiro bloqueio. Os placares não incluem os tracebacks completos. `x_7_placar_rd2.txt:2`, `x_4_placar.txt:2`. Motivo exato de cada falha executada [nao verificado].
- **Testes:** nenhuma asserção foi removida na volta 3. A expectativa antiga alterada na obra conserva as provas de filtro, porta e contador. `app/folha/tests/test_retrato_porta_pelo_motivo.py:435-442`. Novos except/fallback no diff: 0.
- **Deploy:** escritores e formato gravado preservados. Processos antigos podem continuar mostrando os rótulos anteriores até o reload. `app/folha/management/commands/lavrar_retrato_folha.py:77`, `bin/deploy.sh:4-8`.

O placar fornecido registra 21.082 testes e zero vermelhos (`x_5_volta.txt:1`). Não executei testes nem escrevi arquivos. A confirmação independente do hash [nao verificado]. [nao verificado]

**Ressalva da verificação:** ultrapassei o limite de leitura em seis chamadas de comando.

## 20/12 18:49 · sessao 567c46cd4fc6 · ENTRADA-COM-APETITE · leitura · origem=Code

RESUMO: diverge | proximo: devolver ao chat a emenda do item (c) e o alcance do item (6) | onde: CLAUDE.md:214

## 1. Citações

- **ENTRADA-DE-OBRA-1112-1620:** confere. As três perguntas originais estão em `CLAUDE.md:233-238`.
- **Quarta pergunta:** **DEPENDE DE JUIZ EM OBRA?** Se outra obra viva já está unificando o juiz, a célula ou sua entrada, o trabalho vira fatia k/N da dona. Está registrada em `app/docs/CORTES.md:855`, ainda pendente de incorporação ao CLAUDE.md, conforme `app/docs/BACKLOG.md:2964`.
- A ausência do número (4) no x_1 é coerente com a preservação dessa quarta pergunta. A redação final precisa mantê-la expressamente. `app/docs/CORTES.md:855`.
- **LACO-MEDE-IMPACTO-1712-1530:** existe em `app/docs/CORTES.md:744`.
- **FOLHA-ESTRATIFICA-1712-1845:** existe em `app/docs/CORTES.md:751` e estende a estratificação à abertura, ao LAÇO e ao BO.
- **MOTOR-879-AO-DP-1812-2320:** confere, inclusive o caso único e seu destino ao DP e à bateria v3. `app/docs/CORTES.md:804`.
- **O50, medida_c15:** os números 4, 2 e 1 nas competências 10, 11 e 12 constam do aval fornecido. A confirmação independente da medida no RELATO é **[nao verificado]**.
- **INTERVALO:** 13 colaboradores, zero exportado, mais de 70 fatias e encerramento pela medida das 18:29 **[nao verificado]**.

## 2. Conflito com a lei viva

**O item (5) exige emenda expressa ao item (c).** Atualmente, o LAÇO pode escolher entre continuar, reduzir escopo ou redesenhar. `CLAUDE.md:214-219`.

Redação proposta para integrar o corte ao item (c), preservando a medição de impacto e o novo gatilho por classe:

> Dentro do teto escrito no contrato, o LAÇO decide pela lei viva entre continuar, reduzir escopo ou redesenhar. Estourado o teto, decide entre reduzir ao que cabe no teto ou encerrar pela saída do item (3).

Fundamento em `CLAUDE.md:217`, `app/docs/CORTES.md:744` e `app/docs/CORTES.md:856`.

O PRINCÍPIO permanece compatível com essa emenda, pois rege os bloqueios do pouso por achado. A redução de escopo continua sujeita aos portões obrigatórios. `CLAUDE.md:158-175`. [nao verificado]

A **L-117 permite** a emenda por corte literal do Ronald. O próprio aval identifica-se como `corte Ronald`, permitindo incorporá-lo à regra existente sem criar outro L-NNN. `app/docs/LEIS.md:140`.

## 3. Onde mora

A redação operativa deve entrar em dois pontos da PARADA 3 do **CLAUDE.md**.

- LEI-PELO-CODEX, item (c), em `CLAUDE.md:214-219`.
- ENTRADA-DE-OBRA, em `CLAUDE.md:233-238`, substituindo também a expressão “Passou nas tres”. [nao verificado]

As skills `fila-e-dossie` e `paradas-e-avais` dispensam duplicação dessa regra. A PARADA 3 pertence ao CLAUDE.md pela tabela de localização dos blocos. `CLAUDE.md:109-112`.

**Selo de preservação**

- As linhas antigas que contêm `JA FAZ?` e `CABE NA ORIGEM?` estão efetivamente congeladas em `bin/tests/claude_md_linhas.ref:602` e `bin/tests/claude_md_linhas.ref:198`, respectivamente.
- A alteração legítima por corte exige regenerar essa referência no mesmo commit. O selo prevê expressamente essa operação. `bin/tests/test_claude_md_regras_preservadas.sh:119-138`.
- A redação superada que se tornar história deve ir a LAPIDES.md com ponteiro, conforme `CLAUDE.md:313-315` e `app/docs/LEIS.md:137`.
- O selo indicado não estabelece teto de bytes ou de linhas para o CLAUDE.md. Suas verificações são de preservação de nomes, conteúdo, referências e skills. `bin/tests/test_claude_md_regras_preservadas.sh:66-150`.

## 4. Pétrea e obra dona

**Confere o rito.** CLAUDE.md pertence à pétrea. Após o corte 0950, o Codex constrói e o opus confere, com opus final completo e APROVA-DIFF antes do merge. `CLAUDE.md:293-305`.

**Obra dona: ENTRADA-DE-OBRA-1112-1620.** ENTRADA-COM-APETITE-2012-1850 deve ser sua nova fatia, tal como as emendas de 17/12 e 19/12 já registradas sob essa obra. `app/docs/BACKLOG.md:2964`.

O registro original é anterior ao 0950, mas as fatias posteriores têm autorização expressa para construção pelo Codex. `app/docs/CORTES.md:744` e `app/docs/CORTES.md:859`.

## 5. Obras da raia PRODUTO para o item (6)

O marcador vigente contém cinco obras, nesta ordem. `app/docs/BACKLOG.md:8-9`.

| Obra | Referência |
|---|---|
| INTERVALO-PRE-ASSINALADO-CONTRATO | `app/docs/BACKLOG.md:2923` |
| DIA-DA-BATIDA-JUIZ-UNICO | `app/docs/BACKLOG.md:1929` |
| COMPETENCIA-PAGA-UM-JUIZ | `app/docs/BACKLOG.md:2546` |
| VAO-DA-JORNADA-JUIZ | `app/docs/BACKLOG.md:2412` |
| EC141-JORNADA-42H-1012-1110 | `app/docs/BACKLOG.md:2025` |

A MOTOR saiu da raia e virou fatia da DIA. `app/docs/CORTES.md:843-847`.

**Divergência de abrangência:** a O50-CELULA-APOS-DESLIGAMENTO está aberta em `app/docs/BACKLOG.md:1513`, porém ausente da raia PRODUTO em `app/docs/BACKLOG.md:9`. O x_1 a designa expressamente como primeira leitura. A interpretação que concilia os dois registros é incluir a O50 além das cinco obras do marcador. O universo completo das demais obras de produto vivas permanece **[nao verificado]**.

**Devolução ao chat:** explicitar a emenda do item (c) e confirmar o universo do item (6) antes de registrar o corte. `CLAUDE.md:214-219`, `app/docs/BACKLOG.md:9` e `app/docs/BACKLOG.md:1513`.

## 20/12 18:48 · sessao 8ad1d42e43bd · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

RESUMO: achado | proximo: Code certificar REDs, mutantes e ordem de travas | onde: app/ponto/portas/celula.py:280

## 1. Entrega D1–D6

| Decisão | Alteração |
|---|---|
| D1 | Regeneração composta adquire Empresa antes de K9. A aquisição adicional de Colaborador continua condicionada ao ato autônomo ou à cobrança viva. `app/ponto/portas/celula.py:272-293` |
| D2 | Edição, regeneração autônoma e reversão adquirem a Empresa correspondente à filiação relida após travar o Colaborador. `app/ponto/portas/celula.py:282-290`, `:726-738`, `:1381-1391` |
| D3 | A cabeça existente da competência corrente recebe novas filhas, preservando as anteriores, inclusive as feitas. O C11 inclui a corrente paga e conserva o veto da reata em competência paga. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:145-203`, `app/escala/services/cadastro_realidade.py:649-656`, `:1120-1122` |
| D4 | A publicação adquire as Empresas dos titulares dos holerites, inclusive em lote multiempresa, relê a filiação sob a trava do Colaborador e carimba `publicado_em`. `app/holerite/management/commands/processar_lote_holerite.py:125-147` |
| D5 | Conferência por porta abaixo. |
| D6 | Diff restrito aos cinco arquivos autorizados. A correção da tela ocorre pela porta que ela já chama. `app/ponto/views.py:3649`, `app/ponto/portas/celula.py:726-738` |

O alvo textual do mutante `regen_trava_sem_cobranca` permanece presente em `app/ponto/portas/celula.py:282`. O selo c30 conserva sua asserção em `app/ponto/tests/test_e4b_c5_sem_banco.py:1512`. Resultado de ambos [nao verificado].

## 2. D5 — Cadastro sob a trava

| Porta | Releitura |
|---|---|
| Regeneração autônoma | Filiação relida sob C, com aquisição da Empresa encontrada. `app/ponto/portas/celula.py:282-293` |
| Regeneração composta sem cobrança | Filiação relida após aquisição de E. A estabilidade cadastral durante todo o ato permanece [nao verificado]. `app/ponto/portas/celula.py:279-293` |
| Edição | Filiação relida sob C antes de K9. `app/ponto/portas/celula.py:733-738` |
| Reversão | Filiação relida sob C antes de K9, com UPDATE condicional da célula. `app/ponto/portas/celula.py:1386-1409` |
| Pauta | Empresa e colaboradores relidos sob as respectivas travas. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:107-132` |
| Admin | Filiação e atividade conferidas na segunda carga. `app/escala/services/cadastro_realidade.py:553-560` |
| Publicação | Titulares e empresas relidos sob C antes da publicação. `app/holerite/management/commands/processar_lote_holerite.py:138-147` |

### Achados para a certificação

- **Ordem E/Célula.** O calendário adquire a linha da célula antes de chegar à regeneração, enquanto a edição adquire E antes da linha da célula. A D1, conforme determinada, permite uma espera circular entre esses atos. A reprodução concorrente desse ciclo permanece [nao verificado]. Para eliminar essa inversão seria necessário examinar a aquisição antecipada de E nos compositores, especialmente `app/escala/folgas.py:668-688` e `app/ponto/services/cadastro_futuro.py:30-65`, ambos fora da lista autorizada. A ordem inversa está em `app/ponto/portas/celula.py:730-761`.

- **Filhas legadas.** As novas filhas da corrente identificam o colaborador pelo PK. Nas antigas, o texto guardava somente nome e datas. O reconhecimento utiliza nomes inequívocos no cadastro para evitar suprimir homônimos. A correspondência histórica após renomeações permanece [nao verificado]. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:152-178`.

- **Fila 3 do x_1.** Alcance incidental nas escritas de `editar_dia` compostas pela troca e permuta. A aquisição de E antes das barreiras iniciais permanece pendente. `app/ponto/portas/celula.py:932-934`, `:1071`, `:1254`.

A resolução integral dos demais itens de fila está [nao verificado].

## 3. RED-CERTO

Sete testes acrescentados em `app/folha/tests/test_consumidores_competencia_paga.py`.

| Teste | Motivo esperado do RED na BASE | [nao verificado]
|---|---|
| T8a — calendário | A marca confirma enquanto a guarda possui a resposta antiga. Falha na asserção de PID bloqueado. `:1070`, `:1075-1097` |
| T8b — tela de feriado | A transferência confirma antes da trava original de A, e `EntregaNaoTravada` sobe quando a porta encontra B. `:1140-1161` |
| T8b — regeneração | A mesma transferência derruba a regeneração autônoma. `:1163-1177` |
| T8b — reversão | A mesma transferência derruba a reversão. `:1179-1193` |
| T8c — transferido | A cabeça existente impede a filha nova. A segunda execução também verifica idempotência e presença no C11. `:607-670` |
| T8c — filha legada | A cabeça existente impede acrescentar o dia de 26/10. `:672-691` |
| T8d — publicação | O publicador confirma sem aguardar E. Falha na comprovação do PID bloqueado. `:1070-1072`, `:1195-1236` | [nao verificado]

Os testes concorrentes usam `pg_blocking_pids` e identificam a tabela da consulta bloqueada. `app/folha/tests/test_consumidores_competencia_paga.py:1049-1072`.

**Execução dos REDs, GREENs e mortes dos mutantes** [nao verificado].

## 4. Mutantes de produção

Aplicar individualmente sobre a cura. Os oito diffs abaixo tiveram sua sintaxe Python conferida em memória. Mortes dos mutantes [nao verificado].

### M1 — Retirar E da regeneração composta

Morde T8a em `app/folha/tests/test_consumidores_competencia_paga.py:1070`.

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -277,14 +277,14 @@
             desde.isoformat() <= dia <= ate_hoje.isoformat() or dia in dias_para_rejulgar
             for dia in cobrancas_por_dia())
         _emp_id = _empresa_do_colab(ec.colaborador_id)
-        if (ato_autonomo or tem_cobranca or not apesar_da_lavra) and _emp_id not in entregas_travadas():
+        if (ato_autonomo or tem_cobranca) and _emp_id not in entregas_travadas():
             travar_entrega(_emp_id)
         if ato_autonomo or tem_cobranca:
             from chamados.models import PerguntaDisputa
 
             # A folga reescrita é julgada neste atomic, antes de emitir o evento.
             PerguntaDisputa.trava_na_ordem(ec.colaborador_id)
-        if ato_autonomo or tem_cobranca or not apesar_da_lavra:
+        if ato_autonomo or tem_cobranca:
             _emp_id = _empresa_do_colab(ec.colaborador_id)
             if _emp_id not in entregas_travadas():
                 travar_entrega(_emp_id)
```

### M2 — Suprimir aquisição da empresa relida na edição

Morde T8b da tela pela conferência da trava de B em `app/folha/tests/test_consumidores_competencia_paga.py:1132`.

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -732,8 +732,6 @@
         # A mesma ordem da confirmação do Plano. A edição e o DIFF se serializam por colaborador.
         PerguntaDisputa.trava_na_ordem(_cid)
         _emp_id = _empresa_do_colab(_cid)
-        if _emp_id not in entregas_travadas():
-            travar_entrega(_emp_id)
         if not apesar_da_lavra:
             _exp = _competencias_exportadas(_emp_id, colaborador_id=_cid)
             if any(a <= dia <= z for a, z, _m, _a in _exp):
```

### M3 — Suprimir aquisição da empresa relida na regeneração

Morde T8b da regeneração em `app/folha/tests/test_consumidores_competencia_paga.py:1163`, pela asserção de `:1132`.

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -286,8 +286,6 @@
             PerguntaDisputa.trava_na_ordem(ec.colaborador_id)
         if ato_autonomo or tem_cobranca or not apesar_da_lavra:
             _emp_id = _empresa_do_colab(ec.colaborador_id)
-            if _emp_id not in entregas_travadas():
-                travar_entrega(_emp_id)
         if tem_cobranca:
             cobrancas_por_dia.cache_clear()
         _exp = [] if apesar_da_lavra else _competencias_exportadas(_emp_id, colaborador_id=ec.colaborador_id)
```

### M4 — Suprimir aquisição da empresa relida na reversão

Morde T8b da reversão em `app/folha/tests/test_consumidores_competencia_paga.py:1179`, pela asserção de `:1132`.

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1385,8 +1385,6 @@
             travar_entrega(_emp_id)
         PerguntaDisputa.trava_na_ordem(ec.colaborador_id)
         _emp_id = _empresa_do_colab(ec.colaborador_id)
-        if _emp_id not in entregas_travadas():
-            travar_entrega(_emp_id)
         if not apesar_da_lavra:
             _exp = _competencias_exportadas(_emp_id, colaborador_id=ec.colaborador_id)
             if any(a <= dia <= z for a, z, _m, _a in _exp):
```

### M5 — Voltar a barrar qualquer filha da cabeça existente

Morde os dois T8c em `app/folha/tests/test_consumidores_competencia_paga.py:660`, `:688`.

```diff
diff --git a/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py b/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py
--- a/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py
+++ b/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py
@@ -184,8 +184,7 @@
                     self.stdout.write('  FILHA : %s' % f)
                 if ja:
                     self.stdout.write('  pauta #%s ja existe (%s; idempotente)' % (ja.pk, 'feita' if ja.feito_em else 'viva'))
-                    if not corrente:
-                        continue
+                    continue
                 if o['dry'] or not filhas:
                     continue
                 autor = autor or autor_sistema(informado='ti')
```

### M6 — Retirar a corrente paga da lista admin

Morde T8c do transferido em `app/folha/tests/test_consumidores_competencia_paga.py:669`.

```diff
diff --git a/app/escala/services/cadastro_realidade.py b/app/escala/services/cadastro_realidade.py
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1118,7 +1118,7 @@
     # C11 no MESMO dicionario, pela mesma guarda: falha na leitura do beco da folga nao derruba a lista.
     try:
         for _cid, _itens in _folga_nao_definida_sem_porta(
-                empresas, hoje, agora=agora, incluir_corrente_paga=True).items():
+                empresas, hoje, agora=agora, incluir_corrente_paga=False).items():
             cad.setdefault(_cid, []).extend(_itens)
     except Exception:  # noqa: BLE001
         import logging
```

### M7 — Ignorar dias já pautados

Morde T8c pela repetição do dia antigo em `app/folha/tests/test_consumidores_competencia_paga.py:663`, `:690`.

```diff
diff --git a/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py b/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py
--- a/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py
+++ b/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py
@@ -172,6 +172,7 @@
                     if nome in nomes_unicos:
                         existentes = existentes | cobertos[nome]
                     datas = ['%s/%s' % (d[8:10], d[5:7]) for d in sorted(ds)]
+                    existentes.clear()
                     datas = [d for d in datas if d not in existentes]
                     if datas:
                         pessoa = '%s - %s' % (chave, nome) if corrente else nome
```

### M8 — Retirar E da publicação, conservando C

Morde T8d pela identificação da tabela bloqueada em `app/folha/tests/test_consumidores_competencia_paga.py:1071`.

```diff
diff --git a/app/holerite/management/commands/processar_lote_holerite.py b/app/holerite/management/commands/processar_lote_holerite.py
--- a/app/holerite/management/commands/processar_lote_holerite.py
+++ b/app/holerite/management/commands/processar_lote_holerite.py
@@ -129,20 +129,13 @@
                 lote.refresh_from_db()
                 from chamados.models import PerguntaDisputa
                 from chamados.services.trava_do_colaborador import donos_relidos_sob_a_trava
-                from colaboradores.models import Colaborador
-                from folha.export import entregas_travadas, travar_entrega
                 from holerite.models import Holerite
 
                 # K9 lê o holerite por pessoa. Um lote pode ter várias empresas
                 # e a filiação de hoje pode divergir da empresa impressa no PDF.
                 cids = set(Holerite.objects.filter(lote=lote).values_list('colaborador_id', flat=True))
-                empresas = set(Colaborador.objects.filter(pk__in=cids).values_list('empresa_id', flat=True))
-                for eid in sorted(empresas - entregas_travadas()):
-                    travar_entrega(eid)
                 PerguntaDisputa.trava_na_ordem(cids)
-                donos = donos_relidos_sob_a_trava(cids, 'processar_lote_holerite')
-                for eid in sorted({c.empresa_id for c in donos.values()} - entregas_travadas()):
-                    travar_entrega(eid)
+                donos_relidos_sob_a_trava(cids, 'processar_lote_holerite')
                 lote.estado = L.PUBLICADO [nao verificado]
                 lote.publicado_em = timezone.now() [nao verificado]
             else:
```

## 5. Prova entregue

- `ast.parse` passou nos cinco arquivos modificados e nos oito mutantes construídos em memória, com `PYTHONDONTWRITEBYTECODE=1`. [nao verificado]
- `git diff --check` passou. [nao verificado]
- Suite, REDs efetivos, mortes dos mutantes, Ruff e incidência em produção [nao verificado]. [nao verificado]

A certificação permanece com Code e opus.

LEI-AKITA: origem=app/ponto/portas/celula.py:280, testemunha=competencia_ja_paga e K9 lidas sob a trava da Empresa, RED=app/folha/tests/test_consumidores_competencia_paga.py:607, quem-mais-le=compositores da regeneracao, tela de feriado, pauta e publicador de holerite, juizes novos=0, padrao=juiz unico [nao verificado]

## 20/12 18:48 · sessao 6e20a3a6e4e7 · - · - · origem=Ronald (tmux)

RESUMO: achado | proximo: completar i1c, i3c em lotes e TXT antes de decidir a f21g | onde: app/docs/CORTES.md:717

Os dados fornecidos ainda deixam duas incógnitas decisivas:

- **i1:** zero reproduções indevidas em um universo filtrado vazio. A quantidade efetivamente afetada permanece [nao verificado]. `x_5_r_i1.md:7-11`.
- **i3:** 13 colaboradores expostos, 18 dias mistos e cobertura de 787 dos 1.352 colab-comp enumerados. A quantidade efetivamente afetada permanece [nao verificado]. `x_4_r_i3.md:9-17`.

O LAÇO exige menos de dez colaboradores efetivamente afetados e ausência de dinheiro errado exportado para autorizar a saída simples. `CLAUDE.md:233-238`, `app/docs/CORTES.md:717`.

## 1. i1c — Censo e reprodução indevida da guarda legada

**Onde roda:** sombra, com `SONDA_ARVORE` apontando para o `app` da cópia da obra. É necessário observar a guarda da candidata, pelo código que contém a impressão composta e a reprodução de versões anteriores. `app/ponto/services/cartorio.py:595-608,1467-1494`, `bin/sonda_leitura.sh:227-240`.

O censo contempla todas as empresas, células e impressões nas três competências. A exclusão de DNA sem `intervalo_livre` seria excessiva para a reprodução de versão anterior. `app/ponto/services/cartorio.py:1475-1479`.

**Tempo estimado:** 10–90 segundos para o censo inicial e um lote de até 100 candidatos [nao verificado].

SONDA i1c:
```python
import hashlib
import io
import json
import logging
import re
import signal
import sys

from collections import defaultdict
from contextlib import redirect_stdout, redirect_stderr
from datetime import datetime
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone
from django.utils.dateparse import parse_datetime

from colaboradores.models import Empresa
from core.models import LogAuditoria
from escala.models import CelulaDia, EscalaColaborador
from escala.services.regeneracao import reescrita_da_celula
from folha.export import competencia_entregue, janela_competencia
from chamados.services import vigia_fio
from ponto.services import cartorio

ANO = 2026
MESES = (10, 11, 12)

INICIO = 0
TAMANHO = 100
AGORA_ISO = None
SHA_CANDIDATOS = None

AGORA = (
    datetime.fromisoformat(AGORA_ISO)
    if AGORA_ISO else timezone.now()
)

S = defaultdict(set)
M = defaultdict(lambda: [0, 0, 0])
versoes = {}
real_entregue = vigia_fio.competencia_do_dia_entregue


def emitir(tipo, **dados):
    print(
        "I1C_" + tipo,
        json.dumps(dados, ensure_ascii=True, sort_keys=True),
        flush=True,
    )


def marcar(rotulo, k):
    S[rotulo].add(k)


def trilha(cel):
    # app/ponto/portas/celula.py:350-356,737-770,1366-1386
    # app/escala/models.py:1872-1887
    #
    # Reconstrói a cadeia de edições quando ela está disponível.
    # O DNA imediatamente anterior pode não ser o DNA da lavra.

    r = reescrita_da_celula(cel.regenerada_em, cel.editada_em)

    if r == cel.editada_em:
        logs = LogAuditoria.objects.filter(
            acao="editar_dia",
            modelo="CelulaDia",
            objeto_id=cel.pk,
            criado_em__gte=cel.julgada_em,
        ).order_by("criado_em", "pk").values_list(
            "valor_antes", "valor_depois"
        )

        por_instante = defaultdict(list)

        for antes, depois in logs:
            if not isinstance(antes, dict):
                continue
            if not isinstance(depois, dict):
                continue
            if not depois.get("editada_em"):
                continue

            instante = parse_datetime(depois["editada_em"])
            por_instante[instante].append((antes, depois))

        atual = cel.dna
        t = r
        imediato = None

        sem_regen = (
            cel.regenerada_em is None
            or cel.regenerada_em <= cel.julgada_em
        )

        while t is not None and t > cel.julgada_em:
            pares = [
                (a, d)
                for a, d in por_instante.get(t, ())
                if d.get("dna") == atual
            ]

            if len(pares) != 1:
                return imediato, None, "edicao"

            antes, _ = pares[0]

            if imediato is None:
                imediato = antes.get("dna")

            atual = antes.get("dna")

            if "editada_em" not in antes:
                return imediato, None, "edicao"

            anterior = (
                parse_datetime(antes["editada_em"])
                if antes["editada_em"] else None
            )

            if anterior is not None and anterior >= t:
                return imediato, None, "edicao"

            t = anterior

        return imediato, atual if sem_regen else None, "edicao"

    if isinstance(cel.dna_anterior, dict):
        unica = (
            cel.regeneracoes == 1
            and (
                cel.editada_em is None
                or cel.editada_em <= cel.julgada_em
            )
        )

        return (
            cel.dna_anterior,
            cel.dna_anterior if unica else None,
            "regeneracao",
        )

    antes = LogAuditoria.objects.filter(
        acao="regenerar_celulas_vinculo",
        modelo="EscalaColaborador",
        objeto_id__in=EscalaColaborador.objects.filter(
            colaborador_id=cel.colaborador_id
        ).values("pk"),
        descricao__startswith=f"celula {cel.data} REVERTIDA ",
        criado_em__gte=r,
        valor_depois__revertida=True,
        valor_depois__dna=cel.dna,
    ).order_by("criado_em", "pk").values_list(
        "valor_antes", flat=True
    ).first()

    return (antes or {}).get("dna"), None, "reversao"


def observar(cel, sem_guarda=False):
    obs = {"guardas": []}

    def entrega(*args, **kwargs):
        real = real_entregue(*args, **kwargs)

        # Contraprova limitada à guarda ordinária que reproduziu
        # uma impressão. O juiz da entrega continua sendo chamado.
        # cartorio.py:1467-1494,1789-1794
        pai = sys._getframe(1)
        avo = pai.f_back

        if (
            sem_guarda
            and pai.f_code.co_name == "_competencia_entregue"
            and avo.f_globals is vars(cartorio)
            and avo.f_code.co_name == "_proteger_ata_entregue"
            and avo.f_locals.get("reproduz") is True
        ):
            return False

        return real

    def tracer(frame, evento, arg):
        if evento != "call" or frame.f_globals is not vars(cartorio):
            return None

        nome = frame.f_code.co_name

        if nome not in (
            "_proteger_ata_entregue",
            "_julgar_colab_corpo",
        ):
            return None

        frame.f_trace_lines = False

        def local(f, ev, val):
            if ev != "return":
                return local

            l = f.f_locals

            if nome == "_proteger_ata_entregue":
                if val is True:
                    if l.get("reproduz") is not True:
                        classe = "sem_hora_ou_ponta"
                    elif "comum" not in l:
                        classe = "versao_anterior"
                    elif ":" in cel.impressao:
                        classe = "prefixo_composto"
                    else:
                        classe = "legado_mesma_versao"
                else:
                    classe = "nao_protege"

                obs["guardas"].append(classe)

            elif "_par_da_lavra" in l:
                # Resposta do juiz real, antes da escrita.
                # cartorio.py:1911
                obs["par"] = l["_par_da_lavra"]
                obs["ata"] = dict(l["_ata_agora"].ata)

            return local

        return local

    anterior = sys.gettrace()
    sys.settrace(tracer)

    try:
        with patch.object(
            vigia_fio, "competencia_do_dia_entregue", entrega
        ):
            with redirect_stdout(io.StringIO()):
                with redirect_stderr(io.StringIO()):
                    obs["out"] = cartorio.julgar_celula(
                        cel.colaborador,
                        cel.data,
                        agora=AGORA,
                        apply_=False,
                        forcar=True,
                    )
    finally:
        sys.settrace(anterior)

    return obs


def medir():
    candidatos = []

    for mes in MESES:
        for emp in Empresa.objects.order_by("pk"):
            ini, fim = janela_competencia(emp, mes, ANO)

            reg = competencia_entregue(
                emp.pk, mes, ANO, registro=True
            )

            emitir(
                "EMPRESA",
                mes=mes,
                empresa_id=emp.pk,
                export_id=reg.pk if reg else None,
            )

            qs = CelulaDia.objects.filter(
                colaborador__empresa_id=emp.pk,
                data__range=(ini, fim),
            ).select_related(
                "colaborador__empresa"
            ).order_by("pk")

            for cel in qs.iterator(chunk_size=500):
                k = (mes, cel.colaborador_id, cel.data)
                marcar("celulas", k)

                if reg is not None:
                    marcar("entrega", k)

                vk = (emp.pk, cel.data)
                if vk not in versoes:
                    versoes[vk] = cartorio.versao_para(
                        cel.data, emp
                    )

                regra = versoes[vk]
                marcar(f"versao_{regra}", k)

                if not cel.julgada_em:
                    marcar("excluida_sem_julgamento", k)
                    continue

                marcar("julgadas", k)

                if not cel.impressao:
                    formato = "ausente"
                elif re.fullmatch(
                    r"[0-9a-f]{64}", cel.impressao
                ):
                    formato = "legada"
                elif re.fullmatch(
                    r"[0-9a-f]{47}:[0-9a-f]{16}",
                    cel.impressao,
                ):
                    formato = "composta"
                else:
                    formato = "outra"

                marcar("impressao_" + formato, k)

                reescrita = reescrita_da_celula(
                    cel.regenerada_em, cel.editada_em
                )

                posterior = (
                    reescrita is not None
                    and reescrita > cel.julgada_em
                )

                if posterior:
                    marcar("reescrita_pos_lavra", k)
                    marcar("reescrita_" + formato, k)

                if reg is None:
                    marcar("excluida_sem_entrega", k)
                elif (regra or 0) < cartorio.VERSAO_INTERVALO_ESCALAR:
                    marcar("excluida_horizonte", k)
                elif not cel.impressao:
                    marcar("excluida_sem_impressao", k)
                elif not posterior:
                    marcar("excluida_sem_reescrita", k)
                else:
                    marcar("candidatas", k)
                    candidatos.append((cel, k))

    candidatos.sort(key=lambda x: (x[1][0], x[0].pk))

    sha = hashlib.sha256(json.dumps(
        [(k[0], cel.pk) for cel, k in candidatos]
    ).encode()).hexdigest()

    if SHA_CANDIDATOS is not None and sha != SHA_CANDIDATOS:
        raise RuntimeError("universo de candidatos alterado")

    if not (0 <= INICIO <= len(candidatos) and TAMANHO > 0):
        raise ValueError("lote invalido")

    lote = candidatos[INICIO:INICIO + TAMANHO]

    for cel, k in lote:
        normal = observar(cel)
        marcar("consultadas", k)

        guardas = set(normal["guardas"])

        if not guardas:
            marcar("nao_chegou_guarda", k)

        for classe in guardas:
            marcar(classe, k)

        if not guardas.intersection({
            "versao_anterior", "legado_mesma_versao",
        }):
            continue

        marcar("reproducao_legada_pos_reescrita", k)

        imediato, da_lavra, origem = trilha(cel)

        if isinstance(imediato, dict) and imediato != cel.dna:
            marcar("dna_imediato_mudou", k)
            marcar("dna_imediato_mudou_" + origem, k)

        provou_dna = isinstance(da_lavra, dict)
        indevida = provou_dna and da_lavra != cel.dna

        if not provou_dna:
            marcar("dna_da_lavra_indeterminado", k)
        elif indevida:
            marcar("reproducao_indevida_comprovada", k)
        else:
            marcar("dna_da_lavra_conservado", k)

        contra = observar(cel, sem_guarda=True)
        par = contra.get("par")

        if par is None:
            marcar("contraprova_nao_chegou_lavra", k)

            if (contra.get("out") or {}).get("nunca_bateu"):
                marcar("contraprova_sem_adesao_indeterminada", k)

            continue

        marcar("contraprova_chegou_lavra", k)

        mudou = tuple(par) != (cel.veredito, cel.veredito_via)

        if mudou:
            marcar("veredito_mudou", k)

        ata = cel.ata or {}
        ata_nova = contra["ata"]

        for campo in (
            "minutos_previstos", "minutos_realizados",
        ):
            if campo not in ata or campo not in ata_nova:
                marcar("minutos_indeterminados", k)
                continue

            delta = float(ata_nova[campo]) - float(ata[campo])
            n = M[k[0], campo]
            n[0] += delta
            n[1] += abs(delta)
            n[2] += 1

            if delta:
                mudou = True
                marcar("minutos_ata_mudaram", k)

        if mudou:
            marcar("efeito_relavra_observado", k)

            if indevida:
                marcar("afetados_comprovados", k)

    # Permite deduplicar todos os casos entre lotes e competências.
    for cel, k in lote:
        emitir(
            "CASO",
            mes=k[0],
            empresa_id=cel.colaborador.empresa_id,
            colab_id=k[1],
            dia=k[2].isoformat(),
            medidas=sorted(
                nome for nome, conjunto in S.items()
                if k in conjunto
            ),
        )

    return sha, len(candidatos), len(lote)


class Prazo(BaseException):
    pass


def interromper(*_):
    raise Prazo("prazo i1c")


nivel = logging.root.manager.disable
logging.disable(logging.CRITICAL)
signal.signal(signal.SIGALRM, interromper)
signal.setitimer(signal.ITIMER_REAL, 220)

try:
    with transaction.atomic():
        try:
            with connection.cursor() as cursor:
                cursor.execute(
                    "SET TRANSACTION ISOLATION LEVEL "
                    "REPEATABLE READ, READ ONLY"
                )
                cursor.execute(
                    "SET LOCAL statement_timeout = '10000ms'"
                )

            sha, total, tamanho = medir()
        finally:
            transaction.set_rollback(True)
except Exception as exc:
    raise RuntimeError(
        f"I1C falhou tipo={type(exc).__name__}"
    ).with_traceback(exc.__traceback__) from None
finally:
    signal.setitimer(signal.ITIMER_REAL, 0)
    logging.disable(nivel)

for mes in (*MESES, "total"):
    medidas = set(S) | {
        "celulas", "entrega", "julgadas", "impressao_legada",
        "impressao_composta", "reescrita_pos_lavra", "candidatas",
        "consultadas", "reproducao_legada_pos_reescrita",
        "reproducao_indevida_comprovada", "afetados_comprovados",
        "dna_da_lavra_indeterminado", "nao_chegou_guarda",
    }

    for nome in sorted(medidas):
        a = {
            k for k in S[nome]
            if mes == "total" or k[0] == mes
        }

        emitir(
            "MEDIDA",
            mes=mes,
            medida=nome,
            colabs=len({k[1] for k in a}),
            dia_colab=len(a),
        )

for (mes, campo), (liq, absoluto, n) in sorted(M.items()):
    emitir(
        "MINUTOS",
        mes=mes,
        campo=campo,
        minutos_liquidos=liq,
        minutos_absolutos=absoluto,
        comparacoes=n,
    )

emitir(
    "LOTE",
    estado="completo",
    agora_iso=AGORA.isoformat(),
    sha_candidatos=sha,
    universo_candidatos=total,
    inicio=INICIO,
    tamanho_real=tamanho,
    proximo=INICIO + tamanho,
    fim=INICIO + tamanho == total,
)
```

### O que responde ao LAÇO

| Saída | Pergunta respondida | Autoridade |
|---|---|---|
| `celulas`, `entrega`, `julgadas`, `versao_*` | Cobertura integral das competências | `app/ponto/services/cartorio.py:291-307,1475-1494` |
| `impressao_*`, `reescrita_*` | Alcance das exclusões da i1 anterior | `app/ponto/services/cartorio.py:595-608` |
| `reproducao_legada_pos_reescrita` | Quantos dias a guarda real protege após reescrita | `app/ponto/services/cartorio.py:1478-1494` |
| **`reproducao_indevida_comprovada`** | **Colabs e dias com reprodução legada apesar da mudança comprovada do DNA desde a lavra** | `app/ponto/portas/celula.py:1366-1386` |
| `afetados_comprovados` | Subconjunto com alteração demonstrada de veredito ou minutos da ata | `app/ponto/services/cartorio.py:1911` |
| `dna_da_lavra_indeterminado` | Passivo cuja trilha ainda impede concluir afetação | `app/escala/models.py:1872-1887` |

A regeneração pode conservar apenas o DNA imediatamente anterior, deixando inconclusiva a reconstrução do DNA que existia na lavra após múltiplas reescritas. `app/ponto/portas/celula.py:444-460`, `app/escala/models.py:1872-1887`.

**Quantos a guarda efetivamente reproduz indevidamente hoje:** [nao verificado]. O número solicitado sairá de `reproducao_indevida_comprovada`, deduplicado pelos registros `I1C_CASO`.

## 2. i3c — Fechamento integral em lotes retomáveis

**Onde roda:** sombra com `SONDA_ARVORE`. A publicação das decisões da pausa pertence ao código da obra. `app/ponto/calculador/alimentacao.py:720-759`, `bin/sonda_leitura.sh:227-240`.

**Tempo estimado:** aproximadamente 30 segundos por lote de 100 colab-comp, tomando como referência os 787 processados em 240 segundos na i3 anterior. O custo adicional das contraprovas permanece [nao verificado]. `x_4_r_i3.md:3,9-12`.

Começar com `INICIO=0` e `TAMANHO=100`, recuperando também os 18 dias já observados. O dado raspado apresenta somente suas contagens agregadas. `x_4_r_i3.md:9-17`.

A sonda observa dois mecanismos reais de substituição: a publicação das cinco HE e o consumo das valorações da pausa. `app/ponto/calculador/regras.py:815-830,905-921`.

A contraprova principal retira do dia misto a pretensão de autoridade integral, pela entrada `periodos_com_decisao_intervalo` da montagem existente. Conserva os demais insumos do motor e permite à montagem real aplicar inclusive o bloqueio total independente. `app/ponto/calculador/alimentacao.py:377-389,595-674,720-759`.

SONDA i3c:
```python
import hashlib
import io
import json
import logging
import signal
import sys

from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from datetime import datetime
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone

from folha.export import competencia_entregue
from ponto.services import fechamento as F
from ponto.calculador import regras as R
from ponto.calculador.alimentacao import (
    insumos_do_calculador,
    periodos_bloqueados_do_motor,
    rubricas_por_dia,
    tem_decisao_do_dia,
)
from ponto.management.commands.e6_oraculo import InsumosDoDono

ANO = 2026
MESES = (10, 11, 12)

INICIO = 0
TAMANHO = 100

# Copiar estes valores da primeira execução completa.
AGORA_ISO = None
SHA_UNIVERSO = None

agora = (
    datetime.fromisoformat(AGORA_ISO)
    if AGORA_ISO else timezone.now()
)

if not timezone.is_aware(agora):
    raise ValueError("AGORA_ISO precisa de fuso")

HE = (
    "horas_extras_50",
    "horas_extras_100",
    "horas_extras_100_feriado",
    "horas_extras_50_noturna",
    "horas_extras_100_noturna",
)

EPS = 1e-7

particionar_real = R.particionar_ft
do_dia_real = R.do_dia

apurados = set()
mensais = set()
normais = set()
sem_dia = set()
dias = []
entregues = {}
universo = []
lote = []


def emitir(tipo, dado):
    print(
        "I3C_"

[truncado em 20000 de 53248 caracteres]

## 20/12 18:44 · sessao 610dcdb73c34 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: diverge | proximo: devolver ao chat a premissa sobre dinheiro exportado, corrigir a referencia das travas e obter a lista por colab-dia | onde: app/docs/RELATO.md:633

## 1. Conferência do corte

| Referência | Resultado |
|---|---|
| CORTES.md:794 | **Confere.** Decisão da pausa no juiz e consumo pelo motor em um único sítio. |
| CORTES.md:804 | **Confere.** Precedente do col879 destinado ao DP e à bateria da v3. |
| CORTES.md:842 | **Confere.** O item (3) está precisamente em CORTES.md:845. |
| BACKLOG.md:9 | **Confere.** A INTERVALO encabeça a raia PRODUTO, seguida pela DIA. |
| RELATO.md:633 | **Diverge.** A linha trata da CRON-NAO-CABE-SOMBRA-87-MIN. O inventário citado de obras travadas está [nao verificado]. |

O molde de encerramento da MOTOR confere. Encerramento sem pouso, preservação das cópias, transferência dos REDs para a DIA e lista ao DP antes do export da comp 12. `app/docs/CORTES.md:843-848`, `app/docs/BACKLOG.md:2553`.

### Números da medida

| Item | Conferência |
|---|---|
| i1 = 0 | Confere, com cobertura incompleta. `x_2_proximo_intervalo.md:2`, `x_3_consolida_i4.md:9`. |
| i2 = 0/558 | Confere pelo x_3. O x_2 registra somente a saída simples. `x_2_proximo_intervalo.md:2`, `x_3_consolida_i4.md:10`. |
| i3 = 13 colabs/18 dias | Confere como exposição a dias mistos. `x_2_proximo_intervalo.md:2`, `x_3_consolida_i4.md:11`. |
| Zero em competência entregue | Confere para os casos observados. `x_2_proximo_intervalo.md:2`. |
| Três bloqueios da f21f | Confere. `x_2_proximo_intervalo.md:4`. |
| Dois bloqueios criados pela própria obra | [nao verificado]. |
| Zero dinheiro errado exportado | **[nao verificado].** O x_3 informa zero comparações efetivas de TXT. |

A divergência material é a premissa financeira. O TXT é montado a partir do fechamento mensal, e existe comparação específica do conteúdo entregue com o devido. `app/folha/export.py:802-856`, `app/folha/services/vigia_txt.py:120-130`.

## 2. Obras travadas

A cópia permite identificar as seguintes dependências documentadas. A classificação integral das travas vigentes em 20/12 permanece [nao verificado].

| Obra | Dependência documentada | Arquivo comum |
|---|---|---|
| DIA-DA-BATIDA-JUIZ-UNICO, jan4 | INTERVALO | `app/core/tests/test_medida_turno_do_par.py`. `RELATO.md:1838,1919`, `x_4_proximo_dia.md:1-4`. |
| NOTURNO-NAO-APURADO | INTERVALO | `app/ponto/motor_calculo_v2.py`. `RELATO.md:10930,11077`. |
| TOLERANCIA-SEM-LEITOR | INTERVALO | `app/ponto/motor_calculo_v2.py`. `BACKLOG.md:1850`, `RELATO.md:2777`. |
| VINCULO-DE-HOJE-FORA-DO-CENSO, fatia do marco esperado | INTERVALO | `app/chamados/juizes.py`. `RELATO.md:1733-1734`. |

**Com sobreposição documentada de escopo com a COMPETENCIA-PAGA-UM-JUIZ:**

- **EC141-JORNADA-42H-1012-1110** — `app/ponto/services/fechamento.py`. O cálculo nasce na apuração compartilhada, também prevista na integração da COMPETENCIA. `RELATO.md:10754,3419`. A sobreposição das candidatas atuais está [nao verificado].
- **DIA-DA-BATIDA-JUIZ-UNICO, fatia posterior da entrada única** — `app/ponto/services/fechamento.py`. `CORTES.md:842`, `RELATO.md:3419`. O cruzamento específico da jan4 está [nao verificado].

Há ainda a APOSENTA-ORACULO, que espera INTERVALO e TOLERANCIA, e a FURO4 da COMPETENCIA, que espera INTERVALO e ABONO. `BACKLOG.md:2925`, `RELATO.md:1662`.

## 3. Onde gravar pelo molde existente

| Registro | Local confirmado |
|---|---|
| Lista do DP da MOTOR | `logs/MOTOR-LE-O-TURNO/lista_dp.md`. Foram registrados 30 dias de 14 colabs, sete dias na comp 12. `app/docs/RELATO.md:1602`. |
| Caso col879 na bateria v3 | `app/docs/BACKLOG.md:1767`, com o texto apontado para `logs/MOTOR-LE-O-TURNO/desenho_1n_dp/r.md`. |
| Bateria executável da lei | `app/ponto/tests/test_o280_bateria_da_lei.py:2-11`. A inclusão executável do caso específico de 16/10 está [nao verificado]. |
| Encerramento da INTERVALO | `app/docs/BACKLOG.md:2923`. |
| Fonte do corte | `app/docs/CORTES.json`, conforme o precedente em :2985. |
| Escritor | `bin/gerar_cortes.py:23-32,114-137`, que gera o CORTES.md e atualiza a tabela no RELATO. |

O formato exato das colunas da lista da MOTOR está [nao verificado]. Para a INTERVALO já existe exigência expressa de escala, colabs, dias e horas por competência. `app/docs/CORTES.md:810`.

O corte também deve constar no índice de atos do LEIS.md, seguindo o precedente da MOTOR, sem numerar lei nova. `app/docs/LEIS.md:570`, `bin/tests/test_leis_indice.sh:2-5`.

## 4. «Não respondem» e lei viva

| Candidata | Conferência |
|---|---|
| CAMINHO-DO-20-1912-1020 | Correto, substituído. `CORTES.md:836,842`. |
| ORDEM-VIVA-1912-1005 | Correto, substituída. `CORTES.md:817,826`. |
| ENTRADA-E-LACO-POR-CLASSE-1912-1600 | Correto. Disciplina entrada e disparo do laço. `CORTES.md:854-859`. |
| RETOMA-VAGA-1912-1411 e RETOMA-VAGA | Correto. Disciplinam despacho das obras andáveis. `PROMPTS.md:4054,4064`. |
| LEITURA-LONGA-V2-1912-1945 | Correto. Disciplina leituras e ocupação de vagas. `CORTES.md:868-872`. |

**L-117 e PARADA 2:** o encerramento por corte literal do Ronald cabe na autoridade existente. Preservar as cópias e exigir `!` para os atos listados também confere. `LEIS.md:140`, `CLAUDE.md:189-211`.

**DINHEIRO:** a lista ao DP é compatível com a lei viva. A ausência de dinheiro errado exportado permanece [nao verificado]. O encaminhamento de cadastro à origem segue MENOS-E-MAIS. `.claude/skills/dinheiro-e-exportacao/SKILL.md:20-38`, `CLAUDE.md:175-180`.

**Limiar de dez:** o Ronald pode encerrar expressamente esta obra por corte. O encerramento por aplicação ordinária da ENTRADA-DE-OBRA ainda carece de medida conclusiva, conforme o consolida_i4. `CLAUDE.md:208-211,233-238`, `CORTES.md:744`.

### A lista dos 13 colabs/18 dias

O `medir_i3/r.md` está ausente da cópia. A existência dos IDs associados a cada dia nesse laudo está [nao verificado].

Os anexos apresentam os agregados e não individualizam os 18 dias. Também falta estabelecer o impacto financeiro efetivo de cada caso e o destino dos casos anteriores B1/B2, historicamente registrados com 207 dias/74 colabs e 93 dias/43 colabs. `x_3_consolida_i4.md:9-13`, `app/docs/BACKLOG.md:2923`.

**Conclusão:** a decisão de encerrar sem pouso tem amparo como corte de obra. A conferência deve voltar ao chat pelas lacunas factuais antes do registro definitivo. Nenhum arquivo foi criado, editado ou apagado. [nao verificado]

## 20/12 18:44 · sessao a8dd3aa97f6a · P14-CONFIRMAR-IMPLAUSIVEL-SEM-MOTIVO · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e suite | onde: app/chamados/services/validacao.py:814

## Cura construída

- **D1.** O aviso parcial comunica a existência de pendência nos dois canais. O fechamento conserva os textos de resolução total. Os chamadores continuam usando `avisar_regularizacao`. `app/chamados/services/acoes_disputa.py:164-190,222`, `app/chamados/services/fio.py:960`.
- **D2.** A trilha do motivo precede o carimbo e o plantio, dentro do mesmo atomic. `evento_kw=None` provoca a recusa antes da escrita da batida. `app/chamados/services/validacao.py:757,814-842,870-874`.
- **D2, devolução.** Escolhi remover a linha de aceite da tentativa quando `devolvida` é `True` ou `None`. O rollback por competência entregue também desfaz a trilha. `app/chamados/services/validacao.py:876-885`.
- **D2, descrição.** O formato da descrição, a autoria, o IP e os campos antes/depois foram preservados. A contagem `erros_proprios` agora corresponde ao instante anterior ao plantio, quando está vazia. `app/chamados/services/validacao.py:754,819-831`.
- **D3.** Os caminhos remanescentes estão registrados na fila abaixo.
- **D4.** Acrescentei quatro testes e corrigi a extração da função no teste sem banco, conservando os asserts existentes. `app/chamados/tests/test_implausivel_exige_motivo.py:353-495`, `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:254-266`.
- **D5.** O diff contempla quatro arquivos autorizados. As novas operações de trilha não introduzem captura de exceção. `app/chamados/services/validacao.py:814-838,883-885`.

## RED-CERTO

| Teste | RED deduzido da base | [nao verificado]
|---|---|
| `test_RED_regularizar_detalhe_avisa_parcial_e_total` | Os asserts dos dois canais recebem mensagens de resolução total no cenário parcial. M1. `app/chamados/tests/test_implausivel_exige_motivo.py:353-383` |
| `test_RED_regularizar_modal_avisa_parcial_e_total` | Mesmo contraexemplo pela porta do modal. M1. `app/chamados/tests/test_implausivel_exige_motivo.py:353-385` |
| `test_RED_trilha_irregistravel_recusa_antes_do_plantio_e_do_push` | O escritor real é chamado antes de `evento_kw=None`. O dublê do julgamento síncrono observa a batida dentro da transação e aciona o push de supervisão. Os asserts de ausência de chamadas falham. M2. `app/chamados/tests/test_implausivel_exige_motivo.py:427-467` |
| `test_RED_trilha_antecede_plantio_e_some_na_devolucao` | Na base, a trilha está ausente quando o materializador é chamado. Com M3, a trilha permanece após a devolução e falha o assert final. `app/chamados/tests/test_implausivel_exige_motivo.py:469-495` |

O teste de push usa o plantio real e um dublê do julgamento do cartório para reproduzir a emissão síncrona. O controle positivo exige a batida materializada e a chamada ao push. A reprodução dos critérios reais de elegibilidade da célula nesse teste permanece [nao verificado]. `app/chamados/tests/test_implausivel_exige_motivo.py:436-467`.

A extração sem banco agora consulta a declaração com valor padrão e produz falha explícita caso `avisar_regularizacao` esteja ausente. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:254-266`.

## fila

Emissões externas anteriores a possíveis rollbacks, identificadas pela leitura do código.

- Plantio, julgamento síncrono e emissão de cobrança antes do veto tardio K6. `app/ponto/registro_batida.py:223`, `app/ponto/signals.py:97-113,167-172`, `app/ponto/services/cartorio.py:2154-2166`, `app/ponto/management/commands/detectar_ausencias.py:788-799`, `app/chamados/services/validacao.py:876-878`.
- Plantio de par seguido de `_ParDesfeito` ou reprovação da irmã ou principal. `app/chamados/services/validacao.py:683-689`, `app/chamados/services/materializacao.py:1699-1729,1951-1983`.
- Plantio unitário seguido de reprovação pelo juiz de lastro. `app/chamados/services/materializacao.py:2183-2206`.
- Transação externa da validação pelo fio, envolvendo o ato de plantio e sua resposta. `app/chamados/services/fio.py:878-891`.

O envio externo utiliza `webpush` diretamente. `app/chamados/push_utils.py:34-46,89-111`. Incidência efetiva em produção [nao verificado].

## Prova

`python3 -m py_compile` retornou **rc 0** nos cinco arquivos indicados. `git diff --check` retornou **rc 0**. Os três mutantes passaram pela conferência de aplicabilidade com `git apply --check --recount` e pela compilação de sintaxe.

Execução da suite, REDs e morte dos mutantes [nao verificado], reservadas ao Code conforme o rito solicitado. [nao verificado]

## Mutantes

### M1 — volta a comunicar resolução total no parcial

```diff
diff --git a/app/chamados/services/acoes_disputa.py b/app/chamados/services/acoes_disputa.py
--- a/app/chamados/services/acoes_disputa.py
+++ b/app/chamados/services/acoes_disputa.py
@@ -171,7 +171,7 @@
         corpo_fcm = 'Supervisao resolveu sua disputa #%s.' % d.pk
     else:
         titulo_web = titulo_fcm = 'Situacao parcialmente regularizada'
-        corpo_fcm = 'Supervisao regularizou parte da sua disputa #%s; ainda ha pendencia.' % d.pk
+        corpo_fcm = 'Supervisao resolveu sua disputa #%s.' % d.pk
     try:
         from chamados.push_utils import push_colaborador [nao verificado]
         if fechada:
```

### M2 — posterga a trilha para depois do plantio

```diff
diff --git a/app/chamados/services/validacao.py b/app/chamados/services/validacao.py
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -811,30 +811,6 @@
         _entregue = entrega_que_barra_a_validacao(perg)
         if _entregue:
             return _recusa_da_entrega(_entregue, perg, autor)
-        if imp:
-            # O motivo integra o aceite. Registre-o antes do carimbo e do plantio,
-            # cujo post_save pode emitir uma notificacao imediatamente.
-            from core.observ import evento_kw, ip_da_requisicao
-            req = request or _req_para_trilha(autor)
-            usuario = getattr(req, 'user', None)
-            descricao = ('Pergunta %s validada por %s (erros=%s); hora implausivel confirmada: '
-                         'respondida=%s, prevista=%s, diferenca=%d min, motivo=%s' % (
-                             perg.motivo, getattr(autor, 'username', autor), len(erros_proprios),
-                             imp['resp'], imp['esperada'], imp['delta_min'], motivo_implausivel))
-            trilha = evento_kw(
-                acao='val_perg_disp', modelo='PerguntaDisputa', objeto_id=perg.pk, descricao=descricao,
-                usuario=usuario if getattr(usuario, 'is_authenticated', False) else None,
-                ip=ip_da_requisicao(req),
-                valor_antes={'hora_prevista': imp['esperada'], 'hora_respondida': imp['resp'],
-                             'delta_min': imp['delta_min']},
-                valor_depois={'hora_respondida': imp['resp'], 'hora_prevista': imp['esperada'],
-                              'delta_min': imp['delta_min'], 'motivo_implausivel': motivo_implausivel},
-            )
-            if trilha is None:
-                transaction.set_rollback(True)
-                return {'ok': False, 'estado': 'implausivel_sem_motivo',
-                        'msg': 'Nada foi validado: o motivo nao pode ser registrado. Escreva de novo e confirme.',
-                        'erros': [], 'implausivel': imp}
         if somente_pergunta:
             escopo_do_plantio.enter_context(preservar_irmas_no_plantio(perg))
         # O261 RECUSA-FALA: a devolução compara o desfecho com a foto anterior ao carimbo.
@@ -880,13 +856,35 @@
                 devolvida = devolver_validacao_recusada(perg, autor, antes=antes_do_ato, request=request,
                                                         origem='validacao recusada pela porta',
                                                         reabrir=not sem_reabrir)
-                if imp and devolvida is not False:
-                    # A devolucao (inclusive a recusa repetida) retira o aceite desta tentativa.
-                    trilha.delete()
         if (somente_pergunta and not entregue_depois_do_ato
                 and not perguntas_prontas_da_disputa(perg.disputa).exists()):
             _fechar_disputa_se_quitada(perg.disputa, autor,
                                       n_mat=int(perg.materializada_em is not None) + int(par is not None))
+        if imp and not entregue_depois_do_ato:
+            # Mutante: registra o motivo depois do plantio.
+            from core.observ import evento_kw, ip_da_requisicao
+            req = request or _req_para_trilha(autor)
+            usuario = getattr(req, 'user', None)
+            descricao = ('Pergunta %s validada por %s (erros=%s); hora implausivel confirmada: '
+                         'respondida=%s, prevista=%s, diferenca=%d min, motivo=%s' % (
+                             perg.motivo, getattr(autor, 'username', autor), len(erros_proprios),
+                             imp['resp'], imp['esperada'], imp['delta_min'], motivo_implausivel))
+            trilha = evento_kw(
+                acao='val_perg_disp', modelo='PerguntaDisputa', objeto_id=perg.pk, descricao=descricao,
+                usuario=usuario if getattr(usuario, 'is_authenticated', False) else None,
+                ip=ip_da_requisicao(req),
+                valor_antes={'hora_prevista': imp['esperada'], 'hora_respondida': imp['resp'],
+                             'delta_min': imp['delta_min']},
+                valor_depois={'hora_respondida': imp['resp'], 'hora_prevista': imp['esperada'],
+                              'delta_min': imp['delta_min'], 'motivo_implausivel': motivo_implausivel},
+            )
+            if trilha is None:
+                transaction.set_rollback(True)
+                return {'ok': False, 'estado': 'implausivel_sem_motivo',
+                        'msg': 'Nada foi validado: o motivo nao pode ser registrado. Escreva de novo e confirme.',
+                        'erros': [], 'implausivel': imp}
+            if devolvida is not False:
+                trilha.delete()
     if entregue_depois_do_ato:
         # O rollback desfaz o carimbo e a trava adquirida no ato.
         with transaction.atomic():
```

### M3 — conserva indevidamente a trilha de aceite na devolução

```diff
diff --git a/app/chamados/services/validacao.py b/app/chamados/services/validacao.py
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -880,9 +880,6 @@
                 devolvida = devolver_validacao_recusada(perg, autor, antes=antes_do_ato, request=request,
                                                         origem='validacao recusada pela porta',
                                                         reabrir=not sem_reabrir)
-                if imp and devolvida is not False:
-                    # A devolucao (inclusive a recusa repetida) retira o aceite desta tentativa.
-                    trilha.delete()
         if (somente_pergunta and not entregue_depois_do_ato
                 and not perguntas_prontas_da_disputa(perg.disputa).exists()):
             _fechar_disputa_se_quitada(perg.disputa, autor,
```

## 20/12 18:43 · sessao 097023cab564 · - · - · origem=Ronald (tmux)

Sonda TXT entregue em três partes ao agente principal. A comparação usa a apuração devida em leitura e a montagem real do TXT, com identificação das divergências por colaborador, rubrica, porta e datas. `app/ponto/services/fechamento.py:648-675`, `app/folha/export.py:802-857`, `app/folha/services/vigia_txt.py:120-197`.

Os donos dos dias localizados são consultados pelo juiz existente. A atribuição causal de divergências mensais sem localização diária permanece [nao verificado]. `app/ponto/management/commands/e6_oraculo.py:114-195`.

Nenhuma sonda executada. Resultados de produção e duração efetiva [nao verificado].

## 20/12 18:41 · sessao 5a62feb83726 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: diverge | proximo: compatibilizar o FIFO com a precedência vigente e fechar o desenho pela PARADA 5 | onde: app/docs/CORTES.md:638

## 1. FATOS

**Confere quanto aos dois acessos diretos.**

- `bin/trava_teste.sh:21,35-36` abre a trava global e disputa a vez com `flock -w`.
- `bin/handoff_sessao.sh:263-274` tenta adquirir a mesma trava sem esperar, executa `true` e a libera.
- Os hooks PreCompact manual e automático chamam o handoff. `.claude/settings.json:20,29`.
- O selo do handoff também executa o script real e suas cópias, atingindo indiretamente a trava global. `bin/tests/test_handoff_sessao.sh:173,249-262`.

**A espiada pode furar a vez.** Existe uma janela em que o `flock -n` pode adquirir a trava antes de um esperante. O dispositivo atual carece de ordenação explícita por chegada. `bin/handoff_sessao.sh:270`, `bin/trava_teste.sh:35-36`.

As ultrapassagens e os tempos relatados às 18:18 constam do aval fornecido, mas sua comprovação independente permanece [nao verificado].

## 2. DONO E ENCAIXE

**Dona confirmada: ESMERIL-DA-FABRICA.**

- Integra a raia INSTRUMENTO vigente. `app/docs/BACKLOG.md:8-9`.
- TRAVA-SEM-DUPLICATA e TRAVA-HIST-E-ESTADO são complementos do dispositivo destinados ao runner da ESMERIL. `app/docs/BACKLOG.md:3425,3428`.
- O encaixe técnico compete ao Code pela PARADA 5. `CLAUDE.md:207-211`.

**Os dois selos existem:**

- `bin/tests/test_trava_teste.sh:20`
- `bin/tests/test_handoff_sessao.sh:38-39`

**Sobreposição com volta_a16c:** a cópia está sem `logs/ESMERIL-DA-FABRICA/volta_a16c/sha` e sem metadados Git. O conjunto de arquivos alterados pela a16c permanece [nao verificado].

## 3. CONTRA AS LEIS VIVAS

### Os “não respondem”

| Candidata | Conferência |
|---|---|
| O182 | Confere. Resolve a porta única e a exclusão mútua. `app/docs/BACKLOG.md:1637` |
| ESMERIL-3B original, V2 e V3 | Confere quanto aos contratos e substituições registrados. `app/docs/PROMPTS.md:3925-3934` |
| RUNNER-ORQUESTRADOR | Confere. Disciplina despacho e acionamento da sessão. `app/docs/CORTES.md:762-766` |
| DIAL-CODEX-2 | Confere. Disciplina vagas do Codex. `app/docs/CORTES.md:798` |
| ESTOQUE-PARADO | Confere. Destina os saldos ao orquestrador. `app/docs/CORTES.md:795` |
| ACORDA-FATIA2 | Confere. Está encerrada, com saldo destinado à ESMERIL. `app/docs/BACKLOG.md:2409` |

A antiga fatia “vez, falha e morte” refere-se ao elo da cadeia. Seu contrato integral permanece [nao verificado]. `app/docs/RELATO.md:7268,10325`.

### Existe lei sobre a ordem da vez?

Há precedências escritas que o V2 precisa contemplar.

- **L-074** exige um run por vez e preservação do rc. `app/docs/LEIS.md:103`.
- **PISTA-2-EM-USO-1611** determina que, se a pista estiver indisponível, a lateral entre na VM atrás da espinha. `app/docs/CORTES.md:638`. A revogação dessa precedência permanece [nao verificado].
- **ORDEM-VIVA-1912-1012** reserva a primeira vaga disponível de Codex, volta e pista às obras prioritárias. Sua incidência sobre pedidos já bloqueados na trava permanece [nao verificado]. `app/docs/CORTES.md:830`.
- **ESMERIL-VOLTA-SOZINHA-V2** estabeleceu uma exclusividade temporária, registrada como cumprida. `app/docs/CORTES.md:862`.

Uma regra FIFO geral de aquisição da trava permanece [nao verificado]. A divergência do V2 está em deixar indefinida a relação entre ordem de chegada e precedências vigentes. `app/docs/CORTES.md:638,830`.

### PROIBIDO e PRONTO

**O escopo nos dois arquivos e seus selos é plausível. Sua suficiência integral permanece [nao verificado].**

O desenho precisa preservar:

- `--espera`, default de 3600 segundos, rc 75 e rc do comando. `bin/trava_teste.sh:18-42`.
- A posse da trava herdada pelos filhos durante `--na-vez`. `bin/suite.sh:104-109`.
- A separação entre a trava de teste e a da sombra. `bin/handoff_sessao.sh:263-270`.

**Somente o `flock` atual é insuficiente para o objetivo.** A implementação carece de registro da posição dos esperantes, e `--quem` lê exclusivamente o titular registrado em `.quem`. `bin/trava_teste.sh:28,35-41`.

Reutilizar `.quem` como estado interno da fila é uma possibilidade de desenho [nao verificado]. Sua atualização concorrente e a retirada automática de esperantes mortos exigem prova. A espera por arquivo de sinal é uma regra existente. `bin/selo_espera_por_processo.sh:2-5`.

Também é necessário considerar as cópias antigas, pois a suite chama o dispositivo da própria árvore. `bin/suite.sh:37,888`.

O selo atual testa serialização e rc 75. `bin/tests/test_trava_teste.sh:116-136`. O selo do handoff cobra a sondagem por `flock`, mas carece de prova contra ultrapassagem. `bin/tests/test_handoff_sessao.sh:194-205`.

Os três REDs solicitados e a exibição correta da fila permanecem [nao verificado]. O pouso próprio de instrumento confere. `app/docs/LEIS.md:133`.

## 4. PÉTREA

| Arquivo | Pétrea | `do_opus` |
|---|---|---|
| `bin/trava_teste.sh` | Não | Não |
| `bin/handoff_sessao.sh` | Não | Não |
| `bin/tests/test_trava_teste.sh` | Não | Não |
| `bin/tests/test_handoff_sessao.sh` | Sim | Não |

O último selo nomeia `hook_stop_fila1`, integrante da JUIZ-FECHADA. `bin/tests/test_handoff_sessao.sh:208-216`, `bin/codex_pergunta.sh:345-358`.

**Quem constrói:** Codex, inclusive o selo pétreo. Opus confere pelo rito de concorrência e da cláusula pétrea, com APROVA-DIFF. `CLAUDE.md:171-175,279-281,297-303`.

**Conclusão:** o V2 corrige a divergência factual do handoff. Restam a compatibilização das precedências, a prova do desenho da fila e a conferência da sobreposição com a16c. `app/docs/CORTES.md:638,830`, `bin/trava_teste.sh:28-42`.

Conferência realizada exclusivamente por leitura.

## 20/12 18:41 · sessao f4e7d195f387 · - · - · origem=Ronald (tmux)

**i3c — sondagem na sombra com `SONDA_ARVORE` apontando para `app` da obra.** O envelope distingue árvore de código e banco, e monta o código somente para leitura. `bin/sonda_leitura.sh:227-240`. O resultado sobre dados mascarados representa a sombra, com equivalência integral à produção [nao verificado].

O parâmetro de retomada é `(INICIO, TAMANHO)`, alterado no topo do texto pela sessão. Começaria em `(0, 100)`, pois o anexo x_4 contém contagens agregadas, sem os IDs dos 18 dias previamente encontrados. Estimativa inicial de aproximadamente 30 segundos por 100 colab-comp, calculada a partir dos 787 processados em 240 segundos em x_4. O custo adicional da contraprova e do dono permanece [nao verificado]. A sonda adota prazo de 220 segundos e consulta limitada a 10 segundos, preservando margem para o envelope [nao verificado].

SONDA i3c:

```python
import hashlib
import io
import json
import logging
import signal
import sys

from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from datetime import datetime
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone

from folha.export import competencia_entregue
from ponto.services import fechamento as F
from ponto.calculador import regras as R
from ponto.calculador.alimentacao import (
    insumos_do_calculador,
    periodos_bloqueados_do_motor,
    rubricas_por_dia,
    tem_decisao_do_dia,
)
from ponto.management.commands.e6_oraculo import InsumosDoDono

ANO = 2026
MESES = (10, 11, 12)
INICIO = 0
TAMANHO = 100

# Copiar estes dois valores da primeira execução completa.
AGORA_ISO = None
SHA_UNIVERSO = None

agora = (
    datetime.fromisoformat(AGORA_ISO)
    if AGORA_ISO else timezone.now()
)
if not timezone.is_aware(agora):
    raise ValueError("AGORA_ISO precisa de fuso")

HE = (
    "horas_extras_50",
    "horas_extras_100",
    "horas_extras_100_feriado",
    "horas_extras_50_noturna",
    "horas_extras_100_noturna",
)
EPS = 1e-7
particionar_real = R.particionar_ft
do_dia_real = R.do_dia
apurados = set()
mensais = set()
normais = set()
sem_dia = set()
dias = []
entregues = {}
universo = []
lote = []


def emitir(tipo, dado):
    print(tipo, json.dumps(
        dado, ensure_ascii=True, sort_keys=True
    ), flush=True)


def comparar(real, sem_publicacao):
    deltas = {}
    indeterminadas_he = []

    for rubrica in R.RUBRICAS:
        if (
            rubrica in real.nao_decide
            or rubrica in sem_publicacao.nao_decide
            or rubrica not in real.valores
            or rubrica not in sem_publicacao.valores
        ):
            if rubrica in HE:
                indeterminadas_he.append(rubrica)
            continue

        delta = 60 * (
            float(real.valores[rubrica])
            - float(sem_publicacao.valores[rubrica])
        )
        deltas[rubrica] = (
            round(delta, 8) if abs(delta) > EPS else 0.0
        )

    return deltas, indeterminadas_he


def observar_consumidor(kw):
    # Observa os ramos reais de regras.py:825-826 e :905-907.
    ramos = set()

    def trace_local(frame, evento, arg):
        if evento == "line":
            if frame.f_lineno == 826:
                ramos.add("valoracoes")
            if frame.f_lineno == 907:
                ramos.add("he")
        return trace_local

    def trace_global(frame, evento, arg):
        if (
            evento == "call"
            and frame.f_code is do_dia_real.__code__
        ):
            return trace_local
        return None

    anterior = sys.gettrace()
    sys.settrace(trace_global)
    try:
        real = do_dia_real(**kw)
    finally:
        sys.settrace(anterior)

    observacao = {
        "chegou_consumidor": True,
        "he_argumento": kw.get("he_publicada") is not None,
        "he_ramo": "he" in ramos,
        "valoracoes_consumidas": "valoracoes" in ramos,
        "n_valoracoes_argumento": len(
            kw.get("valoracoes_intervalo") or ()
        ),
        "delta_min": {},
        "indeterminadas_he": [],
    }

    if "he" in ramos:
        # A mesma autoridade, com os demais insumos preservados
        # e sem a substituição das cinco rubricas pela publicação.
        sem_publicacao = do_dia_real(
            **dict(kw, he_publicada=None)
        )
        deltas, indeterminadas = comparar(
            real, sem_publicacao
        )
        observacao["delta_min"] = deltas
        observacao["indeterminadas_he"] = indeterminadas

    return real, observacao


def capturar(colab, resultado, contexto, cache, **kwargs):
    particao = particionar_real(
        colab, resultado, contexto, cache, **kwargs
    )
    frame = sys._getframe(1)

    if frame.f_code is not F.recalcular_fechamento_mes.__code__:
        return particao

    l = frame.f_locals
    mes = l["mes"]
    ck = (mes, colab.pk)
    ini, fim = l["_data_ini"], l["_data_fim"]

    if ck in apurados:
        raise RuntimeError("captura duplicada de colab-comp")
    apurados.add(ck)

    bloqueados = periodos_bloqueados_do_motor(resultado)
    por_dia = defaultdict(list)

    for p in resultado.periodos:
        if id(p) in bloqueados:
            continue
        d = resultado.dia_da_jornada.get(id(p))
        if d is None:
            sem_dia.add(ck)
        elif ini <= d <= fim:
            por_dia[d].append(p)

    normais.update((mes, colab.pk, d) for d in por_dia)

    # Classifica composição usando o leitor real de procedência.
    mistos = {
        d for d, ps in por_dia.items()
        if {
            tem_decisao_do_dia([p.decisao_intervalo])
            for p in ps
        } == {True, False}
    }
    if not mistos:
        return particao

    respostas = {}

    def observar(**kw):
        d = kw["dia"]
        if d not in mistos:
            return do_dia_real(**kw)
        if d in respostas:
            raise RuntimeError("consumidor repetido no dia")
        real, respostas[d] = observar_consumidor(kw)
        return real

    # A montagem é a da lavra do oráculo, fechamento.py:1514-1524.
    # O fechamento em leitura fornece os mesmos insumos em memória.
    with patch.object(R, "do_dia", observar):
        rubricas = rubricas_por_dia(
            colab, resultado, ini, fim,
            insumos=insumos_do_calculador(
                colab, resultado, ini, fim,
                celulas=l["_cels_lote"],
            ),
            celulas=l["_cels_lote"],
            certa_cache=cache,
            tipo_escala=l["tipo_escala"],
            escala_colaborador=l["esc"],
            feriados=l["feriados"],
            particao_ft=(
                particao if l["feriado_classificado"] else None
            ),
            feriado_classificado=l["feriado_classificado"],
            batidas_locais=[
                timezone.localtime(b.timestamp)
                for b in l["batidas"]
            ],
            dias_com_ausencia_inteira=l["_dias_aus_inteira"],
        )

    donos = InsumosDoDono(
        colab, ini, fim, timezone.localdate(agora),
        espelho={"resultado": resultado},
        agora=agora,
    )
    for d in sorted(mistos):
        obs = respostas.get(d)
        resposta = rubricas.get(d)

        if obs is not None:
            if resposta is None:
                raise RuntimeError("consumidor sem resposta final")
            if obs["he_ramo"]:
                estado = "publicacao_efetiva"
            elif obs["he_argumento"]:
                estado = "argumento_sem_publicacao"
            else:
                estado = "consumidor_sem_publicacao"
        elif resposta is None:
            estado = "sem_dia_valoravel"
        elif resposta.detalhe.get("pendencias_credito"):
            estado = "pendencia_credito"
        else:
            estado = "diagnostico_indeterminado"

        if obs is None:
            obs = {
                "chegou_consumidor": False,
                "he_argumento": False,
                "he_ramo": False,
                "valoracoes_consumidas": False,
                "n_valoracoes_argumento": 0,
                "delta_min": {},
                "indeterminadas_he": [],
            }

        ek = (colab.empresa_id, mes)
        if ek not in entregues:
            entregues[ek] = competencia_entregue(
                colab.empresa_id, mes, ANO, registro=True
            ) is not None

        afetado = any(
            abs(v) > EPS
            for v in obs["delta_min"].values()
        )
        dias.append({
            "mes": mes,
            "empresa_id": colab.empresa_id,
            "colab_id": colab.pk,
            "dia": d.isoformat(),
            "estado": estado,
            "entregue": entregues[ek],
            "dono_dia": donos.dono(d),
            "periodos_normais": len(por_dia[d]),
            "afetado_he": afetado,
            **obs,
        })

    return particao


def medir():
    for mes in MESES:
        qs = F.universo_da_competencia(mes, ANO)
        universo.extend(
            (mes, cid, eid)
            for cid, eid in qs.order_by("pk").values_list(
                "pk", "empresa_id"
            )
        )

    sha = hashlib.sha256(
        json.dumps(universo, separators=(",", ":")).encode()
    ).hexdigest()

    if SHA_UNIVERSO is not None and SHA_UNIVERSO != sha:
        raise RuntimeError("universo alterado entre lotes")

    if not (0 <= INICIO < len(universo) and TAMANHO > 0):
        raise ValueError("lote fora do universo")

    lote.extend(universo[INICIO:INICIO + TAMANHO])

    with patch.object(R, "particionar_ft", capturar):
        for mes in MESES:
            ids = [cid for m, cid, eid in lote if m == mes]
            if not ids:
                continue

            lido = F.recalcular_fechamento_mes(
                mes, ANO,
                colaborador_ids=ids,
                somente_leitura=True,
                lavrar_dias_pagos=False,
                calcular_devido=True,
                retornar_objeto=True,
                propagar_falha=True,
                agora=agora,
            )
            mensais.update((mes, cid) for cid in lido)

    esperados = {(m, cid) for m, cid, eid in lote}
    if apurados != esperados or mensais != esperados:
        raise RuntimeError("cobertura incompleta do lote")

    return sha


class Prazo(BaseException):
    pass


def interromper(*_):
    raise Prazo("prazo i3c")


# Erros interrompem a execução. A saída nominal do código real
# fica suprimida, e a exceção sobe sem dados pessoais da mensagem.
nivel = logging.root.manager.disable
logging.disable(logging.CRITICAL)
signal.signal(signal.SIGALRM, interromper)
signal.setitimer(signal.ITIMER_REAL, 220)

try:
    with transaction.atomic():
        try:
            with connection.cursor() as cursor:
                cursor.execute("SET TRANSACTION READ ONLY")
                cursor.execute(
                    "SET LOCAL statement_timeout = '10000ms'"
                )
            with redirect_stdout(io.StringIO()):
                with redirect_stderr(io.StringIO()):
                    sha = medir()
        finally:
            transaction.set_rollback(True)
except Exception as exc:
    raise RuntimeError(
        f"I3C falhou tipo={type(exc).__name__}"
    ).with_traceback(exc.__traceback__) from None
finally:
    signal.setitimer(signal.ITIMER_REAL, 0)
    logging.disable(nivel)

for dia in sorted(dias, key=lambda x: (
    x["mes"], x["colab_id"], x["dia"]
)):
    emitir("I3C_DIA", dia)

for mes in (*MESES, "total"):
    ds = [
        d for d in dias
        if mes == "total" or d["mes"] == mes
    ]
    a = {k for k in apurados if mes == "total" or k[0] == mes}
    n = {k for k in normais if mes == "total" or k[0] == mes}
    sd = {k for k in sem_dia if mes == "total" or k[0] == mes}
    afetados = {d["colab_id"] for d in ds if d["afetado_he"]}
    estados = Counter(d["estado"] for d in ds)

    emitir("I3C_MEDIDA", {
        "mes": mes,
        "apurados_colab_comp": len(a),
        "dias_normais": len(n),
        "sem_dia_colab_comp": len(sd),
        "mistos_dias": len(ds),
        "mistos_colabs": len({d["colab_id"] for d in ds}),
        "mistos_entregues_dias": sum(d["entregue"] for d in ds),
        "estados_dias": dict(estados),
        "chegou_consumidor_dias": sum(
            d["chegou_consumidor"] for d in ds
        ),
        "he_efetiva_colabs": len({
            d["colab_id"] for d in ds if d["he_ramo"]
        }),
        "valoracoes_consumidas_dias": sum(
            d["valoracoes_consumidas"] for d in ds
        ),
        "afetados_he_colabs": len(afetados),
        "afetados_he_ids": sorted(afetados),
        "afetados_he_dias": sum(d["afetado_he"] for d in ds),
        "indeterminadas_he_dias": sum(
            bool(d["indeterminadas_he"]) for d in ds
        ),
    })

    for rubrica in R.RUBRICAS:
        deltas = [
            d["delta_min"][rubrica]
            for d in ds if rubrica in d["delta_min"]
        ]
        if deltas or rubrica in HE:
            emitir("I3C_RUBRICA", {
                "mes": mes,
                "rubrica": rubrica,
                "comparacoes": len(deltas),
                "minutos_liquidos": round(sum(deltas), 8),
                "minutos_absolutos": round(
                    sum(abs(v) for v in deltas), 8
                ),
            })

emitir("I3C_LOTE", {
    "estado": "completo",
    "agora_iso": agora.isoformat(),
    "sha_universo": sha,
    "universo_colab_comp": len(universo),
    "universo_por_mes": dict(Counter(m for m, _, _ in universo)),
    "inicio": INICIO,
    "tamanho_real": len(lote),
    "primeiro": lote[0],
    "ultimo": lote[-1],
    "proximo": INICIO + len(lote),
    "fim": INICIO + len(lote) == len(universo),
})
```

Prosseguir pelo valor `proximo` exclusivamente depois de `I3C_LOTE estado=completo`, mantendo `AGORA_ISO` e `SHA_UNIVERSO`. Em caso de falha de prazo, repetir o mesmo `INICIO` com `TAMANHO` menor. A restrição real `colaborador_ids` filtra o universo do fechamento e `propagar_falha=True` relança suas falhas. `app/ponto/services/fechamento.py:648-676,746-755,1573-1581`.

**Interpretação para o LAÇO**

- A composição mista resulta do leitor de procedência e da exclusão real dos períodos bloqueados, no mesmo universo do publicador. `app/ponto/calculador/alimentacao.py:45-64,612-619`.
- Cada `I3C_DIA` identifica chegada e execução do ramo efetivo da publicação. Ausência do dia no retorno e pendência de crédito são observadas na montagem real. Um argumento `he_publicada` pode chegar a `do_dia` e retornar pelo ramo de folga antes da substituição. `app/ponto/calculador/alimentacao.py:595-643,720-759`, `app/ponto/calculador/regras.py:833-886,905-921`.
- `afetados_he_ids` identifica colaboradores cuja resposta numérica muda ao chamar o consumidor real com os mesmos insumos, retirando a publicação de HE. O sinal do delta é publicado menos régua sem publicação. A contraprova preserva outros insumos e computações do consumidor. `app/ponto/calculador/regras.py:905-921`.
- `valoracoes_consumidas_dias` registra o alcance do outro ramo de substituição, relativo a valorações e déficit. Seu efeito causal integral permanece [nao verificado]. Esvaziar apenas a tupla de valorações não desativa necessariamente esse ramo, pois há fallback para `decisao_intervalo`, cuja remoção também altera as demais bases. Portanto, zero `afetados_he_ids` não resolve sozinho eventual afetação por valorações parciais. `app/ponto/calculador/regras.py:798-830`.
- `dono_dia` consulta `InsumosDoDono.dono` com o resultado do motor já disponível. É o dono daquela divergência diária. A atribuição causal do TXT mensal necessita da comparação própria de TXT. `app/ponto/management/commands/e6_oraculo.py:128-196`.
- A consolidação deduplica os IDs de afetados entre competências e lotes. Os deltas são somados por rubrica, sem juntar HE 100% com HE 100% feriado, que têm sobreposição. `app/ponto/calculador/regras.py:905-913`. Os registros `I3C_DIA` alimentam a sonda TXT com `(mes, empresa_id, colab_id, dia)`.
- Menos de dez afetados exige cobertura integral, ausência de rubricas relevantes indeterminadas e conclusão da medida de dinheiro exportado. A condição permanece [nao verificado]. `CLAUDE.md:233-238`, `app/docs/CORTES.md:717`.

Todas as sondas acima permanecem sem execução [nao verificado].

## 20/12 18:40 · sessao 5408c0a50658 · - · - · origem=Ronald (tmux)

**i1c — usar sombra com `SONDA_ARVORE`**, com possibilidade de lotes de candidatos de 100 por execução. Estimativa de tempo [nao verificado], inicialmente 10–90 segundos por lote de 100, ajustando ao teto. A competência 10 tem versão aplicável 4 e as competências 11/12, versão 6, segundo `app/ponto/services/cartorio.py:162-165,291-307`. A guarda de versão anterior abrange qualquer DNA ordinário, portanto o filtro `dna__intervalo_livre=True` da i1 original eliminava candidatos antes do teste real. Impressões compostas também entram na investigação, preservando o caso legítimo de conservação do prefixo. `app/ponto/services/cartorio.py:1467-1494,595-608`.

SONDA i1c:
```python
import io
import logging
import re
import sys
from collections import defaultdict
from contextlib import redirect_stdout, redirect_stderr
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone
from django.utils.dateparse import parse_datetime

from colaboradores.models import Empresa
from core.models import LogAuditoria
from escala.models import CelulaDia, EscalaColaborador
from escala.services.regeneracao import reescrita_da_celula
from folha.export import competencia_entregue, janela_competencia
from chamados.services import vigia_fio
from ponto.services import cartorio

ANO = 2026
MESES = (10, 11, 12)
INICIO = 0
TAMANHO = 100
AGORA = timezone.now()
S = defaultdict(set)
M = defaultdict(lambda: [0, 0, 0])

def marcar(rotulo, k):
    S[rotulo].add(k)

def trilha(cel):
    # O DNA imediatamente anterior só prova o DNA da lavra
    # se também for possível provar que não houve outro passo.
    # portas/celula.py:350-356,737-770,1366-1386
    # escala/models.py:1872-1887
    r = reescrita_da_celula(cel.regenerada_em, cel.editada_em)
    if r == cel.editada_em:
        logs = LogAuditoria.objects.filter(
            acao="editar_dia", modelo="CelulaDia",
            objeto_id=cel.pk, criado_em__gte=cel.julgada_em,
        ).order_by("criado_em", "pk").values_list(
            "valor_antes", "valor_depois"
        )
        por_instante = {}
        for antes, depois in logs:
            if not isinstance(antes, dict) or not isinstance(depois, dict):
                continue
            instante = parse_datetime(depois["editada_em"])
            por_instante.setdefault(instante, []).append((antes, depois))
        atual = cel.dna
        t = r
        imediato = None
        sem_regen = (
            cel.regenerada_em is None
            or cel.regenerada_em <= cel.julgada_em
        )
        while t is not None and t > cel.julgada_em:
            pares = [
                (a, d) for a, d in por_instante.get(t, ())
                if d.get("dna") == atual
            ]
            if len(pares) != 1:
                return imediato, None, "edicao"
            antes, _ = pares[0]
            if imediato is None:
                imediato = antes.get("dna")
            atual = antes.get("dna")
            anterior = (
                parse_datetime(antes["editada_em"])
                if antes.get("editada_em") else None
            )
            if anterior is not None and anterior >= t:
                return imediato, None, "edicao"
            t = anterior
        return imediato, atual if sem_regen else None, "edicao"

    if isinstance(cel.dna_anterior, dict):
        unica = (
            cel.regeneracoes == 1
            and (
                cel.editada_em is None
                or cel.editada_em <= cel.julgada_em
            )
        )
        return (
            cel.dna_anterior,
            cel.dna_anterior if unica else None,
            "regeneracao",
        )

    antes = LogAuditoria.objects.filter(
        acao="regenerar_celulas_vinculo",
        modelo="EscalaColaborador",
        objeto_id__in=EscalaColaborador.objects.filter(
            colaborador_id=cel.colaborador_id
        ).values("pk"),
        descricao__startswith=f"celula {cel.data} REVERTIDA ",
        criado_em__gte=r,
        valor_depois__revertida=True,
        valor_depois__dna=cel.dna,
    ).order_by("criado_em", "pk").values_list(
        "valor_antes", flat=True
    ).first()
    return (antes or {}).get("dna"), None, "reversao"

real_entregue = vigia_fio.competencia_do_dia_entregue

def observar(cel, sem_guarda=False):
    obs = {"guardas": []}

    def entrega(*args, **kwargs):
        real = real_entregue(*args, **kwargs)
        # A contraprova muda somente a resposta à chamada da
        # guarda ordinária que já reproduziu a impressão.
        # cartorio.py:1467-1494; a guarda de 1789-1794 permanece.
        pai = sys._getframe(1)
        avô = pai.f_back
        if (
            sem_guarda and pai.f_code.co_name == "_competencia_entregue"
            and avô.f_globals is vars(cartorio)
            and avô.f_code.co_name == "_proteger_ata_entregue"
            and avô.f_locals.get("reproduz") is True
        ):
            return False
        return real

    def tracer(frame, evento, arg):
        if evento != "call" or frame.f_globals is not vars(cartorio):
            return None
        nome = frame.f_code.co_name
        if nome not in ("_proteger_ata_entregue", "_julgar_colab_corpo"):
            return None

        frame.f_trace_lines = False

        def local(f, ev, val):
            if ev != "return":
                return local
            l = f.f_locals
            if nome == "_proteger_ata_entregue":
                if val is True:
                    if l.get("reproduz") is not True:
                        classe = "sem_hora_ou_ponta"
                    elif "comum" not in l:
                        classe = "versao_anterior"
                    elif ":" in cel.impressao:
                        classe = "prefixo_composto"
                    else:
                        classe = "legado_mesma_versao"
                else:
                    classe = "nao_protege"
                obs["guardas"].append(classe)
            elif "_par_da_lavra" in l:
                # Resposta real da porta de leitura, 1905-1909.
                obs["par"] = l["_par_da_lavra"]
                obs["ata"] = dict(l["_ata_agora"].ata)
            elif "_ata_nb" in l:
                obs["ata_nb"] = dict(l["_ata_nb"] or {})
            return local
        return local

    anterior = sys.gettrace()
    sys.settrace(tracer)
    try:
        with patch.object(vigia_fio, "competencia_do_dia_entregue", entrega):
            obs["out"] = cartorio.julgar_celula(
                cel.colaborador, cel.data,
                agora=AGORA, apply_=False, forcar=True,
            )
    finally:
        sys.settrace(anterior)
    return obs

def medir():
    candidatos = []
    empresas = list(Empresa.objects.order_by("pk"))
    for mes in MESES:
        for emp in empresas:
            ini, fim = janela_competencia(emp, mes, ANO)
            reg = competencia_entregue(emp.pk, mes, ANO, registro=True)
            print(f"I1C comp={mes} empresa_id={emp.pk} "
                  f"txt_vigente={int(reg is not None)}")
            qs = CelulaDia.objects.filter(
                colaborador__empresa_id=emp.pk,
                data__range=(ini, fim),
            ).select_related("colaborador__empresa").order_by("pk")
            for cel in qs.iterator(chunk_size=500):
                k = (mes, cel.colaborador_id, cel.data)
                marcar("celulas", k)
                if reg is not None:
                    marcar("entrega", k)
                regra = cartorio.versao_para(cel.data, emp)
                marcar(f"versao_{regra}", k)
                if not cel.julgada_em:
                    continue
                marcar("julgadas", k)
                if cel.impressao:
                    if re.fullmatch(r"[0-9a-f]{64}", cel.impressao):
                        formato = "legada"
                    elif re.fullmatch(r"[0-9a-f]{47}:[0-9a-f]{16}", cel.impressao):
                        formato = "composta"
                    else:
                        formato = "outra"
                else:
                    formato = "ausente"
                marcar("impressao_" + formato, k)
                reescrita = reescrita_da_celula(
                    cel.regenerada_em, cel.editada_em
                )
                posterior = (
                    reescrita is not None and reescrita > cel.julgada_em
                )
                if posterior:
                    marcar("reescrita_pos_lavra", k)
                    marcar("reescrita_" + formato, k)
                if reg is None:
                    marcar("excluida_sem_entrega", k)
                elif (regra or 0) < cartorio.VERSAO_INTERVALO_ESCALAR:
                    marcar("excluida_horizonte", k)
                elif not cel.impressao:
                    marcar("excluida_sem_impressao", k)
                elif not posterior:
                    marcar("excluida_sem_reescrita", k)
                else:
                    marcar("candidatas", k)
                    candidatos.append((cel, k))

    candidatos.sort(key=lambda x: (x[1][0], x[0].pk))
    lote = candidatos[INICIO:INICIO + TAMANHO]
    print(f"I1C universo_candidatas={len(candidatos)} "
          f"inicio={INICIO} tamanho={len(lote)} "
          f"proximo={min(INICIO + len(lote), len(candidatos))}")

    for cel, k in lote:
        normal = observar(cel)
        marcar("consultadas", k)
        guardas = set(normal["guardas"])
        if not guardas:
            marcar("nao_chegou_guarda", k)
        for classe in guardas:
            marcar(classe, k)
        if not guardas.intersection(
            {"versao_anterior", "legado_mesma_versao"}
        ):
            continue
        marcar("reproducao_legada_pos_reescrita", k)
        imediato, da_lavra, origem = trilha(cel)
        if isinstance(imediato, dict) and imediato != cel.dna:
            marcar("dna_imediato_mudou", k)
            marcar("dna_imediato_mudou_" + origem, k)
        provou_dna = isinstance(da_lavra, dict)
        if not provou_dna:
            marcar("dna_da_lavra_indeterminado", k)
        elif da_lavra != cel.dna:
            marcar("reproducao_indevida_comprovada", k)
        else:
            marcar("dna_da_lavra_conservado", k)

        contra = observar(cel, sem_guarda=True)
        par = contra.get("par")
        if par is None:
            if (contra.get("out") or {}).get("nunca_bateu"):
                marcar("contraprova_sem_adesao_indeterminada", k)
            else:
                marcar("contraprova_nao_chegou_lavra", k)
            print(f"I1C caso comp={k[0]} colab_id={k[1]} dia={k[2]} "
                  f"origem={origem} par_disponivel=0")
            continue
        marcar("contraprova_chegou_lavra", k)
        mudou = tuple(par) != (cel.veredito, cel.veredito_via)
        if mudou:
            marcar("veredito_mudou", k)
        ata = cel.ata or {}
        ata_nova = contra["ata"]
        for campo in ("minutos_previstos", "minutos_realizados"):
            if campo not in ata or campo not in ata_nova:
                marcar("minutos_indeterminados", k)
                continue
            delta = ata_nova[campo] - ata[campo]
            n = M[k[0], campo]
            n[0] += delta
            n[1] += abs(delta)
            n[2] += 1
            if delta:
                mudou = True
                marcar("minutos_ata_mudaram", k)
        if mudou:
            marcar("efeito_relavra_observado", k)
            if provou_dna and da_lavra != cel.dna:
                marcar("afetados_comprovados", k)
        print(f"I1C caso comp={k[0]} colab_id={k[1]} dia={k[2]} "
              f"origem={origem} dna_lavra_conhecido={int(provou_dna)} "
              f"relavra_muda_veredito_ou_minutos={int(mudou)}")

logging.disable(logging.CRITICAL)
with transaction.atomic():
    try:
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ READ ONLY")
            cursor.execute("SET LOCAL statement_timeout = '10000ms'")
        # A saída do programa é controlada, inclusive os IDs.
        # A função real recebe write=None; nada é lavrado.
        medir()
    finally:
        transaction.set_rollback(True)

for mes in (*MESES, "total"):
    for nome in sorted(S):
        a = {k for k in S[nome] if mes == "total" or k[0] == mes}
        print(f"I1C comp={mes} medida={nome} "
              f"colabs={len({k[1] for k in a})} dia_colab={len(a)}")
for (mes, campo), (liquido, absoluto, n) in sorted(M.items()):
    print(f"I1C comp={mes} ata={campo} minutos_liquidos={liquido} "
          f"minutos_absolutos={absoluto} comparacoes={n}")
print("I1C estado=lote_completo")
```

A sessão deve consolidar candidatos/consultados e IDs dos casos entre lotes sem somar colabs distintos. A reprodução indevida comprovada é a medida de afetação contratual quando a trilha identifica mudança desde a lavra; a contraprova mede alteração comprovada do veredito retornado pela porta de leitura e dos minutos da ata real. `app/ponto/portas/celula.py:1582-1599`, `app/ponto/services/cartorio.py:784-797,1905-1909`. A trilha da regeneração comum guarda somente o DNA imediatamente anterior e o evento agregado, portanto múltiplas regenerações podem deixar indeterminada a identidade do DNA lavrado. `app/escala/models.py:1872-1887`, `app/ponto/portas/celula.py:444-460`. O ramo nunca-bateu classifica o veredito dentro de `apply_`, motivo pelo qual a sonda indica indisponibilidade explícita ali. `app/ponto/services/cartorio.py:1577-1609`.

A ausência de entrega, de julgamento, de impressão ou de versão aplicável explica inequivocamente as respectivas exclusões; ausência de reescrita posterior afasta o defeito específico da i1. `app/ponto/services/cartorio.py:1476-1494`. Caso o censo integral não encontre candidatos, o zero responde à i1. Candidatos com trilha indeterminada impedem deduzir zero afetados pelo mero resultado parcial. O limiar do LAÇO usa colabs distintos afetados pelas três medidas e a comprovação sobre dinheiro exportado. `CLAUDE.md:233-238`, `app/docs/CORTES.md:717`.

## 20/12 18:32 · sessao e78d19d4e9bc · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: medir | proximo: completar i1 e i3, conferir os casos de origem e aplicar o LACO ao escopo reduzido | onde: app/docs/CORTES.md:717

## 1. Decisão da obra

**Manter a decisão de REDUZIR da x_1. A abertura da f21g aguarda a conclusão da medida.** O LACO-MEDE-IMPACTO exige conhecer quantos colaboradores são efetivamente afetados antes de decidir a continuidade da construção. `app/docs/CORTES.md:717`.

| Classe | Resultado fornecido | Destino |
|---|---|---|
| i1 — proteção legada | Zero afetados em universo filtrado vazio | Completar cobertura. `cartorio.py:1476-1494` |
| i2 — reconciliador | Zero afetados em 558 colaboradores | Saída simples para o universo observado. `reconciliar_grade.py:193-201` |
| i3 — publicação mista | 13 expostos, 18 dia-colab, zero publicações capturadas | Completar medida de afetação. `alimentacao.py:720-753` |

Fonte numérica dos três resultados: anexos x_2, x_3 e x_4 fornecidos. Reprodução independente [nao verificado].

### Julgamento das três opções

- **Pousar a f21f com lista:** vedado. A proteção legada, a prevalência da ata obsoleta e a publicação mista apresentam defeitos no caminho da fatia. O PRINCIPIO considera esses achados bloqueadores do pouso independentemente do volume encontrado. `CLAUDE.md:162-173`. [nao verificado]
- **Construir a f21g reduzida:** caminho cabível se a medida justificar a continuidade da obra. `app/docs/CORTES.md:717,767`.
- **Fechar com saída simples:** exige demonstrar menos de dez colaboradores afetados e ausência de dinheiro errado exportado. As condições permanecem [nao verificado]. `CLAUDE.md:233-238`.

Há ainda uma medida obrigatória do problema original. O BACKLOG registra historicamente B1 com 207 dias/74 colaboradores e B2 com 93 dias/43 colaboradores. A incidência atual desses casos e sua cura pela f21f permanecem [nao verificado]. `app/docs/BACKLOG.md:2903`.

## 2. As lacunas exigem nova medida?

**Sim, para decidir entre construir e encerrar.** A lei já resolve o destino dos bloqueios de pouso e estabelece o limiar de continuidade. A satisfação desse limiar depende dos fatos medidos. `CLAUDE.md:162-170,233-238`, `app/docs/CORTES.md:717`.

### i1 — medida mínima

Completar a cobertura mediante uma contagem progressiva:

1. Competências 10, 11 e 12, empresas e entregas vigentes, células julgadas, versões aplicáveis, impressões legadas e reescritas posteriores à lavra. `app/ponto/services/cartorio.py:162-165,1476-1494`.
2. Examinar as exclusões da sonda e demonstrar que elas realmente afastam a reprodução indevida. Para os candidatos restantes, chamar `julgar_celula` em leitura e observar a guarda real. `app/ponto/services/cartorio.py:2533-2624`.
3. Confrontar os DNAs pela trilha existente e medir eventual relavratura impedida, mudança de veredito e minutos. `app/ponto/portas/celula.py:1366-1386`.

Se o censo completo comprovar ausência de competências entregues no universo pertinente, a própria condição da guarda resolve a incidência observada de i1. `app/ponto/services/cartorio.py:1460-1465,1489-1494`.

### i2 — medida suficiente para o snapshot

O zero observado sustenta saída simples para o passivo existente. A incidência depois da lavratura pela f21f permanece [nao verificado]. Caso o produtor escalar permaneça no contrato reduzido, a regressão do reconciliador continua sujeita ao portão do PRINCIPIO. `app/ponto/services/cartorio.py:1773-1800`, `CLAUDE.md:162-167`.

### i3 — medida mínima

A execução alcançou 787 de 1.352 colab-comp já enumerados. Novembro ficou incompleto e dezembro sequer foi alcançado, conforme x_4. A distribuição integral permanece [nao verificado].

- Completar novembro e dezembro em lotes pelo fechamento real, aproveitando a sonda existente. `app/ponto/services/fechamento.py:648-672,1222-1227`.
- Nos 18 dias conhecidos e nos novos dias mistos, identificar chegada ao consumidor, ausência de dia valorável, pendência de crédito, publicação efetiva ou falha de diagnóstico. `app/ponto/calculador/alimentacao.py:595-643,720-753`.
- Quando houver publicação mista, confrontar a resposta do consumidor com a régua aplicável pela autoridade existente. Medir colaboradores efetivamente afetados e diferenças de minutos por rubrica, líquidas e absolutas. `app/ponto/calculador/regras.py:905-921`, `app/docs/LEIS.md:61`.

Os 13 colaboradores satisfazem o limiar de **exposição**. A quantidade efetivamente afetada pela publicação indevida permanece [nao verificado].

### Dinheiro errado exportado

O zero fornecido corresponde à ausência de entregas entre os dias mistos observados. As comparações efetivas de TXT foram zero, conforme x_4. **Dinheiro errado exportado igual a zero permanece [nao verificado].**

A igualdade das cinco rubricas entre as duas versões gravadas em 16 dias também tem alcance limitado. O mensal recebe os valores do motor, enquanto o calculador lavra a versão oráculo e o TXT lê o mensal. `app/ponto/services/fechamento.py:1215-1221,1504-1543`, `app/folha/export.py:802-856`.

A medida mínima é censar os TXT vigentes nas competências pertinentes e, onde existirem entregas atingidas, confrontar o conteúdo entregue com o devido calculado em leitura, pela montagem real do TXT. Atribuir cada divergência ao seu dono. `app/folha/export.py:668-707,802-856`, `app/folha/services/vigia_txt.py:120-195`, `app/docs/LEIS.md:124`.

Mesmo admitindo zero dinheiro errado exportado como premissa, ainda falta conhecer a quantidade de colaboradores efetivamente afetados.

## 3. Escopo exato da eventual f21g reduzida

Se a medida justificar continuidade, o contrato é o seguinte.

| Componente | Escopo |
|---|---|
| Juiz da pausa | Preservar `periodos_do_dia` como autoridade declarada e o motor como consumidor da resposta em um único sítio. `app/docs/CORTES.md:767`, `app/core/juizes.py:1220` |
| i1 | Condicionar a reprodução legada à evidência de conservação dos insumos, respeitando reescritas posteriores à lavra. Preservar a proteção legítima da fotografia entregue. `app/ponto/services/cartorio.py:1476-1494` |
| i2 | Consumir o julgamento vigente da cobrança, preservar identidades escalares legítimas e faltas nominais devidas, respeitar cobertura e isenção antes das ações. `app/ponto/management/commands/reconciliar_grade.py:193-201,227-267,308-337` |
| i3 | Exigir cobertura integral da decisão para substituir rubricas e valorações. Preservar o bloqueio total e a régua existente para os demais casos. Conferir a mesma condição em `reler`. `app/ponto/calculador/alimentacao.py:646-674,720-759`, `app/ponto/calculador/periodo.py:622-648,821-844` |

A cura mínima ou a retirada efetiva dos caminhos regressivos é obrigatória para qualquer candidata ao pouso. O baixo volume observado permite reduzir investimento em funcionalidades, sujeito ao portão de regressão. `CLAUDE.md:162-180`. [nao verificado]

**Ficam na fila:**

- Duplicação histórica sem geradora, sob a O69, cuja reabertura exige caso medido. `app/docs/BACKLOG.md:1552`.
- Mecanismos adicionais para sobreposição cadastral e composição financeira parcial, sujeitos à ENTRADA-DE-OBRA e à identificação do dono. `CLAUDE.md:175-180,233-238`, `app/docs/LEIS.md:124`.
- Demais achados de x_1 elegíveis como saldo, após resolver eventual regressão no recorte mantido. `CLAUDE.md:162-170`.

**PRONTO:** casos da L-031, L-084 e turno curto, incluindo col1023 de 06/11 e os sete casos do laço c71, verdes pela autoridade real. Zero derivação própria da pausa no motor, DIFF 10/11/12 por dono e rito completo de mão única. `app/docs/CORTES.md:719,728,767`.

Os resultados atuais desses casos, os REDs das três curas e a certificação integral permanecem [nao verificado].

## 4. Registro

`DECIDIDO PELA LEI LACO-MEDE-IMPACTO-1712-1530: REDUZIR ESCOPO E COMPLETAR A MEDIDA ANTES DE ABRIR F21G OU ENCERRAR POR SAIDA SIMPLES | contestavel`

Fundamento: `app/docs/CORTES.md:717,728,767`, `CLAUDE.md:162-180,212-238`, `app/docs/LEIS.md:61,124`.

Comprovados menos de dez afetados e zero dinheiro errado exportado, encerra-se a candidata sem pouso, com saída simples registrada no RELATO e no BACKLOG. Confirmado impacto a partir de dez colaboradores ou dinheiro errado exportado, segue o rito do laço sobre o contrato reduzido. `CLAUDE.md:233-238`, `app/docs/CORTES.md:717`.

## 20/12 18:32 · sessao 4140943ad66f · O50-CELULA-APOS-DESLIGAMENTO · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO e suíte, Opus conferir | onde: app/escala/tests/test_o143_batida_sem_vinculo.py:320

## O50 — volta 17, fatia 1/4

Cura construída sobre a BASE `18d40bd3270a789e9d030af822480010b72ec5a1`. Os nove arquivos Python alterados passaram em `ast.parse`. Os oito mutantes abaixo passaram na conferência de sintaxe e em `git apply --check`.

RED, verde, execução dos mutantes e contagem efetiva de consultas [nao verificado]. [nao verificado]

## 1. Decisões

| Decisão | Implementação |
|---|---|
| D1 | Conservada a seleção nominal pelo desligamento efetivado e pelo dia atribuído à batida. `app/escala/services/previsto_cego.py:147-170` |
| D2 | Conservado o recorte das três competências, inclusive entregues e trancadas para o fato posterior. `app/escala/services/previsto_cego.py:137-178` |
| D3 | O dono continua sendo respondido por `dono_da_divergencia`. `app/ponto/management/commands/e6_oraculo.py:102,195-213` |
| D4 | A C14 é revalidada pela batida atualmente apurável e pela situação cadastral. `app/escala/services/cadastro_realidade.py:1365-1380` |
| D5 | Conservada a carga nominal em lote e ampliada para a lista. `app/escala/services/previsto_cego.py:158-168`, `app/escala/services/cadastro_realidade.py:1345-1360` |
| D6 e D7b | A fábrica existente recebe a correção de texto e prazo. `app/chamados/services/fabrica_da_celula.py:382-424` |
| D7 | Preservado o teste das exclusões ordinárias. `app/escala/tests/test_o143_batida_sem_vinculo.py:220-235` |
| D8 | Pauta, C14 e agrupador usam o texto produzido por `texto_c14`. O tooltip recebe os rótulos efetivamente apresentados nas linhas, inclusive quando há ocorrências dos dois tipos. `app/escala/services/previsto_cego.py:64`, `app/chamados/services/fabrica_da_celula.py:310-342`, `app/escala/services/cadastro_realidade.py:1223,1259`, `app/templates/escala/cadastro_x_realidade.html:20` |
| D9 | A porta existente atualiza texto e prazo da pauta viva sem prazo, sob a trava do colaborador. A seleção conserva a regra de uma pauta por colaborador. A atualização preserva o identificador e relavra o contador. `app/chamados/services/fabrica_da_celula.py:397-424` |
| D10 | A permanência de qualquer C14 exige a batida atribuída ao dia na carga atual. A retirada independe da origem ordinária ou posterior da assinatura. `app/escala/services/cadastro_realidade.py:1365-1380` |
| D11 | O horizonte `agora` chega à carga unitária e à carga em lote. `app/ponto/management/commands/e6_oraculo.py:199`, `app/ponto/supra_juiz.py:234-235`, `app/escala/services/cadastro_realidade.py:1355` |
| D12 | A lista carrega colaboradores, células, vínculos e dias atribuídos por empresa. O oráculo é consultado sob demanda e o juiz recebe as marcas já carregadas no fato posterior. `app/escala/services/cadastro_realidade.py:1342-1360`, `app/ponto/management/commands/e6_oraculo.py:155-166,195-203` |

## 2. RED-CERTO

Os motivos de RED abaixo são deduzidos da BASE. A reprodução pelo Code permanece [nao verificado].

| Teste | Falha esperada sobre a BASE | [nao verificado]
|---|---|
| T10 | A pauta contém o diagnóstico falso de ausência de vínculo. Depois dessa correção, o rótulo antigo do agrupador constitui uma segunda falha independente. `app/escala/tests/test_o143_batida_sem_vinculo.py:328-331` |
| T11 | A guarda da pauta viva impede o preenchimento do prazo, que permanece nulo. `app/escala/tests/test_o143_batida_sem_vinculo.py:358` |
| T12 | A primeira leitura promove a C14 ordinária. Depois da retração, ela sobrevive porque o snapshot original carece da marca de desligamento. `app/escala/tests/test_o143_batida_sem_vinculo.py:367-380` |
| T13 | A marca futura sustenta indevidamente a C14 após a retração da marca passada. O teste também pergunta ao carregador unitário para selar o horizonte dele. `app/escala/tests/test_o143_batida_sem_vinculo.py:383-407` |
| T14 | Os dias adicionais provocam consultas unitárias adicionais. O selo compara um e três dias por pessoa e também acrescenta outra pessoa na mesma empresa. `app/escala/tests/test_o143_batida_sem_vinculo.py:409-438` |

## 3. Censo dos consumidores

| Consumidor | Efeito esperado |
|---|---|
| Cartório, `emitir_furo_retroativo` e comando `supra_juiz` | Conservam a classificação ordinária do cadastro. `app/ponto/services/cartorio.py:1336,1394`, `app/ponto/management/commands/emitir_furo_retroativo.py:79`, `app/ponto/management/commands/supra_juiz.py:155,204` |
| C5 e C11 | Recebem o mesmo horizonte da lista, conservando seus universos ordinários. `app/escala/services/cadastro_realidade.py:172,202,240,539,592` |
| E6 | A marca futura deixa de sustentar o insumo de desligamento posterior. `app/ponto/management/commands/e6_oraculo.py:199,396` |
| `pautas_discordantes` | Conserva a pergunta preliminar e recebe a carga temporal corrigida na pergunta final. `app/ponto/management/commands/pautas_discordantes.py:102,118` |
| Retenção | Conserva a pergunta pelo defeito de folga. `app/folha/portas_retencao.py:378` |
| Teto, CXR, censo de fase e férias com batida | Podem mudar de resposta quando a única marca posterior estiver além do horizonte. `app/ponto/services/teto_na_lista.py:72,86`, `app/ponto/services/cxr_na_lista.py:99,103`, `app/ponto/management/commands/censo_fase_12x36.py:288-290`, `app/ferias/management/commands/listar_ferias_com_batida.py:53-57` |
| O143 | Conserva a lavra nominal e entrega a pauta pela fábrica. `app/escala/services/previsto_cego.py:159-178`, `app/escala/management/commands/lavrar_previsto_cego.py:49-83` |
| HTML e PDF | Recebem rótulo e detalhe corrigidos. `app/templates/escala/cadastro_x_realidade.html:20,31`, `app/escala/services/cadastro_realidade.py:1493-1496` |
| Vigia do fio e fechadores da lista | Leem a lista revalidada com seus recortes existentes. `app/chamados/services/vigia_fio.py:192-197`, `app/escala/management/commands/fechar_avisos_regua_na_lista.py:27-28`, `app/ponto/management/commands/fechar_chamados_vinculo_na_lista.py:31-40` |

## 4. Mutantes de produção

Cada bloco é independente e foi conferido para aplicação sobre a cópia curada. A morte de cada mutante permanece [nao verificado].

**M10a — T10, restaura o texto falso da pauta.**

```diff
--- a/app/chamados/services/fabrica_da_celula.py
+++ b/app/chamados/services/fabrica_da_celula.py
@@ -403,5 +403,5 @@
             PAUTA_BATIDA_POS_DESLIGAMENTO.format(dia=f'{dia:%d/%m/%Y}', prazo=f'{prazo:%d/%m/%Y}',
                                                  demissao=f'{colaborador.data_demissao:%d/%m/%Y}')
-            if posterior else
+            if False else
             PAUTA_BATIDA_SEM_VINCULO.format(nome=colaborador.nome, dia=f'{dia:%d/%m/%Y}', prazo=f'{prazo:%d/%m/%Y}')
         )
```

**M10b — T10, restaura o rótulo falso no agrupador.**

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1257,6 +1257,5 @@
     # maior do que a propria lista debaixo dele.
     for _cod, _e in sorted(por_cod.items()):
-        por_ass[_cod] = {'o_que_se_repete': (' / '.join(sorted(_e['rotulos'])) if _e.get('rotulos')
-                                            else rotulos[_cod][0]),
+        por_ass[_cod] = {'o_que_se_repete': ('Batida sem vínculo' if _cod == 'C14' else rotulos[_cod][0]),
                          'dono': (' / '.join(sorted(_e['donos'])) if _e.get('donos')
                                   else rotulos[_cod][1]),
```

**M11 — T11, restaura o bloqueio da pauta viva sem prazo.**

```diff
--- a/app/chamados/services/fabrica_da_celula.py
+++ b/app/chamados/services/fabrica_da_celula.py
@@ -408,5 +408,5 @@
         # A selecao precisa ocorrer DEPOIS da trava, inclusive na segunda chamada.
         if pauta_cadastro_existente(cel.colaborador_id, cel.data):
-            if posterior:
+            if False:
                 pauta = (_pautas_cadastro().filter(ancora_id=str(cel.colaborador_id), prazo__isnull=True)
                          .select_for_update().order_by('pk').first())
```

**M11-prazo — T11 e T8, suprime a gravação do prazo.**

```diff
--- a/app/chamados/services/fabrica_da_celula.py
+++ b/app/chamados/services/fabrica_da_celula.py
@@ -413,5 +413,5 @@
                 if pauta is not None:
                     anterior = pauta.texto
-                    pauta.texto, pauta.prazo = texto, prazo
+                    pauta.texto, pauta.prazo = texto, None
                     pauta.save(update_fields=['texto', 'prazo'])
                     _trilha(pauta, 'pauta_atualizada', {'texto_anterior': anterior, 'texto': texto,
@@ -421,4 +421,4 @@
         escrever(autor_user=autor_sistema('ti'), destinatario_departamento='dp',
                  ancora_tipo=ANCORA_COLAB, ancora_id=str(cel.colaborador_id), remetente_informado='ti',
-                 texto=texto, prazo=prazo)
+                 texto=texto, prazo=None)
         return True
```

**M12 — T12, restaura a permanência da C14 ordinária sem batida atual.**

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1311,5 +1311,4 @@
 
     from colaboradores.models import Colaborador
-    from colaboradores.services.desligamento import esta_desligado
     from escala.services.previsto_cego import texto_c14
     from ponto.janelas import janela_atual
@@ -1366,8 +1365,8 @@
             if a['codigo'] != 'C14':
                 continue
-            if dia in dias_batidas[cid]:
+            if True:
                 cadastro = cadastros[cid](dia)
                 demissao = cadastro.get('data_desligamento_com_batida')
-                if demissao is not None or (not a.get('data_desligamento') and not esta_desligado(col[cid])
+                if demissao is not None or (not a.get('data_desligamento')
                                              and cadastro['sem_vinculo_no_dia']):
                     if demissao is not None:
```

**M13-lote — T13, retira o horizonte da lista.**

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1353,5 +1353,5 @@
         for cid in ids:
             marcas = {}
-            for pk, dia in carga.dia_das_batidas(col[cid], ate=agora).items():
+            for pk, dia in carga.dia_das_batidas(col[cid]).items():
                 marcas.setdefault(dia, []).append(pk)
             dias_batidas[cid] = marcas
```

**M13-unitario — T13, retira o horizonte do carregador unitário.**

```diff
--- a/app/ponto/supra_juiz.py
+++ b/app/ponto/supra_juiz.py
@@ -233,5 +233,5 @@
             from ponto.turnos import CargaDaJanela
             dias_batidas_do_colab = CargaDaJanela([colaborador], data, data).dia_das_batidas(
-                colaborador, ate=agora).values()
+                colaborador).values()
         else:
             dias_batidas_do_colab = dias_batidas
```

**M14 — T14, restaura as consultas de cadastro por dia.**

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1308,5 +1308,5 @@
     """
     import datetime
-    from functools import cache
+    from functools import cache, partial
 
     from colaboradores.models import Colaborador
@@ -1315,5 +1315,5 @@
     from ponto.janelas import janela_atual
     from ponto.management.commands.e6_oraculo import InsumosDoDono
-    from ponto.supra_juiz import cadastro_do_dia
+    from ponto.supra_juiz import cadastro_do_dia_carregado
     from ponto.turnos import CargaDaJanela
 
@@ -1356,7 +1356,5 @@
                 marcas.setdefault(dia, []).append(pk)
             dias_batidas[cid] = marcas
-            cadastros[cid] = cache(cadastro_do_dia(col[cid], carga.vinculos_de(cid),
-                                                   carga.celulas_de(cid, ini, fim), para_dono=True,
-                                                   dias_batidas=marcas))
+            cadastros[cid] = cache(partial(cadastro_do_dia_carregado, cid, agora=agora))
 
     ins, cxr_do = {}, None
```

## 5. Adequações de selos existentes

Três arquivos de teste adicionais precisaram de adequação ao contrato desta volta. [nao verificado]

- O selo da fábrica continua exigindo trava, guarda e escrita em atomic e passa a admitir a atualização dentro da guarda posterior. `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:209-249`
- O dublê da O66 passa a representar `CargaDaJanela` com o horizonte recebido. `app/chamados/tests/test_o66_classe_c_memoria.py:110-113`
- O dublê de falha no segundo dia passa a receber e encaminhar `agora`. `app/ponto/tests/test_col129_teto_vira_lista.py:126-130`

A testemunha anterior da carga unitária da C14 foi adaptada para conferir que o carregador em lote recebe a pergunta pelo mesmo colaborador e dia. `app/escala/tests/test_o143_batida_sem_vinculo.py:896-915`

## 6. Prova pendente

**LEI-AKITA:** origem=app/escala/services/previsto_cego.py:127, testemunha=app/ponto/management/commands/e6_oraculo.py:102, RED=app/escala/tests/test_o143_batida_sem_vinculo.py:320, quem-mais-le=censo da seção 3, juizes novos=0, padrao=Single Source of Truth

- Sintaxe dos nove arquivos alterados e aplicabilidade dos oito mutantes conferidas.
- Suíte, RED sobre a BASE, verde após a cura, morte dos mutantes, Ruff e preservação efetiva do acervo entregue [nao verificado]. [nao verificado]
- Certificação reservada ao Code e ao Opus verificador.

## 20/12 18:31 · sessao 4d9999e281ea · P14-CONFIRMAR-IMPLAUSIVEL-SEM-MOTIVO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 1 | proximo: corrigir a comunicacao parcial e os efeitos externos anteriores ao commit | onde: app/chamados/services/acoes_disputa.py:164

## 1. Achados bloqueantes

**BLOQUEIA 1 — A regularização parcial ainda comunica resolução total.**

Contraexemplo concreto:

- Uma disputa contém duas perguntas respondidas. A primeira está validada, aguardando materialização. A segunda contém hora implausível, aguardando confirmação fundamentada. Ambas passam pela guarda de existência de resposta. `app/chamados/services/acoes_disputa.py:193-206`
- O materializador grava a primeira e conserva a segunda pendente. O resultado pode ser `materializadas=1, pendentes=1, disputa_fechada=False`. `app/chamados/services/materializacao.py:2376-2384,2466-2501`
- A nova função envia **“Supervisao resolveu sua disputa”** ao colaborador, enquanto o gestor recebe a informação de que resta uma pendência. `app/chamados/services/acoes_disputa.py:164-180,217-228`

O bloqueio 2 da mi3 foi curado para zero materializações sem fechamento. A mesma classe de comunicação falsa permanece no sucesso parcial, pelo modal e pelo detalhe. `app/chamados/services/fio.py:953-965`, `app/chamados/services/acoes_disputa.py:206-217`

**BLOQUEIA 2 — O rollback da validação pode deixar um push externo de cobrança já enviado.** [nao verificado]

Contraexemplo concreto pelo caminho de produção:

1. O gestor confirma uma hora implausível com motivo irregistrável. A materialização planta uma batida antes de tentar gravar `val_perg_disp`. `app/chamados/services/validacao.py:846-884`
2. O `post_save` da batida aciona o cartório, incluindo os dias anteriores aos dias julgados pelo salvamento. `app/ponto/signals.py:97-113,129-138,167-172`
3. Se um desses dias apresenta furo parcial sem chamado vivo, com célula existente e demais guardas satisfeitas, o cartório chama `_abrir_chamado`. Em escala operacional, esse emissor chama `push_supervisao` diretamente. `app/ponto/services/cartorio.py:2154-2166`, `app/ponto/management/commands/detectar_ausencias.py:588-601,788-799`
4. O envio chega a `webpush(...)` antes do desfecho da transação. Quando a trilha falha, o rollback desfaz a batida e o chamado criado, mas não recupera a notificação entregue, cujo endereço aponta para aquele chamado. `app/chamados/push_utils.py:34-46,89-111`, `app/chamados/services/validacao.py:882-895`

O teste de motivo irregistrável não verifica chamadas de push nem monta uma célula com emissão de cobrança nesse percurso. `app/chamados/tests/test_implausivel_exige_motivo.py:59-72,353-390`

Entrega efetiva em produção [nao verificado].

## 2. Portas e permissões

| Porta | Verificação |
|---|---|
| Detalhe | Encaminha confirmação e motivo ao escritor central. `app/chamados/views.py:515-534`, `app/chamados/services/acoes_disputa.py:27-31` |
| Fio e modal | Compartilham a casca e a validação sob trava. `app/chamados/services/fio.py:853-891`, `app/chamados/views.py:987-988` |
| Lote e copiloto | Reclassificam cada pergunta sob trava antes de validar. `app/chamados/services/validacao.py:1216-1244`, `app/core/views_ia.py:174-181` |
| Inline | Passa pela mesma guarda central. `app/chamados/views_cobrar.py:214-232` |
| Aplicativo, recebimento de foto | Delega sem confirmação automática. `app/api/foto_recebida.py:92-98` |
| Resolver da grade | **Porta adicional independente.** Encaminha confirmação, motivo e `somente_pergunta=True`. `app/ponto/services/veredito_celula.py:310-316` |
| Correção administrativa e declaração em texto | Delegam sem confirmação automática. `app/chamados/services/acoes_disputa.py:486`, `app/chamados/services/declaracao_texto.py:747-749` |
| Comando classe A | Delega sem confirmação automática. `app/chamados/management/commands/validar_classe_a.py:132` |

O bloqueio 1 da mi3 está fechado. O modal resolve o chamado pelo identificador e colaborador, verifica `pode_agir_chamado` e só então despacha a declaração. O detalhe conserva sua autorização contextual. `app/chamados/services/fio.py:824-836`, `app/chamados/views.py:453-455,511-513`

- Followup de outro chamado é recusado, pois as propostas são originadas em `ch.followups` e filtradas pelo identificador recebido. `app/chamados/services/declaracao_texto.py:638-639,680-683`
- Followup pertencente ao chamado de outro colaborador também fica fora desse conjunto. A hipótese de um followup de autoria alheia incorretamente vinculado ao próprio chamado permanece [nao verificado].
- A proposta é reconferida sob trava, e a validação recebe a resposta esperada. `app/chamados/services/declaracao_texto.py:685-693,747-749`

## 3. Atomicidade do motivo

O bloqueio 3 da mi3 está fechado quanto à persistência conjunta do aceite e da justificativa. `app/chamados/services/validacao.py:758,864-895`

| Caminho | Resultado |
|---|---|
| `devolvida=False` | Grava a trilha obrigatória dentro do atomic. `app/chamados/services/validacao.py:864-881` |
| `devolvida=True` | A devolução desfaz o carimbo de validação e recebe trilha própria. `app/chamados/services/validacao.py:303-339` |
| `devolvida=None` | Recusa repetida sem alteração de estado. Retorna antes da trilha de aceite comum. `app/chamados/services/validacao.py:327-328,902-906` |
| `somente_pergunta=True` | O fechamento eventual da disputa também antecede a trilha dentro do atomic. `app/chamados/services/validacao.py:860-884` |
| Aceite de folga | Segue sua porta e suas ações de auditoria próprias. `app/chamados/services/validacao.py:572-579,605-610,808-809` |
| Atomic externo do chamador | O rollback do atomic interno preserva a fronteira do chamador. `app/chamados/services/fio.py:878-891`, `app/chamados/services/validacao.py:758,882-895` |

**Falha SQL além do NUL:** o escritor possui savepoint próprio. Uma falha imediata do INSERT provoca rollback desse savepoint, é capturada pelo `engolir` e resulta em `None`. O serviço então marca o atomic do aceite para rollback. `app/core/observ.py:86-91,128-161`, `app/chamados/services/validacao.py:882-895`

A execução de falha SQL real, de restrição diferida ou de perda de conexão [nao verificado].

Há uma particularidade para `data_hora`. O juiz também a examina, enquanto o plantio avulso antecipado contempla `tipo_resposta='hora'`. Para `data_hora`, carimbo e motivo ficam juntos antes da materialização posterior. Uma recusa do plantio posterior pode deixar o aceite fundamentado registrado. `app/chamados/juizes.py:2265-2285`, `app/chamados/services/validacao.py:196-206,846-884,898-931`

## 4. Alcance do rollback e unicidade

- Batida, carimbo, atos de decisão, irmã validada no par e fechamento realizado dentro do atomic participam da mesma fronteira de rollback. `app/chamados/services/validacao.py:172-180,676-700,758-884`
- O recálculo mensal, o fechamento de becos e a retomada de regularizações são agendados por `on_commit`. Esses agendamentos feitos dentro do ato são descartados quando ele volta. `app/ponto/services/fechamento.py:2290-2296`, `app/chamados/signals.py:133-156,253-265`
- O tempo real da batida usa `pg_notify` pela conexão do banco, portanto participa da transação. `app/ponto/realtime.py:40-42`
- O push externo descrito no bloqueio 2 escapa dessa garantia. Escritas externas em cache ou arquivos de negócio [nao verificado]. [nao verificado]

As duas emissões de `val_perg_disp` são mutuamente exclusivas pelo predicado `imp`. A validação implausível aceita passa pelo escritor obrigatório, e a comum conserva `registrar_log`. `app/chamados/services/validacao.py:864-884,907-911`

A irmã implausível ainda sem validação continua impedida de receber aprovação por tabela. `app/chamados/services/materializacao.py:214-222`

Autoria e IP conservam a mesma derivação anterior, incluindo a requisição sintética sem request. `app/chamados/services/validacao.py:107-111,867-880`, `app/core/auditoria.py:18-23`, `app/core/observ.py:153-161`

Quanto ao número de erros, a trilha implausível agora conta `erros_proprios`, enquanto a comum continua contando a lista agregada. Os leitores específicos encontrados consultam existência ou conteúdo da trilha. Leitor que dependa do total agregado [nao verificado]. `app/chamados/services/validacao.py:871,898-911`, `app/chamados/tests/test_implausivel_exige_motivo.py:102-106,178-181`

## 5. Aviso de regularização

O controle positivo continua coberto quando ocorre materialização ou fechamento. `app/chamados/services/acoes_disputa.py:164-165`, `app/chamados/tests/test_implausivel_exige_motivo.py:326-345`

Existe escrita legítima fora dessa contagem. Uma colisão pode receber carimbo por fato ocupado e registro da recusa, enquanto `_materializar_uma` retorna falso. Se uma irmã continua pendente, o aviso fica suprimido. Isso é compatível com o critério D2 e exige cuidado com a linguagem de regularização, conforme o bloqueio 1. `app/chamados/services/materializacao.py:1899-1936,2184-2185,2490-2501`

## 6. REDs e mutantes

O placar da mi4 registra controle verde, RED e RED4 vermelhos e os onze mutantes mortos. `x_4_placar.txt:1-14` [nao verificado]

As mortes registradas são compatíveis com as seguintes asserções:

| Mutante | Proteção examinada |
|---|---|
| M1 | Ausência de motivo rejeitada. `app/chamados/tests/test_implausivel_exige_motivo.py:149-154` |
| M2 | Motivo composto por espaços rejeitado. Mesmo arquivo, `:149-154` |
| M3 | Preservação da hora plausível e da folga. Mesmo arquivo, `:167-195` |
| M4 | Motivo, horas e diferença presentes na trilha. Mesmo arquivo, `:102-110` |
| M5 | Declaração implausível permanece respondida sem plantio. Mesmo arquivo, `:228-243` |
| M6 | Despacho pelo modal. Mesmo arquivo, `:257-264` |
| M7 | Zero pushes sem regularização. Mesmo arquivo, `:305-324` | [nao verificado]
| M8 | Foto anterior preservada após falha da trilha. Mesmo arquivo, `:353-369` |
| M9 | Recusa com motivo irregistrável. Mesmo arquivo, `:377-385` |
| M10 | Permissão contextual do modal. Mesmo arquivo, `:266-292` |
| M11 | Pushes exigidos no controle positivo. Mesmo arquivo, `:342-345` | [nao verificado]

O RED4 apresenta as seis falhas correspondentes às curas da volta. O primeiro assert efetivamente atingido em cada execução e as causas dos nove erros do RED geral [nao verificado]. `x_4_placar.txt:2-3`

### Mi5 — teste sem banco [nao verificado]

O delta incorpora a função real `avisar_regularizacao` extraída da fonte, mantém os asserts anteriores e acrescenta a exigência de uma chamada a cada push. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:241-263`

O controle passou e os dois mutantes falharam no teste correspondente. `x_4_placar.txt:15-18` [nao verificado]

**FILA 1 — O RED sem banco pode morrer na montagem do teste.** [nao verificado]

Contraexemplo. Na base onde `avisar_regularizacao` ainda não existe, sua extração por `funcao(...)` pode levantar `StopIteration` antes de executar `regularizar`. A extração usa `next(...)` sem valor padrão. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:253`, `app/chamados/tests/e4_apoio.py:14-19`

O placar registra precisamente um erro nesse teste. A exceção efetiva e a correspondência individual dos dois mutantes da mi5 [nao verificado]. `x_4_placar.txt:16-18` [nao verificado]

A adequação da mi5 fortalece a prova comportamental. O mutante que retira a chamada ao aviso deve cair nos novos asserts, após os anteriores demonstrarem a materialização da irmã. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:257-263`

## 7. Classes históricas

- **Segundo juiz e derivação paralela:** permanece a consulta ao juiz existente. `app/chamados/services/validacao.py:795`, `app/chamados/juizes.py:2265-2285`
- **Ordem de trava:** preservada a aquisição anterior à releitura e à decisão. `app/chamados/services/validacao.py:758-786`
- **Competência entregue:** preservadas a consulta K6 anterior e a reconferência posterior ao plantio. `app/chamados/services/validacao.py:810-813,852-859`
- **Texto sem escape:** a descrição continua exibida por interpolação normal do template Django. `app/templates/core/log_auditoria.html:56,73`
- **Órfão:** curado o despacho inexistente da declaração pelo modal. `app/chamados/services/fio.py:824-836`
- **Selo sem mordida:** ressalva registrada na FILA 1, com os controles comportamentais preservados. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:257-263`

Os três itens de BACKLOG indicados não foram reabertos.

## 8. Certificação

O x_5 informa **20.972 testes, zero vermelhos, zero fora da catraca e Ruff zero**. `x_5_volta.txt:1` [nao verificado]

A reprodução independente, a identidade do HEAD Git da cópia e a incidência dos dois bloqueios em produção permanecem [nao verificado].

## 20/12 18:30 · sessao 1f3b820a9baa · MAPA-TRAVAS · sonda · origem=Code

RESUMO: saida simples | proximo: registrar aviso e fechar f6 | onde: CLAUDE.md:233-238

## 1. Resultado da sonda f6b

Execução completa segundo o dado fornecido (`sonda completa = 1/1`).

| Indicador | Resultado | Código de referência |
|---|---:|---|
| Contadores existentes e válidos | 4/4 | `app/pautas/models.py:159-171` |
| Contadores com chave inválida | 0 | `app/pautas/models.py:159-171` |
| Destinatários vivos sem contador | 0 | `app/pautas/services.py:382-391` |
| Contadores sem pauta viva | 0 | `app/pautas/models.py:57-64` |
| Contadores exatamente iguais | 4/4 | `app/pautas/services.py:394-395` |
| Contadores divergentes em não lidas | 0 | `app/pautas/services.py:394` |
| Contadores divergentes em atrasadas | 0 | `app/pautas/services.py:395` |

## 2. DIFF exato

| Indicador | Gravadas | Exatas | Faltantes | Excedentes |
|---|---:|---:|---:|---:|
| Não lidas | 919 | 919 | 0 | 0 |
| Atrasadas | 64 | 64 | 0 | 0 |

Fonte dos valores: dado raspado `f6b unidades_*`. Predicados conferidos em `app/pautas/services.py:394-395`.

- Divergência bruta: **0 destinatários**.
- Explicável pela última virada: **0**.
- Explicável por calendário antigo: **0**.
- Contadores lavrados antes de hoje: **0**.
- Divergência real: **0 destinatários**, com resíduo de 0 faltantes e 0 excedentes.

Fonte: dado raspado `f6b igualdade_exata`, `destinatario_anonimo` e `residuo_atrasadas_apos_calendario`. `app/pautas/models.py:163`, `app/pautas/services.py:389-395`, `app/pautas/management/commands/lavrar_pautas.py:1-9`.

## 3. Alcance

| Indicador | Universo | Divergência bruta | Divergência real | Referência |
|---|---:|---:|---:|---|
| Pautas | 920 | 0 | 0 | `app/pautas/models.py:57-64` |
| Colabs distintos identificados | 176 | 0 | 0 | `app/pautas/models.py:27-41` |
| Dia-colab distintos identificados | 117 | 0 | 0 | `app/chamados/juizes.py:90-136,346-350` |
| Pautas com competência identificada | 485 | 0 | 0 | `app/ponto/janelas.py:72-75` |
| Pautas em competência entregue | 199 | 0 | 0 | `app/folha/export.py:668-707` |
| Colabs em competência entregue | 54 | 0 | 0 | `app/folha/export.py:668-707` |
| Dia-colab em competência entregue | 94 | 0 | 0 | `app/folha/export.py:668-707` |

Fonte dos valores: dado raspado `f6b alcance_*`.

**Limite da identificação:** 723 pautas sem colab identificado, 869 sem dia-colab identificado e 170 de 301 referências a perguntas localizadas. O alcance integral dessas pautas permanece [nao verificado]. `app/pautas/models.py:27-41`, `app/chamados/services/competencia_trancada.py:252-253`.

## 4. Decisão da conferência_s5

**SAÍDA SIMPLES — aviso.** Os quatro contadores coincidem integralmente com os COUNTs exatos. A divergência real é zero, com zero colabs no alcance divergente. O corte de dez colabs não foi atingido. `app/pautas/services.py:382-398`, `CLAUDE.md:233-238`.

Dinheiro errado efetivamente exportado e vítimas históricas de concorrência: [nao verificado].

Nenhum arquivo criado, editado ou apagado durante a leitura.

## 20/12 18:29 · sessao 11b1cbea9451 · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: autorizar adequação do selo e do mutante anteriores à D1 | onde: app/ponto/tests/test_e4b_c5_sem_banco.py:1510

A D1 contradiz uma asserção existente que exige exatamente a ausência da trava do Colaborador durante a regeneração composta sem cobrança viva.

Dois arquivos fora da lista precisam de adequação:

- `app/ponto/tests/test_e4b_c5_sem_banco.py:1510-1512` — exige `cadastro.travar.assert_not_called()`.
- `app/chamados/tests/e4b_c7_mutantes.py:155-157` — o mutante existente protege precisamente o comportamento que D1 manda corrigir.

O conflito foi identificado por leitura estática. A execução permanece [nao verificado].

Interrompi conforme D6, antes de alterar arquivos. Preciso da autorização expressa para adequar esses dois selos ao novo contrato. Nenhuma suíte foi executada. [nao verificado]

## 20/12 18:28 · sessao 8494664e6fed · INTERVALO-PRE-ASSINALADO-CONTRATO · sonda · origem=Code

RESUMO: vermelho | proximo: completar i3 e diagnosticar a ausência de publicação nos dias mistos | onde: app/ponto/calculador/alimentacao.py:720-753

**Sonda parcial por prazo.** A saída registra `estado=parcial_prazo`, após o limite de 240 segundos previsto no anexo `mede.py`. A medida permanece inconclusiva para o LAÇO. `app/docs/CORTES.md:717`.

### Impacto observado

| Competência | Colabs apurados | Colabs distintos com dias mistos | Dia-colab misto | Colabs entregues com dias mistos |
|---|---:|---:|---:|---:|
| 10 | 698/698 | 11/512 | 16/7.745 | 0 |
| 11 | 89/654 | 2/81 | 2/1.192 | 0 |
| 12 | 0/0 | — | — | — |
| **Total** | **787/1.352 colab-comp** | **13/514** | **18/8.937** | **0** |

Fonte dos números: S3 raspado. Autoridades de apuração e classificação em `app/ponto/services/fechamento.py:1222-1227` e `app/ponto/calculador/alimentacao.py:45-64,612-619`.

- **13 colabs distintos, 18 dia-colab** apresentam composição mista. O universo de colabs efetivamente prejudicados permanece [nao verificado].
- **0/13 colabs e 0/18 dias** tiveram publicação capturada. Portanto, nenhuma contraprova financeira foi concluída. `app/ponto/calculador/alimentacao.py:720-753`.
- **11 colabs, 16 dias** possuem ambas as versões diárias gravadas, com divergência zero nas cinco rubricas examinadas. `app/ponto/services/fechamento.py:1453-1543`.
- **0/787 colab-comp** apresentou período normal sem dia atribuído, no recorte alcançado. `app/ponto/calculador/alimentacao.py:120-133`.

### Delta financeiro

Na competência 10, o S3 encontrou estas diferenças entre o mensal recalculado e o mensal gravado, em 11 comparações por rubrica. `app/ponto/services/fechamento.py:1215-1221`.

| Rubrica | Minutos líquidos | Minutos absolutos |
|---|---:|---:|
| HE 100% | +1.243,8 | 1.363,8 |
| HE 100% feriado | +1.243,8 | 1.363,8 |
| HE 100% noturna | −60 | 60 |
| HE 50% | 0 | 0 |
| HE 50% noturna | 0 | 0 |

As rubricas de HE 100% possuem sobreposição e sua soma duplicaria parcelas. `app/ponto/calculador/regras.py:905-913`.

A atribuição dessas diferenças à publicação mista está [nao verificado].

**Dinheiro errado exportado em reais: [nao verificado].** Houve zero TXT vigente capturado no universo alcançado e zero comparações efetivas de TXT. `app/folha/export.py:668-707,802-856`.

### Subestimação e superestimação

- **Subestimação:** novembro ficou parcial e dezembro sequer foi alcançado. O consumidor também pode deixar de chegar à publicação por ausência de dia valorável ou pendência de crédito. A causa concreta nos 18 dias está [nao verificado]. `app/ponto/calculador/alimentacao.py:595-643`.
- **Superestimação:** contar os 13 colabs mistos como afetados financeiramente confundiria exposição com alteração comprovada. A contraprova necessária compara a resposta com e sem publicação. `app/ponto/calculador/regras.py:905-921`.

**Decisão do LAÇO: vermelho.** Os 13 colabs expostos já ultrapassam o limiar de dez, mas a quantidade de afetados permanece [nao verificado]. A execução parcial e a ausência de comparação do dinheiro exportado impedem autorizar a saída simples. `CLAUDE.md:233-238`, `app/docs/CORTES.md:717`.

## 20/12 18:27 · sessao 555bb33e8075 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: diverge | proximo: voltar ao chat antes de registrar | onde: bin/handoff_sessao.sh:263-270

## 1. Fatos

- **Confere.** A trava usa `flock -w "$ESPERA" 9`, sem mecanismo explícito de ordenação por chegada. O código não garante FIFO. `bin/trava_teste.sh:35-42`.
- **Diverge.** `bin/handoff_sessao.sh` também tenta adquirir `/tmp/juliani_db_test.lock` mediante `flock -n "$_arq" true`. É uma sondagem breve de disponibilidade, sem execução de suite, mas adquire a mesma trava. `bin/handoff_sessao.sh:263-270`.

**O `ps` fornecido** mostra cinco processos `flock -w 43200 7` com idades de 03:18:21, 02:39:33, 02:33:46, 01:24:08 e 00:16:42. `anexo x_2_flock_vivos.txt:1-7`.

Há três limitações da prova:

- A cópia usa FD **9**, enquanto esses cinco processos usam FD **7**. `bin/trava_teste.sh:35-36`.
- O `ps` não identifica o arquivo aberto pelo FD 7, os chamadores, nem o instante de aquisição da trava. [nao verificado]
- As ultrapassagens atribuídas à volta_pr7 e à sonda_45b constam do aval, mas o `ps` isolado não as comprova. [nao verificado]

## 2. Dona pela ORDEM VIVA

**ESMERIL-DA-FABRICA.**

| Evidência | Conferência |
|---|---|
| `app/docs/BACKLOG.md:9` | ESMERIL-DA-FABRICA integra a raia INSTRUMENTO vigente. |
| `app/docs/BACKLOG.md:973` | TRAVA-MENOS-FILA trata da redução e medição da espera. |
| `app/docs/BACKLOG.md:3425` | TRAVA-SEM-DUPLICATA declara complemento de instrumento de `bin/trava_teste.sh`, com destino runner (ESMERIL). |
| `app/docs/BACKLOG.md:3428` | TRAVA-HIST-E-ESTADO tem o mesmo destino. |
| `app/docs/BACKLOG.md:1637` | O182 curada em 04/10, pela porta única da suite. |
| `app/docs/BACKLOG.md:2985` | ESMERIL-DA-FABRICA contém o programa de evolução do runner e seus contratos. |

O enquadramento como fatia da ESMERIL-DA-FABRICA confere. O encaixe técnico compete ao Code pela PARADA 5. `CLAUDE.md:207-211`, `app/docs/CORTES.md:756`.

## 3. Sobreposição com volta_a16c

**[nao verificado].** A cópia fornecida não contém `logs/ESMERIL-DA-FABRICA/` nem metadados Git para conferir:

- `volta_a16c/sha`;
- `volta_a16c/lanca.sh`;
- os arquivos alterados pelo commit testado; [nao verificado]
- o contrato integral dos itens 1 a 7.

O BACKLOG registra os contratos das etapas 3, 4 e 5, e o RELATO registra a dependência dos sete itens em relação à a13. Esses registros não demonstram o conjunto de arquivos da a16c. `app/docs/BACKLOG.md:2985`, `app/docs/RELATO.md:1891`, `app/docs/RELATO.md:1902`.

O encaixe sobre a a16c permanece [nao verificado].

## 4. CLAUDE.md, leis vivas e desenho

### Os “não respondem”

| Candidata | Conferência |
|---|---|
| O182 | Confere. Define a porta única e a exclusão mútua. `app/docs/BACKLOG.md:1637` |
| ESMERIL-3B, V2 e V3 | Confere quanto às substituições registradas. `app/docs/PROMPTS.md:3925-3934` |
| RUNNER-ORQUESTRADOR | Disciplina despacho dos passos e acionamento da sessão. `app/docs/CORTES.md:762-766` |
| DIAL-CODEX-2 | Disciplina vagas Codex. `app/docs/CORTES.md:798` |
| ESTOQUE-PARADO | Destina os saldos à etapa 3 da ESMERIL. `app/docs/CORTES.md:795` |
| ACORDA-FATIA2 | Encerrada em direção ao orquestrador. `app/docs/BACKLOG.md:2409` |

A ressalva é que o contrato anterior menciona uma fatia denominada “vez, falha e morte”. Seu conteúdo integral permanece [nao verificado]. `app/docs/RELATO.md:7268`.

### Existe lei escrita sobre a ordem da vez?

**Não encontrei uma regra FIFO geral para a aquisição da trava da VM.** Existem, contudo, precedências que precisam ser consideradas:

- **L-074** exige um run por vez e preservação do rc do processo. `app/docs/LEIS.md:103`.
- **PISTA-2-EM-USO-1611** determina que, quando a pista não responde, a lateral entra na VM atrás da espinha. As regras posteriores alteraram o roteamento, mas a revogação expressa dessa precedência permanece [nao verificado]. `app/docs/CORTES.md:638`, `app/docs/PROMPTS.md:2977`, `.claude/skills/suite-e-pistas/SKILL.md:16-19`.
- **ORDEM-VIVA-1912-1012** define precedência de vagas de Codex, volta e pista. Sua aplicação à aquisição de uma trava já solicitada permanece [nao verificado]. `app/docs/CORTES.md:830`.
- **ESMERIL-VOLTA-SOZINHA-V2** estabelece exclusividade temporária da VM durante a bateria de selos de host, seguida de retomada da fila. `app/docs/CORTES.md:862`.

A compatibilidade do FIFO com essas precedências merece conferência no encaixe da fatia. `CLAUDE.md:199-225`.

### PROIBIDO e PRONTO

**A implementação é plausível nos dois arquivos**, condicionada à conferência da a16c e à resolução da divergência sobre o handoff. O dispositivo e o selo isolado já existem. `bin/trava_teste.sh:21-42`, `bin/tests/test_trava_teste.sh:86-136`.

Desenho mínimo proposto, ainda [nao verificado]:

1. Registrar cada pedido com senha crescente, sob um `flock` curto do estado interno da própria fila. A chegada fica definida pelo instante desse registro.
2. Permitir somente ao primeiro da fila tentar adquirir o lock global existente.
3. Associar a cada pedido uma prova de posse por arquivo, liberada pelo kernel quando o esperante morre. PID vivo, sozinho, contraria a regra escrita. `bin/trava_teste.sh:11-12`.
4. Preservar o prazo de `--espera`, o default de 3600 segundos, o rc 75 e o rc do comando executado. `bin/trava_teste.sh:18-42`.
5. Preservar o FD da trava herdado pelos filhos, pois `suite.sh --na-vez` depende dessa posse. `bin/suite.sh:104-109`.
6. Manter o formato atual de `.quem` e acrescentar a fila à resposta de `--quem`. `bin/trava_teste.sh:28,37,40-41`.

O selo atual comprova serialização entre A e B e timeout com rc 75. Ainda faltam os REDs de três esperantes com ordem conhecida, morte na espera e exibição da fila. `bin/tests/test_trava_teste.sh:116-136`.

O pouso próprio de instrumento e o rito de concorrência continuam exigíveis, incluindo revisão, mutante e censo. `app/docs/LEIS.md:133`, `CLAUDE.md:171-175`.

### Censo de leitores

**Chamadores efetivos da trava:**

- `bin/suite.sh:888`
- `bin/pre-push.sh:142`
- `bin/regua.sh:165`
- `bin/regua_relogio.sh:51`
- `bin/vigia_arvore.sh:83,131`
- `bin/molde_fatia/rodar.sh:40`

**Outros consumidores do contrato:**

- `bin/handoff_sessao.sh:263-270` sonda diretamente o lock.
- `bin/tests/test_trava_teste.sh:102-114` copia e reaponta o script para isolamento.
- `bin/tests/test_suite_sh.sh:71-72` cobra a passagem pela trava.
- `bin/tests/test_handoff_sessao.sh:202` cobra a presença do lock no handoff.

**Arquivo `.quem`:** as leituras diretas encontradas estão no próprio script, em `bin/trava_teste.sh:28,37`. A interface de consulta para a sessão consta em `CLAUDE.md:144-149`. Leitores externos adicionais em produção [nao verificado].

## 5. ENTRADA-DE-OBRA e reincidência

ENTRADA-DE-OBRA não se aplica, pois a fatia pertence à obra existente. `CLAUDE.md:233-238`, `app/docs/BACKLOG.md:3425,3428`.

A repetição do episódio das 18:18 está **[nao verificado]**. O histórico `logs/trava_teste.hist` está indisponível nesta cópia. Existe contrato anterior para registrar pedido, início, fim, chamador, obra e rc. `app/docs/RELATO-ARQUIVO.md:48147`. Há também registro anterior da ausência desse histórico no main. `app/docs/RELATO-ARQUIVO.md:55046`.

**Conclusão:** dona identificada, desenho plausível, divergência comprovada na exclusividade de aquisição da trava, sobreposição e reincidência sem comprovação. O aval deve voltar ao chat antes do registro. `app/docs/BACKLOG.md:3425`, `bin/handoff_sessao.sh:263-270`, `anexo x_1_aval.txt:6`.

**Desvio da dieta:** a busca inicial listou de uma vez as 144 linhas de `bin/tests/test_trava_teste.sh`, excedendo a janela solicitada.

## 20/12 18:26 · sessao af3a6fba596f · - · - · origem=Ronald (tmux)

- L-074 exige exclusividade do banco e veredito pelo rc do processo. A regra viva do O182 fixa o comando da suite, o encaminhamento à trava e o significado do rc 75. Ambas deixam a ordem de aquisição indefinida. `app/docs/LEIS.md:103`, `CLAUDE.md:142-149`, `.claude/skills/suite-e-pistas/SKILL.md:13-25`.
- Candidata adicional relevante, PISTA-2-EM-USO-1611, estabelece que, na indisponibilidade da pista, a lateral entra na VM atrás da espinha. O roteamento posterior mudou os critérios de ingresso na VM, mas a revogação literal dessa precedência permanece [nao verificado]. `app/docs/CORTES.md:227`, `app/docs/CORTES.md:638`, `app/docs/PROMPTS.md:2977`, `.claude/skills/suite-e-pistas/SKILL.md:16-19`.
- ORDEM-VIVA-1912-1012 determina precedência de vagas Codex, volta e pista para SELOS-LENTOS → B3 → ESMERIL e PISTA-PESO. A aplicação dessa precedência à aquisição interna de uma trava já solicitada permanece [nao verificado]. `app/docs/CORTES.md:830`.
- A prioridade da principal sobre a raia BOs consta historicamente em `app/docs/PROMPTS.md:1101`; os limites dessa raia são referenciados em `.claude/skills/raias-e-pouso/SKILL.md:36-39`. ESMERIL-VOLTA-SOZINHA-V2 determinava exclusividade temporária durante a bateria de host da a11, já cumprida. `app/docs/CORTES.md:862`.
- RUNNER-ORQUESTRADOR, ESTOQUE-PARADO e DIAL-CODEX-2 tratam de despacho/acordar sessão, retirada de ACORDA da ordem viva e redução de vagas Codex, respectivamente. Nenhum estabelece FIFO da trava. `app/docs/CORTES.md:762-766`, `app/docs/CORTES.md:795`, `app/docs/CORTES.md:798`.
- A implementação deve respeitar RED primeiro, suite verde, verificação Codex, opus final, mutante e censo obrigatórios em concorrência, pouso próprio de instrumento e encaixe técnico pelo Code. `CLAUDE.md:171-175`, `app/docs/LEIS.md:133`, `CLAUDE.md:199-225`, `.claude/skills/paradas-e-avais/SKILL.md:41-46`.
- Para detectar desistências, a posse de um token por `flock` com liberação automática na morte é um desenho plausível [nao verificado]. PID como sinal suficiente contraria a lição escrita no próprio script. `bin/trava_teste.sh:11-12`, `.claude/skills/crons-e-tabuleiro/SKILL.md:19`. A divergência do outro adquirente, `bin/handoff_sessao.sh:263-270`, impede atestar exclusividade absoluta da solução restrita aos dois arquivos.
- ENTRADA-DE-OBRA incide sobre abertura de obra nova. `CLAUDE.md:233-238`.

## 20/12 18:25 · sessao 44c5df3ece8d · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | proximo: executar a sonda f6b em producao | onde: app/pautas/services.py:382-398

SONDA f6b:

```python
from collections import defaultdict
from datetime import date, timedelta
from functools import lru_cache
import logging
import re
import signal

from django.db import connection, transaction
from django.utils import timezone


def medir(hoje):
    from pautas.models import Pauta, ContadorPauta
    from pautas.services import _dia_da_ancora
    from chamados.models import ChamadoColaborador, PerguntaDisputa
    from chamados.juizes import dia_do_fato, _dia_de_turno_da_pergunta
    from chamados.services.fecho_runtime import MARCADOR
    from colaboradores.models import Colaborador, Empresa
    from ponto.janelas import janela_atual
    from folha.export import competencia_entregue
    from pautas.management.commands.pauta_pago_x_devido_exportada import (
        MARCA as MARCA_PAGO,
    )
    from ponto.services.autorizacao_he_periodo import MARCADOR_PAUTA as MARCA_HE

    linhas = []
    ontem = hoje - timedelta(days=1)

    def emitir(rotulo, **numeros):
        linhas.append(
            'f6b ' + rotulo + ' ' +
            ' '.join(f'{k}={int(v)}' for k, v in numeros.items())
        )

    # Universo REAL de pautas vivas.
    # app/pautas/models.py:57-64
    vivas = Pauta.objects.vivas().order_by()
    pautas = {
        p.pk: p for p in vivas.only(
            'destinatario_departamento',
            'destinatario_user_id',
            'ancora_tipo',
            'ancora_id',
            'texto',
        ).iterator(chunk_size=2000)
    }

    por_destino = defaultdict(set)
    for p in pautas.values():
        chave = (p.destinatario_departamento, p.destinatario_user_id)
        por_destino[chave].add(p.pk)

    # Fotografia integral dos valores lavrados.
    # app/pautas/models.py:159-171
    todos_cp = list(ContadorPauta.objects.order_by())

    cp = {}
    invalidos = []

    for c in todos_cp:
        if bool(c.departamento) == (c.user_id is not None):
            invalidos.append(c)
        else:
            cp[(c.departamento, c.user_id)] = c

    destinos_vivos = set(por_destino)
    destinos = set(cp) | destinos_vivos

    emitir(
        'universo',
        contadores=len(todos_cp),
        contadores_chave_valida=len(cp),
        contadores_chave_invalida=len(invalidos),
        destinatarios_vivos=len(destinos_vivos),
        destinatarios_uniao=len(destinos),
        destinatarios_vivos_sem_contador=len(destinos_vivos - cp.keys()),
        contadores_sem_pauta_viva=len(cp.keys() - destinos_vivos),
        pautas_vivas=len(pautas),
        invalidos_nao_lidas_gravadas=sum(c.nao_lidas for c in invalidos),
        invalidos_atrasadas_gravadas=sum(c.atrasadas for c in invalidos),
    )

    # Predicado literal de lavrar sobre o queryset REAL.
    # app/pautas/services.py:386-395
    def vencidas(base, dia):
        return base.filter(
            prazo__isnull=False,
            prazo__lt=dia,
        ).count()

    registros = {}
    divergentes = set()
    reais = set()
    so_virada = set()
    so_calendario_antigo = set()

    for i, chave in enumerate(
        sorted(destinos, key=lambda k: (k[0], k[1] or 0)), 1
    ):
        dep, uid = chave
        c = cp.get(chave)

        # Mesma selecao de destinatario de lavrar.
        # app/pautas/services.py:382-395
        base = (
            vivas.filter(destinatario_departamento=dep)
            if dep else vivas.filter(destinatario_user_id=uid)
        )

        n = base.filter(lido_em__isnull=True).count()
        a = vencidas(base, hoje)
        venceram_ontem = base.filter(prazo=ontem).count()

        ng = c.nao_lidas if c is not None else 0
        ag = c.atrasadas if c is not None else 0

        dn = n - ng
        da = a - ag

        # Contrafactual exclusivamente temporal, no universo vivo atual.
        # app/pautas/models.py:163
        # app/pautas/services.py:389-395
        # app/pautas/management/commands/lavrar_pautas.py:1-9
        dia_lavra = (
            timezone.localdate(c.lavrado_em)
            if c is not None else hoje
        )

        lavra_antiga = c is not None and dia_lavra < hoje

        a_data_lavra = (
            vencidas(base, dia_lavra) if lavra_antiga else a
        )

        novas_vencidas = a - a_data_lavra
        residuo = a_data_lavra - ag

        explicavel = (
            c is not None
            and lavra_antiga
            and da > 0
            and residuo == 0
        )

        a_virada = explicavel and novas_vencidas == venceram_ontem
        a_calendario_antigo = explicavel and not a_virada
        a_real = da != 0 and not explicavel

        bruto = c is None or dn != 0 or da != 0
        real = c is None or dn != 0 or a_real

        if bruto:
            divergentes.add(chave)
        if real:
            reais.add(chave)
        elif a_virada:
            so_virada.add(chave)
        elif a_calendario_antigo:
            so_calendario_antigo.add(chave)

        r = dict(
            linha=i,
            departamento=bool(dep),
            tem_contador=c is not None,
            vivas=len(por_destino[chave]),
            nao_lidas_gravadas=ng,
            nao_lidas_exatas=n,
            diff_nao_lidas=dn,
            atrasadas_gravadas=ag,
            atrasadas_exatas=a,
            diff_atrasadas=da,
            prazo_ontem=venceram_ontem,
            lavrado_antes_de_hoje=lavra_antiga,
            atrasadas_na_data_lavra=a_data_lavra,
            novas_vencidas_desde_lavra=novas_vencidas,
            diff_atrasadas_na_data_lavra=residuo,
            atrasadas_explicaveis_ultima_virada=a_virada,
            atrasadas_explicaveis_calendario_antigo=a_calendario_antigo,
            atrasadas_divergencia_real=a_real,
            divergencia_bruta=bruto,
            divergencia_real=real,
        )
        registros[chave] = r
        emitir('destinatario_anonimo', **r)

    valores = list(registros.values())
    existentes = [r for r in valores if r['tem_contador']]

    emitir(
        'igualdade_exata',
        contadores_comparados=len(existentes),
        contadores_iguais=sum(
            not r['divergencia_bruta'] for r in existentes
        ),
        contadores_diff_nao_lidas=sum(
            r['diff_nao_lidas'] != 0 for r in existentes
        ),
        contadores_diff_atrasadas=sum(
            r['diff_atrasadas'] != 0 for r in existentes
        ),
        contadores_diff_qualquer=sum(
            r['divergencia_bruta'] for r in existentes
        ),
        destinatarios_divergentes_brutos=len(divergentes),
        destinatarios_divergentes_reais=len(reais),
        destinatarios_somente_virada=len(so_virada),
        destinatarios_somente_calendario_antigo=len(so_calendario_antigo),
        contadores_atrasadas_explicaveis_ultima_virada=sum(
            r['atrasadas_explicaveis_ultima_virada'] for r in existentes
        ),
        contadores_atrasadas_explicaveis_calendario_antigo=sum(
            r['atrasadas_explicaveis_calendario_antigo'] for r in existentes
        ),
        contadores_atrasadas_divergencia_real=sum(
            r['atrasadas_divergencia_real'] for r in existentes
        ),
    )

    # Excesso e falta separados, sem cancelamento entre destinatarios.
    for campo in ('nao_lidas', 'atrasadas'):
        diffs = [r['diff_' + campo] for r in valores]
        emitir(
            'unidades_' + campo,
            gravadas=sum(r[campo + '_gravadas'] for r in valores),
            exatas=sum(r[campo + '_exatas'] for r in valores),
            faltantes=sum(max(d, 0) for d in diffs),
            excedentes=sum(max(-d, 0) for d in diffs),
        )

    residuos = [
        r['diff_atrasadas_na_data_lavra']
        for r in existentes if r['diff_atrasadas'] != 0
    ]
    emitir(
        'residuo_atrasadas_apos_calendario',
        faltantes=sum(max(d, 0) for d in residuos),
        excedentes=sum(max(-d, 0) for d in residuos),
    )

    # Identidade dos fatos pelas ancoras persistidas.
    # app/pautas/models.py:27-41
    # app/pautas/services.py:419-425
    donos = defaultdict(set)
    dias = defaultdict(set)
    competencias = {}
    chamado_por_pauta = {}
    perguntas_por_pauta = {}
    perguntas_declaradas = {}

    # Identificadores explicitos dos escritores de pautas de competencia.
    # app/chamados/services/fecho_runtime.py:43-84,116-125
    molde_e4b = re.compile(
        r'^' + re.escape(MARCADOR)
        + r' Lote [0-9a-f]{16}\. Competencia [^;]+;'
          r' chamado #(\d+)\. (\d+) pergunta\(s\):'
          r' (.*?)\. Reabertura recusada:'
    )

    # app/chamados/services/competencia_trancada.py:139,241-260
    molde_tranca = re.compile(
        r'^\[TRANCA\] Competencia \d{2}/\d{4} trancada: '
        r'(\d+) resposta\(s\).*? Perguntas: (.*)$'
    )

    # app/pautas/management/commands/pauta_pago_x_devido_exportada.py:37-54,169-171
    molde_pago = re.compile(
        r'^' + re.escape(MARCA_PAGO)
        + r' col(\d+) (\d{4}-\d{2})(?: -- | > )'
    )

    # app/ponto/services/autorizacao_he_periodo.py:180-189
    molde_he = re.compile(
        r'^' + re.escape(MARCA_HE)
        + r' col(\d+) \. competencia (\d{2})/(\d{4}) EXPORTADA \.'
    )

    teto = Pauta._meta.get_field('texto').max_length

    for pk, p in pautas.items():
        if p.ancora_tipo == 'dia':
            cid, dia = _dia_da_ancora(p.ancora_id)
            if cid is not None and dia is not None:
                donos[pk].add(cid)
                dias[pk].add((cid, dia))

        elif p.ancora_tipo == 'colab' and p.ancora_id.isdecimal():
            donos[pk].add(int(p.ancora_id))

        elif p.ancora_tipo == 'chamado' and p.ancora_id.isdecimal():
            chamado_por_pauta[pk] = int(p.ancora_id)

        elif p.ancora_tipo == 'competencia':
            try:
                eid, aaaamm = p.ancora_id.split(':', 1)
                d = date.fromisoformat(aaaamm + '-01')
                competencias[pk] = (int(eid), d.month, d.year)
            except ValueError:
                continue

            m = molde_e4b.match(p.texto)
            if m:
                chamado_por_pauta[pk] = int(m[1])
                perguntas_declaradas[pk] = int(m[2])
                perguntas_por_pauta[pk] = {
                    int(x) for x in re.findall(r'#(\d+)', m[3])
                }
                continue

            m = molde_tranca.match(p.texto)
            if m:
                lista = m[2]

                # Evita aceitar como PK um numero cortado no teto.
                # app/pautas/services.py:203-209
                if len(p.texto) == teto:
                    lista = re.sub(r'#\d+$', '', lista)

                perguntas_declaradas[pk] = int(m[1])
                perguntas_por_pauta[pk] = {
                    int(x) for x in re.findall(r'#(\d+)', lista)
                }
                continue

            m = molde_pago.match(p.texto)
            if m and m[2] == aaaamm:
                donos[pk].add(int(m[1]))
                continue

            m = molde_he.match(p.texto)
            if m and f'{m[3]}-{m[2]}' == aaaamm:
                donos[pk].add(int(m[1]))

    chamados = (
        ChamadoColaborador.objects.select_related('celula')
        .only(
            'colaborador_id', 'celula__data',
            'contexto_json', 'modulo_origem',
        )
        .in_bulk(set(chamado_por_pauta.values()))
    )

    qids = set().union(*perguntas_por_pauta.values())
    perguntas = (
        PerguntaDisputa.objects.select_related('disputa')
        .only('disputa__colaborador_id', 'conversa', 'data_evento')
        .in_bulk(qids)
    )

    # Dia forte do chamado e dia de turno da pergunta pelos juizes reais.
    # app/chamados/juizes.py:90-136,346-350
    for pk, chid in chamado_por_pauta.items():
        ch = chamados.get(chid)
        if ch is None:
            continue

        cid = ch.colaborador_id
        donos[pk].add(cid)

        if pautas[pk].ancora_tipo == 'chamado':
            d = dia_do_fato(ch, fortes=True)
            if d is not None:
                dias[pk].add((cid, d))

    for pk, ids in perguntas_por_pauta.items():
        for qid in ids & perguntas.keys():
            q = perguntas[qid]
            cid = q.disputa.colaborador_id
            donos[pk].add(cid)

            d = _dia_de_turno_da_pergunta(q)
            if d is not None:
                dias[pk].add((cid, d))

    colabs = (
        Colaborador.objects.select_related('empresa')
        .only('empresa_id', 'empresa__dia_inicio_competencia')
        .in_bulk(set().union(*donos.values()))
    )

    empresas = Empresa.objects.only('pk').in_bulk({
        t[0] for t in competencias.values()
    })

    comp_identificada = defaultdict(set)
    comp_entregue = defaultdict(set)
    colabs_entregues = defaultdict(set)
    dias_entregues = defaultdict(set)
    dias_com_comp = defaultdict(set)

    @lru_cache(None)
    def entregue(e, m, a):
        # Juiz unico da entrega vigente.
        # app/folha/export.py:668-707
        return competencia_entregue(e, m, a)

    for pk, p in pautas.items():
        donos[pk] &= colabs.keys()
        dias[pk] = {
            (cid, d) for cid, d in dias[pk]
            if cid in colabs
        }

        if p.ancora_tipo == 'competencia':
            t = competencias.get(pk)
            if t is not None and t[0] in empresas:
                comp_identificada[pk].add(t)
                dias_com_comp[pk] |= dias[pk]

                if entregue(*t):
                    comp_entregue[pk].add(t)
                    colabs_entregues[pk] |= donos[pk]
                    dias_entregues[pk] |= dias[pk]

            continue

        for cid, d in dias[pk]:
            emp = colabs[cid].empresa

            # Competencia que contem o dia, pelo corte real da empresa.
            # app/ponto/janelas.py:72-75
            _, fim = janela_atual(d, emp)
            t = (emp.pk, fim.month, fim.year)

            comp_identificada[pk].add(t)
            dias_com_comp[pk].add((cid, d))

            if entregue(*t):
                comp_entregue[pk].add(t)
                colabs_entregues[pk].add(cid)
                dias_entregues[pk].add((cid, d))

    def uniao(mapa, ids):
        return set().union(*(mapa[pk] for pk in ids))

    def alcance(rotulo, ids, **extras):
        cs = uniao(donos, ids)
        ds = uniao(dias, ids)

        emitir(
            rotulo,
            **extras,
            pautas=len(ids),
            colabs_distintos=len(cs),
            dia_colab_distintos=len(ds),
            pautas_competencia_identificada=sum(
                bool(comp_identificada[pk]) for pk in ids
            ),
            pautas_competencia_entregue=sum(
                bool(comp_entregue[pk]) for pk in ids
            ),
            colabs_competencia_entregue=len(
                uniao(colabs_entregues, ids)
            ),
            dia_colab_competencia_entregue=len(
                uniao(dias_entregues, ids)
            ),
            dia_colab_competencia_identificada=len(
                uniao(dias_com_comp, ids)
            ),
            pautas_sem_colab_identificado=sum(
                not donos[pk] for pk in ids
            ),
            pautas_sem_dia_colab_identificado=sum(
                not dias[pk] for pk in ids
            ),
            referencias_perguntas_declaradas=sum(
                perguntas_declaradas.get(pk, 0) for pk in ids
            ),
            referencias_perguntas_localizadas=sum(
                len(perguntas_por_pauta.get(pk, set()) & perguntas.keys())
                for pk in ids
            ),
        )

    alcance('alcance_universo', set(pautas))

    for chave in divergentes:
        alcance(
            'alcance_destinatario_anonimo',
            por_destino[chave],
            linha=registros[chave]['linha'],
        )

    alcance(
        'alcance_divergencia_bruta',
        uniao(por_destino, divergentes),
    )
    alcance(
        'alcance_divergencia_real',
        uniao(por_destino, reais),
    )
    alcance(
        'alcance_somente_virada',
        uniao(por_destino, so_virada),
    )
    alcance(
        'alcance_somente_calendario_antigo',
        uniao(por_destino, so_calendario_antigo),
    )

    # Contadores malformados podem apontar simultaneamente para dois
    # destinatarios. Mede o alcance identificavel dessas chaves.
    candidatos_invalidos = set()
    for c in invalidos:
        if c.departamento:
            candidatos_invalidos.add((c.departamento, None))
        if c.user_id is not None:
            candidatos_invalidos.add(('', c.user_id))

    alcance(
        'alcance_chaves_invalidas',
        uniao(por_destino, candidatos_invalidos),
    )

    return linhas


def limite(*args):
    raise TimeoutError()


nivel = logging.root.manager.disable
antigo = signal.signal(signal.SIGALRM, limite)
logging.disable(logging.CRITICAL)
signal.alarm(235)

try:
    with transaction.atomic():
        try:
            with connection.cursor() as cursor:
                cursor.execute(
                    'SET TRANSACTION ISOLATION LEVEL '
                    'REPEATABLE READ, READ ONLY'
                )
                cursor.execute("SET LOCAL statement_timeout = '30s'")
                cursor.execute('SELECT statement_timestamp()')
                instante = cursor.fetchone()[0]

            linhas = medir(timezone.localdate(instante))
        finally:
            transaction.set_rollback(True)

    for linha in linhas:
        print(linha)

    print('f6b sonda completa = 1/1')

except Exception:
    print('f6b sonda completa = 0/1')

finally:
    signal.alarm(0)
    signal.signal(signal.SIGALRM, antigo)
    logging.disable(nivel)
```

## 1. O que cada número responde

| Saída | Pergunta respondida | Fonte |
|---|---|---|
| `universo` | Quantos contadores existem, quantos destinatários têm pautas vivas e quantos estão sem contador? | `app/pautas/models.py:57-64,143-171` |
| `destinatario_anonimo` | Quais são os valores gravados, os COUNTs exatos e as diferenças de cada destinatário? | `app/pautas/services.py:382-398` |
| `igualdade_exata` | Quantos contadores coincidem integralmente com seus universos reais? | `app/pautas/services.py:386-395` |
| `unidades_nao_lidas` e `unidades_atrasadas` | Quantas unidades faltam ou sobram, inclusive quando diferenças entre destinatários se compensariam na soma? | `app/pautas/services.py:394-395` |
| `residuo_atrasadas_apos_calendario` | Quanto da diferença permanece após considerar a data da última lavra? | `app/pautas/models.py:163`, `app/pautas/services.py:389-395` |
| `alcance_divergencia_bruta` | Quantas pautas, colaboradores distintos e dia-colab pertencem aos destinatários com alguma divergência? | `app/pautas/models.py:27-41,57-64` |
| `alcance_divergencia_real` | Qual é o alcance identificado das divergências que exigem a decisão da conferência? | `CLAUDE.md:233-238` |
| `competencia_entregue` | Qual parcela desse alcance está associada a competência com TXT vigente? | `app/folha/export.py:668-707` |

A sonda chama o queryset real `Pauta.objects.vivas()` e aplica os filtros literais de leitura de `lavrar`. A função `lavrar` contém operações de escrita, enquanto os dois COUNTs estão disponíveis diretamente pelo queryset. `app/pautas/models.py:57-64`, `app/pautas/services.py:382-398`.

## 2. Separação da virada do dia

- **Última virada:** contador lavrado antes de hoje, déficit de atrasadas exatamente explicado pelas pautas atualmente vivas com prazo igual a ontem.
- **Calendário antigo:** déficit integralmente explicável pelos vencimentos acumulados desde uma lavra anterior.
- **Divergência real:** diferença de não lidas, ausência de contador ou diferença de atrasadas incompatível com a passagem da data no universo vivo atual.

A fundamentação está no campo `lavrado_em`, no predicado de vencimento e na finalidade declarada do cron. `app/pautas/models.py:163`, `app/pautas/services.py:389-395`, `app/pautas/management/commands/lavrar_pautas.py:1-9`

[truncado em 20000 de 21653 caracteres]

_5878 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
