# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 05:46** · publicado em **20/12/2026 05:46** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 05:46 · sessao 33e30a6d8911 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: medir os defeitos vivos pela fonte e fechar a guarda de cadastro | onde: app/ponto/services/ausencia.py:1989

Leitura da cópia indicada, sem alterações em arquivos. A identidade do hash não pôde ser confirmada por Git [nao verificado]. Os números de produção abaixo provêm exclusivamente do anexo fornecido.

Aplicam-se L-001 (cura na origem), L-002 (testemunha lê a autoridade), L-003 (medição pela função real) e L-004 (escopo literal do aval). A abertura exige medir colaboradores e dias, verificar dinheiro exportado e examinar a solução simples. `app/docs/LEIS.md:59-62`, `CLAUDE.md:233-239`. Também deve ser verificada a dependência de juiz em outra obra viva. `app/docs/CORTES.md:855`

## 1. HJ-066 — Cards de Férias e Benefícios

**Já faz? SIM, a pendência permanece.**

Os cards continuam nos dois templates.

- `app/templates/core/dashboard_colaborador.html:154-175`
- `app/templates/core/dashboard_colaborador_v2.html:104-113`

A porta atual seleciona a V2. A URL antiga redireciona para a dashboard principal. `app/core/views.py:269-270`, `app/core/urls.py:17-18`

**Quanto afeta?** Usuários autenticados que entram no ramo de colaborador, sem a ação `ver_dashboard_gestao`. `app/core/views.py:179,228-270`

A medida deve reproduzir `tem_acao` e a escolha efetiva do template, contando colaboradores elegíveis que recebem os cards. Dias de exposição efetiva exigiriam registros de acesso [nao verificado]. A retirada dos cards é exclusivamente apresentação. `app/templates/core/dashboard_colaborador_v2.html:104-113`

**Cabe na origem?** Sim, diretamente nos dois templates.

**Arquivos da cura:** 2, os templates acima. Pré-requisito de triagem é medir o defeito, conforme `app/docs/BACKLOG.md:3450`.

## 2. HJ-068 — Fio lateral do administrador

### 2.1. Mostrar somente acionáveis

**Existe: SIM.** `montar_chamados_fio`, com `so_janela=False`, reúne os chamados do colaborador sem limitar a lista aos acionáveis. O template percorre esse conjunto, inclusive resolvidos. `app/chamados/services/fio.py:448-470`, `app/templates/chamados/partials/modal_fio.html:69-76`

### 2.2. Encerrados em Histórico explícito

**Existe: SIM.** Os encerrados aparecem misturados no mesmo percurso do fio. `app/templates/chamados/partials/modal_fio.html:69-76`

### 2.3. Contador igual aos acionáveis

**Existe: SIM, parcialmente curado.** O contador da renderização completa já utiliza `qs_na_fila().count()`. A lista continua utilizando outro universo. O contexto parcial também recompõe o fio sem devolver esse contador. `app/chamados/views.py:929-932,983`, `app/chamados/services/fio.py:706-753`

**Quanto afetam os três itens?** Porta `/chamados/modal/<id>/`, acessível a staff, DP/RH, gestor e administrador de TI. `app/chamados/urls.py:42`, `app/chamados/views.py:27-41,907-918`

Consulta de leitura:

- Obter os chamados apresentados por `montar_chamados_fio`.
- Comparar seus IDs com `qs_na_fila` e as classes de `particionar_verbos`, incluindo Validar, Cobrar e Decidir. `app/chamados/services/painel.py:188-190`, `app/chamados/services/verbos.py:30-62`
- Contar encerrados misturados, divergências do contador, colaboradores e pares distintos colaborador/dia mediante `dias_do_fato`. `app/chamados/services/juizes_do_dia.py:86-92`

A própria requisição HTTP marca mensagens como lidas. A sonda deve utilizar os leitores diretamente. `app/chamados/views.py:915-918`

Impacto financeiro indireto por omissão de ato [nao verificado].

**Cabe na origem?** Sim. A composição do fio deve fornecer o universo acionável e o histórico, com contador derivado da mesma autoridade. L-002. `app/docs/LEIS.md:60`

**Arquivos da cura:** 3 estimados.

- `app/chamados/services/fio.py`
- `app/chamados/views.py`
- `app/templates/chamados/partials/modal_fio.html`

Sem pré-requisito nomeado na linha. Escopo de tela. `app/docs/BACKLOG.md:3451`

## 3. HJ-071-NO-APP-NATIVO — Horário da declaração

**Já faz? SIM, a API ainda omite o horário.**

A fonte do espelho já entrega `periodo_ausencia_cracha` e `periodo_ausencia_palavra`. A tela e o PDF consomem o resultado. `app/ponto/services/espelho.py:322-337`, `app/templates/ponto/espelho.html:207`, `app/relatorios/pdf_espelho.py:683`

A API monta o mapa de dias e os dois formatos de resposta sem esses campos. `app/api/views.py:1366-1379,1497-1505,1559-1567`

**Quanto afeta?** GET autenticado do colaborador em `/api/espelho/v2/`. `app/api/urls.py:81`, `app/api/views.py:1307-1314`

Consulta pela função `_espelho_do_mes`, contando colaboradores e dias distintos nos quais o período da declaração está preenchido na fonte e ausente na resposta da API. A autoridade exige declaração no dia inicial com ambas as horas preenchidas. `app/api/views.py:1295-1304`, `app/ponto/services/dia_decidido.py:434-440`

É perda de informação na apresentação. Alteração de dinheiro ou de competência exportada por essa omissão [nao verificado].

**Cabe na origem?** Sim. Repassar os campos existentes nas duas montagens da API, conforme L-002. `app/docs/LEIS.md:60`

**Arquivos da cura:** 1 conhecido, `app/api/views.py`. Necessidade de alteração no consumidor nativo [nao verificado].

**Pré-requisito:** HJ-071, registrada como fechada em 17/12. A entrega do horário já está presente nesta árvore. `app/docs/BACKLOG.md:3452-3453`, `app/ponto/services/espelho.py:322-337`

## 4. HJ-073 — Decidir × permissão do supervisor

**Já faz? SIM, permanece a divergência entre fila e ato disponível.**

O painel particiona os chamados vivos sem receber o usuário. A pílula Decidir apresenta esse total. O fio calcula a autorização contextual por departamento e o POST reafirma o veto. `app/chamados/services/painel.py:198-232`, `app/templates/chamados/painel_gestao.html:82-84`, `app/chamados/utils.py:24-72`, `app/chamados/services/fio.py:982-996`

O formulário efetivamente depende de `pode_agir_map`. `app/templates/chamados/partials/modal_fio.html:692-725`

**Quanto afeta?** Gestores e staff através de `/chamados/` e `/painel/`. `app/chamados/urls.py:10,25`, `app/chamados/views.py:27,38-41,756-774`

O dado fornecido registra:

- 29 de 161 chamados na competência sem ato para cinco supervisores.
- 23 colaboradores.
- 252 chamados sem dia do fato excluídos da conta.

Medida informada na linha `app/docs/BACKLOG.md:3454`. Validação independente da sonda [nao verificado].

Consulta de leitura por causa, área e perfil:

1. Particionar `qs_vivos()` por `particionar_verbos`, intersectando Decidir com `qs_na_fila`. `app/chamados/services/verbos.py:30-62`, `app/chamados/services/painel.py:158-190`
2. Consultar `pode_agir_chamado`, `pode_mover_chamado_no_fio` e `alvos_disponiveis_no_fio` para cada supervisor. `app/chamados/utils.py:24-72`, `app/chamados/services/fio.py:400-445`
3. Contar chamados, colaboradores e dias distintos por `dias_do_fato` e `janela_atual`. Publicar os sem dia separadamente. `app/chamados/juizes.py:177-220`, `app/ponto/janelas.py:72-75`

O possível reflexo em dinheiro decorre de decisão pendente. Valor ou exportação afetada [nao verificado].

**Cabe na origem?** Parcialmente. O aviso de restrição já existe no fio. Mostrar o responsável e os atos disponíveis desde o painel pode resolver a porção de legibilidade. `app/templates/chamados/partials/modal_fio.html:721-725`. Aplicam-se L-002 e L-120. `app/docs/LEIS.md:60,143`

**Arquivos da cura:** 3–5 estimados, entre `app/chamados/services/painel.py`, `app/chamados/views.py`, `app/chamados/services/fio.py`, `app/templates/chamados/painel_gestao.html` e o parcial `_lista_resumo.html`.

**Pré-requisito:** censo completo e F0, expressamente exigidos. `app/docs/BACKLOG.md:3447,3454`

## 5. HJ-058-MEDIA-AUSENCIAS — Arquivos anômalos

**Já faz? A origem dos arquivos de produção é [nao verificado]. Há uma lacuna atual de validação comprovada.**

O código reconhece assinaturas PDF, JPEG, PNG e HEIC. `normalizar_nome_documento` devolve arquivos de conteúdo desconhecido. A criação exclui `documento` do `full_clean`. Anexar e reabrir também aceitam o documento sem validar seu conteúdo. `app/ponto/services/ausencia.py:861-901,635-680,1192-1215,1527-1550`

Já existe limpeza de arquivos escritos em atos recusados e isolamento de armazenamento na CI. `app/ponto/services/ausencia.py:315-354,688-724,746-750`, `app/config/settings/ci.py:22-26`

**Quanto afeta?** O anexo informa 3.838 arquivos `text/plain`, três vazios e um MP4. A origem permanece desconhecida. `app/docs/BACKLOG.md:3459`

Portas alcançáveis:

- PWA do colaborador, `/ponto/ausencias/submeter/`. `app/ponto/urls.py:66`, `app/ponto/views.py:2616-2642`
- Lançamento e anexo pelo DP com `editar_ausencias`. `app/ponto/urls.py:57,73`, `app/ponto/views.py:2146-2168,2479-2481,2515-2516`
- API de ausências e de documentos. `app/api/urls.py:82-83`, `app/api/views.py:1746-1760,3023-3075`

A presença de documento participa da decisão de estado, e ausências aprovadas entram no universo da folha. Portanto, existe caminho potencial até dinheiro. `app/ponto/services/ausencia.py:1087-1105,1192-1215`, `app/ponto/turnos.py:2599-2608`. Dano efetivo [nao verificado].

Consulta de leitura:

1. Inventariar tamanho e conteúdo pelo `tipo_real_documento`, no armazenamento `MEDIA_ROOT/ausencias`. `app/config/settings/base.py:102-103`, `app/ponto/services/ausencia.py:861-889`
2. Cruzar caminho com `Ausencia.documento` e `documento_referencia`, separando arquivos órfãos. `app/ponto/models.py:782-808`
3. Cruzar os registros associados com `ausencias_do_periodo`, por competência, contando colaboradores e dias distintos. `app/ponto/turnos.py:2599-2647`
4. Consultar autoria e trilha de criação/anexação para atribuir origem. `app/ponto/services/ausencia.py:732-740,1210-1212`, `app/core/models.py:295-307`

**Cabe na origem?** Sim, após identificar os formatos admitidos. A validação deve viver na porta central de gravação, com erro compreensível nas interfaces. L-001. `app/docs/LEIS.md:59`. A L-009 veda apagar arquivos usados em produção. `app/docs/LEIS.md:67`

**Arquivos da cura:** 3 estimados, `app/ponto/services/ausencia.py`, `app/ponto/views.py` e `app/api/views.py`.

**Pré-requisito:** censo de origem obrigatório. `app/docs/BACKLOG.md:3459`

## 6. CLOCK-INJECTION-RESTO

**A classe permanece.** A L-128 formaliza Clock Injection. A leitura do relógio deve ocorrer na borda e ser propagada aos julgamentos. `app/docs/LEIS.md:152`, `app/docs/PLANO-PADROES.md:97-105`

Para todos os itens, a medida precisa distinguir o default existente de uma divergência efetivamente alcançada por produção. Reconstituir a mesma entrada com os instantes relevantes, contar somente resultados divergentes e agrupar por colaborador e dia. Utilizar a competência do fato e verificar a entrega pelo leitor real. `app/ponto/services/fechamento.py:1991`, `app/folha/export.py:668`

Número de ocorrências reais e dinheiro exportado afetado [nao verificado].

### 6.1. `aplicar_folgas_em_lote`

**Existe: SIM, residual.** O default permanece e o ramo de relavra pode consultar novamente o relógio. A tela do Plano já injeta `agora` e `hoje`. `app/escala/folgas.py:296-314,444-471`, `app/escala/views_plano_folgas.py:236-247`

**Alcance:** POST do Plano de Folgas, perfil `editar_escalas`. `app/escala/views_plano_folgas.py:29-32,179-184`. Medir os dias alterados por `previa_folgas` cujo resultado diverge na virada. `app/escala/folgas.py:713-774`. Existe caminho até fechamento pela conclusão de folgas corrigidas. `app/escala/folgas.py:794`

**Origem e arquivos:** propagar o instante recebido inclusive à relavra. 1 arquivo conhecido, `app/escala/folgas.py`.

### 6.2. `reparentar_folga`

**Existe: SIM.** O default é lido e utilizado na janela que determina relavra ou rejulgamento. `app/escala/folgas.py:520,561-574`

**Alcance:** pós-vínculo via signal e comando `reparentar_folgas`. `app/escala/signals.py:204`, `app/escala/management/commands/reparentar_folgas.py:26-34`

Medir folgas manuais migráveis por `reparentar_folga(aplicar=False)` e identificar quais mudam de tratamento entre as janelas dos dois instantes. Contar colaborador/dia. `app/escala/folgas.py:533-574`. Há caminho de rejulgamento da competência no mesmo trecho.

**Origem e arquivos:** 3 conhecidos, `app/escala/folgas.py`, `app/escala/signals.py` e o comando acima.

### 6.3. `recusa_ancora_futura`

**Existe: SIM.** O default continua e a comparação da âncora depende de `hoje`. `app/escala/models.py:1085,1112-1117`

**Alcance:** julgamento de vínculo e comando de correção retroativa. Ambos possuem chamada sem injeção. `app/colaboradores/services/vinculo.py:162-165`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:185`

Medir entradas nas quais `recusa_ancora_futura(ancora, hoje=..., data_inicio=...)` muda de veredito. Contar colaboradores e dias das células cuja fase pode mudar. Pedidos antigos recusados [nao verificado]. O possível reflexo financeiro passa pela alteração de vínculo e relavra. `app/colaboradores/services/vinculo.py:347-370`

**Origem e arquivos:** 3 conhecidos, os arquivos citados acima.

### 6.4. `escala_auto_executor`

**Existe: SIM.** Há leituras independentes em `inicio_do_efeito`, aplicação, desfazimento e `ajustes_recentes`. `app/escala/services/escala_auto_executor.py:24-31,98-108,127-148,155-161`

**Alcance:** comando `ajustar_escalas_auto`, incluindo desfazimento. A aplicação exige propostas automáticas e aval `!`. `app/escala/management/commands/ajustar_escalas_auto.py:32-54,95-98`

Medir as propostas de `dry_da_frota(hoje=...)`, comparar `inicio_do_efeito` e os limites dos ajustes recentes e de desfazimento. Contar colaboradores e dias futuros de regeneração. `app/escala/services/escala_auto.py:163-182`, `app/escala/services/escala_auto_executor.py:107-108,128-148`

A aplicação normal tem início estritamente futuro. `app/escala/services/escala_auto_executor.py:98-108`. Chamador produtivo de `ajustes_recentes` e efeito imediato em competência exportada [nao verificado].

**Origem e arquivos:** 3 estimados, executor, `app/escala/services/escala_auto.py` e o comando.

### 6.5. `furos_diarios.apurar_colab`

**Existe: SIM, residual.** A assinatura ainda recebe default, embora `apurar` e o pós-vínculo já injetem data. `app/escala/services/furos_diarios.py:18-28,65-67,98`, `app/colaboradores/services/pos_vinculo.py:89`

**Alcance:** cron `apurar_furos_diarios`, cujo comando chama `apurar` sem congelar a data para todas as empresas. `app/config/crons.py:1650`, `app/escala/management/commands/apurar_furos_diarios.py:7-19`

Medir o universo real de colaboradores em operação e as janelas utilizadas por `apurar`, comparando os resultados de `apurar_colab` com os tetos injetados. Contar colaboradores e dias divergentes. `app/escala/services/furos_diarios.py:67-98`. Dinheiro direto [nao verificado].

**Origem e arquivos:** 2, `app/escala/services/furos_diarios.py` e o comando.

### 6.6. `julgar_vinculo`

**Existe: SIM.** Lê `hoje`, mas chama a recusa de âncora e o impacto da troca sem propagar a mesma data. `app/colaboradores/services/vinculo.py:90-102,162-171`, `app/escala/services/impacto_troca.py:22-30`

**Alcance:** POST de vínculo com `editar_escalas`, troca pelo chat, realocação e comando de censo de fase. `app/colaboradores/views.py:427-466`, `app/colaboradores/services/troca_pelo_chat.py:50-75`, `app/escala/regua_defesa.py:283-317`, `app/ponto/management/commands/censo_fase_12x36.py:427`

Medir `piso_do_inicio_do_vinculo`, `recusa_do_piso_do_vinculo`, `recusa_ancora_futura` e `impacto_da_troca` sob a mesma data de referência. `app/colaboradores/services/vinculo.py:64,83,162-171`. Contar resultados e dias de efeito divergentes. O executor pode relavrar passado e futuro. `app/colaboradores/services/vinculo.py:347-374`

**Origem e arquivos:** 6 conhecidos, `vinculo.py`, os quatro chamadores acima e `impacto_troca.py`.

### 6.7. `_copiar_folga_padrao`

**Existe: SIM.** Determina os meses atual e seguinte com leitura própria do relógio. O executor do vínculo já possui `_hoje` e deixa de passá-lo. `app/colaboradores/services/vinculo.py:180-195,223-224,314,330`

**Alcance:** criação ou reativação de vínculos com calendário padrão e sem calendário próprio. `app/colaboradores/services/vinculo.py:186-195`

Medir as diferenças entre os pares de meses na virada mensal por `datas_que_o_calendario_manda` e avaliar os dias com `previa_folgas`. `app/escala/folgas.py:175-176,736`. Pode afetar o previsto por materialização das folgas.

**Origem e arquivos:** 2 estimados, `app/colaboradores/services/vinculo.py` e `app/escala/folgas.py`.

### 6.8. `pos_vinculo`

**Existe: SIM.** `reconciliar_apos_vinculo` lê `hoje`, limita o intervalo e chama `julgar_celula` sem o mesmo instante. `app/colaboradores/services/pos_vinculo.py:56-92`

**Alcance:** execução do vínculo, tela Resolver dia e comando de correção retroativa. `app/colaboradores/services/vinculo.py:373`, `app/ponto/views.py:3518,3578`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:238`

Medir células no intervalo limitado por `hoje`, utilizando `datas_com_decisao_humana` e a mesma exclusão dos dias já julgados. Comparar o resultado de furos pelo leitor `apurar_colab`. `app/colaboradores/services/pos_vinculo.py:63-97`. Efeito direto em dinheiro [nao verificado].

**Origem e arquivos:** 5 estimados, `pos_vinculo.py`, `vinculo.py`, `app/ponto/views.py`, comando retroativo e `app/ponto/services/cartorio.py`.

### 6.9. `cartorio.julgar_celula`

**Existe: SIM, parcialmente curado.** A função já deriva `hoje` de `agora`, propaga ambos e preserva o instante no callback. O default ainda permanece. `app/ponto/services/cartorio.py:2406-2426,2437-2444,2460-2465,2491-2494`

**Alcance:** o vigia de hora já injeta instante. `app/ponto/services/vigia_de_hora.py:128,183`. Continuam chamadas sem injeção nos seguintes caminhos:

- Batida e ausência, `app/ponto/signals.py:114,168,180`.
- Chamados, `app/chamados/signals.py:241`.
- Porta da célula, `app/ponto/portas/celula.py:547`.
- Reconciliação, `app/chamados/reconciliador.py:901`.
- Pós-vínculo, `app/colaboradores/services/pos_vinculo.py:80`.
- Cobranças, `app/chamados/services/cobrar_dia.py:41`, `app/ponto/services/furos_sem_cobranca.py:128`.
- Comandos `rejulgar_ausencia_em_folga.py:78` e `curar_residuo_bug115.py:146`, em `app/ponto/management/commands/`.

A medida candidata é `julgar_celula(apply_=False, agora=...)`, comparando vereditos de células nas datas-limite. A garantia integral de ausência de escrita nesse modo [nao verificado]. Deve ser confirmada antes da sonda. O efeito financeiro pode então ser examinado pelo caminho `recalcular_fechamento_mes(somente_leitura=True)`. `app/ponto/services/fechamento.py:648`

**Origem e arquivos:** cartório mais nove chamadores sem injeção identificados, mínimo de 10 arquivos.

**Conclusão da linha CLOCK:** cadastro e aviso são insuficientes para eliminar relógios independentes. A propagação é a cura da classe pela L-128. Nenhum pré-requisito é nomeado na linha `app/docs/BACKLOG.md:3438`. Cruzamento com juízes em obras ainda vivas [nao verificado].

## 7. LASTRO-GUARDA-NO-CADASTRO

### 7.1. Cadastro de tipo ativo sem faixa

**Já faz? SIM, o defeito permanece.**

`gravar_tipo_ausencia` atribui diretamente os campos e salva, ou cria o registro. Aceita `ativo=True` sem consultar `faixa_de`. `app/ponto/services/ausencia.py:1989-2002`

A autoridade já existe. `faixa_de` levanta `TipoSemFaixa` para códigos ausentes do mapa. A criação e a edição de ausências já utilizam `_exigir_faixa`. `app/ponto/precedencia.py:96-109`, `app/ponto/services/ausencia.py:75-81,418,779`

O vigia detecta posteriormente tipos ativos sem faixa, inclusive sem uso. `app/ponto/services/vigia_ausencia.py:135-137,217-221`

**Quanto afeta?** Superusuário ou usuário com `editar_ausencias`, pelos POSTs de criação e edição de tipo. `app/ponto/views_tipos_ausencia.py:19-20,53-96`, `app/ponto/urls.py:85-86`

Consulta de leitura:

- Chamar `vigia_ausencia.contadores` para medir o passivo de tipos ativos. `app/ponto/services/vigia_ausencia.py:78,135-137`


[truncado em 20000 de 26187 caracteres]

## 20/12 05:46 · sessao f7bffc654a7f · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: medir os casos reais e priorizar as falhas estruturais independentes | onde: CLAUDE.md:233

## Regra de entrada aplicada [nao verificado]

- **L-001 e L-002** determinam cura na origem e leitura pela autoridade única. `app/docs/LEIS.md:59-60`
- **L-003** exige medição pela função real do sistema. `app/docs/LEIS.md:61`
- A ENTRADA-DE-OBRA exige medir colaboradores e dias. Abaixo de dez colaboradores, sem dinheiro errado já exportado, a saída é cadastro ou lista ao DP. `CLAUDE.md:233-238`
- Se outra obra estiver unificando o juiz necessário, a cura integra aquela obra. `app/docs/CORTES.md:855`

Os tamanhos indicados abaixo são estimativas de implementação. Os números de colaboradores, dias afetados e dinheiro efetivamente incorreto permanecem **[nao verificado]**.

## 1. LASTRO-SALDO-BORDAS

A autoridade atual é `faixa_de`, que levanta `TipoSemFaixa` para tipo desconhecido. Existe uma função própria de leitura em lote, `recusas_de_faixa(pares)`, para medir o alcance. `app/ponto/precedencia.py:104-110,309-330`

| Borda | Já faz? | Porta e consequência |
|---|---|---|
| 1. Espelho API | Parcialmente curada. O espelho incorpora a recusa em `palavra_dia` e a API copia essa palavra. `app/ponto/services/espelho.py:326-327`, `app/api/views.py:1371-1374,1566-1568` | GET autenticado do colaborador. Cobertura da recusa fora da janela do espelho [nao verificado]. `app/api/views.py:1307-1336` |
| 2. Feriado | Sim, falta tratamento próprio da recusa. `app/chamados/services/feriado_reavaliar.py:24-41` | Evento e comando `reavaliar_ausencias_feriado`. Pode alcançar fechamento de chamado. `app/chamados/services/feriado_reavaliar.py:44-61`, `app/chamados/management/commands/reavaliar_ausencias_feriado.py:38-39` |
| 3. Detector | Sim. `app/ponto/management/commands/detectar_ausencias.py:623-625` | Cron a cada cinco minutos, alcança cobrança. `app/config/crons.py:399` |
| 4. Abriu e não bateu | Sim. `app/ponto/services/abriu_nao_bateu.py:94-124` | Cron de log. `app/config/crons.py:317` |
| 5. Faltas de hoje | Sim. `app/ponto/services/faltas_de_hoje.py:57-65` | Comando homônimo. `app/ponto/management/commands/faltas_de_hoje.py:15-16` |
| 6. Deslogados | Sim. `app/ponto/services/deslogados.py:163-168` | Contador de deslogados. Chamador de produção [nao verificado]. |
| 7. Sem furo | Sim. `app/folha/services/sem_furo.py:16-32` | Contagem de colaboradores sem furo. Consequência na exportação [nao verificado]. |
| 8. Mensageria | Sim, a borda omite a recusa que a grade já conserva. `app/escala/services/semana_do_posto.py:153-160`, `app/api/views_mensageria.py:2136-2154` | API registrada em `app/api/urls.py:56`. |

**Quanto afeta.** Obter os pares colaborador/dia do universo de cada leitor e passar à função `recusas_de_faixa`. Contar pares distintos, colaboradores distintos e competência. Na mensageria, conferir também os buracos com recusa retornados por `grade_do_posto`. `app/ponto/precedencia.py:309-330`, `app/escala/services/semana_do_posto.py:153-160`

**Dinheiro.** As portas de reavaliação e detecção alcançam chamados. O efeito posterior em diária, desconto ou competência exportada é [nao verificado].

**Cabe na origem?** Se forem tipos de ausência cadastrados sem faixa, cabe identificar o cadastro e entregar lista ao DP. Para a recusa já produzida pela autoridade, cabe propagá-la nos leitores. `CLAUDE.md:11-16,176-179`

**Arquivos.** Os sete leitores com lacuna confirmada e seus testes, conforme a medição de cada borda. Espelho API depende da confirmação da lacuna residual. Estimativa de 2 arquivos por borda curada [nao verificado]. [nao verificado]

**Pré-requisito.** Caso real medido, conforme a ENTRADA-DE-OBRA. `CLAUDE.md:233-238`

## 2. LASTRO-SALDO-CARTA-DE-TROCA

**Já faz?** O conflito ainda existe. O diagnóstico de precedência exclui a carta de troca como fato vencedor, enquanto a cobertura de ausência trabalha com o filtro por efeito e expande os períodos incluídos. `app/ponto/precedencia.py:450-454`, `app/ponto/turnos.py:2599-2608,2888-2920`

**Quanto afeta.** A troca tem porta atômica e recalcula a célula. O fechamento possui abonação de ausência paga por cobertura parcial. `app/ponto/portas/celula.py:815,932`, `app/ponto/services/fechamento.py:931`

Medir as cartas existentes chamando `cobertura_ausencia_periodo` para os efeitos folha e cobrança, confrontando com `fatos_do_dia` nos mesmos pares colaborador/dia. Contar divergências por competência. A abonação efetiva em dinheiro e a diária da troca permanecem [nao verificado]. `app/ponto/turnos.py:2888-2920`, `app/ponto/precedencia.py:274-290`

**Cabe na origem?** A divergência está na classificação do efeito da ausência. Uma validação de cadastro só resolveria se a medição identificasse cadastro inválido. `app/ponto/turnos.py:2599-2608`, `CLAUDE.md:176-179`

**Arquivos.** `app/ponto/turnos.py` e teste de contrato de cobertura, com eventual ajuste do consumidor conforme o RED. Estimativa de 2–3 arquivos [nao verificado].

**Pré-requisito.** Caso real medido. `CLAUDE.md:233-238`

## 3. O261-E-F5C-FILA-DO-OPUS

### (1) Silêncio vencido

A pergunta de lei permanece registrada, com duas opções de comportamento. `app/docs/RELATO-ARQUIVO.md:48333`

O juiz da fila admite silêncio vencido, mas o fluxo atual da tarefa exclui determinados resíduos históricos. A existência do defeito no fluxo completo permanece [nao verificado]. `app/chamados/juizes.py:1813-1832,1948-1959`, `app/chamados/services/tarefa_do_dia.py:833-844`

Medir com `censo_alcance` e a tarefa do dia para os chamados com `silenciado_ate <= agora`, contando colaboradores e dias. `app/chamados/services/vigia_fio.py:524`

Saída depende da resposta de lei F5C-1. Arquivos potenciais `juizes.py`, `tarefa_do_dia.py` e teste. Alcance financeiro [nao verificado]. [nao verificado]

### (2) Dono de escala que não descreve o dia

A pergunta F5C-2 está registrada. Os conjuntos de donos hoje têm os mesmos elementos, embora continuem declarados em dois lugares. `app/docs/RELATO-ARQUIVO.md:48334`, `app/chamados/services/vigia_fio.py:150`, `app/ponto/services/pautas_dos_discordantes.py:41`

Medir `censo_alcance` e `dias_na_lista`, confrontando colaboradores e dias fora da lista do admin. `app/chamados/services/vigia_fio.py:524`, `app/escala/services/cadastro_realidade.py:1365`

Pela L-099, cadastro é tratado por seu dono. A decisão de encaminhamento permanece pré-requisito. `app/docs/LEIS.md:124`

Arquivos potenciais `vigia_fio.py`, `pautas_dos_discordantes.py` e teste [nao verificado]. [nao verificado]

### (3) `date.today()` em `_jornada_que_mente`

**Sim.** O uso permanece, agora em `app/escala/services/cadastro_realidade.py:287`. A lista chama essa função em `app/escala/services/cadastro_realidade.py:1040`.

Atinge o universo de cadastro do admin. Medir `dias_na_lista` e `_jornada_que_mente` nos dias julgados, isolando discrepâncias quando a data julgada difere da data civil. Consequência financeira [nao verificado]. `app/escala/services/cadastro_realidade.py:1365,287`

A cura cabe na origem temporal da função, com data de julgamento explícita. Estimativa de 2 arquivos incluindo teste [nao verificado]. [nao verificado]

### (5a) Escritores de `validada_em`

A denúncia documental foi parcialmente superada. O documento atual distingue o escritor do ato de validar dos demais escritores da coluna. `app/docs/JUIZES.md:43-44`

A materialização chama `p.carimbar`. A resposta do colaborador ainda desfaz o carimbo, com trilha. `app/chamados/services/materializacao.py:2240`, `app/chamados/services/disputa_emissao.py:1704-1715,1743-1753`

A violação atual de escritor único permanece [nao verificado]. Medir perguntas materializadas e posteriormente descarmibadas pelo fluxo real, agrupando colaborador e dia do fato. A lei aplicável é o escritor único de estado. `CLAUDE.md:24-26`

Arquivos potenciais `materializacao.py`, `disputa_emissao.py`, teste e registro de autoridade [nao verificado]. [nao verificado]

### (5b) Segunda tabela verbo → dono

**Sim quanto à duplicação.** `ficha.py` tem tradução própria, enquanto `FIO_DO_VERBO` está no juiz dos chamados. `app/colaboradores/services/ficha.py:159-160`, `app/chamados/juizes.py:1894-1910`

Chega à ficha e ao copiloto pela mensageria. `app/colaboradores/services/ficha.py:275-277`, `app/api/views_mensageria.py:1128-1150`

Medir a mesma partição de chamados vivos pela ficha e pelo juiz, contando divergências por colaborador/dia. Divergência funcional e financeira [nao verificado].

Cura potencial em `ficha.py` e teste, sob L-002. `app/docs/LEIS.md:60`

### (5c) Selo de `DONOS_DE_PAUTA`

**Sim.** O teste AST se restringe ao módulo `vigia_fio`, enquanto `DONOS_DE_PAUTA` continua declarado em outro módulo. `app/chamados/tests/test_o261e_f5_alcance.py:324-331`, `app/ponto/services/pautas_dos_discordantes.py:41,157`

Hoje os conjuntos têm os mesmos elementos. A deficiência é de proteção estrutural. `app/chamados/services/vigia_fio.py:150`

Cura em três arquivos, as duas declarações e o teste, condicionada à definição de autoridade da F5C-2 [nao verificado]. [nao verificado]

### (6) Número no drawer do chamado

**A passagem de `fila` à lavra já foi curada.** A publicação serializa a lista e `fora_da_folha` a incorpora ao fio chamado. `app/folha/portas_retencao.py:405-407`, `app/folha/fora_da_folha.py:362`

O drawer usa portas gravadas e rótulos por data. A exibição literal do número permanece [nao verificado]. `app/folha/retrato_folha.py:1178-1205`

Medir `fora_da_folha(com_itens=True, com_motivos_por_dia=True)` e `publicacoes_dos_dias`, agrupando por colaborador/dia e presença de `fila`. `app/folha/portas_retencao.py:358-364`

Possível cura residual em `retrato_folha.py` e teste. Pré-requisito da lavra cumprido. `app/docs/CORTES.md:568`

### (7) Painel versus juiz da porta

A diferença de universos permanece. O juiz exclui silêncio futuro, enquanto a partição preserva chamado com verbo `None`. `app/chamados/juizes.py:1813-1832`, `app/chamados/services/verbos.py:47-52`, `app/chamados/services/painel.py:316-331`

A tarefa também exclui determinados resíduos sem ação exigível. Existe resposta de lei F5C-3 pela lista padrão. Classificar essa diferença como defeito vigente exige conferir o caso com essa resposta. `app/chamados/services/tarefa_do_dia.py:833-844`, `app/docs/RELATO-ARQUIVO.md:48310,48325`

Medir a diferença entre `particionar_verbos(qs_vivos)`, `qs_na_fila` e a porta alcançável, por colaborador/dia. Cura potencial em `painel.py`, `juizes.py` e teste. Efeito financeiro [nao verificado]. [nao verificado]

## 4. LENVIVOS-SOBRAS-ESMERIL

### (2) Teste sem lavra [nao verificado]

**Sim, proteção incompleta.** O teste confirma estado vivo e presença de `CSF_SEM_LAVRA`, sem afirmar explicitamente ausência de retratação nesse cenário. `app/ponto/tests/test_lenvivos_retratador_le_a_lavra.py:134-140`

Atinge a cobertura do selo. Cabe completar a asserção no próprio teste, 1 arquivo. Colaboradores e dias de produção não se aplicam à deficiência do teste. `app/ponto/tests/test_lenvivos_retratador_le_a_lavra.py:134-140`

### (3) `CSF_SEM_LAVRA` sem alarme

**Sim.** O comando contabiliza essa classe, porém `--alarme` verifica apenas outros dois contadores. `app/ponto/management/commands/supra_juiz.py:234,242-249`

Chega aos crons do suprajuiz. `app/config/crons.py:648,651,655`

Medir pelos julgamentos atuais do suprajuiz e pelo predicado `pode_executar_csf`, agrupando os casos sem lavra por colaborador/dia. `app/ponto/supra_juiz.py:647-664,777-788`

Cabe aviso simples no comando, com teste. Estimativa de 2 arquivos [nao verificado]. Dinheiro afetado [nao verificado]. [nao verificado]

### (4) Censo de leitores incompleto

As referências mudaram. `export.py:1147` é atualmente um campo de competência e `:1228` abre comentário relacionado à prontidão. O reconciliador continua consultando perguntas e seu estado vivo. `app/folha/export.py:1147,1228`, `app/chamados/reconciliador.py:829-849`

A identidade exata dos leitores omitidos na revisão citada permanece [nao verificado].

Cabe refazer o inventário de leitores diretos da lavra, 1 arquivo documental estimado [nao verificado].

### (5) Colaborador sem batida pulado

**Sim.** A seleção usa `Exists` de batidas apuráveis antes de consultar grade e lavra. `app/ponto/management/commands/supra_juiz.py:101-126,214-234`

Chega ao comando agendado do suprajuiz. `app/config/crons.py:648,651,655`

Medir colaboradores ativos excluídos pelo `Exists` na janela real, cruzar os chamados vivos pelo `dia_do_fato` e consultar `pode_executar_csf` para cada célula. Contar colaboradores e dias omitidos. `app/ponto/management/commands/supra_juiz.py:81-115,172`, `app/ponto/supra_juiz.py:777-788`

Cabe corrigir a seleção na origem do comando. Estimativa de 2 arquivos incluindo teste [nao verificado]. Impacto monetário [nao verificado]. [nao verificado]

**Pré-requisito da linha.** O anexo condiciona o tratamento ao ESMERIL-V2. Há referência à pausa em `app/docs/CORTES.md:829`. Cumprimento atual [nao verificado].

## 5. ORFAS-FILA-DO-VERIFICADOR

### (1) Ação ausente do seletor de auditoria

**Sim.** A ação `pergunta_reate_na_emissao` é gravada pelo serviço, mas está ausente de `ACOES`. O seletor usa essa lista, embora o GET aceite a ação literal. `app/chamados/services/disputa_emissao.py:507,515`, `app/core/models.py:285-296`, `app/core/views.py:682-706,729-735`

Alcança o perfil `ver_saude_sistema`. Medir `LogAuditoria` com `acao='pergunta_reate_na_emissao'` e `modelo='PerguntaDisputa'`, relacionando o objeto à disputa, colaborador e dia do fato. `app/core/views.py:682-706`

Cabe incluir a ação no catálogo de auditoria. `app/core/models.py` e teste, 2 arquivos estimados. Dinheiro direto [nao verificado].

### (2) Autoria lida antes do savepoint

**Sim.** `evento()` resolve usuário, ator e IP antes de entrar no `transaction.atomic`. A escrita do evento está protegida, mas a avaliação do usuário pode disparar consulta antes desse savepoint. `app/core/observ.py:110-139`

Alcança eventos de requests e comandos. `app/core/observ.py:96-102`

Medir ocorrências reais de erro na avaliação da autoria em transações e identificar os colaboradores/dias do ato original. A ocorrência histórica pede logs ou reprodução controlada e permanece [nao verificado].

Cabe corrigir a fronteira do savepoint em `app/core/observ.py` e teste transacional. Estimativa de 2 arquivos, sob escritor único e trilha. `CLAUDE.md:24-26`

### (3) Concorrência na foto de exceção

**Sim quanto à janela estrutural.** A fotografia de `materializada_em` é tomada antes do atomic do reate. O caminho da exceção publica a fotografia fora dele. `app/chamados/services/disputa_emissao.py:490-511`

A porta principal possui atomic externo. Há outro chamado à geração na fábrica da célula, cuja proteção completa não foi confirmada. `app/chamados/services/disputa_emissao.py:718-720,769-771`, `app/chamados/services/fabrica_da_celula.py:160-176`

Medir eventos de reate com `valor_depois__falhou=True`, associar pergunta, disputa, colaborador e dia e confrontar com a trilha concomitante. Provar a corrida exige demonstrar um produtor real desprotegido. [nao verificado]

Cura potencial em `disputa_emissao.py` e teste concorrente, condicionada à prova do produtor. Consequência financeira [nao verificado]. [nao verificado]

## 6. PREVISTO-FILA-DO-OPUS

### (1) Edição simultânea à primeira exportação ou transferência

**Sim.** O invalidador consulta a guarda antes do UPDATE, com atomic próprio e sem a trava da empresa que protege a entrega. A transferência de colaborador pode mudar sua empresa. `app/ponto/services/fechamento.py:2019-2031,2053,2069-2081`, `app/folha/export.py:599-618`, `app/colaboradores/views.py:1491-1517`

Alcança a exportação e a edição de postos. `app/folha/views.py:155-158`

Medir mensais com `previsto_em` ou `derivado_em` preenchidos, usando `empresas_com_competencia_guardada`, `competencias_do_fato` e `competencia_entregue(..., registro=True)`. Cruzar edição, transferência e primeira entrega por colaborador/dia. `app/ponto/services/fechamento.py:1932-1944,1962-1988`, `app/folha/export.py:668-706`

A cura cabe na fronteira de concorrência da entrega e invalidação. Estimativa de 3–5 arquivos envolvendo fechamento, exportação, transferência e testes. Pré-requisito explícito de caso real medido. `app/docs/CORTES.md:803`

### (2) Aprovar, reabrir e reabrir período exportado

**Sim.** Permanecem caminhos de escrita nessas operações. `app/ponto/services/fechamento.py:1633-1687,1803-1823`

Chegam por POSTs de edição de folha e pela reabertura de período de administração. `app/ponto/views.py:1459-1511,1540-1573`

Medir empresas guardadas pelo juiz da entrega, mensais aprovados/reabertos e `periodo_trancado`. Cruzar os atos efetivamente registrados na auditoria e expandir pela janela de fechamento. `app/ponto/services/fechamento.py:1835,1932-1944`, `app/ponto/views.py:1479-1480,1570-1573`

Cabe aviso ou guarda na origem dos atos, conforme a lei da competência exportada. `app/docs/LEIS.md:161`

Estimativa de 2–3 arquivos, fechamento, porta e teste. Caso real exigido. `app/docs/CORTES.md:803`

### (3) Carimbo preenchido após saída da guarda

**Sim, risco presente.** Os invalidadores pulam o UPDATE durante a guarda. O teste existente prova uma edição posterior à revogação, deixando sem demonstração a limpeza no instante da saída. `app/ponto/services/fechamento.py:2027-2031,2073-2081`, `app/ponto/tests/test_previsto_zerado_sem_guarda.py:158-173`

Atinge a prontidão, que lê os carimbos. `app/folha/export.py:1221-1256`

Medir mensais anteriormente guardados, agora livres, com carimbo preenchido, confrontando o gravado com a `grade_do_fechamento`. `app/folha/export.py:1271-1277`

Cabe lista de reconciliação ao DP após medição. Eventual invalidação na saída da guarda toca fechamento, exportação e teste, 2–3 arquivos estimados. A própria saída da guarda tem condicionante. `app/ponto/services/fechamento.py:37-44`

### (4) Mutante do UPDATE fora do savepoint

**Código atual protegido. Lacuna do teste presente.** O UPDATE está dentro do atomic. O teste de erro do UPDATE existente cobre `derivado_em`, enquanto o teste correspondente de `previsto_em` exercita outra falha. `app/ponto/services/fechamento.py:2026-2031`, `app/ponto/tests/test_previsto_zerado_sem_guarda.py:229-266,287-305`

Cabe completar o teste adversarial, 1 arquivo. Sem impacto direto em produção pelo defeito do mutante. `CLAUDE.md:22-23` [nao verificado]

### (5) Custo em lote sem medida

Existe instrumento de medição em modo leitura para universo da competência e invalidação da frota. Resultado efetivamente medido [nao verificado]. `app/scripts/medir_custo_frota_razao.py:18-64`

Medir tamanho do universo, tempo total e tempo por colaborador, discriminando competência. Zero arquivos para medir com o instrumento existente. `app/scripts/medir_custo_frota_razao.py:52-64`

### (6) Pergunta repetida

**Sim.** A porta pergunta pela guarda e o invalidador volta a perguntar. Há diferença entre a empresa da instância e a FK atual consultada pelo fechamento. `app/ponto/portas/celula.py:118-132`, `app/ponto/services/fechamento.py:1884-1886,2073`

Medir divergência e custo pela modalidade de leitura de `invalidar_mensal_da_frota` e `invalidar_fechamento`, por colaborador/dia. `app/ponto/services/fechamento.py:2053-2081`

Cabe manter a pergunta na autoridade, com ajuste em `celula.py` e teste. Estimativa de 2 arquivos. Falso descarte e dinheiro errado [nao verificado]. [nao verificado]

### (7) Teste com PK fixo [nao verificado]

**Sim.** A fixture fixa `pk=612`. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:44-46`

Cabe corrigir no teste, 1 arquivo. Alcance restrito à fixture. [nao verificado]

### (8) Comentário velho

**Sim.** O comentário sobre o significado do snapshot preenchido não reflete a preservação dos carimbos durante a guarda. `app/folha/export.py:1216-1225`, `app/ponto/services/fechamento.py:2019-2031`

Cabe atualizar o comentário na origem, 1 arquiv

[truncado em 20000 de 29648 caracteres]

## 20/12 05:45 · sessao b3ee2e911a8c · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: medir duplicidade de push e divergencias do BO antes de abrir obra | onde: app/ponto/views.py:2695-2701, app/folha/retrato_folha.py:580-608

## Critério de entrada

A ENTRADA-DE-OBRA exige defeito existente, alcance medido e impossibilidade de resolver por cadastro ou aviso simples. Abaixo de 10 colaboradores, sem dinheiro errado exportado, o destino é cadastro ou lista ao DP. A medição deve chamar a autoridade real. (`CLAUDE.md:233-238`, `app/docs/LEIS.md:59-61`)

Os tamanhos de cura abaixo são estimativas dos arquivos de produção e dos selos pertinentes. O alcance efetivo sem medição fornecida está [nao verificado].

## 1. A4-PUSH-FILA-DO-VERIF-PB2 [nao verificado]

**1.1. Reenvio de ausência rejeitada pela API — SIM.**

- **Já faz?** O serviço reabre a ausência e devolve `_criada=False`, `_reaberta=True`. A API retorna `ja_recebido` quando `_criada=False`, antes de abrir o chamado do DP. (`app/ponto/services/ausencia.py:1550-1558`, `app/api/views.py:1819-1827`)
- **Alcance.** Colaborador autenticado pela API de ausência. Contar registros de auditoria de transição rejeitada para espera, cruzar com `ChamadoColaborador` pelo `ausencia_id` e contar colaboradores e dias distintos usando `dias_da_ausencia`. O dado fornecido de 20/12 informa zero reaberturas e zero colaboradores. Alteração monetária posterior [nao verificado]. (`app/api/urls.py:82`, `app/api/views.py:1656-1661`, `app/ponto/services/ausencia.py:965-985,1176-1185`, `app/ponto/turnos.py:2922-2938`, `linhas.md:1`)
- **Origem e cura.** Fazer a porta API encaminhar também a reabertura pelo serviço canônico. Dois arquivos estimados, `api/views.py` e selo. Pela medição fornecida, **não admite obra agora**. (`app/api/views.py:1819-1827`, `CLAUDE.md:233-238`)

**1.2. Dois pushes na PWA — SIM.** [nao verificado]

- **Já faz?** A abertura do chamado já dispara push quando criado. A view chama a abertura e depois dispara outro push. (`app/ponto/services/ausencia.py:986-989`, `app/ponto/views.py:2695-2701`)
- **Alcance.** Colaborador vinculado autenticado na PWA. Consultar ausências e chamados efetivamente criados pela chave da ausência, contar pessoas e dias por `dias_da_ausencia`. Quantidade de notificações efetivamente entregues [nao verificado]. A duplicidade está na notificação, sem escrita financeira nesse trecho. (`app/ponto/views.py:2615-2623`, `app/ponto/urls.py:66`, `app/ponto/turnos.py:2922-2938`)
- **Origem e cura.** Retirar o segundo disparo da view. Dois arquivos, `ponto/views.py` e `test_push_diz_a_espera.py`. L-001 e L-002. Pré-requisito nomeado [nao verificado]. (`app/docs/LEIS.md:59-60`)

**1.3. Textos de espera escritos à mão — SIM.**

- **Já faz?** A view mantém frases próprias e a materialização escreve `Aguarda aprovacao do DP.` mesmo obtendo o estado inicial pelo juiz. Existe o mapa canônico `ESPERA`. (`app/ponto/views.py:2704-2706,2741-2744`, `app/chamados/services/materializacao.py:1087-1095`, `app/ponto/services/dia_decidido.py:146-149`)
- **Alcance.** Reversão de ausência pelo DP com permissão `editar_ausencias` e materialização da pergunta de declaração de falta. Medir as ausências alcançadas por essas transições, agrupando pelo estado e dias retornados por `dias_da_ausencia`. Efeito financeiro causado pela frase [nao verificado]. (`app/ponto/views.py:2730-2735`, `app/chamados/services/materializacao.py:1064-1081,1882`, `app/ponto/turnos.py:2922-2938`)
- **Origem e cura.** Consumir `ESPERA` a partir do estado real. Dois arquivos de produção e um selo, eventualmente o compositor compartilhado. L-002. (`app/docs/LEIS.md:60`)

**1.4. Link Histórico perde formulário — SIM no caminho de navegação.**

- **Já faz?** O formulário está dentro do painel e o link navega para outra página. O retorno conduz à lista, sem identificação do painel anterior. Perda observada em clique real [nao verificado]. (`app/templates/ponto/partials/painel_ausencia.html:148-174,258`, `app/templates/ponto/historico_atestados.html:52`)
- **Alcance.** DP com acesso ao painel e permissão `ver_ausencias`. Medir os colaboradores e dias da população devolvida por `_historico_do_colab` e `linha_do_tempo`. Número de edições abandonadas [nao verificado]. (`app/ponto/views.py:2009-2037,3003-3018`, `app/ponto/services/dia_decidido.py:625-656`)
- **Origem e cura.** Preservar o formulário ao abrir o histórico. Um template e selo de navegação. (`app/templates/ponto/partials/painel_ausencia.html:258`)

**1.5. Selo não morde cópia de ESPERA — SIM.**

- **Já faz?** O selo de push verifica frases literais e idempotência, sem alterar o mapa `ESPERA`. Outro teste da família já demonstra a técnica de alterar o mapa. (`app/ponto/tests/test_push_diz_a_espera.py:21-71`, `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:131-142`)
- **Alcance.** Cobertura de regressão dos emissores de push. Colaboradores efetivamente prejudicados pela insuficiência do selo [nao verificado]. [nao verificado]
- **Origem e cura.** Um arquivo de teste, alterando o mapa durante a prova. Pode integrar a cura dos itens 1.2 e 1.3. L-070. (`app/docs/LEIS.md:99`)

## 2. A4-HISTORICO-FILA-DO-OPUS

**2.1. Espera manual que afirma existir anexo — SIM.**

A numeração mudou. O trecho correspondente está na reversão da rejeição, que compõe a frase manualmente e afirma a existência do documento. A porta, a consulta de alcance e a cura são as mesmas do item 1.3. A frase deve ler o estado e a situação efetiva do documento. (`app/ponto/views.py:2730-2744`, `app/ponto/services/dia_decidido.py:146-149`)

**2.2. Espera escrita no template — SIM.**

- O ramo do painel escreve literalmente `Aguardando o documento`. A porta AJAX exige `ver_ausencias`, com ação condicionada a `editar_ausencias` e `somente_decisao`. (`app/templates/ponto/partials/painel_ausencia.html:341`, `app/ponto/views.py:2075-2097`)
- Medir os colaboradores e dias retornados pelo painel nesse ramo, usando a linha do tempo e o estado real. Efeito financeiro [nao verificado]. (`app/ponto/services/dia_decidido.py:625-656`)
- Cura em `ponto/views.py`, `painel_ausencia.html` e selo, fornecendo ao template a palavra da autoridade. L-002. (`app/docs/LEIS.md:60`)

**2.3. Nome encurtado de licença — SIM.**

- Maternidade e paternidade recebem ambas o rótulo `Licença`. `rotulo_curto` privilegia o catálogo, e o juiz da palavra o consome. (`app/ponto/catalogo/ausencias.py:135-136,161-175`, `app/ponto/services/dia_decidido.py:249-251`)
- Medir os colaboradores e dias desses dois tipos através de `linha_do_tempo` e `rotulo_curto`. O trecho altera apresentação. Efeito financeiro [nao verificado]. (`app/ponto/services/dia_decidido.py:625-656`)
- Cura no catálogo, com ajuste do teste correspondente. Dois arquivos estimados. L-001 e L-002. (`app/docs/LEIS.md:59-60`)

**2.4. Emoji no histórico de atestados — SIM.**

O símbolo aparece quando `alerta_15dias` é verdadeiro. Medir pela seleção de atestados aprovados e pelo cálculo existente de `empresa_paga >= 15`, que utiliza `dias_da_ausencia`. A remoção do emoji exige um template e afeta apresentação. (`app/templates/ponto/historico_atestados.html:12`, `app/ponto/views.py:3012-3018,3045-3065`)

**2.5. Docstring antiga — SIM.**

A docstring descreve o ramo literal anterior. O teste atual verifica a palavra composta pelo juiz. Cura documental em um arquivo. Alcance sobre colaboradores e dinheiro [nao verificado]. (`app/relatorios/tests/test_a4_pdf_espera_da_ausencia.py:4-11,36-47`, `app/ponto/services/dia_decidido.py:146-149,674`)

O agrupamento dessas duas linhas A4 consta no anexo. Dependência obrigatória adicional [nao verificado]. (`linhas.md:1-2`)

## 3. BO-ROTULO-FILA-DO-LAUDO-J1

As portas comuns são a lista Cadastro × Realidade, acessível ao perfil `ver_escala`, e a gaveta do colaborador, com `ver_cadastro` e `ver_folha`. A lista também alimenta o vigia. (`app/escala/urls.py:14`, `app/escala/views.py:23,746-766`, `app/colaboradores/urls.py:48`, `app/colaboradores/views.py:981-991,1081-1094`, `app/chamados/services/vigia_fio.py:185-208`)

**3.1. `ec_id` sem leitor — SIM.**

- É produzido por `_vinculos`, mas as ações datadas buscam `ec_do_dia`. Leitor do `ec_id` nesse caminho [nao verificado]. (`app/escala/services/cadastro_realidade.py:873-885,928,1155`)
- Medir os vínculos devolvidos por `_vinculos` e os pares colaborador/dia que chegam à lista com esse campo. Consequência funcional ou financeira direta [nao verificado].
- Cura de limpeza em `cadastro_realidade.py`, um arquivo. L-111 fundamenta a retirada do componente sem leitor. (`app/docs/LEIS.md:139`)

**3.2. `medido_ate` inválido derruba lista — SIM, possibilidade demonstrada no código.**

- O leitor converte a data diretamente por `date.fromisoformat`. O produtor normal grava ISO, e o leitor da lavra aceita o dicionário. Existe teste que espera `ValueError` diante de entrada inválida. (`app/escala/services/cadastro_realidade.py:671-673,1106-1107,1136-1138`, `app/escala/services/esmeril_espelho.py:268-279,405-424`, `app/folha/tests/test_dono_cadastral_do_dia.py:520-554`)
- Pode atingir lista, PDF e vigia, inclusive sua execução por cron. Produtor inválido pelas portas de produção [nao verificado]. Medir com `ler_lavra()` e `avisos_cadastrais_da_linha()`, registrando quais lavras falham e a população de colaboradores/dias correspondente. (`app/escala/views.py:746-766`, `app/chamados/services/vigia_fio.py:185-208`, `app/config/crons.py:1861`)
- Cabe na origem. Validar o aviso na fronteira da lavra e tratar explicitamente a ausência de medida no leitor, revendo o contrato do selo. Dois a três arquivos. (`CLAUDE.md:175-178`, `app/escala/services/cadastro_realidade.py:1136-1138`)

**3.3. Rótulo por data somente em linha com aviso cadastral — SIM.**

- As funções retornam cedo quando não há aviso cadastral. Resumo e gaveta dependem dessa condição para compor os rótulos datados. (`app/folha/retrato_folha.py:580-608,1121-1127,1192-1205`)
- Medir `RetratoFolha.linhas` com tarefas datadas e `avisos_cadastrais_da_linha()` vazio, consultando `_rotulos_dos_dias_publicados`, `portas_e_dias_da_linha` e `o_que_fazer`. Contar pares distintos colaborador/dia. As funções examinadas são leitoras. Dano financeiro [nao verificado].
- Cura na composição do retrato, um a dois arquivos, incluindo selo. L-002. (`app/docs/LEIS.md:60`)

**3.4. C11 ou C14 ao lado de A11 no mesmo dia — SIM.**

- `um_dono_por_dia` conserva etiquetas do mesmo dono. C11 permanece; C14 e A11 têm condições específicas de remoção. O oráculo pode devolver CADASTRO tanto para folga indefinida quanto para ausência de vínculo. (`app/escala/services/cadastro_realidade.py:1314-1325,1342-1347`, `app/ponto/management/commands/e6_oraculo.py:98-99`)
- Medir por `lista()`, agrupando A11 com C11/C14 por colaborador/data e confrontando `dias_na_lista`, que resolve o dono publicado. Separar os casos com vínculo atual dos sem vínculo. (`app/escala/services/cadastro_realidade.py:1205-1215,1380-1387`)
- Cura no serviço da lista e seu selo. Um a dois arquivos. A necessidade de suprimir toda coexistência de causas distintas [nao verificado]. L-040 exige lista única e L-099 separa dado de estrutura. (`app/docs/LEIS.md:90,124`)

**3.5. Lavra antiga mostra agregada e datada juntas — SIM, comportamento deliberado.**

O agregado só é suprimido quando existem metadados suficientes para identificar vínculo e mês medido. O teste exige conservar ambos quando esses metadados são desconhecidos. (`app/escala/services/cadastro_realidade.py:1134-1138,1220-1232`, `app/folha/tests/test_dono_cadastral_do_dia.py:520-554`)

Medir pela `lista()`, encontrando assinaturas A11 agregadas e datadas da mesma população. Cabe um aviso simples de medida desconhecida. Alterar a supressão exige rever o contrato do leitor e o selo, dois arquivos. (`CLAUDE.md:175-178`)

**3.6. Retrato gravado só muda na próxima lavra — SIM, por desenho.**

O comando `lavrar_retrato_folha --apply` grava a fotografia. A gaveta lê o retrato gravado da empresa e competência. Há execução por cron. (`app/folha/management/commands/lavrar_retrato_folha.py:43-79`, `app/config/crons.py:1774`, `app/colaboradores/views.py:1081-1094`)

Medir divergências entre avisos gravados e `avisos_cadastrais_da_linha()` confrontados com o cadastro vigente. O efeito monetário dessa defasagem [nao verificado]. Um aviso de data da fotografia cabe na origem da apresentação. Relavra dirigida envolveria dois a três arquivos e precisa preservar a competência exportada pela L-092. (`app/docs/LEIS.md:127`, `app/folha/retrato_folha.py:1121-1127`)

**3.7. Folga cadastrada sai da lista imediatamente e da gaveta na próxima lavra — SIM.**

- A lista revalida `defeito_folga_nao_definida` do vínculo. A gaveta conserva o aviso gravado no retrato. (`app/escala/services/cadastro_realidade.py:675-694`, `app/escala/models.py:1388-1397`, `app/folha/retrato_folha.py:1121-1127`)
- A porta Plano de Folgas permite o cadastro e sua conclusão chega à competência e ao recálculo, passando pelo juiz de exportação. O atraso do rótulo em si afetar o dinheiro [nao verificado]. (`app/escala/views_plano_folgas.py:132-176`, `app/escala/folgas.py:794-839`)
- Medir avisos gravados cujo vínculo já responde falso a `defeito_folga_nao_definida`, utilizando `vinculos_dos_dias`, `lista()` e `portas_e_dias_da_linha`. Separar competências abertas e entregues.
- O cadastro já dispõe da correção da folga. Para a defasagem, cabe primeiro aviso de frescor; eventual relavra dirigida tocaria `escala/folgas.py`, `lavrar_retrato_folha.py` e `retrato_folha.py`. L-092. (`app/docs/LEIS.md:127`)

Nenhum pré-requisito de outra obra foi nomeado na linha BO. Os itens 3.6 e 3.7 compartilham a decisão sobre atualização do retrato. (`linhas.md:3`, `app/folha/management/commands/lavrar_retrato_folha.py:65-79`)

## 4. PORTA-DE-[nome]-LE-A-TRANCA

**SIM.**

- **Já faz?** A porta `PerguntaDisputa.abrir` entra em contrato atômico, resolve o dia, procura pergunta existente e pode criar outra sem perguntar previamente a C20. O juiz `dia_da_pergunta_trancado` já aceita o par colaborador/dia, inclusive no acervo. (`app/chamados/models.py:3424-3440,3467-3473,3497-3505,3534-3583,3673-3687`, `app/chamados/juizes.py:1092-1114,1197-1218`)
- **Portas diretas.** Emissores de disputa e declaração por texto, fábrica de perguntas da célula, triagem de batida e API. (`app/chamados/services/disputa_emissao.py:471,938`, `app/chamados/services/declaracao_texto.py:403,709`, `app/chamados/services/fabrica_da_celula.py:160-176`, `app/ponto/services/triagem_batida.py:747`, `app/api/views.py:757`)
- **Alcance.** O dado fornecido registra 58 casos distribuídos em três colaboradores. Dias distintos e quantos nasceram depois do instante efetivo da tranca [nao verificado]. (`linhas.md:4`)
- **Consulta.** Selecionar perguntas datadas, excluindo conversa. Resolver cada dia pelo juiz e consultar `dias_trancados`/C20 com `acervo=True`. Cruzar a emissão auditada `pergunta_emitida` com o instante da tranca. Contar colaboradores e pares colaborador/dia distintos. A inserção é uma pergunta; consequência posterior no dinheiro e na exportada [nao verificado]. (`app/chamados/juizes.py:1113-1126,1197-1208`, `app/chamados/models.py:3443-3452,3691-3696`)
- **Origem e arquivos.** Perguntar a C20 dentro da porta atômica, antes do nascimento datado, preservando o contrato próprio de conversa. Estimativa inicial de `chamados/models.py` e selo, sujeita ao censo. L-051 preserva o passivo histórico. (`app/docs/LEIS.md:94`, `app/docs/CORTES.md:578`)
- **Pré-requisito.** Censo dos emissores pelo Codex, expressamente nomeado. A linha determina que a construção aguarde. (`linhas.md:4`)

## 5. JUIZ-NOVO-SEM-FRASE-NO-CORTES

**NÃO. Curado nesta árvore.**

As dez entradas estão na fonte `CORTES.json`, incluindo `esta_desligado`, `tem_gps`, `tarefa_do_dia`, `motivo_do_veto` e `porta_alcancavel_do_dia`. O Markdown gerado contém as respectivas frases. (`app/docs/CORTES.json:1729-1792`, `app/docs/CORTES.md:571-580,588`)

A comparação somente leitura do registro com a base do selo encontrou:

- 87 autoridades registradas.
- 33 posteriores à base.
- Zero posteriores sem a frase exigida.

A comparação segue o critério de `bin/tests/test_juiz_novo_tem_corte.sh:27-45`. O selo completo pode escrever arquivos temporários, motivo pelo qual sua execução integral permanece [nao verificado]. (`bin/tests/test_juiz_novo_tem_corte.sh:47-60`)

**Alcance:** portão de registro de autoridades, cuja unidade é juiz registrado. Não há contagem financeira pertinente a este achado. A lei que resolve é L-011. Cura adicional de zero arquivos. (`app/docs/LEIS.md:69`, `CLAUDE.md:70-72`)

## 6. CORTES-RECEBIDO-FORA-DA-PAUSA

**NÃO. Curado nesta árvore.**

Conferi os treze registros marcados com a atualização de 15/11 e confirmei os estados:

- Seis `no ar`.
- Seis `construindo`.
- Um `registrado`.

(`app/docs/CORTES.json:902,909,916,923,1021,1028,1056,1063,1070,1091,1098,1154,1161`)

A consulta somente leitura às funções reais `sem_fatia()` e `atrasados()` devolveu zero cortes sem fatia, 12 atrasados e zero atrasados fora de `COBRE`. (`bin/gerar_cortes.py:60-71,143-151`, `cortes.alarme.pausado:5`)

A pausa antiga ainda declara sua condição de saída. Sua situação efetiva em produção [nao verificado]. (`cortes.alarme.pausado:1-5`)

**Alcance:** alarme e Pauta de sistema. O selo confronta atrasos com a cobertura da pausa. A unidade de contagem é corte. As leis pertinentes são L-060, L-062 e L-079. Zero arquivos necessários para corrigir os treze casos originais. (`bin/tests/test_cortes_registrados.sh:34-68`, `app/docs/LEIS.md:96,98,108`)

O selo completo aponta para a árvore viva por caminho absoluto; a conferência acima utilizou a cópia. (`bin/tests/test_cortes_registrados.sh:11,24,35`)

## 7. DIAPAGO-ABONADOS-ACEITA-NULO

**SIM.**

- **Já faz?** `minutos_abonados` é `FloatField(default=0.0)`. O escritor inicializa os minutos em zero e há coerção do insumo de abono com `float(m or 0)`. (`app/ponto/models.py:354`, `app/ponto/services/dia_pago.py:191-195,319-323`)
- **Alcance.** O fechamento mensal consulta `por_dia_da_grade` e lavra DiaPago. Há também comando de lavra retroativa e porta de recálculo autenticada. O export consome abono do mensal. O dado de 17/12 informa uma pessoa, cinco dias com zero sem ata e zero leitor somando. Dano monetário ou TXT incorreto por causa desses zeros [nao verificado]. (`app/ponto/services/fechamento.py:1333-1337,1461-1474`, `app/ponto/management/commands/lavrar_dias_pagos.py:108`, `app/ponto/views.py:1251-1252,1278`, `app/folha/export.py:1254`, `linhas.md:7`)
- **Consulta.** Selecionar `DiaPago` diário, versão motor, com `minutos_abonados=0`, confrontando cada par colaborador/data com `grade_da_celula` e `por_dia_da_grade` para identificar ausência de ata ou célula. Contar colaboradores e dias distintos. Censar consumidores de `soma_da_competencia`, incluindo o contador da porta de exportação. (`app/escala/services/leitor_celula.py:514-526,547-557`, `app/ponto/services/dia_pago.py:421-437,583-602`, `app/folha/porta_export.py:441-456,514-530`)
- **Origem e arquivos.** É contrato de esquema e escritor. `ponto/models.py`, migration, `ponto/services/dia_pago.py`, selo e leitores censados. Pelo menos quatro arquivos. Deve distinguir ausência de ata de zero decidido e preservar a exportada pela L-092. (`app/docs/LEIS.md:127`)
- **Pré-requisito.** `JUSTIFICATIVA-PAGA-O-PERIODO`, explicitamente nomeado, antes da mudança do campo. (`linhas.md:7`, `app/docs/CORTES.md:629`)

## Quadro final

| Linha e item | Existe hoje | Alcance a medir | Tamanho da cura em arquivos | Pré-requisito |
|---|---|---|---:|---|
| A4-PUSH 1. API | Sim | Zero colabs no dado. Reaberturas/dias (`api/views.py:1819`) | 2 | Entrada de obra não satisfeita |
| A4-PUSH 2. Push duplo | Sim | Ausências com chamado criado (`ponto/views.py:2695`) | 2 | — |
| A4-PUSH 3. Frases | Sim | Ausências/Perguntas por estado (`materializacao.py:1095`) | 3–4 | — | [nao verificado]
| A4-PUSH 4. Histórico | Sim | Painéis com histórico (`ponto/views.py:2037`) | 2 | — |


[truncado em 20000 de 23233 caracteres]

## 20/12 05:45 · sessao bcf6ca0f5daa · FOLGA-TRABALHADA-RESOLVE · leitura · origem=Code

RESUMO: redesenhar | proximo: medir impacto e encaixar a cura nas autoridades existentes antes de abrir construtor | onde: app/docs/CORTES.md:744

## 1. Julgamento dos cinco bloqueios

O laço disparou corretamente. Os dois laudos registram cinco bloqueios e apontam para `app/ponto/services/veredito_celula.py:349`. A condição da PARADA 3 está satisfeita. `CLAUDE.md:212-219`.

A árvore disponível contém a base anterior ao diff. A função `veredito_celula` ainda começa na linha 349 e recusa a folga. As referências à candidata abaixo correspondem às alterações apresentadas em x_3 e examinadas em x_2. A identidade Git da cópia está [nao verificado]. `app/ponto/services/veredito_celula.py:349,400-401`.

### B1 — Inversão da ordem das travas

**BLOQUEIA.**

- **Na candidata:** existe. A nova aquisição de Empresa antecede Colaborador em todo `trabalhou`, inclusive nos dias de trabalho.
- **Na main:** a declaração de folga já pode adquirir Colaborador → Empresa. A classe de inversão também preexiste contra a revisão de pares. O ciclo específico envolvendo o Resolver nasce do diff.

`app/ponto/services/veredito_celula.py:367` (base), `app/ponto/services/veredito_celula.py:421-425` (candidata), `app/ponto/services/par_relampago_na_lista.py:184-186`.

O produtor de produção está demonstrado pela cadeia:

1. A validação aceita a declaração sob trava do colaborador. `app/chamados/services/validacao.py:589-597,800`.
2. A declaração chama `lancar_folga`. `app/ponto/services/declarar_dia.py:179-194`.
3. A porta relavra as células. `app/escala/folgas.py:306-311,349-360`.
4. Havendo cobrança viva no intervalo, a regeneração tenta adquirir Empresa. `app/ponto/portas/celula.py:270-280`.

A candidata acrescenta um participante ao ciclo de espera e altera a concorrência do dia de trabalho expressamente preservado pelo pedido. Enquadra-se em regressão criada pela volta e bug provado no caminho da fatia. `CLAUDE.md:163-167`, `app/docs/BACKLOG.md:1159`.

Deadlock efetivamente ocorrido em produção [nao verificado].

### B2 — Aprovação e trancamento concorrentes

**BLOQUEIA.**

- **Na candidata:** existe. F6 pode responder aberto, outra transação aprovar a competência e o flip escrever depois.
- **Na main:** a janela concorrente já existe no Resolver de trabalho. A candidata estende o caminho à folga.

`app/ponto/services/flip_batida.py:41-54` (base), `app/ponto/services/veredito_celula.py:478-488` (base), `app/ponto/services/veredito_celula.py:373-393` (candidata).

Os produtores são as portas HTTP de aprovação individual, aprovação em lote e trancamento. Seus escritores carecem da coordenação pelas travas que protegem o novo ato. `app/ponto/views.py:1388-1393,1484-1535`, `app/ponto/services/fechamento.py:1633-1671,1771-1796`.

O fechamento em modo somente leitura também deixa de adquirir as travas condicionadas à escrita. `app/ponto/services/fechamento.py:1105-1139,2178-2187`.

É bug no caminho da nova escrita. A origem anterior do defeito não o torna saldo elegível para fila quando a candidata passa a depender dele. `CLAUDE.md:20-25,163-169`.

Dinheiro efetivamente alterado por essa corrida [nao verificado].

### B3 — FolgaDia e célula editada dão respostas diferentes

**BLOQUEIA.**

- **Na candidata:** existe. O calendário acrescenta o veto `celula.trabalha=True`, enquanto o clique obedece ao `tipo_dia` da grade.
- **Na main:** a divergência entre a foto de folga e a célula já pode existir. A promessa contraditória acompanhada da nova correção de batidas nasce do diff.

`app/escala/utils.py:1244-1253,1992`, `app/colaboradores/services/calendario.py:795-801` (candidata), `app/ponto/services/veredito_celula.py:461-469` (candidata).

Há produtor real. A porta de lançamento cria `FolgaDia`. A edição posterior do feriado escreve `CelulaDia.trabalha=True`, preservando a possibilidade de aplicação do overlay. `app/escala/folgas.py:350-360`, `app/ponto/views.py:3647-3658`, `app/ponto/portas/celula.py:736-756`.

A lei da célula soberana e a autoridade da folga lançada precisam ser respeitadas conjuntamente. O veto exclusivo da tela cria uma segunda resposta e deixa de cumprir a promessa da ação. `app/docs/LEIS.md:60,71,124`, `app/docs/CORTES.md:575`.

Enquadra-se em regressão e descumprimento da entrega obrigatória. `CLAUDE.md:163-166`, `app/docs/BACKLOG.md:1159`.

Incidência da combinação em produção [nao verificado].

### B4 — Paridade calculada sobre universos diferentes

**BLOQUEIA.**

- **Na candidata:** existe. O calendário conta as batidas dos turnos apresentados. O Resolver conta também as apuráveis sem reclamante, atribuídas pelo mapa ao dia civil.
- **Na main:** os dois universos já existem para finalidades distintas. A utilização deles para responder à mesma pergunta de paridade nasce do diff.

`app/colaboradores/services/calendario.py:357-361,437-440,737` (base), `app/ponto/turnos.py:3027-3054,3105-3113`, `app/colaboradores/services/calendario.py:797-801` (candidata), `app/ponto/services/veredito_celula.py:358-367` (candidata).

O contraexemplo das três batidas é produzível pelas portas existentes. Há materialização manual de intervalo, retração administrativa e lançamento de folga. O pareador pode deixar o intervalo sem reclamante e produzir as duas saídas órfãs. `app/ponto/services/veredito_celula.py:448,490-491`, `app/ponto/views.py:3450-3457`, `app/escala/folgas.py:399`, `app/ponto/turnos.py:1378-1383,1501-1502`.

A recusa do ímpar está correta isoladamente. A oferta fundada em outra contagem é a regressão. A autoridade apurável e o mapa por PK já existem. `app/docs/LEIS.md:60,76,124`, `CLAUDE.md:163-166`.

Ocorrência do conjunto exato em produção [nao verificado].

### B5 — Promessa do lote

**BLOQUEIA.**

- **Na candidata:** existe. O checkbox acompanha a ampliação da oferta e a barra continua prometendo trabalho no horário da escala.
- **Na main:** a barra e os checkboxes já existem. Uma folga alcançada pelo Resolver era recusada no `trabalhou`. O sucesso mediante inversão de tipos sob a promessa antiga nasce do diff.

`app/templates/colaboradores/partials/_calendario_grade.html:155-158`, `app/templates/ponto/partials/_veredito_lote_barra.html:10`, `app/ponto/services/veredito_celula.py:400-401` (base), `app/ponto/services/veredito_celula.py:461-474` (candidata).

O produtor é o próprio POST coletivo, que chama o serviço por data. Um lote misto pode materializar marcos no trabalho e inverter tipos na folga. `app/ponto/views.py:3564-3572`.

É regressão da promessa e consequência direta da ampliação do universo selecionável. `CLAUDE.md:163-166`, `app/docs/LEIS.md:60,124`.

Uso desse lote misto em produção [nao verificado].

**Placar do julgamento: cinco bloqueios mantidos.** Nenhum depende exclusivamente de fixture artificial sem produtor de produção. A eventual ausência de ocorrências observadas não elimina os contraexemplos pelo critério escrito do PRINCÍPIO. `CLAUDE.md:163-169`.

## 2. Pedido original versus crescimento do diff

O contrato original está reproduzido em `app/docs/BACKLOG.md:1159`. O aval também explicita proteção das batidas retratadas e intocáveis, RED e idempotência em `app/docs/PROMPTS.md:1666`.

### Partes exigidas pela encomenda

| Parte da candidata | Fundamento |
|---|---|
| Ramo de folga no `trabalhou`, alternância E,S,E,S e recusa explicada do ímpar | PRONTO original. `app/ponto/services/veredito_celula.py:349-371,461-474` (candidata). |
| Uso de `flip_tipo`, autor e motivo determinados | Escritor único e trilha. `app/docs/BACKLOG.md:1159`, `app/docs/LEIS.md:65`. |
| Preservação das PKs e horários, exclusão das retratadas e proteção das inversões intocáveis | Aval original e universo apurável. `app/docs/PROMPTS.md:1666`, `app/docs/LEIS.md:76`. |
| Lavratura pelo fio existente, inclusive quando já existem tipos em ordem | Veredito administrativo pedido. `app/ponto/services/veredito_celula.py:598-605` (candidata). |
| Ampliação da oferta pelo juiz existente e texto avulso correspondente | `app/docs/BACKLOG.md:1159`, `app/colaboradores/services/calendario.py:96-108` (candidata). |
| RED, controle do dia de trabalho e idempotência | `app/docs/PROMPTS.md:1666`, `CLAUDE.md:22-23`, `app/docs/LEIS.md:138`. |

A extração de `tipos_fora_da_ordem` compartilha uma operação determinada pelo pedido. É compatível com o escritor único e evita duas implementações da alternância. `app/ponto/services/flip_batida.py:10-12` (candidata), `app/docs/LEIS.md:60,65`.

### Partes acrescentadas para responder aos laudos

| Ampliação | Origem e lei aplicável |
|---|---|
| C20 e K6 nas datas do turno e civis, extração de `dias_da_competencia` | B1 de x_1. Proteção da competência e derivação única. L-026, L-085 e PRINCÍPIO. `app/docs/LEIS.md:77,119`, `CLAUDE.md:163-164`. |
| Empresa → Colaborador e releitura da empresa | B2 de x_1. A lei exige consistência do ato e proteção da exportada. A implementação concreta deve obedecer à ordem global existente. `app/folha/export.py:599-665`, `CLAUDE.md:163-174`. |
| Mapa ampliado D−1 a D+1 e comparação integral após os flips | B3 de x_1. Protege atribuição ao dia e coerência. L-085 e L-099. `app/docs/LEIS.md:119,124`. |
| Captura de `tipo_dia` da grade e veto sobre `celula.trabalha` | B4 de x_1. A promessa uniforme é exigida por L-002. O veto adicional específico não decorre da lei e introduz B3 de x_2. `app/docs/LEIS.md:60,71`. |
| Guarda explícita de vínculo histórico válido | B5 de x_1. Protege a jurisdição do ato pela autoridade existente do vínculo. `app/escala/alimentacao.py:280-297,332-342`, `CLAUDE.md:33-36`. |
| Geração de célula, rollback e recompute | Infraestrutura para assegurar a lavratura da própria entrega. A necessidade da integridade decorre da L-007 e L-099. `app/docs/LEIS.md:65,124`. |
| Dublês, registro da medida e catraca de data civil | Consequências das extrações e importações. A lei exige selos que mordem e censo proporcional. `CLAUDE.md:22-23,171-174`, `app/core/tests/test_medida_turno_do_par.py:213,271` (candidata). |

A aquisição de Empresa para **todo** `trabalhou` ultrapassa a fronteira da folga. O pedido preserva expressamente o dia de trabalho. `app/ponto/services/veredito_celula.py:421-425` (candidata), `app/docs/BACKLOG.md:1159`, `app/docs/LEIS.md:62`.

Há ainda uma decisão de oferta a explicitar. A candidata restringe o último recurso de `folga_trabalhada` ao par fora da ordem. O pedido menciona folga com batida e recusa do ímpar no clique. O registro resumido não determina expressamente essa restrição adicional. `app/colaboradores/services/calendario.py:96-108` (candidata), `app/docs/BACKLOG.md:1159`. Aceitação dessa restrição pelo caso real [nao verificado].

As guardas de competência precisam respeitar a alteração da L-092 pela L-113. Existe autorização geral para recálculo fora da guarda, preservados o TXT anterior e a trilha. O escopo desta obra continua sujeito à PARADA 2 para tocar o gravado exportado. `app/docs/LEIS.md:127,160-161`, `CLAUDE.md:190-192`.

## 3. Ordem das travas e as três saídas

### Censo das entradas relevantes

| Entrada de produção | Ordem observada |
|---|---|
| Resolver avulso e lote, `trabalhou` | Colaborador na base. Empresa → Colaborador → Batida na candidata. `app/ponto/views.py:3514-3519,3564-3572`, `app/ponto/services/veredito_celula.py:367` (base), `:424-425` (candidata). |
| Resolver `faltou` e `justificado` | Colaborador → porta de ausência. A ausência verifica a ordem antes de adquirir Empresa. `app/ponto/services/ausencia.py:84-94`. |
| Declaração interna de falta | Entra exclusivamente pelo `faltou`. `app/ponto/services/declarar_dia.py:213-219`. |
| Declaração de folga | Colaborador → regeneração que pode adquirir Empresa. Alcança também o fechamento do fio. `app/ponto/services/declarar_dia.py:179-211`, `app/ponto/portas/celula.py:270-280`. |
| F1a pelo mesmo POST | Colaborador primeiro. Validação de horário delimitada à pergunta. `app/ponto/views.py:3536-3555`, `app/ponto/services/veredito_celula.py:249-346`, `app/chamados/services/validacao.py:196-204,790-800`. |
| Revisão de pares | Empresas → Colaborador → Batidas. `app/ponto/services/par_relampago_na_lista.py:184-186`. |
| Aprovação individual/coletiva e tranca | Escritores sem a coordenação necessária com o novo Resolver. `app/ponto/services/fechamento.py:1633-1671,1771-1796`. |
| Exportador e fechamento | Autoridade de Empresa anterior ao dono e verificação de precedência. `app/folha/export.py:599-665`, `app/ponto/services/fechamento.py:1105-1139`. |

A ordem interna do fio também precisa ser preservada, Colaborador → Disputa → Chamado → Pergunta. `app/chamados/models.py:3230-3308`.

Chamador de produção de `trabalhou` entrando com Colaborador previamente travado [nao verificado].

### A. Continuar com o escopo integral

Arquivos que a próxima construção teria de alcançar:

- `app/ponto/services/veredito_celula.py`, para a operação nova e sua atomicidade.
- `app/chamados/services/validacao.py`, `app/ponto/services/declarar_dia.py` e a porta de regeneração, nos pontos responsáveis pela ordem inversa.
- `app/ponto/services/fechamento.py` e os chamadores das aprovações e trancas.
- `app/colaboradores/services/calendario.py`, `app/ponto/turnos.py` e a fonte da natureza do dia na grade.
- Os templates avulso e coletivo e os respectivos selos.

Locais responsáveis: `app/chamados/services/validacao.py:589-597`, `app/ponto/portas/celula.py:270-280`, `app/ponto/services/fechamento.py:1633-1671,1771-1796`, `app/colaboradores/services/calendario.py:437-440`, `app/escala/utils.py:1244-1253`, `app/templates/ponto/partials/_veredito_lote_barra.html:10`.

**O que deixa sem cura.** As dívidas de regularização externa, trilha best-effort e efeitos posteriores ao lote permanecem sujeitas a avaliação individual. `app/chamados/services/regularizacao_ext.py:148-166`, `app/core/observ.py:108-151`, `app/colaboradores/services/pos_vinculo.py:67-90`.

**Risco.** A pequena porta humana passa a exigir mudanças em escritores de aprovação, tranca, escala e fechamento compartilhados por outras operações. É especialmente inadequado repetir a ampliação local de guardas enquanto as autoridades correspondentes estão em unificação. `CLAUDE.md:176-179`, `app/docs/CORTES.md:855`, `app/docs/BACKLOG.md:1929,2546`.

### B. Reduzir

Há duas reduções possíveis.

- **Somente avulso:** retirar a nova folga da seleção coletiva, usando a mesma autoridade de oferta. Arquivos mínimos envolvidos são o calendário, o template da grade, o template avulso, a view e o serviço do veredito. Resolve B5, mas deixa B1, B2, B3 e B4 alcançáveis no próprio clique. `app/templates/colaboradores/partials/_calendario_grade.html:155-158`, `app/ponto/views.py:3564-3572`, `app/ponto/services/veredito_celula.py:349` (candidata).
- **Lista ao DP/admin:** manter a base e encaminhar os casos identificados para as portas humanas existentes. É a redução determinada pelo corte posterior quando o impacto medido fica abaixo de dez colaboradores e inexiste dinheiro exportado errado. `app/docs/CORTES.md:744`, `app/docs/LEIS.md:124`.

**O que deixa sem cura.** Na segunda redução, permanece por entregar a automação de um clique do col502. Na primeira, permanecem quatro bloqueios. `app/docs/BACKLOG.md:1159`, `CLAUDE.md:163-167`.

**Risco.** Declarar a obra reduzida e pronta sem provar o critério quantitativo faria o PRONTO desaparecer por uma decisão técnica sem fundamento suficiente. `app/docs/CORTES.md:744`, `app/docs/LEIS.md:62`.

### C. Redesenhar

O desenho deve separar o ato administrativo das correções das autoridades que ele consome.

1. **Dia da batida e universo.** Calendário e Resolver devem consumir a mesma atribuição por PK e o mesmo universo apurável, aproveitando a carga existente. A exibição de marcações conserva seu universo cru, conforme L-025. `app/ponto/turnos.py:2992-3054,3380-3383`, `app/docs/LEIS.md:76`.

2. **Natureza do dia.** Resolver na fonte a combinação da célula editada com a folga lançada. Uma resposta comum alimenta grade, oferta e ação. `app/escala/utils.py:1244-1253`, `app/ponto/precedencia.py:244-269`, `app/docs/LEIS.md:60,71`, `app/docs/CORTES.md:575`.

3. **Competência e concorrência.** Coordenar as portas de declaração, aprovação e tranca pela ordem existente de Empresa e Colaborador, antes da leitura decisória. Revalidar empresa, universo e jurisdição após a aquisição das travas. O caminho interno de falta precisa continuar compatível com a entrada sob Colaborador. `app/folha/export.py:599-665`, `app/ponto/services/declarar_dia.py:213-219`, `app/ponto/services/fechamento.py:1633-1671,1771-1796`.

4. **Ato da folga.** Conservar a alternância, o escritor `flip_tipo` e a lavratura pelo fio. Validar a geometria antes e depois da alteração pela autoridade existente. A comparação exclusiva de PK → data é insuficiente para demonstrar igualdade de papéis, minutos e assinaturas de turnos. `app/ponto/turnos.py:3252-3278`, `app/docs/BACKLOG.md:1159`.

Os arquivos de responsabilidade seriam `turnos.py`, `calendario.py`, `escala/utils.py` e a precedência, as portas de validação e fechamento identificadas acima, `veredito_celula.py` e os templates. O conjunto exato de arquivos de cada fatia depende do encaixe nas obras donas. `app/docs/CORTES.md:842-843,855`.

**O que deixa sem cura.** Até a conclusão das dependências e da porta humana, o col502 continua sem o novo comportamento solicitado. As dívidas independentes seguem a classificação individual do PRINCÍPIO. `app/docs/BACKLOG.md:1159`, `CLAUDE.md:168-170`.

**Risco.** Alterar uma autoridade compartilhada pode atingir outros leitores e escritores. Por isso o redesenho exige o censo da dona, RED pela regra e medição de impacto. `CLAUDE.md:22-23,28-29,171-174`.

## 4. Decisão pela lei viva

**A saída técnica sustentada é redesenhar, condicionada à medição exigida pelo corte posterior.**

A L-001 determina a cura na origem. A L-002 determina autoridade comum entre leitores. A L-099 exige coerência estrutural mesmo diante de dado imperfeito. Os cinco bloqueios demonstram que a candidata encontrou problemas nas próprias fronteiras dessas autoridades. `app/docs/LEIS.md:59-60,124`.

Há dois cortes decisivos.

- **LACO-MEDE-IMPACTO-1712-1530.** Antes da escolha efetiva, é obrigatório medir colaboradores e minutos por competência pela função real. Abaixo de dez colaboradores e sem dinheiro exportado errado, a saída é reduzir para lista ou aviso. `app/docs/CORTES.md:744`.
- **ENTRADA-E-LACO-POR-CLASSE-1912-1600.** Se a solução depende de autoridade cuja entrada ainda está sendo unificada por obra viva, o novo trabalho entra como fatia da dona. `app/docs/CORTES.md:854-859`.

A DIA-DA-BATIDA-JUIZ-UNICO está viva e trabalha precisamente sobre a atribuição e a entrada comum que B4 necessita. O desenho deve ser encaixado nela. A parte de competência precisa ser conferida com a COMPETENCIA-PAGA-UM-JUIZ, também registrada como viva, preservando a distinção das perguntas K6, C20 e F6. `app/docs/CORTES.md:778-783,842-843`, `app/docs/BACKLOG.md:1929,2546`, `app/folha/export.py:668-741`.

### Registro da decisão

`DECIDIDO PELA LEI L-001/L-002/L-099 e CORTES.md:854-859: redesenhar a candidata pelas autoridades existentes | contestavel`

A aplicação definitiva dessa decisão fica condicionada à medida de `app/docs/CORTES.md:744`. O dado fornecido identifica o caso golden, mas não fornece o universo apurado nem os minutos por competência. Limiar de redução [nao verificado].

**Perguntas de lei: 0.** A insuficiência é de medição e de desenho técnico. A regra escrita já determina o destino de cada resultado possível da medição. `CLAUDE.md:193-203,214-229`, `app/docs/CORTES.md:744`.

## 5. Medição pendente e casos RED do redesenho

### Consulta de leitura necessária

O caso col502, 10/10, #35892, está nomeado no PRONTO. Suas batidas, competência, vínculo, estado financeiro e resultado de um clique estão [nao verificado]. `app/docs/BACKLOG.md:1159`.

A consulta para responder ao corte de impacto deve:

1. Obter os colaboradores com batidas por `batidas_apuraveis(None)` e atribuir as PKs aos di

[truncado em 20000 de 24813 caracteres]

## 20/12 05:44 · sessao 96ae4f161be1 · - · - · origem=Ronald (tmux)

O261-E-F5C-FILA-DO-OPUS

- **(1)** Pergunta de lei registrada em `app/docs/RELATO-ARQUIVO.md:48333`. `qs_na_fila` inclui silêncio vencido (`app/chamados/services/painel.py:189-190`), mas a tarefa atual exclui resíduos históricos (`app/chamados/services/tarefa_do_dia.py:833-844`). O juiz anterior conserva a porta (`app/chamados/juizes.py:1948-1959`). Medir pelo `censo_alcance` e pela tarefa do dia, agrupando colaborador/dia. A decisão sobre a regra permanece [nao verificado].
- **(2)** A pergunta consta em `app/docs/RELATO-ARQUIVO.md:48334`. Os conjuntos de donos permanecem duplicados, embora equivalentes (`app/chamados/services/vigia_fio.py:150`, `app/ponto/services/pautas_dos_discordantes.py:41,157`). O selo inspeciona somente o módulo do vigia (`app/chamados/tests/test_o261e_f5_alcance.py:324-331`). A decisão depende do corte previsto na pergunta de lei. Medir pela lista real e pelos censos `vigia_fio.py:296,524`. Três arquivos para unificar a fonte e selar, caso aprovado.
- **(3)** Sim. `app/escala/services/cadastro_realidade.py:287` usa `date.today()` independentemente do instante fornecido à lista (`:1009,1030,1040`). A porta é `cadastro-x-realidade/`, condicionada à ação correspondente (`app/escala/urls.py:14`, `app/escala/views.py:746-766`). Medir pela própria `_jornada_que_mente`, que usa `periodos_do_dia` (`cadastro_realidade.py:270-301`). O diagnóstico cadastral envolve jornada que influencia dinheiro, mas efeito monetário do relógio [nao verificado]. Cura na passagem do dia da borda, em `cadastro_realidade.py` e teste.
- **(5)** A documentação atual distingue o ato de validar, de escritor único, da coluna com vários escritores (`app/docs/JUIZES.md:43-44`), tornando a objeção original parcialmente superada. Materialização usa `p.carimbar` (`app/chamados/services/materializacao.py:2240`), enquanto resposta desfaz a validação e grava trilha (`app/chamados/services/disputa_emissao.py:1704-1715,1743-1753`). A divergência ato/coluna deve ser medida pela autoridade `DecisaoPergunta.composta` e pelo invariante `app/chamados/models.py:5167`. Defeito atual [nao verificado].
- **Dono da ficha.** Sim, existe segunda tradução (`app/colaboradores/services/ficha.py:159-160` versus `app/chamados/juizes.py:1894-1910`). Divergência funcional [nao verificado], pois os vocabulários são distintos. Entrada pelo copiloto (`app/api/views_mensageria.py:1128-1150`, `app/colaboradores/services/ficha.py:275-277`). Medir fichas e partição real por chamado/dia. Cura potencial em `ficha.py` e selo, pela L-002 (`app/docs/LEIS.md:60`).
- **(6)** Curado no requisito de lavra. `app/folha/portas_retencao.py:405-407` serializa `fila`, e `app/folha/fora_da_folha.py:362` publica o dado. O número literal na gaveta [nao verificado], pois a apresentação lê rótulos dos endereços gravados (`app/folha/retrato_folha.py:1178-1205`, `app/folha/portas_retencao.py:477-480`). Medir pela saída de `fora_da_folha` e `publicacoes_dos_dias`, contando dias e colaboradores com fio chamado. Corte `app/docs/CORTES.md:568`.
- **(7)** Diferença de universos confirmada. O verbo None não recebe o véu em `app/chamados/services/verbos.py:47-52`; o painel exclui pelos verbos (`app/chamados/services/painel.py:316-331`), enquanto o juiz usa `qs_na_fila` (`app/chamados/juizes.py:1813-1832`). A opção b foi respondida no relato (`app/docs/RELATO-ARQUIVO.md:48310,48325`), mas a tarefa atual exclui None residual (`app/chamados/services/tarefa_do_dia.py:833-844`). Defeito funcional atual [nao verificado]. Medir a diferença entre as consultas reais, agrupando colaborador/dia, e conferir as saídas da tarefa.

ORFAS-FILA-DO-VERIFICADOR

- **(1)** Sim. A ação `pergunta_reate_na_emissao` é gravada (`app/chamados/services/disputa_emissao.py:507,515`), mas ausente em `ACOES` (`app/core/models.py:285-296`). O seletor lê essa lista, embora a consulta aceite ação literal (`app/core/views.py:682-706,729-735`). Porta auditoria, perfil com `ver_saude_sistema` (`app/core/urls.py:32`, `app/core/views.py:684`). Medir `LogAuditoria` pela ação e modelo, associando objeto à pergunta e ao colaborador/dia. Cura `core/models.py` e selo. Efeito monetário direto [nao verificado].
- **(2)** Sim. Autoria preguiçosa é avaliada antes do savepoint (`app/core/observ.py:110-139`). Uma falha de banco nesse trecho pode comprometer o isolamento do negócio. Frequência e impacto real [nao verificado]. Medição exige falhas observadas e reprodução transacional. Cura em `core/observ.py` e selo, pela L-007 (`app/docs/LEIS.md:65`).
- **(3)** O risco estrutural permanece. A foto precede o savepoint e pode ser publicada após exceção (`app/chamados/services/disputa_emissao.py:490-511`). O chamador principal é atômico (`:718-720,769-771`), e a fábrica tem segunda chamada direta (`app/chamados/services/fabrica_da_celula.py:160-176`). Produtor real concorrente desprotegido [nao verificado]. Medir eventos de reate com `falhou=True`, relacionando pergunta, colaborador e dia e conferindo atos concorrentes. Cura potencial em `disputa_emissao.py` e selo, após provar o produtor.

## 20/12 05:43 · sessao 765c46c5488a · - · - · origem=Ronald (tmux)

**CLOCK-INJECTION-RESTO — existe hoje.** A L-128 exige leitura única do relógio na borda e propagação aos julgamentos. O cadastro e avisos não resolvem a divergência temporal. A cura pertence às portas e aos chamadores. (`app/docs/LEIS.md:152`, `app/docs/PLANO-PADROES.md:97-105`).

| Item | Existe | Alcance a medir | Arquivos estimados |
|---|---|---|---:|
| `aplicar_folgas_em_lote` | Sim, residual | Lotes e dias divergentes na virada. A tela já injeta ambos os parâmetros. `app/escala/folgas.py:444-471`, `app/escala/views_plano_folgas.py:236-247` | 1 |
| `reparentar_folga` | Sim | Folgas migráveis cujo limite de competência muda. `app/escala/folgas.py:559-574`, `app/escala/signals.py:204` | 3 |
| `recusa_ancora_futura` | Sim | Âncoras cujo veredito muda entre dois dias consecutivos. `app/escala/models.py:1085-1117` | 3 |
| `escala_auto_executor` | Sim | Propostas automáticas, horizonte futuro e prazo de desfazimento. `app/escala/services/escala_auto_executor.py:24-31`, `:98-108`, `:127-148`, `:155-161` | 3 |
| `apurar_colab` | Sim, residual | Diferença de dias e furos entre os dois tetos. O chamador imediato já injeta hoje. `app/escala/services/furos_diarios.py:18-28`, `:98` | 2 |
| `julgar_vinculo` | Sim | Piso, recusa da âncora e impacto da troca. `app/colaboradores/services/vinculo.py:99-102`, `:162-171` | 6 |
| `_copiar_folga_padrao` | Sim | Diferença entre os dois pares de meses quando o ato atravessa a virada mensal. `app/colaboradores/services/vinculo.py:180-195` | 2 |
| `pos_vinculo` | Sim | Dias julgados, furos e cobranças decorrentes. `app/colaboradores/services/pos_vinculo.py:56-97` | 5 |
| `julgar_celula` | Sim, parcial | Comparar o julgamento com `apply_=False` e dois instantes injetados. A função já conserva o instante no callback. `app/ponto/services/cartorio.py:2414-2426`, `:2437-2444`, `:2491-2494` | 10 |

Nenhum pré-requisito foi nomeado na linha fornecida. As estimativas consideram os chamadores diretos examinados. Incidência em produção e impacto monetário efetivo [nao verificado].

A ordem interna começaria pela propagação nas portas de vínculo e cartório, seguida pelos consumidores de folgas e furos. Há relógios independentes nesses caminhos, inclusive no pós-vínculo expressamente excluído da cura anterior (`app/colaboradores/services/vinculo.py:220-224`).

## 20/12 05:43 · sessao 047cbe3a4d12 · - · - · origem=Ronald (tmux)

**PORTA-DE-[nome]-LE-A-TRANCA — SIM.** A porta datada `PerguntaDisputa.abrir` chega à inserção sem consultar C20. Trava colaborador, recusa desligado, deriva dia do turno, reaproveita identidade existente e cria a pergunta (`app/chamados/models.py:3424`, `3497`, `3534`, `3552`, `3673`). O C20 está disponível em `app/chamados/juizes.py:1092`, com forma em lote e proteção do toque humano em `1198–1218`.

- Emissores diretos datados em `app/chamados/services/disputa_emissao.py:471`, `938` e `app/chamados/services/declaracao_texto.py:403`, `709`. Chegam pelo cartório, triagem de batida, API e comandos retroativos (`app/ponto/services/cartorio.py:1171`, `app/ponto/services/triagem_batida.py:747`, `app/api/views.py:757`, `app/ponto/management/commands/marcar_foto_ausente_retro.py:96`). Conversa tem porta própria (`app/chamados/models.py:3443`).
- Medição informada de 58 perguntas, três colaboradores, dias distintos [nao verificado]. Consultar perguntas datadas com o juiz C20 em lote, cruzar a emissão registrada em `LogAuditoria` com o fechamento da tranca, contar colaboradores e pares colaborador/dia distintos (`app/chamados/juizes.py:1126`, `1198`, `app/chamados/models.py:3693`, `app/core/models.py:307`). Histórico integral das trancas, efeito financeiro e exportações atingidas [nao verificado].
- Cura estrutural na porta de nascimento, sob trava, antes da inserção, preservando as leis do toque humano e do acervo (`app/docs/LEIS.md:94`, `124`, `app/docs/CORTES.md:578`). Estimativa mínima de dois arquivos, modelo e selo, sujeita ao censo exigido dos emissores. O anexo manda registrar e aguardar o censo.

**DIAPAGO-ABONADOS-ACEITA-NULO — SIM.** Campo não nulo com default zero (`app/ponto/models.py:354`). Lavratura inicializa campos em zero e coage valores ausentes a zero (`app/ponto/services/dia_pago.py:191`, `319`). O retrato da exportada também coage (`app/ponto/services/dia_pago.py:509`, `514`).

- Porta de recálculo autenticada (`app/ponto/views.py:1251`, `1278`), comando `lavrar_dias_pagos` (`app/ponto/management/commands/lavrar_dias_pagos.py:108`) e escritor acionado pelo fechamento (`app/ponto/services/fechamento.py:1461`). O mensal calcula abono antes da lavra (`1333`), e o export lê o mensal (`app/folha/export.py:1254`). Existe soma genérica dos dias pagos (`app/ponto/services/dia_pago.py:583`), consumida pelo contador da porta (`app/folha/porta_export.py:451`, `514`). Efeito monetário efetivo [nao verificado].
- Dado raspado de um colaborador, cinco dias, zero leitor somando. Consultar `DiaPago` diário, versão motor e `minutos_abonados=0`, cruzar com `grade_da_celula` e sua indicação de ausência de célula ou ata vazia, executar `por_dia_da_grade` para distinguir ausência de resposta de zero apurado, contar pares e colaboradores distintos (`app/escala/services/leitor_celula.py:487`, `514`, `547`, `app/ponto/services/dia_pago.py:421`). A marca literal `sem_ata` como campo de DiaPago [nao verificado].
- Cura necessita modelo, migration, lavratura, entrada do fechamento se necessária e leitores/guarda, incluindo `folha/porta_export.py`. Estimativa de pelo menos quatro arquivos e leitores censados. L-095 e L-092 (`app/docs/LEIS.md:115`, `127`). Depende de JUSTIFICATIVA-PAGA-O-PERIODO conforme anexo e `app/docs/CORTES.md:629`. Não abrir agora.

## 20/12 05:43 · sessao c5b30c6fa697 · - · - · origem=Ronald (tmux)

**LASTRO-SALDO-BORDAS**

A consulta de referência é `recusas_de_faixa(pares)`, que encontra recusas por colaborador/dia em lote e preserva o motivo original. Aplicá-la aos universos de cada leitor, agrupando colaboradores distintos e dias por competência. Quantidades reais [nao verificado]. `app/ponto/precedencia.py:309-330`.

| Borda | Existe | Alcance e cura estimada |
|---|---|---|
| Espelho API | [nao verificado] | GET autenticado do próprio colaborador. O espelho já publica recusa em `palavra_dia`, copiada pela API. Alcance fora da janela do espelho [nao verificado]. `app/api/views.py:1307-1336,1371-1374,1566-1568`; `app/ponto/services/espelho.py:326-327`. |
| Feriado | Sim | `espurios(universo())`, cruza dia do chamado com juiz. Recebe eventos e comando; encerra chamados. Tratar recusa no serviço, 1 arquivo + teste. Impacto financeiro [nao verificado]. `app/chamados/services/feriado_reavaliar.py:15-41,44-61,64-89`; `app/ponto/management/commands/reavaliar_ausencias_feriado.py:38-39`. |
| Detectar ausências | Sim | Cron de cinco minutos; juiz estrito no funil de cobrança. Medir candidatos reais à emissão. Tratar no funil, 1 arquivo + teste. `app/config/crons.py:399`; `app/ponto/management/commands/detectar_ausencias.py:623-625`. |
| Abriu e não bateu | Sim | Cron de log, candidatos `mudos`/`recusados`; chamada estrita. Medir candidatos de `com_nomes`, por dia. Serviço + teste. `app/config/crons.py:317`; `app/ponto/services/abriu_nao_bateu.py:94-124`. |
| Faltas de hoje | Sim | Comando `faltas_de_hoje_sem_cobranca`, candidatos após exclusão de batidas e coberturas. Serviço + teste. `app/ponto/services/faltas_de_hoje.py:57-70`; `app/ponto/management/commands/faltas_de_hoje_sem_cobranca.py:15-16`. |
| Deslogados | Sim | `apurar`, dias da lâmpada após cobertura. Serviço + teste. `app/ponto/services/deslogados.py:125-126,163-168`. |
| Sem furo | Sim | `dias_com_furo`, com comando `colabs_sem_furo`. Medir pares da janela examinada. Serviço + teste. `app/folha/services/sem_furo.py:16-36`; `app/folha/management/commands/colabs_sem_furo.py:12-13`. |
| Mensageria | Sim | `grade_do_posto` já captura recusa no buraco e na célula, mas a API só devolve contagens e pares. Medir buracos com campo `recusa`. API + teste. `app/escala/services/semana_do_posto.py:153-160`; `app/api/views_mensageria.py:2136-2154`. |

A validação na origem deve impedir tipos sem faixa e o aviso nomeado atende ao dado histórico. A exceção é lançada pelo juiz em `app/ponto/precedencia.py:104-110,447-465`. Condição para construtor é medição prévia. `CLAUDE.md:233-238`.

**LASTRO-SALDO-CARTA-DE-TROCA**

Sim para cobertura da carta. `_pelo_efeito` filtra apenas pelo status aprovado ou não rejeitado, conforme finalidade. `cobertura_ausencia_periodo` continua expandindo a carta como ausência. A precedência já exclui a carta como fato vencedor, e a porta de troca altera o par de células atomicamente. `app/ponto/turnos.py:2599-2608,2888-2920`; `app/ponto/precedencia.py:450-454`; `app/ponto/portas/celula.py:815`.

Medir a saída de `cobertura_ausencia_periodo` para folha e cobrança com valor `tipo=troca_de_plantao`, cruzando o juiz `fatos_do_dia`, por dia/colaborador/competência. A relevância monetária depende também do catálogo de tipos pagos. `app/ponto/services/fechamento.py:931`. Dinheiro, diária de troca e número de casos [nao verificado]. Cura estimada em `turnos.py` e testes, com consumidor financeiro adicional condicionado à prova.

**LENVIVOS-SOBRAS-ESMERIL**

- **(2) Parcialmente curado.** Teste garante chamado vivo e presença do nome `CSF_SEM_LAVRA`. Quantidade exata e ausência explícita do contador de retratação ainda não são assertadas. Um arquivo de teste. `app/ponto/tests/test_lenvivos_retratador_le_a_lavra.py:134-140`.
- **(3) Sim.** O placar conta o impedimento, mas `--alarme` só exige zero de `FURO_SEM_COBRANCA` e `COBRANCA_SEM_FURO`. Cron executa às 07:31 e verifica às 08:11/08:20. Medir o retorno de `pode_executar_csf(..., motivos=True)` para chamados vivos por célula, contar dias e colaboradores. Corrigir alarme na origem, comando + teste. `app/ponto/management/commands/supra_juiz.py:234-249`; `app/ponto/supra_juiz.py:647-664,777-788`; `app/config/crons.py:648-655`.
- **(4) [nao verificado].** As referências históricas mudaram. `app/folha/export.py:1147` contém `competencia_he`; `:1228` contém comentário de denominador; `app/chamados/reconciliador.py:839` seleciona perguntas e `:849` consulta `pergunta_viva`. Identidade dos leitores históricos e medida de alcance [nao verificado].
- **(5) Sim.** O comando restringe colaboradores ativos por `Exists` de batidas apuráveis no período expandido, pula contagem vazia antes de ler a grade. Medir ativos excluídos pelo `Exists`, com chamados vivos, `dia_do_fato` e `pode_executar_csf` para localizar dias omitidos. Origem no universo do comando, 1 arquivo + teste. `app/ponto/management/commands/supra_juiz.py:81-126,172,214-234`; `app/ponto/supra_juiz.py:777-788`. Dinheiro [nao verificado].

Aplica-se L-061, consumidor lê a lâmpada. `app/docs/LEIS.md:97`. ESMERIL-V2 segue parado, `app/docs/CORTES.md:829`, pré-requisito da linha.

## 20/12 05:43 · sessao 1ff303f7e463 · - · - · origem=Ronald (tmux)

### HJ-073 — Decidir × perfil supervisor

**Existe hoje: sim.** O painel calcula a fila sem receber o usuário e particiona os chamados vivos. A pílula Decidir exibe esse total, enquanto o fio exige permissão por departamento para disponibilizar o formulário. O POST reafirma o veto. `app/chamados/services/painel.py:198-232`, `app/chamados/utils.py:32-72`, `app/templates/chamados/partials/modal_fio.html:692-725`, `app/chamados/services/fio.py:982-996`.

- **Alcance.** Gestores e staff chegam por `app/chamados/urls.py:10,25` e `app/chamados/views.py:27,38-41,756-774`. O anexo informa 29/161 chamados, 23 colaboradores e cinco supervisores sujeitos ao veto, além de 252 chamados sem dia do fato excluídos da medida [nao verificado]. Impacto financeiro efetivo [nao verificado].
- **Medida.** Usar `particionar_verbos(qs_vivos(), agora=T)`, intersectar Decidir com `qs_na_fila(agora=T)`, cruzar cada chamado com `pode_agir_chamado(supervisor,chamado)` e `pode_mover_chamado_no_fio`. Obter o dia com `dias_do_fato` e delimitar a competência com `janela_atual`. Contar chamados, colaboradores e pares distintos colaborador/dia por causa e perfil. `app/chamados/services/verbos.py:30-62`, `app/chamados/services/painel.py:158-190`, `app/chamados/services/fio.py:400-445`, `app/chamados/juizes.py:177-220`, `app/ponto/janelas.py:72-75`.
- **Origem.** Mostrar o departamento responsável já no painel e fazer a contagem corresponder aos atos disponíveis ao perfil. O aviso de restrição já existe no fio. `app/chamados/utils.py:75-83`, `app/templates/chamados/partials/modal_fio.html:721-725`, L-120 `app/docs/LEIS.md:143`.
- **Cura estimada.** 3–5 arquivos entre `services/painel.py`, `views.py`, `services/fio.py`, `painel_gestao.html` e `_lista_resumo.html`. Pré-requisitos expressos no anexo são censo e F0.

### HJ-058-MEDIA-AUSENCIAS

**Origem do passivo: [nao verificado]. Lacuna atual de validação: sim.** `tipo_real_documento` reconhece PDF, JPEG, PNG e HEIC. `normalizar_nome_documento` devolve o arquivo desconhecido inalterado. A criação exclui `documento` do `full_clean`, e o anexo e a reabertura gravam o arquivo sem validar seu conteúdo. `app/ponto/services/ausencia.py:861-901,635-680,1192-1215,1527-1550`.

- **Portas.** PWA do colaborador e lançamento/anexo do DP em `app/ponto/urls.py:57,66,73`, `app/ponto/views.py:2146-2168,2479-2481,2515-2516,2616-2642`. API em `app/api/urls.py:82-83`, `app/api/views.py:1746-1760,1791-1798,3023-3075`.
- **Dinheiro.** A presença do arquivo basta para passar à decisão. A folha considera ausências aprovadas. Um comprovante inválido pode, portanto, anteceder uma decisão financeira, mas dano efetivo ou competência exportada afetada [nao verificado]. `app/ponto/services/ausencia.py:1087-1105,1192-1215`, `app/ponto/turnos.py:2599-2608`.
- **Medida.** Inventariar os arquivos de `MEDIA_ROOT/ausencias`, por tamanho e `tipo_real_documento`, associando os caminhos a `Ausencia.documento` e `documento_referencia`. Separar órfãos e cruzar os associados com `ausencias_do_periodo` por competência, para folha e cobrança, contando colaboradores e dias distintos. Consultar autoria, origem e trilha para atribuir produtor. `app/config/settings/base.py:102-103`, `app/ponto/models.py:782-808`, `app/ponto/turnos.py:2611-2623`, `app/ponto/services/ausencia.py:732-740,1210-1212`, `app/core/models.py:295-307`.
- **Origem.** Após o censo e a definição dos formatos admissíveis, concentrar a validação na gravação central e devolver aviso inteligível pelos chamadores. O isolamento do storage de CI e a limpeza dos arquivos de INSERT recusado já existem. `app/config/settings/ci.py:22-26`, `app/ponto/services/ausencia.py:315-354,688-724,746-750`. L-009 proíbe apagar arquivos usados em produção, `app/docs/LEIS.md:67`. Trava na origem, `CLAUDE.md:175-178`.
- **Cura estimada.** Três arquivos, `app/ponto/services/ausencia.py`, `app/ponto/views.py` e `app/api/views.py`. Pré-requisito é o censo de origem expresso no anexo.

| Linha | Existe hoje | Alcance a medir | Arquivos estimados | Pré-requisito |
|---|---|---|---|---|
| HJ-073 | Sim | Chamados × perfil sem ato, colaboradores/dias | 3–5 | Censo e F0 |
| HJ-058-MEDIA-AUSENCIAS | Sim, lacuna de validação. Origem [nao verificado] | Arquivos associados, órfãos, colaboradores/dias | 3 | Censo de origem |

Nenhuma das duas está liberada para construção independente pelos pré-requisitos expressos no anexo.

## 20/12 05:43 · sessao b6db14d589a2 · - · - · origem=Ronald (tmux)

- **HJ-066 — sim.** Férias e Benefícios continuam nos dois templates, `app/templates/core/dashboard_colaborador.html:154-175` e `app/templates/core/dashboard_colaborador_v2.html:104-113`. A dashboard V2 é a selecionada pela porta atual `/`, e a URL legada redireciona para ela (`app/core/views.py:269-270`, `app/core/urls.py:17-18`). Medir colaboradores autenticados que efetivamente alcançam o ramo sem `ver_dashboard_gestao` e os cards renderizados. Acessos por dia [nao verificado]. Cura em dois templates, somente apresentação, sem pré-requisito técnico nomeado.
- **HJ-068 — sim.** `app/chamados/services/fio.py:448-470` reúne todos os chamados. `app/templates/chamados/partials/modal_fio.html:69-76` os apresenta juntos, inclusive resolvidos. O contador completo já lê `qs_na_fila` (`app/chamados/views.py:929-932`), mas a lista é diferente e o contexto parcial não fornece esse contador (`app/chamados/services/fio.py:706-753`). A porta `/chamados/modal/<id>/` atende staff, DP/RH, gestor e admin TI (`app/chamados/urls.py:42`, `app/chamados/views.py:27-41,907-918`). Censo pela função atual `montar_chamados_fio`, comparando com `qs_na_fila` e `particionar_verbos` (`app/chamados/services/painel.py:188-190`, `app/chamados/services/verbos.py:30-62`), agrupando diferenças por colaborador e dia com `dias_do_fato` (`app/chamados/services/juizes_do_dia.py:86-92`). Cura estimada em três arquivos: `services/fio.py`, `views.py` e `partials/modal_fio.html`. Efeito financeiro indireto [nao verificado]. Sem pré-requisito nomeado.
- **HJ-071-NO-APP-NATIVO — sim.** A fonte agora entrega o horário da declaração (`app/ponto/services/espelho.py:322-337`), mas a API descarta os campos de período nas duas montagens do dia (`app/api/views.py:1366-1379,1497-1505,1559-1567`). GET autenticado do colaborador (`app/api/urls.py:81`, `app/api/views.py:1307-1314`). Censo com `_espelho_do_mes` (`app/api/views.py:1295-1304`), contando colaboradores e dias distintos cujo período da declaração é preenchido no espelho e ausente no JSON. Cura de servidor em `app/api/views.py`, leitor nativo [nao verificado]. Pré-requisito HJ-071 registrado como fechado (`app/docs/BACKLOG.md:3452`). Repasse de informação, sem mudança de cálculo.

Aplicam-se origem e testemunha sem derivação própria, medição pela função real e escopo literal (`CLAUDE.md:11-16,28-31`, `app/docs/LEIS.md:60`). Nenhuma dessas curas exige validação cadastral.

## 20/12 05:43 · sessao eb8baa027813 · - · - · origem=Ronald (tmux)

A4-PUSH-FILA-DO-VERIF-PB2 e A4-HISTORICO-FILA-DO-OPUS permanecem com os defeitos de código descritos. Evidências, portas, consultas propostas e arquivos de cura enviados ao coordenador. [nao verificado]

- Reenvio API: defeito existente, alcance medido zero no dado fornecido. Não admite obra pela regra de entrada. `app/api/views.py:1819-1827`, `app/ponto/services/ausencia.py:1556-1558`, `CLAUDE.md:233-238`.
- Outros itens: medir antes da admissão. Priorizar a correção conjunta das frases de espera e a duplicidade de push, com selo que altere o mapa `ESPERA`. `app/ponto/views.py:2695-2706`, `app/ponto/services/ausencia.py:986-989`, `app/ponto/tests/test_push_diz_a_espera.py:21-71`.
- Dinheiro efetivamente alterado ou competência exportada atingida: [nao verificado].

## 20/12 05:43 · sessao 864c4f5ecf0f · - · - · origem=Ronald (tmux)

PREVISTO-FILA-DO-OPUS mantém os riscos dos itens 1–3 e as pendências dos itens 4, 6–8. O custo do item 5 permanece [nao verificado], embora exista medidor em `app/scripts/medir_custo_frota_razao.py:18-64`.

| Item | Existe hoje | Alcance a medir | Arquivos estimados | Pré-requisito |
|---|---|---|---|---|
| 1 | Sim, `app/ponto/services/fechamento.py:2019-2031,2053,2069-2081` | Edições concorrentes com entrega ou transferência | 3–5 [nao verificado] | Caso real, `app/docs/CORTES.md:803` |
| 2 | Sim, `app/ponto/services/fechamento.py:1633-1687,1803-1823` | Atos sobre mensais e períodos de competências guardadas | 2–3 [nao verificado] | Caso real, `app/docs/CORTES.md:803` |
| 3 | Sim, `app/ponto/services/fechamento.py:2073-2081` | Carimbos preservados durante guarda e após sua saída | 2–3 [nao verificado] | Saída da guarda, `app/ponto/services/fechamento.py:37-44` |
| 4 | Sim, lacuna de teste, `app/ponto/tests/test_previsto_zerado_sem_guarda.py:229-266,287-305` | Cobertura de falha do UPDATE de previsto | 1 | Nenhum nomeado [nao verificado] |
| 5 | [nao verificado] | Milissegundos por colaborador da frota, `app/scripts/medir_custo_frota_razao.py:52-64` | 0 para medir | Medição [nao verificado] |
| 6 | Sim, `app/ponto/portas/celula.py:118-132` e `app/ponto/services/fechamento.py:2073` | Divergência por empresa atual e custo da pergunta duplicada | 2 [nao verificado] | Nenhum nomeado [nao verificado] |
| 7 | Sim, `app/ponto/tests/test_previsto_zerado_sem_guarda.py:44-46` | Fixture de teste | 1 | Nenhum nomeado [nao verificado] |
| 8 | Sim, `app/folha/export.py:1216-1225` | Comentário desatualizado | 1 | Nenhum nomeado [nao verificado] |

A prioridade proposta é o item 4, seguido da medição do item 6 e do aviso do item 3 se houver divergência comprovada, depois os itens 7 e 8. O item 5 já admite medição sem construção. Os itens 1 e 2 dependem expressamente de caso real medido. (`CLAUDE.md:22-30,233-238`, `app/docs/CORTES.md:803`).

## 20/12 05:43 · sessao 03ed2b63483c · - · - · origem=Ronald (tmux)

BO-ROTULO-FILA-DO-LAUDO-J1 — confirmado nos sete itens, com ressalvas quanto ao caráter intencional dos itens 5 e 6.

| Item | Existe hoje | Alcance a medir | Arquivos estimados | Pré-requisito |
|---|---|---|---|---|
| 1 | Sim, campo sem leitor identificado (`cadastro_realidade.py:928`) | Vínculos retornados por `_vinculos` | 1 | Nenhum nomeado |
| 2 | Sim, falha potencial (`cadastro_realidade.py:1106,1137`) | Lavras inválidas e população da lista | 2–3 | Nenhum nomeado |
| 3 | Sim (`retrato_folha.py:585,607`) | Datas publicadas em linhas sem aviso cadastral | 1–2 | Nenhum nomeado | [nao verificado]
| 4 | Sim (`cadastro_realidade.py:1314–1325,1342–1347`) | Pares colaborador/data com A11 e C11/C14 | 1–2 | Nenhum nomeado |
| 5 | Sim, comportamento deliberado (`cadastro_realidade.py:1220–1232`) | Lavras sem identidade ou mês medido | 2 | Decisão sobre representação do legado |
| 6 | Sim, comportamento deliberado (`lavrar_retrato_folha.py:65–79`) | Retratos desatualizados | 2–3 | Decisão sobre frescor |
| 7 | Sim (`cadastro_realidade.py:681–694`, `retrato_folha.py:1121–1127`) | Avisos ainda gravados após a regularização da folga | 2–3 | Mesma decisão do item 6 |

Os detalhes e as citações das portas, dos juízes, da medição e das curas foram enviados ao agente principal. Números de produção [não verificado].

## 20/12 05:42 · sessao 32741926ee9e · - · - · origem=Ronald (tmux)

A árvore real contém a main anterior ao diff. O serviço recusa qualquer `tipo_dia` diferente de `trabalho`, inclusive folga (`app/ponto/services/veredito_celula.py:349,400-401`).

| Achado | Main | Candidata | Destino |
|---|---|---|---|
| B3 | A divergência estrutural entre foto de folga e célula editada já existe. | O clique passa a corrigir tipos na folga que a tela apresenta como trabalho. | Bloqueia pela regressão e pela promessa exigida no aval. |
| B4 | A tela conta somente marcas reclamadas por turnos. | Esse universo passa a comandar a nova oferta por paridade, enquanto o clique conta todas as marcas apuráveis atribuídas ao dia. | Bloqueia pelo contraexemplo produzido pelas portas existentes. |
| B5 | O lote promete horário da escala e recusa folgas. | O mesmo botão agora pode inverter tipos nas folgas selecionáveis. | Bloqueia pela promessa incorreta introduzida pela ampliação do serviço. |

B3 tem produtor na edição humana do feriado (`app/ponto/views.py:3647-3658`, `app/ponto/portas/celula.py:736-756`) e na declaração anterior de folga (`app/escala/folgas.py:350-360`). O overlay conserva a foto válida (`app/escala/utils.py:1244-1253,1992`). A candidata acrescenta veto próprio na tela, mas aceita a classificação da grade no clique (`x_2`, `app/colaboradores/services/calendario.py:797-801`, `app/ponto/services/veredito_celula.py:461-469`).

B4 tem produtor no Resolver de trabalho, que materializa intervalos manuais (`app/ponto/services/veredito_celula.py:448,490-491`), na retração humana (`app/ponto/views.py:3450-3457`) e na alteração de folga (`app/escala/folgas.py:399`). O pareador descarta intervalo sem turno aberto e materializa saídas órfãs (`app/ponto/turnos.py:1378-1383,1501-1502`). O mapa por PK conserva marcas sem reclamante (`app/ponto/turnos.py:3027-3054,3105-3113`). A carga já disponibiliza essa autoridade com corte temporal (`app/ponto/turnos.py:3380-3383`).

B5 alcança tanto o calendário quanto o drawer (`app/templates/colaboradores/calendario_partial.html:73`, `app/templates/colaboradores/partials/_drawer_diagnostico.html:38`). Ambos usam o mesmo botão coletivo (`app/templates/ponto/partials/_veredito_lote_barra.html:10`) e a mesma porta por dia (`app/ponto/views.py:3564-3572`).

Os três achados satisfazem o critério de bloqueio do `CLAUDE.md:163-167`. A resposta escrita exige autoridade única para tela e clique, sem recomposição paralela (`app/docs/LEIS.md:60,124`, `app/docs/LEIS-UI.md:23-25`).

Incidência e impacto financeiro em produção [nao verificado]. O corte do laço exige essa medida pela função real antes da decisão definitiva de redução por impacto inferior a dez colaboradores (`app/docs/CORTES.md:744`).

## 20/12 05:42 · sessao cd914fff6fa2 · - · - · origem=Ronald (tmux)

## B1 — ordem das travas

**Bloqueia.** Na base, o Resolver toma Colaborador primeiro e recusa `tipo_dia='folga'`. O diff acrescenta Empresa antes de Colaborador para qualquer `trabalhou`, inclusive dia de trabalho. O ciclo específico com o Resolver nasce do diff. A ordem inversa da declaração de folga já existe na base. `app/ponto/services/veredito_celula.py:367,398`; x_3, hunk `-364/+418`.

A cadeia é de produção:

- Validação aceita folga sob trava do colaborador. `app/chamados/services/validacao.py:589-597,800`.
- Declaração chama `lancar_folga`. `app/ponto/services/declarar_dia.py:179-194`.
- A porta relavra células até hoje. `app/escala/folgas.py:306-311,349-360`.
- Existindo cobrança viva no intervalo, a regeneração tenta adquirir Empresa. `app/ponto/portas/celula.py:270-280`.

A classe já pode ocorrer na base contra a revisão de pares, que toma Empresa → Colaborador → Batida. `app/ponto/services/par_relampago_na_lista.py:172-186,405`; `app/ponto/views.py:3478-3494`.

A regressão e o bug demonstrado no caminho da fatia bloqueiam pelo PRINCIPIO. `CLAUDE.md:163-167`. Ocorrência efetiva de deadlock [nao verificado].

## B2 — aprovação e trancamento concorrentes

**Bloqueia.** A classe é preexistente. `flip_tipo` consulta F6 antes de `anotar`, e o Resolver de trabalho da base já utiliza essa porta. A aplicação do mesmo caminho à folga nasce do diff. `app/ponto/services/flip_batida.py:41-54`; `app/ponto/services/veredito_celula.py:478-488`.

As aprovações individual e em lote, assim como `trancar_periodo`, escrevem sem compartilhar as duas travas. São alcançadas por portas HTTP. `app/ponto/services/fechamento.py:1633-1671,1771-1796`; `app/ponto/urls.py:32-33`; `app/ponto/views.py:1388-1393,1541`.

A leitura avulsa também não serializa a aprovação, pois usa `somente_leitura=True`, enquanto as travas do fechamento estão condicionadas a `grava`. `app/ponto/services/fechamento.py:2178-2187,1105-1139`.

O risco alcança diretamente a nova escrita. Portanto, aplica-se a LEI-AKITA 6 e o PRINCIPIO. `CLAUDE.md:163-167`. Valor financeiro efetivamente alterado [nao verificado].

## Entradas do Resolver

| Entrada | Ordem |
|---|---|
| Avulso/lote `trabalhou` | Empresa → Colaborador → Batida na candidata. `app/ponto/views.py:3514-3519,3564-3572`; x_3, hunk `-364/+418`. |
| `faltou` e `justificado` | Colaborador, depois ausência. A porta de ausência evita adquirir Empresa depois do dono, e o cartório adia a lavra correspondente. `app/ponto/services/veredito_celula.py:367,499-511`; `app/ponto/services/ausencia.py:84-94`; `app/ponto/services/cartorio.py:2430-2455`. |
| Declaração interna de falta | Chama exclusivamente `faltou`. `app/ponto/services/declarar_dia.py:213-219`. |
| Declaração interna de folga | Colaborador → possível Empresa, depois fechamento do fio. `app/ponto/services/declarar_dia.py:179-211`; `app/ponto/portas/celula.py:270-280`. |
| F1a, no mesmo POST | Colaborador primeiro. A validação de hora delimita o ato e exclui o escape de folga. `app/ponto/views.py:3536-3555`; `app/ponto/services/veredito_celula.py:249-346`; `app/chamados/services/validacao.py:196-204,790-800`. |

A autoridade existente documenta Empresa antes do dono e permite conferir a ordem registrada. `app/folha/export.py:599-665`. A ordem interna do fio é Colaborador → Disputa → Chamado → Pergunta. `app/chamados/models.py:3230-3308`.

Continuar exige curar a inversão nas portas de declaração e regeneração, além de sincronizar a aprovação individual, em lote e a tranca antes da leitura decisória e escrita. Reduzir para clique avulso mantém os dois riscos. `app/ponto/portas/celula.py:270-280`; `app/ponto/services/fechamento.py:1633-1671,1771-1796`; `app/ponto/views.py:3564-3572`.

## Lei do laço

`app/docs/CORTES.md:744` exige medir colaboradores e minutos por competência antes da decisão. Menos de dez colaboradores e nenhuma exportada errada determinam saída em lista ao DP ou aviso. O dado fornecido identifica um golden, mas não mede o universo ou impacto [nao verificado].

O corte posterior de `app/docs/CORTES.md:854-859` acrescenta a verificação de dependência de juiz em obra viva. O novo desenho consome o juiz do dia da batida e as autoridades de competência. As respectivas obras ainda estão vivas em `app/docs/BACKLOG.md:1929,2546`. Isso sustenta redesenhar em coordenação com suas obras donas, condicionado à medida exigida pelo corte anterior.

A lei L-113 permite recálculo genérico fora da guarda e preserva TXT anterior e aviso ao DP. O escopo desta obra continua submetido à PARADA 2 quanto à escrita em exportada. `app/docs/LEIS.md:160-161`; `CLAUDE.md:189-192`.

Consultas de leitura pendentes:

- B1 — cruzar `chamados_que_falam_de_batida(colab, somente_vivos=True)` com o intervalo de regeneração. `app/ponto/services/cartorio.py:133-155`; `app/escala/folgas.py:306-311`. `pg_stat_database.deadlocks` informa quantidade agregada, sem identificar os atos históricos [nao verificado].
- B2 — consultar `FechamentoMensal` aberto, `fechamento_lido`, `classificar_export` e C20 para os candidatos obtidos pelo mapa real de batidas. `app/ponto/services/fechamento.py:2178-2187`; `app/folha/export.py:879`; `app/chamados/juizes.py:1092`; `app/ponto/turnos.py:3027-3054`. O interleaving histórico requer log ou observação concorrente [nao verificado].

## 20/12 05:42 · sessao 5e47ce5b7b9c · - · - · origem=Ronald (tmux)

A lei sustenta redesenhar a candidata, com medição de impacto antes de autorizar nova construção. O corte posterior manda reduzir a lista ao DP se a medição comprovar menos de 10 colaboradores e nenhum dinheiro exportado incorreto. Esse limiar está [nao verificado] nos anexos. `app/docs/CORTES.md:744`, `CLAUDE.md:214-229`.

- Os bloqueios se julgam individualmente. Regressão introduzida, bug reproduzível por porta de produção e entrega obrigatória descumprida bloqueiam mesmo sem incidente consumado em produção. `CLAUDE.md:162-171`.
- A divergência do universo precisa consumir `dia_das_batidas`, autoridade cuja unificação possui obra viva. Deve-se conferir a absorção dessa dependência pela DIA-DA-BATIDA-JUIZ-UNICO antes de abrir nova construção. `app/docs/CORTES.md:778-783`, `:843`, `:854-859`.
- O pedido original está registrado em `app/docs/BACKLOG.md:1159`. O aval original também explicita batidas não retratadas e não intocáveis, RED e idempotência em `app/docs/PROMPTS.md:1666`.
- Guardas de competência precisam considerar a alteração da L-092 pela L-113. A lei distingue gravado protegido, recálculo fora da guarda, preservação da fotografia TXT e aviso ao DP. Não sustenta indistintamente novas recusas de negócio em toda competência entregue. `app/docs/LEIS.md:127`, `:160-161`, `app/docs/CORTES.md:726`.
- O veto local sobre `CelulaDia.trabalha` e os universos divergentes violam a autoridade única e a coerência entre consumidores. `app/docs/LEIS.md:60`, `:97`, `:124`. A lei distingue ainda folga lançada pelo admin, que pertence à pessoa e sobrevive à troca de vínculo. `app/docs/CORTES.md:575`.

A decisão de redesenho deriva das leis existentes L-001, L-002 e L-099, com o próximo passo condicionado pela medida exigida em `app/docs/CORTES.md:744`. Não há lacuna de lei demonstrada.

## 20/12 05:37 · sessao 4a292fcfd01a · FOLGA-TRABALHADA-RESOLVE · verificador · origem=Code

RESUMO: bloqueia 5 | fila 8 | proximo: corrigir ordem das travas, guardas concorrentes, universo das batidas e promessa da tela | onde: app/ponto/services/veredito_celula.py:349

## BLOQUEIA

### B1. A nova ordem das travas encontra um caminho de produção na ordem inversa

O Resolver `trabalhou` agora toma Empresa → Colaborador. Existe um caminho que toma Colaborador → Empresa ao declarar folga. `app/ponto/services/veredito_celula.py:421-425`, `app/ponto/services/declarar_dia.py:188-192`

A cadeia é:

1. Aceitar a resposta de folga toma a trava do colaborador. `app/chamados/services/validacao.py:589-597`
2. `_escrever_folga` chama `lancar_folga`. `app/ponto/services/declarar_dia.py:179-194`
3. `lancar_folga` chama `relavrar_celulas_da_foto`, que alcança `regenerar_celulas_vinculo`. `app/escala/folgas.py:358-360`, `:306-310`, `app/ponto/management/commands/gerar_celulas.py:13`
4. Havendo cobrança viva no intervalo, a regeneração tenta adquirir Empresa. `app/ponto/portas/celula.py:270-280`

**Contraexemplo:** aceitar uma declaração de folga de um colaborador com outra cobrança viva no intervalo regenerado, simultaneamente ao Resolver desse colaborador. O primeiro ato segura Colaborador e espera Empresa. O segundo segura Empresa e espera Colaborador. `app/escala/folgas.py:306-310`, `app/ponto/portas/celula.py:270-280`, `app/ponto/services/veredito_celula.py:421-425`

O ciclo de dependências está demonstrado pelo código. Ocorrência efetiva do deadlock no banco de produção [nao verificado].

### B2. Aprovação e trancamento ainda podem vencer a guarda durante o ato

A guarda F6 consulta o fechamento individual, e o flip volta a consultá-lo antes de escrever. A aprovação avulsa e a aprovação em lote escrevem o fechamento sem adquirir as mesmas travas do Resolver. `app/ponto/janelas.py:95-107`, `app/ponto/services/flip_batida.py:46-59`, `app/ponto/services/fechamento.py:1633-1671`

**Contraexemplo:** folga com duas saídas órfãs `S,S`, fechamento aberto e colaborador elegível à aprovação. Entre a consulta F6 do último flip e `anotar`, o DP aprova a competência. O Resolver prossegue com a inversão, apesar de o fechamento agora estar aprovado. A conferência final compara somente o mapa das batidas. `app/ponto/turnos.py:1501-1502`, `app/ponto/views.py:1484-1535`, `app/ponto/services/flip_batida.py:48-59`, `app/ponto/services/veredito_celula.py:398`

A aprovação integral também chama `trancar_periodo`, cujo escritor cria ou atualiza a tranca sem adquirir Empresa e Colaborador. A janela concorrente alcança C20. `app/ponto/views.py:1385-1390`, `app/ponto/services/fechamento.py:1771-1796`

### B3. A promessa continua divergindo da grade quando existe FolgaDia

A grade viva pode devolver `folga` mesmo com `CelulaDia.trabalha=True`. O overlay de folga lançada escreve esse tipo depois da montagem da grade. A tela acrescenta um veto próprio quando a célula diz trabalho. `app/escala/utils.py:1992`, `:1248-1253`, `app/colaboradores/services/calendario.py:795-800`

**Contraexemplo:** feriado com uma `FolgaDia` válida, posteriormente transformado em dia de trabalho pela porta de edição do feriado.

- A porta admite editar a célula de folga e escreve `trabalha=True`. `app/colaboradores/services/calendario.py:899-901`, `app/ponto/views.py:3647-3658`, `app/ponto/portas/celula.py:749-756`
- A foto de folga continua elegível ao overlay da grade. `app/escala/utils.py:1244-1253`
- Com quatro batidas `E,S,S,E`, a tela calcula `folga_com_batidas=False`. `app/colaboradores/services/calendario.py:797-801`
- O clique recebe `dd0.tipo_dia='folga'` e corrige os tipos pela ordem. `app/ponto/services/veredito_celula.py:461-469`

A condição adicional sobre `celula.trabalha` cria uma segunda resposta para a pergunta que D4 pretendia unificar.

### B4. A tela e o Resolver contam universos diferentes

A tela reúne as batidas pertencentes aos turnos apresentados. O Resolver também inclui as batidas apuráveis que nenhum turno reivindicou, atribuindo-lhes o dia civil. `app/colaboradores/services/calendario.py:441-444`, `:748`, `app/ponto/turnos.py:3027-3054`, `:3105-3113`

**Contraexemplo:** dia de folga com as seguintes marcas:

| Hora | Tipo | Particularidade |
|---|---|---|
| 07h | E | Intervalo manual |
| 10h | S | App |
| 17h | S | App |

Sem turno aberto às 07h, o pareador deixa a primeira marca sem reclamante. As duas saídas aparecem como órfãs. A tela conta duas marcas fora da ordem e pode oferecer o Resolver como último recurso. A porta conta três e recusa por ímpar. `app/ponto/turnos.py:1378-1383`, `:1501-1502`, `app/colaboradores/services/calendario.py:104-108`, `:797-801`, `app/ponto/services/veredito_celula.py:359-365`

Há produtores de intervalo manual no Resolver de trabalho, de retração humana e de mudança de trabalho para folga. Portanto, o estado pode ser construído por portas existentes. `app/ponto/services/veredito_celula.py:522`, `:564-565`, `app/ponto/views.py:3448-3457`, `app/ponto/portas/celula.py:749-756`

Incidência desse conjunto exato em produção [nao verificado].

### B5. O lote oferece uma promessa incorreta para as novas folgas selecionáveis

A tabela mantém o checkbox também nas folgas que passaram a oferecer Resolver. O botão coletivo continua dizendo **“Trabalharam no horário da escala”**. `app/templates/colaboradores/partials/_calendario_grade.html:155-158`, `app/templates/ponto/partials/_veredito_lote_barra.html:10`

**Contraexemplo:** selecionar uma folga com quatro batidas `E,S,S,E` e um dia previsto incompleto. O mesmo botão materializa marcos no trabalho e inverte tipos na folga, conforme a natureza que o serviço encontra. `app/ponto/views.py:3564-3572`, `app/ponto/services/veredito_celula.py:461-573`

A promessa avulsa recebeu a mudança. A promessa coletiva ficou incorreta após a ampliação do universo selecionável.

## 1. Escritores e leitores

| Campo ou função | Escritor e consumidores |
|---|---|
| `Batida.tipo` | Nasce em `registrar_batida`, inclusive pelo aplicativo. A obra usa `flip_tipo` → `anotar`. O pareador lê o tipo e o papel da ata. `app/ponto/registro_batida.py:225-229`, `app/api/views.py:659`, `app/ponto/services/flip_batida.py:56`, `app/ponto/turnos.py:1389` |
| `origem`, `aprovada_por_id`, `retratada_em` | Escritas pela porta de Batida. O Resolver consulta origem e aprovação das inversões. `batidas_apuraveis` elimina retratadas. `app/ponto/registro_batida.py:298-301`, `app/ponto/views.py:482`, `app/ponto/services/veredito_celula.py:368-371`, `app/ponto/turnos.py:3010-3025` |
| `CelulaDia.trabalha`, `dna`, `escala_geradora` | Escritos pela geração e edição da célula. Lidos pelo juiz do vínculo, `eh_dia_trabalho`, grade e `_marcos_do_dia`. `app/ponto/portas/celula.py:749-756`, `:1471-1476`, `app/escala/alimentacao.py:280-297`, `app/escala/models.py:1236-1244`, `app/ponto/services/veredito_celula.py:23-43` |
| Veredito, via, instante, ata e status | `lavrar_veredito` escreve. `status_da_lavra` decide o status e D4 o publica segundo a borda temporal. `app/ponto/portas/celula.py:1646-1737`, `app/ponto/status_dia.py:113-165`, `:279-305` |
| Trilha | `anotar` chama `_trilha`, `registrar_log` e `evento`. O calendário lê `flips_de` e a decisão humana. `app/ponto/registro_batida.py:320`, `:382-388`, `app/core/auditoria.py:8`, `app/core/observ.py:94`, `app/colaboradores/services/calendario.py:541`, `:739` |
| `tipos_fora_da_ordem` | Função pura compartilhada pelo calendário e Resolver. `app/ponto/services/flip_batida.py:10-12`, `app/colaboradores/services/calendario.py:801`, `app/ponto/services/veredito_celula.py:367` |
| `folga_com_batidas` | Produzido pelo calendário. Consumido pelo template avulso e pela derivação da paridade. `app/colaboradores/services/calendario.py:797-801`, `app/templates/colaboradores/partials/_calendario_grade.html:158`, `app/templates/ponto/partials/_veredito_dia.html:35-55` |
| `resolver_dia_oferecido` | Produzido pelo predicado homônimo. Lido pelo template, consulta plural, tarefa e indiretamente pelo vigia. `app/colaboradores/services/calendario.py:96-108`, `:219`, `:265`, `:920-923`, `app/chamados/services/tarefa_do_dia.py:766`, `app/chamados/services/vigia_fio.py:391` |
| `dias_da_competencia` | Derivação pura consumida por F6 e pelo conjunto de datas das guardas C20/K6. `app/ponto/janelas.py:87-105`, `app/ponto/services/veredito_celula.py:373` |

A unidade principal é colaborador × dia do turno, com timestamps aware e projeção no fuso local. O fuso padrão é `America/Sao_Paulo`. A tela usa o teto `agora`, enquanto a porta consulta o histórico apurável sem esse teto. A data civil é usada também para marcas sem reclamante e para a competência das batidas. `app/config/settings/base.py:94`, `app/colaboradores/services/calendario.py:362-365`, `app/ponto/turnos.py:3027-3054`, `:3140-3159`, `app/ponto/janelas.py:87-92`

## 2 e 13. Matriz da tela e do clique

A fórmula por status ou faixa pertence à versão anterior. Na cópia atual, `folga_com_batidas` depende do tipo da grade, da presença de batidas e do veto de `celula.trabalha=True`. `x_7_delta.patch`, `app/colaboradores/services/calendario.py:795-801`

| Situação | Tela e clique |
|---|---|
| Folga par fora da ordem | Oferece no último recurso quando o status permite. Corrige respeitando as guardas. `app/colaboradores/services/calendario.py:104-108`, `app/ponto/services/veredito_celula.py:365-400` |
| Folga par em ordem | Pode oferecer por pergunta aberta ou status genérico elegível. Lavra com zero flips. `app/colaboradores/services/calendario.py:104-108`, `app/ponto/services/veredito_celula.py:470-474` |
| Folga ímpar | Pode oferecer por pergunta aberta ou status `aberto`, `irregular` ou `sem_certidao`. Trabalhou recusa com a contagem. `app/colaboradores/services/calendario.py:93-108`, `app/ponto/services/veredito_celula.py:365-366` |
| Feriado sem jornada | A grade devolve `folga`. Aplica a promessa nova e a porta de folga. `app/escala/utils.py:1753-1755`, `:1944`, `app/ponto/services/veredito_celula.py:461` |
| Feriado com jornada prevista | Grade `trabalho`, texto usual e tratamento de marcos. `app/escala/models.py:1236-1244`, `app/escala/utils.py:1952`, `app/ponto/services/veredito_celula.py:475-573` |
| Feriado editado com FolgaDia ainda válida | Divergência B3. `app/escala/utils.py:1251`, `app/colaboradores/services/calendario.py:798` |
| Ausência aprovada | Grade `ausencia`, inclusive parcial. Trabalhou recusa. A oferta pode persistir se o status pedir decisão. `app/escala/utils.py:1342-1350`, `app/ponto/services/veredito_celula.py:475-476` |
| Falta aprovada sobre trabalho | Grade `falta`. Trabalhou recusa. `app/escala/utils.py:1332-1339`, `app/ponto/services/veredito_celula.py:475-476` |
| Falta aprovada sobre folga | A grade conserva `folga`. Aplica o ramo da folga. `app/escala/utils.py:1332`, `app/ponto/services/veredito_celula.py:461` |
| Sem célula, vínculo válido | Pode oferecer por `sem_certidao`. O serviço pode corrigir e gerar a célula antes de lavrar. `app/ponto/status_dia.py:297-305`, `app/ponto/services/veredito_celula.py:589-597` |
| Fora do vínculo, com ou sem célula | A grade viva pode devolver `folga`. O serviço recusa antes do flip pela guarda de vínculo. `app/escala/utils.py:1746-1750`, `:1944`, `app/ponto/services/veredito_celula.py:384-385` |

### De onde vem o tipo da grade

- **Grade viva calculada.** `sobras_das_linhas` a consulta quando algum dia com batidas carece de foto de sobras. O calendário aproveita o resultado da janela toda. A ordem `data_fim - i` respeita o contrato da grade. `app/escala/services/leitor_celula.py:314-320`, `app/colaboradores/services/calendario.py:448-457`, `app/escala/utils.py:1007-1025`
- **Grade viva dispensada.** `grade_da_celula` usa `ata.tipo_dia`, depois `cel.trabalha`. Também possui as respostas `sem_celula` e `fora_vinculo`. O calendário adota essa classificação por `setdefault`. `app/escala/services/leitor_celula.py:519-526`, `app/colaboradores/services/calendario.py:493`
- **Grade viva em produção.** O builder por turno é o padrão configurado. Existe o caminho legado, que também consulta o juiz do vínculo e aplica os overlays. `app/config/settings/base.py:166`, `app/escala/utils.py:2245-2251`, `:1072-1115`
- **Falha da grade da célula.** A exceção é registrada e engolida. Sem tipo previamente carregado, o mapa fica sem resposta e a condição de folga resulta falsa. `app/colaboradores/services/calendario.py:533-535`, `:797-798`

A igualdade entre ata histórica e grade viva depende da atualização da ata. O teste de feriados exercita a grade viva, pois sua fixture não preenche as chaves que declaram a foto de sobras. `app/ponto/tests/test_folga_trabalhada_resolve.py:436-443`, `:482-517`, `app/escala/services/leitor_celula.py:242-244`

## 3. Travas, atomicidade e recusas

| Recusa | Estado no ponto da recusa |
|---|---|
| Veredito inválido | Antes do atomic. `app/ponto/services/veredito_celula.py:416-417` |
| Empresa mudou | Após as travas e releitura, antes das escritas do veredito. `app/ponto/services/veredito_celula.py:421-432` |
| C20 inicial ou motivo vazio | Antes de corrigir batidas. `app/ponto/services/veredito_celula.py:434-444` |
| Sem marcas, ímpar, intocável, competência ou vínculo ausente | Antes do primeiro flip. `app/ponto/services/veredito_celula.py:362-385` |
| Segundo flip recusado | Pode existir escrita temporária do primeiro flip, incluindo trilha e sinais. O atomic recebe rollback. `app/ponto/services/veredito_celula.py:388-393`, `:464-466` |
| Mapa alterado | Após inversões e recompute. Mesmo rollback integral. `app/ponto/services/veredito_celula.py:394-400`, `:464-466` |
| Não conseguiu gerar célula | Após as inversões. Rollback integral. `app/ponto/services/veredito_celula.py:589-597` |
| Exceção propagada | O atomic abrange o ato. `app/ponto/services/veredito_celula.py:419-620` |

O sucesso fecha perguntas, grava decisões e ocorrências, lavra a célula e reconcilia os chamados. Os sinais das batidas já podem ter atuado durante as inversões. `app/ponto/services/veredito_celula.py:174-248`, `app/ponto/signals.py:167-172`, `:245-279`

Os callbacks transacionais de recálculo ficam subordinados ao commit. O aviso de abono pertence ao ramo `justificado`. `app/ponto/services/fechamento.py:2292-2296`, `app/ponto/services/veredito_celula.py:612-618`

A recusa HTTP grava uma linha deliberada de log fora da transação recusada, inclusive por dia de lote. `app/ponto/views.py:3564-3596`, `app/core/respostas.py:158`, `app/core/recusa_critica.py:70-86`

### FILA F1. Trilha e efeitos essenciais continuam best-effort

**Contraexemplo:** falha na inserção da trilha do primeiro flip. `evento` usa savepoint próprio e pode devolver `None`, enquanto `anotar` prossegue e o flip retorna sucesso. O fechamento por evento também captura exceções. `app/core/observ.py:108-151`, `app/ponto/registro_batida.py:382-388`, `app/ponto/services/flip_batida.py:67`, `app/ponto/services/fechamento.py:2283-2299`

Falhas concretas desses efeitos no dado fornecido [nao verificado].

## 4 e 12. Duas inversões, vizinhança e universo do mapa

Cada flip relê a linha travada e consulta o dia do turno naquele momento. Portanto, o primeiro pode mudar a geometria que o segundo consulta. `app/ponto/services/flip_batida.py:28-31`, `:46-59`

O sinal compara dias e assinaturas dos turnos antes e depois de cada escrita. O recompute e o cartório podem alcançar outros dias, inclusive a véspera. `app/ponto/turnos.py:3252-3278`, `app/ponto/signals.py:130-146`

A cura D3 passou a comparar integralmente os mapas. A consulta D−1 até D+1 também carrega o histórico, inclui o envelope civil adicional e as PKs reivindicadas pelos turnos apresentados. `app/ponto/services/veredito_celula.py:358-360`, `:394-399`, `app/ponto/turnos.py:1848-1860`, `:3225-3236`

| Evento | Efeito sobre a comparação |
|---|---|
| Batida deslocada ou absorvida do vizinho | Muda o valor de uma PK ou o conjunto, provocando rollback. `app/ponto/services/veredito_celula.py:398-399` |
| Batida retratada | Sai do universo apurável. Se surgir diferença no intervalo, recusa. `app/ponto/turnos.py:3010-3025` |
| Batida nova | Entra no mapa quando contemplada pelo recorte ou reivindicada pelo turno. Diferença provoca recusa. `app/ponto/turnos.py:3225-3236` |
| Eco de batida offline | O carimbo `_eco_flush` é calculado em memória. A marca original ainda pode integrar o mapa civil. `app/ponto/turnos.py:351-381`, `:1405-1408`, `:3105-3113` |
| Outra interpretação de sombra | [nao verificado] |

A igualdade dos mapas protege a atribuição final de PKs a dias. Mudanças de papel, minutos, fechamento de turno e efeitos intermediários podem ocorrer com os mesmos pares PK/data. `app/ponto/turnos.py:3266-3278`, `app/ponto/services/veredito_celula.py:398`

## 5 e 16. Competências e extração de `dias_da_competencia`

A extração está correta. A resposta continua sendo `(dia_civil,)` quando o turno inexiste ou coincide com o civil, e `(dia_turno, dia_civil)` quando diverge. F6 continua deduplicando as competências e recusando `aprovado` e `exportado`. `app/ponto/janelas.py:87-107`, `x_7_delta.patch`

Os quatro leitores com `data_turno` continuam recebendo a mesma resposta:

- `app/chamados/services/materializacao.py:928`.
- `app/ponto/registro_batida.py:208`.
- `app/ponto/services/flip_batida.py:48`.
- `app/ponto/services/veredito_celula.py:381`.

Há também o leitor sem `data_turno` no comando de lavratura de folgas. `app/escala/management/commands/lavrar_foto_folgas.py:95`

Para turno de 17/10 com saída em 18/10 e corte da empresa no dia 18:

| Guarda | Cobertura |
|---|---|
| K6, entregue | Competências 10 e 11. `app/ponto/services/veredito_celula.py:373-379` |
| C20, trancada | Ambas as datas. A chamada com colaborador/dia usa `acervo=True`, inclusive depois de toque administrativo. `app/chamados/juizes.py:1103-1105`, `:1201-1208` |
| F6, aprovada ou exportada individualmente | Ambas as competências. `app/ponto/janelas.py:87-107` |
| TXT concorrente | Serializado pela trava de Empresa. `app/folha/views.py:157`, `app/ponto/services/veredito_celula.py:424` |
| Aprovação ou trancamento concorrente | Lacuna B2. `app/ponto/services/fechamento.py:1633-1671`, `:1771-1796` |

A catraca conserva 47 derivações registradas. A ocorrência que estava em `competencia_fechada` foi transferida para `dias_da_competencia`, mantendo uma ocorrência B1. O registro por sítio acompanha a mudança. `app/core/medida_turno_do_par.py:197-228`, `app/core/tests/test_medida_turno_do_par.py:131,213,271`, `app/ponto/tests/test_contract_no_batida_date.py:258`

## 6. Lote, tarefa e vigia

O lote chama o mesmo serviço por data, com o mesmo motivo e a mesma guarda. Cada sucesso pode permanecer gravado quando uma data posterior recusa. `app/ponto/views.py:3564-3572`

### FILA F2. O lote pode escrever posteriormente sobre o dia recusado

**Contraexemplo:** sábado corrigido e domingo ímpar recusado. O sucesso do sábado dispara o pós-vínculo sobre o intervalo inteiro. O pós-vínculo pode forçar julgamento do domingo e regravar furos. `app/ponto/views.py:3575-3580`, `app/colaboradores/services/pos_vinculo.py:67-90`

### FILA F3. Oferta e execução legítima de Trabalhou são condições diferentes

**Contraexemplo:** folga ímpar, ainda com pergunta aberta. A oferta permanece verdadeira e Trabalhou recusa. Se a tarefa chegar ao ramo sem outra rota elegível, ela anuncia `resolver_dia/admin/porta_acao`, que o vigia contabiliza como fio vivo. `app/colaboradores/services/calendario.py:104-108`, `app/ponto/services/veredito_celula.py:365-366`, `app/chamados/services/tarefa_do_dia.py:758-771`, `:853-862`, `app/chamados/services/vigia_fio.py:406`

Na competência corrente, a consulta plural otimizada consegue responder pela pergunta aberta usando o mesmo predicado. `app/colaboradores/services/calendario.py:190-222`

A afirmação de que existe uma porta é verdadeira. Se há um veredito legítimo disponível para aquele dia depende do caso concreto [nao verificado].

## 7. Repetição e concorrência

Dois administradores que ex

[truncado em 20000 de 31769 caracteres]

## 20/12 05:37 · sessao 9fbda760a600 · PILHA-DA-BATIDA-RECALCULO-INLINE · censo · origem=Code

RESUMO: achado | proximo: reduzir releituras na origem, mantendo o recalculo por evento e medir novamente a posse de Empresa | onde: app/escala/utils.py:1545

# PILHA-DA-BATIDA-RECALCULO-INLINE — Dossiê v2

**Recomendação.** Começar pela opção **(a), menos trabalho para entregar o mesmo resultado no mesmo ato**. Existem releituras dispensáveis demonstráveis no código. O mensal e o cartório respondem juntos por 69,2% do tempo medido na sombra. A transferência do mensal para a fila retiraria uma parcela maior da latência individual, mas contraria o aval vigente de frescor do gravado na competência aberta. `app/escala/utils.py:1433–1439,1545–1546` · `x_1_medida.txt:4–6` · `app/docs/PROMPTS.md:3500`

A fila de Empresa em produção está comprovada. A contribuição de cada bloqueador para a cauda da latência permanece [nao verificado]. `app/docs/RELATO.md:9935`

## 1. Mapa do POST da batida

O Caddy encaminha `/api/ponto/*` ao core. As duas cascas REST chegam ao escritor único `registrar_batida`. O caminho comum opera em autocommit, com transações locais. Assim, o callback mensal executa antes de a porta devolver a batida à view. `Caddyfile:8` · `app/api/urls_core.py:14` · `app/api/urls.py:67` · `app/config/settings/saas.py:83–92` · `app/ponto/registro_batida.py:222–230` · `app/ponto/services/fechamento.py:2292–2299`

| Ordem | Etapa | Transação, trava e soltura |
|---|---|---|
| 1 | Autenticação, situação do colaborador, afastamento, corpo e anomalias | Leituras ordinárias. A cobrança de afastamento pode escrever Pauta. Empresa ainda livre. `app/api/views_core.py:378–424` · `app/ponto/services/afastado_avisa.py:46` |
| 2 | Hora efetiva, dedup, sequência e autoridade de tipo | Consultas da API e julgamento da tentativa. Empresa ainda livre. Duplicata da API termina aqui. `app/api/views_core.py:487–544,572–633` |
| 3 | Dedup e colisão na porta | Leituras da chave, mesmo tipo e tipo oposto. Retorno antecipado quando aplicável. `app/ponto/registro_batida.py:185–220` |
| 4 | INSERT da Batida | Unicidade por colaborador e timestamp. No caminho em autocommit, a inserção se confirma antes do trabalho subsequente dos signals. A disputa de unicidade pode causar espera entre inserções concorrentes. `app/ponto/models.py:111` · `app/ponto/registro_batida.py:222–225` |
| 5 | Signals de núcleo, onboarding e tempo real | Julgamento antes/depois da marca, recomposição de `TurnoMaterializado` em atomic próprio, atualização eventual de onboarding e `pg_notify`. As escritas liberam suas travas no término da respectiva transação. `app/ponto/signals.py:19–57` · `app/ponto/nucleo.py:40–70` · `app/colaboradores/signals.py:87–102` · `app/ponto/realtime.py:22–42` |
| 6 | Cartório de cada dia afetado e da véspera | Seleção inicial da célula. Para lavra elegível ordinária, atomic com **Empresa FOR NO KEY UPDATE → Colaborador FOR NO KEY UPDATE**. Releitura da célula, carga, grade, julgamento, lavras e precedência acontecem sob essas travas. Soltura ao sair do contexto de transações do julgamento unitário. `app/ponto/signals.py:97–140,167–172` · `app/ponto/services/cartorio.py:1055–1101,2481–2515` · `app/folha/export.py:599–618` · `app/chamados/models.py:3304` |
| 7 | Fechos e emissão dentro do cartório | Conforme o ramo, alcança célula, Disputa, Chamado, Pergunta e Justificativa. O salvamento da célula e seu evento são atômicos. Há emissão com push à supervisão dentro do julgamento. `app/chamados/models.py:3315–3338` · `app/ponto/services/justificativa.py:453–482` · `app/ponto/portas/celula.py:1557–1577` · `app/ponto/management/commands/detectar_ausencias.py:790–799` |
| 8 | Reconciliação de chamados e adesão | Após o cartório, signals chamam o reconciliador e o fechamento de adesão. Nos ramos S143 existe trava do contador DP seguida de `pg_advisory_xact_lock` da âncora, liberadas ao término do atomic do ato. `app/ponto/signals.py:245–280` · `app/chamados/services/fecho_runtime.py:86–146` · `app/pautas/services.py:367–382` |
| 9 | Reunião dos dias e agendamento mensal | Reúne os dias julgados no salvamento e os dias lavrados pelas células. Chama `recalcular_por_evento(serializar=True)` por um contexto que captura falhas. `app/ponto/registro_batida.py:30–51,244–251,267–277` |
| 10 | Callback mensal | Para cada dia candidato, atomic com **Empresa FOR NO KEY UPDATE → Colaborador FOR NO KEY UPDATE**. Relê cadastro, confirma Empresa, resolve competência, deduplica, apura e grava. Solta as travas ao sair do `with escopo`. `app/ponto/services/fechamento.py:2254–2284,2323–2342` |
| 11 | Publicação financeira do mensal | Dentro do escopo anterior: carga do universo, feriados, células, marcas, motor, `FechamentoMensal`, `DiaPago` e efeitos de exportada. Quando aplicável, adquire também **FechamentoMensal FOR UPDATE**. Soltura no término da transação externa do callback. `app/ponto/services/fechamento.py:749–875,1190–1200,1417–1479` |
| 12 | Retorno à API, desvio de escala e disputa | Atualização eventual de ordem, abertura de chamado ou disputa, perguntas e notificações. A transação do mensal já terminou. `app/api/views_core.py:667–749` |
| 13 | Foto, geofence, resolução de entrada e resposta | Foto inline pode criar `FotoBatida` e anotar `Batida` sob **Colaborador → Batida FOR UPDATE**. Geofence pode enviar push. Entrada pode fechar cobrança. Resposta segue ao final. `app/api/views_core.py:752–802` · `app/ponto/registro_batida.py:346–348,453–469` · `app/ponto/services/geofence.py:331–340` |

### Fronteiras importantes

- A trava de Empresa do cartório permanece até publicar a precedência, inclusive quando a lavra chama outros escritores. Se houver atomic externo, a soltura depende do término desse atomic. `app/ponto/services/cartorio.py:1055–1093,2481–2515` · `app/folha/export.py:599–627`
- A ordem inversa, quando o chamador já segura Colaborador, possui tratamento específico de adiamento do julgamento para depois do commit. `app/ponto/services/cartorio.py:2426–2454,2510–2515`
- A deduplicação mensal acontece **depois** da aquisição das travas, por chave Empresa e competência. Dois dias da mesma competência podem pagar duas aquisições e um único cálculo. `app/ponto/services/fechamento.py:2254–2277`
- O modo da Empresa é `FOR NO KEY UPDATE`, tanto no cartório quanto no mensal e na entrega do TXT. Duas lavras que disputam a mesma linha de Empresa serializam mesmo quando pertencem a colaboradores diferentes. `app/folha/export.py:599–618` · `app/folha/views.py:126,157`

## 2. A posse de Empresa explica a fila?

### Conta com x_1

| Componente | Soma em 68 batidas | Média por batida |
|---|---:|---:|
| Mensal | 45,70 s | 0,672 s |
| DiaPago | 1,13 s | 0,017 s |
| Cartório | 30,35 s | 0,446 s |
| Soma dos três | 77,18 s | **1,135 s** |
| Espera pela aquisição | 0,24 s | 0,004 s |

Fonte dos valores e cálculo: `x_1_medida.txt:2–6`. Os três primeiros componentes são uma aproximação do serviço sob Empresa, considerando suas respectivas fronteiras transacionais. A sonda mede fases, e o tempo exato de posse da linha permanece [nao verificado]. `app/ponto/services/cartorio.py:2481–2515` · `app/ponto/services/fechamento.py:2254–2284`

Supondo todas as batidas de uma única Empresa e aproximadamente 1,135 s de posse acumulada por batida:

| Batidas/minuto | Demanda da trava por minuto | Ocupação estimada |
|---:|---:|---:|
| 11 | 12,5 s | 21% |
| 30 | 34,1 s | 57% |
| 50 | 56,8 s | 95% |
| 60 | 68,1 s | 114% |

Conta derivada de `x_1_medida.txt:4–6`. Capacidade teórica aproximada de **53 batidas/minuto por Empresa**, sem outros escritores e sob as hipóteses acima.

**Onze batidas distribuídas uniformemente durante um minuto não saturariam a trava.** Onze chegando quase juntas podem formar fila, porque competem por dois trechos serializados no caminho individual. O agrupamento do access log é por minuto. A distribuição intraminuto e a concentração por Empresa estão [nao verificado]. `app/docs/RELATO.md:9641` · `app/folha/export.py:612`

### O que x_5 acrescenta

- Às 07:00 houve até oito esperadores, espera máxima de 14,3 s e 363,8 s somados de espera `tuple` naquela janela. O mecanismo de amplificação por rajada está demonstrado. `x_5_trava_em_producao.txt:92–108` · `app/docs/RELATO.md:9935`
- O serviço aproximado de oito batidas serializadas seria 9,1 s. É uma ordem de grandeza compatível com a fila observada, sob a hipótese de que sejam as mesmas chaves e que cada requisição consuma o serviço médio da sombra. A identidade dos bloqueadores está [nao verificado]. `x_1_medida.txt:4–6` · `x_5_trava_em_producao.txt:92–108`
- Às 07:30 apareceu espera de 43,3 s por Empresa e espera de 37,5 s por Colaborador. A ordem Empresa → Colaborador torna possível que um detentor de Empresa esteja esperando pelo dono. A cadeia concreta desse bloqueio está [nao verificado]. `x_5_trava_em_producao.txt:120–137` · `app/ponto/services/fechamento.py:2336–2338`
- Há bloqueadores cuja assinatura contém `ponto_diapago` e `ponto_fechamentomensal`, e outros com célula, eventos e chamados. As duas famílias são compatíveis com os respectivos caminhos do código. A assinatura de tabelas isoladamente não identifica a função responsável. `x_5_trava_em_producao.txt:66–90` · `app/ponto/services/fechamento.py:1417–1479` · `app/ponto/portas/celula.py:1557–1577`

### Outras causas

| Candidata | Evidência |
|---|---|
| Workers do Gunicorn | Configuração de dois workers gthread com quatro threads cada, portanto oito posições de atendimento simultâneo nessa configuração. Oito requests bloqueados podem ocupar essas posições. Saturação efetiva em produção [nao verificado]. `app/gunicorn.core.conf.py:2–6` |
| Conexões | Há conexão PostgreSQL por configuração Django. Esgotamento, fila de conexões e limite efetivo em produção [nao verificado]. `app/config/settings/saas.py:83–92` |
| Foto | Foto inline envolve dois registros e armazenamento em filesystem. Frequência e duração em produção [nao verificado]. `app/ponto/registro_batida.py:453–469` · `app/config/settings/saas.py:109–110` |
| Push | Web Push percorre inscrições e FCM chama `messaging.send`. A emissão do cartório pode ocorrer sob Empresa. A sombra fez mock do push. Tempo real dos provedores [nao verificado]. `app/chamados/push_utils.py:38–49` · `app/chamados/fcm_utils.py:85` · `app/ponto/management/commands/detectar_ausencias.py:790–799` · `x_1_medida.txt:8` |
| Trabalho próprio | Mesmo sem concorrência, a porta real tem p50 1,40 s e p95 3,18 s. É uma contribuição medida para a latência de base. `x_1_medida.txt:10` |

**Veredito causal:** o trabalho serializado explica um mecanismo real da fila. Ainda não existe atribuição quantitativa das 1.627 batidas lentas ao mensal, ao cartório, aos demais bloqueadores ou à saturação das threads. `app/docs/RELATO.md:9641,9935` · [nao verificado]

As decomposições v3 e v4 foram contaminadas pelo bloqueador criado pela própria sonda. Ficam descartadas para estimar a participação da espera pela trava. `app/docs/RELATO.md:10979–10981`

## 3. O que existe nos 30,91 s de «resto»?

São **20.761 de 43.170 consultas (48,1%)**, aproximadamente 305 consultas e 455 ms por batida medida. `x_1_medida.txt:2,9`

A sonda fornecida mede a porta `registrar_batida`. O trabalho anterior e posterior da view, incluindo o detector chamado antes do dedup da API, integra a análise da pilha completa. A atribuição de consultas desse trabalho ao «resto» da sonda está [nao verificado]. `app/api/views_core.py:424,521,648,690` · `x_1_medida.txt:1`

### Trabalho compatível com o resto

| Código | Trabalho |
|---|---|
| `registrar_batida` | Dedup, chave existente, colisão oposta, sanitização e INSERT. `app/ponto/registro_batida.py:183–225` |
| `julgamento_do_salvamento` | Carrega histórico e julga as versões anterior e atual, determinando os dias afetados. `app/ponto/turnos.py:3255–3286` |
| `recompute_turnos` | Recomposição materializada e emissão por fechamento de turno. `app/ponto/nucleo.py:40–97` |
| Signals restantes | Onboarding, tempo real, reconciliação de chamados e fechamento de adesão. `app/colaboradores/signals.py:87–102` · `app/ponto/signals.py:51–57,245–280` |
| Preparação do mensal | Reunião de dias, resolução de competência, releitura cadastral e deduplicação. `app/ponto/registro_batida.py:267–277` · `app/ponto/services/fechamento.py:2254–2277` |

A divisão dos 20.761 SQL entre essas funções está [nao verificado].

### Há leitura do histórico inteiro?

**Sim, em vários caminhos.**

- Antes do dedup da API, `detectar_bloqueio_turno_orfao` lista todas as batidas apuráveis e chama o pareador. `app/chamados/detector_anomalias.py:31–32` · `app/ponto/utils_turno_orfao.py:20–39`
- `_carregar_dias_das_batidas` consulta as marcas do colaborador desde o início do histórico, monta células e vínculos no envelope histórico, julga e posteriormente recorta a saída. `app/ponto/turnos.py:3140–3233`
- O julgamento da tentativa, utilizado pela API e pela colisão na porta, volta a esse carregador. `app/ponto/turnos.py:3070–3095` · `app/ponto/registro_batida.py:54–65`
- A apuração mensal também pode repetir a leitura histórica por dia de falta, pois `_furos_encerrados` chama `dia_encerrado` individualmente, que consulta o pareador. `app/ponto/services/fechamento.py:447–502` · `app/ponto/turnos.py:2067,1864–1880`

### Releitura concretamente dispensável

Dentro de `montar_grade_prevista_periodo_por_turno`, a função já carrega `_cels_gr` com as células da janela ampliada. Depois consulta novamente a mesma tabela para extrair o DNA dos marcos e das pausas. Os dois carregadores já aceitam o mapa de células como alimentação e fazem o mesmo recorte por colaborador e data em memória. `app/escala/utils.py:28–57,85–111,1433–1439,1545–1546`

A janela necessária está contida na carga existente, inclusive a véspera do primeiro dia. `app/escala/utils.py:1430–1439,1543–1561` · `app/ponto/turnos.py:1848–1861` · `app/escala/alimentacao.py:54–80`

Essa é uma candidata concreta a **duas consultas a menos por montagem elegível**, conservando a autoridade, os filtros e as respostas.

Há ainda dois pareamentos dentro da grade, mas eles recebem versões diferentes das atas. O primeiro usa as células lidas, e o segundo recebe atas produzidas em memória pela própria grade. É possível investigar compartilhamento da carga bruta, preservando os dois julgamentos. `app/escala/utils.py:1584–1603,2032–2049`

O código já possui um instrumento de alimentação desse tipo, `CargaDaJanela`, com memos delimitados por histórico, corte temporal e envelope de células. `app/ponto/turnos.py:3295–3373`

Também existe economia potencial no mensal, pois o adaptador entrega apenas `colaborador_ids=[id]`, embora já tenha a Empresa confirmada sob trava. O universo consulta todas as Empresas para montar o predicado de elegibilidade. Restringir a consulta à Empresa confirmada preserva o predicado quando a identidade e o corte são os mesmos. `app/ponto/services/fechamento.py:553–566,749–753,2274–2277,2336–2342`

## 4. Opções de cura

| Opção | Mudança | Ganho sustentado pela medida | Frescor e lei |
|---|---|---|---|
| **(a) Alimentação reutilizada** | Alimentar marcos e pausas com as células que a grade já carregou. Depois medir o reaproveitamento do histórico bruto e o escopo da Empresa no mensal. | Duas consultas por montagem elegível. Na x_1, 136 chamadas da grade no cartório dão até 272 consultas evitáveis nesse recorte, condicionadas ao builder usado. O tempo dessas consultas isoladamente está [nao verificado]. O custo exclusivo da grade inteira foi 14,32 s. `app/escala/utils.py:1545–1546` · `x_1_medida.txt:11` | Mantém o frescor atual. Permitida pela L-001, L-002 e MENOS-E-MAIS. `app/docs/LEIS.md:59–60` · `CLAUDE.md:175–179` |
| **(b1) Empresa por menos tempo** | Calcular a parte pura fora da trava e validar todos os insumos na entrada da publicação. | Pode retirar da posse parte dos 76,05 s de mensal e cartório. O POST continua pagando a computação. Economia efetiva [nao verificado]. `x_1_medida.txt:4,6` | Exige prova de que fato novo, transferência, mudança cadastral ou TXT concorrente invalidam a fotografia anterior. `app/ponto/services/fechamento.py:2336–2342` · `app/folha/views.py:126–157` |
| **(b2) Empresa em FOR SHARE nas lavras** | Lavras compatíveis poderiam coexistir enquanto a entrega conservaria modo incompatível. | Redução da fila potencialmente relevante. Custo individual de cálculo permanece. Ganho produtivo [nao verificado]. `app/folha/export.py:599–618` | Precisa migrar todo o protocolo de participantes, distinguir os modos na sentinela e provar ausência de promoção concorrente de trava. A guarda de exportação continua obrigatória. `app/folha/export.py:582–665` · `app/docs/LEIS.md:161` |
| **(b3) Chave Empresa/competência** | Separar competências distintas. | Duas batidas na mesma competência ainda disputariam a chave. A distribuição da fila por competência está [nao verificado]. `app/ponto/services/fechamento.py:2262–2269` | Requer protocolo comum também para TXT, cadastro, viradas e transferências. `app/folha/views.py:157` · `app/ponto/services/fechamento.py:2335–2342` |
| **(c) Pedido durável mensal** | Adaptar o mecanismo financeiro da REGEN para os fatos da batida. | Teto aritmético de retirada da pilha medido em 45,70 s + 1,13 s de DiaPago, aproximadamente 0,69 s por batida ou 42,7% do total, antes do custo novo de emissão. `x_1_medida.txt:4–5` | Introduz uma janela de gravado velho após a batida. O aval de frescor de 04/12 decide contra essa janela na competência aberta. `app/docs/PROMPTS.md:3500` |
| **(d) Tirar push externo do trecho crítico** | Preservar ato e intenção de notificar, enviando posteriormente. | A x_1 fez mock do push. Economia em produção [nao verificado]. `x_1_medida.txt:8` | Cabe preservar a condição de emissão, a trilha e a atomicidade do ato. `app/ponto/management/commands/detectar_ausencias.py:790–799` · `app/docs/LEIS.md:65` |

O custo exclusivo de `montar_grade_prevista_periodo` e de `dias_encerrados` soma **21,06 s**, 19,2% do total da x_1. Esse é o envelope de trabalho a investigar, e não uma previsão de economia integral. `x_1_medida.txt:11–12`

### Quem observaria o mensal velho na opção (c)?

| Leitor | Consequência |
|---|---|
| Confirmação da batida | A resposta usa a marca, seus campos e os resultados do ato. O mensal fica fora do conteúdo financeiro dessa resposta. `app/api/views_core.py:791–802` |
| Cartão, espelho e app | Podem ler rubricas online, porém `turnos_abertos` continua vindo do gravado. A existência da linha mensal também importa. `app/relatorios/cartao_pela_celula.py:48–69,346–380` |
| Lista e prontidão do fechamento | Podem apresentar totais, consistência ou turnos anteriores. `app/ponto/services/fechamento_lista.py:108–123` |
| Relatórios e CSV mensais | Leem `FechamentoMensal` e podem entregar os valores anteriores. `app/relatorios/views.py:76–104,147–168` |
| Aprovação em lote | Pode decidir com os mensais anteriores ao fato. `app/ponto/views.py:1296–1355,1384–1393` |
| Aprovação individual | Já deriva a leitura pela porta `fechamento_lido`, com as exceções da guarda. `app/ponto/views.py:1487–1542` · `app/ponto/services/fechamento.py:2178–2187` |
| TXT | Recalcula rubricas em leitura, mas usa `turnos_abertos` gravado em seu crivo. A defasagem chega a uma decisão financeira. `app/folha/views.py:199–208` · `app/folha/export.py:945–953` |

A REGEN possui as seguintes peças reaproveitáveis:

- Emissão do pedido com autoria, motivo, colaborador e data, representando uma competência. `app/ponto/portas/celula.py:1525–1545`
- Consumidor com transação durável que trava o evento e baixa a etapa financeira após lavra ou veto definitivo. `app/chamados/reconciliador.py:1744–1769`
- Cron a cada minuto, seleção de até cinco tentativas e distinção entre pendente e esgotado. `app/config/crons.py:429` · `app/chamados/reconciliador.py:1542,1582–1588`

A idade normal de um pedido dependeria da próxima rodada, da fila anterior e do cálculo. Pode exceder um minuto e ficar indefinida se esgotar as tentativas. Prazo máximo garantido [nao verificado]. 

[truncado em 20000 de 41670 caracteres]

## 20/12 05:28 · sessao 23723576b517 · BO-ROTULO-FILA-DO-VERIF-RF2 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO e Opus verificar | onde: app/api/views.py:1156

## Decisões

| Decisão | Entrega | Referência |
|---|---|---|
| D1 | A correção recebe as perguntas recém-carregadas do fio. O rótulo conserva a reutilização das instâncias da consulta do app. | `app/api/views.py:1094,1121,1156` |
| D2 | Preservados os juízes existentes, sem cópia de memo, comparação de respostas ou recarga adicional. | `app/api/views.py:1094,1156` |
| D3 | Comentário ajustado para descrever o universo e as instâncias efetivamente usados pelo rótulo. | `app/api/views.py:1119-1120` |
| D4 | R10 conta os julgamentos frios até a produção do rótulo. A igualdade de consultas entre uma e cinco perguntas foi preservada como asserção. | `app/api/tests/test_rotulo_da_espera_no_app.py:201-233` |
| D5 | Diff restrito aos dois arquivos autorizados, conforme `git status --short`. | `app/api/views.py:1156`, `app/api/tests/test_rotulo_da_espera_no_app.py:201` |

## RED-CERTO

- **T1:** executa `reabrir_por_colab` entre as duas cargas, confirma a limpeza da resposta e o incremento do contador. Na i5, a instância antiga permite indevidamente a correção, fazendo falhar `assertFalse`. `app/api/tests/test_rotulo_da_espera_no_app.py:235-254`, `app/chamados/models.py:2700-2706`.
- **T2:** titular com `is_staff=True` recebe «Falta a sua resposta» pelo GET real. M1 retira essa espera e deve derrubar a asserção final. `app/api/tests/test_rotulo_da_espera_no_app.py:256-263`.

Ambos usam o relógio congelado e o GET real. `app/api/tests/test_rotulo_da_espera_no_app.py:27,72-75`.

### Julgamentos frios no cenário do R10

Contagem esperada pela leitura do código, com todas as perguntas da fixture vivas e pendentes.

| Versão | Uma pergunta | Cinco perguntas |
|---|---:|---:|
| Base `921eb6f47` | 2 | 6 |
| i5 | 1 | 5 |
| i6 | 2 | 6 |

A consulta julga todas as perguntas. Na base e na i6, a porta de correção acrescenta um julgamento frio pelo curto-circuito de `fio_vivo`. O rótulo da i6 acrescenta zero. `app/chamados/services/pergunta_no_app.py:66`, `app/chamados/juizes.py:968,1720`, `app/api/views.py:1121,1156`.

A nova asserção observa os julgamentos antes da entrada em `rotulo_para_pessoa`, quando a espera já foi avaliada e a correção ainda será consultada. Assim, M7 deve falhar mesmo quando a contagem do GET inteiro coincide com a da cura. `app/api/tests/test_rotulo_da_espera_no_app.py:205-218`.

Contagens em execução e igualdade efetiva de consultas nesta volta [nao verificado].

## Comando para o Code

A partir de `app/`, executar R1–R10, T1 e T2.

```bash
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test \
  api.tests.test_rotulo_da_espera_no_app.RotuloDaEsperaNoAppTest \
  --settings=config.settings.ci --noinput
```

## Mutantes

M1–M5 continuam aplicáveis quanto ao comportamento descrito no laudo. A aplicabilidade literal dos patches originais da i5 está [nao verificado], pois o anexo contém seus efeitos, sem os diffs. Reconstruí os cinco abaixo. Todos os sete patches passaram individualmente por `git apply --check --recount --unidiff-zero`.

### M1 — Retirar a espera

Queda esperada em R1 e T2. `app/api/tests/test_rotulo_da_espera_no_app.py:100-106,263`.

```diff
diff --git a/app/api/views.py b/app/api/views.py
--- a/app/api/views.py
+++ b/app/api/views.py
@@ -1121,1 +1121,1 @@
-            'status_display': rotulo_para_pessoa(c.status_local, aguarda_o_colaborador(perguntas_cartao))[0],
+            'status_display': rotulo_para_pessoa(c.status_local)[0],
```

### M2 — Usar o universo do payload

Queda esperada em R9 pela inclusão da pergunta da disputa não eleita. `app/api/tests/test_rotulo_da_espera_no_app.py:176-185`.

```diff
diff --git a/app/api/views.py b/app/api/views.py
--- a/app/api/views.py
+++ b/app/api/views.py
@@ -1121,1 +1121,1 @@
-            'status_display': rotulo_para_pessoa(c.status_local, aguarda_o_colaborador(perguntas_cartao))[0],
+            'status_display': rotulo_para_pessoa(c.status_local, aguarda_o_colaborador(perguntas))[0],
```

### M3 — Restringir a espera a dois estados

Queda esperada em R2. `app/api/tests/test_rotulo_da_espera_no_app.py:108-115`.

```diff
diff --git a/app/api/views.py b/app/api/views.py
--- a/app/api/views.py
+++ b/app/api/views.py
@@ -1121,1 +1121,1 @@
-            'status_display': rotulo_para_pessoa(c.status_local, aguarda_o_colaborador(perguntas_cartao))[0],
+            'status_display': rotulo_para_pessoa(c.status_local, c.status_local in ('aberto', 'em_analise') and aguarda_o_colaborador(perguntas_cartao))[0],
```

### M4 — Excluir perguntas ausentes da consulta

Queda esperada em R6, pela ausência do julgamento C6 da pergunta morta. `app/api/tests/test_rotulo_da_espera_no_app.py:141-154`.

```diff
diff --git a/app/api/views.py b/app/api/views.py
--- a/app/api/views.py
+++ b/app/api/views.py
@@ -1094,1 +1094,1 @@
-        perguntas_cartao = [perguntas_julgadas.get(p.pk, p) for p in perguntas_do_fio.get(c.pk, ())]
+        perguntas_cartao = [perguntas_julgadas[p.pk] for p in perguntas_do_fio.get(c.pk, ()) if p.pk in perguntas_julgadas]
```

### M5 — Retirar a reutilização das instâncias

Queda esperada na nova asserção de R10. `app/api/tests/test_rotulo_da_espera_no_app.py:217-218`.

```diff
diff --git a/app/api/views.py b/app/api/views.py
--- a/app/api/views.py
+++ b/app/api/views.py
@@ -1094,1 +1094,1 @@
-        perguntas_cartao = [perguntas_julgadas.get(p.pk, p) for p in perguntas_do_fio.get(c.pk, ())]
+        perguntas_cartao = perguntas_do_fio.get(c.pk, ())
```

### M6 — Correção volta a receber as instâncias da consulta

Queda esperada em T1, pelo booleano indevidamente verdadeiro. `app/api/tests/test_rotulo_da_espera_no_app.py:254`.

```diff
diff --git a/app/api/views.py b/app/api/views.py
--- a/app/api/views.py
+++ b/app/api/views.py
@@ -1156,1 +1156,1 @@
-            'pode_solicitar_correcao': pode_solicitar_correcao(disputa, perguntas_do_fio.get(c.pk, ())),
+            'pode_solicitar_correcao': pode_solicitar_correcao(disputa, perguntas_cartao),
```

### M7 — Rótulo usa somente as instâncias do fio

Queda esperada na nova asserção do R10, pelo julgamento frio adicional antes do rótulo. `app/api/tests/test_rotulo_da_espera_no_app.py:217-218`.

```diff
diff --git a/app/api/views.py b/app/api/views.py
--- a/app/api/views.py
+++ b/app/api/views.py
@@ -1121,1 +1121,1 @@
-            'status_display': rotulo_para_pessoa(c.status_local, aguarda_o_colaborador(perguntas_cartao))[0],
+            'status_display': rotulo_para_pessoa(c.status_local, aguarda_o_colaborador(perguntas_do_fio.get(c.pk, ())))[0],
```

Mortes efetivas dos mutantes e motivos observados em execução [nao verificado].

## Prova entregue

- `python3 -m py_compile` passou nos dois arquivos modificados, com `PYTHONDONTWRITEBYTECODE=1` e cache temporário removido ao término. [nao verificado]
- `git diff --check` passou. [nao verificado]
- `git status --short` confirmou somente `app/api/views.py` e `app/api/tests/test_rotulo_da_espera_no_app.py` modificados.

**LEI-AKITA** — origem `app/api/views.py:1156`, testemunha `app/chamados/services/fio.py:255-257`, RED `app/api/tests/test_rotulo_da_espera_no_app.py:235-254`, juízes novos zero, padrão Single Source of Truth.

Suite, RED executado, mutantes mortos e homologação final [nao verificado], conforme o rito reservado ao Code e ao Opus verificador. [nao verificado]

## 20/12 05:25 · sessao 9d95e786f36e · - · - · origem=Ronald (tmux)

Leitura concluída sem escrita. Os resultados individualizados e referências foram enviados ao agente principal, incluindo:

- O261-F5C (1) curado na tarefa do dia pelo LU-02, (2) pendente de definição de destino, (3) relógio ainda interno, (5) escritores migrados parcialmente e tabelas duplicadas, (6) fila já lavrada com apresentação ainda incompleta, (7) divergência entre painel e fila ainda presente.
- LENVIVOS (2) selo verifica chamado vivo e contagem, (3) falta alarme, (4) omissão histórica não verificada, (5) colaboradores sem batidas continuam excluídos.
- ORFAS (1) seletor incompleto, (2) autoria fora do savepoint, (3) risco concorrente condicional com produtor efetivo não verificado.
- PREVISTO (1–3) possibilidades remanescentes com alcance real por medir, (4) implementação protegida e teste de UPDATE ausente, (5) sonda existente sem resultado disponível, (6) guarda repetida, (7) PK fixo, (8) comentário desatualizado. [nao verificado]

A abertura de PREVISTO (1–2) continua condicionada a caso real medido, conforme app/docs/CORTES.md:803. O restante deve passar pela ENTRADA-DE-OBRA, conforme CLAUDE.md:233–241 e app/docs/CORTES.md:854–855.

_5457 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
