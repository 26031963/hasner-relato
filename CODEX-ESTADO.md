# CODEX-ESTADO

> Ultima resposta processada: **11/12/2026 20:29** · publicado em **11/12/2026 20:30** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 11/12 20:29 · sessao e90a9a72eb60 · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

**F17 entregue parcialmente.** O [r.md](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/r.md:1) registra `bloqueia 3`, com 12 patches de mutantes aplicáveis, os resultados das provas em memória e o comando do recorte CI.

- A cobrança individual conserva a nota para o limite diário. Painel, placar e pauta individual passam a ler a evidência gravada após o sucesso do FCM. O teste do POST positivo pela API foi restaurado. `app/chamados/views_cobrar.py:77` · `app/chamados/views_cobrar.py:116` · `app/chamados/services/cobranca.py:312` · `app/chamados/tests/test_competencia_paga_f7_fila.py:332`
- O transporte individual propaga erros. O cartório respeita a ordem Empresa → Colaborador. A prova HTML/API compara as notas gravadas, e o enunciado de K9 cita K10 ou holerite publicado. `app/chamados/fcm_utils.py:89` · `app/ponto/services/cartorio.py:1159` · `app/chamados/tests/test_e4c_f5_voltaB_sitios.py:105` · `app/core/juizes.py:188`

Os três bloqueios são a leitura estrita do texto, cuja origem está fora do censo de escrita, a identificação de `mx23` e `mx25`, e a execução Django/PostgreSQL pelo Code [nao verificado]. O commit ficou pendente pela proibição do brief e pelo acesso somente de leitura a `.git`. A mensagem está no fim do relatório. `app/comunicados/services.py:85` · `app/r.md:43` · `app/r.md:65` · `app/r.md:463`

## 11/12 20:29 · sessao 785d90105790 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: diagnosticar os TXT incomparaveis e repetir a sonda | onde: CLAUDE.md:222
RETIFICACAO-DA-10-8069-PRIMEIRO	[nao verificado]	[nao verificado]	[nao verificado]	[nao verificado]	nao-medido	SONDA-FALHOU	Saída fornecida: empresas 2, 3 e 4 com `TXT_incomparavel` nos dois meses, seguidas de `10 comparados 0 afetados 0` e `11 comparados 0 afetados 0`. O zero é de comparações. Causa e linha no script [nao verificado]. Corte pendente em CLAUDE.md:222.

```python
# Correção proposta para a leitura do TXT e a checagem de cobertura.
# Integração com a sonda original [nao verificado].
from folha.export import (
    agregar_export_dominio,
    competencia_entregue,
    hash_do_txt,
    validar_layout_dominio,
)


def ler_8069_exportada(empresa_id, mes, ano=2026):
    # app/folha/export.py:661, app/folha/models.py:86
    txt = competencia_entregue(empresa_id, mes, ano, registro=True)
    escopo = f"empresa={empresa_id} competencia={mes:02d}/{ano}"
    if txt is None:
        raise ValueError(f"{escopo} TXT_VIGENTE_AUSENTE")

    # app/folha/export.py:568, app/folha/export.py:266
    if hash_do_txt(txt.conteudo) != txt.hash_sha256:
        raise ValueError(f"{escopo} TXT_CONTEUDO_SEM_PROVA")

    linhas = txt.conteudo.splitlines()
    if validar_layout_dominio(linhas):
        raise ValueError(f"{escopo} TXT_LAYOUT_INVALIDO")

    # app/folha/export.py:310
    return {
        matricula: rubricas["8069"]
        for matricula, rubricas in agregar_export_dominio(linhas).items()
        if "8069" in rubricas
    }


def exigir_cobertura(comparacoes_concluidas):
    # Marcar (empresa, mês) só após comparar com o devido pela regra.
    # Chamar antes de publicar os totais usados no corte de CLAUDE.md:222.
    esperado = {(empresa, mes) for empresa in (2, 3, 4) for mes in (10, 11)}
    faltam = esperado - set(comparacoes_concluidas)
    if faltam:
        raise ValueError(f"SONDA-FALHOU comparacoes pendentes: {sorted(faltam)}")
```

## 11/12 20:27 · sessao 40fc57aed9e0 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: achado 1 | proximo: medir os dias e conferir o TXT dos quatro casos | onde: CLAUDE.md:222
O54	4	0	4	0 medidos, total [nao verificado]	nao-medido	OBRA	A saída de O54.py mostra `afetados_triagem` 4/0, `dias=0` nos dois meses e quatro `TXT_incomparavel` em outubro. A ausência de dinheiro errado exportado fica [nao verificado], conforme o tratamento de incomparáveis em app/folha/services/vigia_txt.py:36. O corte para SAIDA-SIMPLES exige essa confirmação (CLAUDE.md:222).

## 11/12 20:24 · sessao d66585301a25 · PAR-PELO-TURNO · construtor · origem=Code

**Bloqueia 1 fora do censo.** Dois testes da p1 e da p3 passaram na base e passaram a levantar `AttributeError` porque a fixture compartilhada omite a flag. Ambos voltaram a passar ao declarar `False` apenas em memória. [Fixture](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_par_pelo_turno_p1.py:24) · [Laudo com mensagem de commit](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:1) [nao verificado]

Saiu o `getattr` com default. Entrou a leitura direta da flag no único sítio, `MotorBase._publicar_intervalo`. O E3 agora exige essa leitura pelo aval 2130 (c), segue rejeitando literais e preserva os outros nove casos. [Motor](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/motor_calculo_v2.py:2126) · [Selo E3](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:152)

Em memória, os dez casos E3 passaram na candidata e o selo atualizado falhou na base. O mutante remove a condição e torna incondicionais a indenização e o alerta acima da tolerância. Caíram o selo e os quatro subcasos da p18 com flag falsa, que receberam 30 min de indenização em vez de zero. [Mutante](/home/ronald/wt-codex-par-pelo-turno-075322/app/mutantes_p20/01-indenizacao-incondicional.patch:4) · [Asserção p18](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_par_pelo_turno_p18.py:37)

O Django parou antes da coleta por falta de `django.core`. Suíte e certificação por Code e Opus [nao verificado]. [Entrada Django](/home/ronald/wt-codex-par-pelo-turno-075322/app/manage.py:11) [nao verificado]

## 11/12 20:24 · sessao e8cc8c1db3d1 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

**c67 bloqueada em dois sítios fora do censo.** Deixei apenas o [laudo `app/r.md`](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/r.md:1), com as causas, as curas propostas, as correções do brief e a mensagem de commit.

- **C20:** reproduzi em memória que o mesmo instante em São Paulo e em UTC gera hashes distintos. A fila classifica como superada a foto equivalente. A cura na origem passa por `identidade_da_lavra`. A atribuição ao caso ORM da pista fica [nao verificado]. [celula.py:1153](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/ponto/portas/celula.py:1153) · [reconciliador.py:1872](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/chamados/reconciliador.py:1872)
- **Nota do agregador e S143:** a fase de absolvição acumula a falha do fecho e deixa a unidade avançar para outra fase, que pode repetir o ato antes do rollback. A cura passa pela captura em `retratar_chamados_absolvidos_por_celula`. [reconciliador.py:1283](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/chamados/reconciliador.py:1283) · [reconciliador.py:2045](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/chamados/reconciliador.py:2045)
- **Dublês:** os outros dois REDs passam pelo helper que tenta copiar uma ata nula antes da porta. Em cadastro futuro, reproduzi 23 erros de `_state`, sendo 22 no dublê de vínculo e um no de célula. O ensaio ajustado somente em memória passou **47/47**. [test_folha_online_defasagem.py:380](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/ponto/tests/test_folha_online_defasagem.py:380) · [test_cadastro_futuro_sem_banco.py:269](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/ponto/tests/test_cadastro_futuro_sem_banco.py:269) · [r.md:45](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/r.md:45) [nao verificado]

Passaram **49 testes** do recorte sem banco. O selo C27 rejeitou as variantes M07–M09 recriadas em memória. M04 e M10 continuam mascarados pela falha do helper. A parada deixou os mutantes c67 descritos no laudo, sem patches. O recorte ORM parou na importação do Django. Verde ORM, corrida e consumo financeiro real [nao verificado]. [r.md:43](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/r.md:43) [nao verificado]

## 11/12 20:23 · sessao 7cd6d397693f · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · construtor · origem=Code

A c16 está entregue na cópia, com o dossiê em [r.md](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/r.md:1). A guarda e a lista do DP usam o mesmo veredito do `TipoEscala`. No ensaio em memória, o override de 30 minutos foi recusado e a fixture da escala 157 foi recusada e listada uma vez. As sete fixtures foram restauradas à base. [Guarda](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/escala/models.py:586) · [Evidência](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/r.md:27)

As 12 testemunhas passaram em memória. Os dez mutantes acionaram os REDs e seus patches passaram em `git apply --check`. O m1 inclui a faixa de 15 minutos na lista do DP e o m2 deixa a pausa de 30 minutos passar pela trava. Os demais retiram a duração do override, incluem folga ou padrão da personalizada, apagam o segundo par isolado, reintroduzem a validação no leitor semanal, ampliam a recusa de 15 minutos, pulam ciclos sem fase ou suprimem a janela legada. [RED-CERTO e patches](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/r.md:31)

Suíte Django e certificação pelo Code e pelo opus **[nao verificado]**. O commit ficou pendente porque os metadados Git estão fora das raízes graváveis. A mensagem completa, com o selo LEI-AKITA, está no fim do relatório. [Comando de CI e mensagem de commit](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/r.md:214) [nao verificado]

## 11/12 20:22 · sessao 954a9d373e21 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: medir colabs distintos e dias em 10/11 e conferir o TXT exportado da emp4 | onde: CLAUDE.md:222
O294	[nao verificado]	[nao verificado]	[nao verificado]	[nao verificado]	nao-medido	OBRA	O dado raspado traz `4 TXT_incomparavel` em 10 e 11. A leitura de `4` como contagem de colabs fica [nao verificado]. O BACKLOG identifica a emp4 e registra o achado em 09/2026 (app/docs/BACKLOG.md:1765). OBRA pelo senão do corte (CLAUDE.md:222), com impacto e erro no exportado [nao verificado].

## 11/12 20:21 · sessao e5a0a9a18053 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: achado 1 | proximo: classificar os candidatos por dia e conferir o TXT exportado | onde: CLAUDE.md:222
O277	0 identificados (63 incertos)	0 identificados (113 incertos)	0 identificados (125 incertos distintos)	0 identificados	nao-medido	OBRA	OBRA pelo “senao” do aval informado. Raspado:3–182 (linha 1 = cabecalho sonda_leitura), com 51 IDs em ambos os meses. Total real de colabs e dias afetados, dinheiro exportado errado e comentario inicial de O277.py [nao verificado]. Corte em CLAUDE.md:222–223.

## 11/12 20:21 · sessao 011fda71b1ad · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: achado 1 | proximo: conferir no TXT entregue os três casos incomparáveis | onde: app/folha/models.py:86
O179	2	1	3	[nao verificado]	nao-medido	OBRA	Dado raspado, linhas 3–20 a partir de `sonda_leitura`. Pareamento positivo para 300 e 883 na comp. 10 e 696 na comp. 11. Os três têm `TXT_incomparavel`. Os totais registram `min=0.00/dias=0/valor=0`. Dias afetados e ausência de dinheiro errado no TXT entregue seguem [nao verificado]. Corte em CLAUDE.md:222. Comentário de O179.py:1 [nao verificado].

## 11/12 20:20 · sessao ec1a76150332 · - · - · origem=Ronald (tmux)

Confirmei duas classes de causa nos quatro REDs da obra. O dublê de relavra expande uma ata nula antes da chamada que deveria testar a entrega. Os REDs do agregador e do S143 chegam ao tratamento de falha em produção, mas o reconciliador continua por outras rotas e repete o ato antes do rollback. `app/ponto/tests/test_folha_online_defasagem.py:376` · `app/escala/models.py:1791` · `app/chamados/signals.py:136` · `app/chamados/signals.py:406` · `app/chamados/reconciliador.py:1283` · `app/chamados/reconciliador.py:2045` · `app/chamados/reconciliador.py:2195`

No C20, executei a identidade de lavra em memória e confirmei que o mesmo instante em São Paulo e em UTC gera hashes diferentes. O cartório usa hora local e a publicação usa a representação da instância em memória. O consumidor classifica a divergência como foto superada. A correção na origem alcança o cálculo da identidade ou o emissor da política, funções que o censo literal exclui. Reprodução ORM [nao verificado]. `app/ponto/services/cartorio.py:2262` · `app/ponto/portas/celula.py:1153` · `app/ponto/portas/celula.py:1180` · `app/chamados/reconciliador.py:1872`

Em uma sobreposição em memória do teste de cadastro, os 47 testes passaram após completar os dublês de estado, alias e publicação. Nenhum arquivo foi editado nesta exploração. `app/ponto/tests/test_cadastro_futuro_sem_banco.py:143` · `app/ponto/tests/test_cadastro_futuro_sem_banco.py:269` · `app/ponto/tests/test_cadastro_futuro_sem_banco.py:472`

## 11/12 20:20 · sessao 549755052a51 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: achado 1 | proximo: confrontar a rubrica 8069 dos três alvos com os TXTs vigentes de 10 e 11 | onde: app/folha/export.py:463
O147	3	3	3	0	nao-medido	OBRA	app/docs/BACKLOG.md:1585 identifica a O147. saida_raspada.txt:3–12 mostra os mesmos três alvos nos dois meses, com horas devidas pelo motor para um em 10 e dois em 11, e imprime dias=0 em ambos. Divergência no exportado [nao verificado]. Vale o ramo «senão OBRA» do pedido, pois falta confirmar a condição de saída simples (CLAUDE.md:222–223).

## 11/12 20:20 · sessao a335e0c0e938 · PAR-PELO-TURNO · construtor · origem=Code

**Bloqueia 1.** A p18 lê `intervalo_indenizavel` por `getattr` em `MotorBase._publicar_intervalo`. A sonda da AST encontrou zero leituras por atributo e um único literal, que a asserção preservada do E3 rejeita. Para liberar a volta, sai o `getattr` e entra a leitura direta do atributo nesse único ponto. [motor_calculo_v2.py:2126](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/motor_calculo_v2.py:2126) · [test_e3_metade_intervalo_cadastrado.py:176](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:176)

Parei antes de editar o selo ou criar o patch. O laudo descreve o mutante que torna a indenização incondicional e o RED esperado no teste da p18, que exige zero com a flag falsa. A execução do mutante e da suíte ficou [nao verificado]. [r.md:15](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:15) · [test_par_pelo_turno_p18.py:37](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_par_pelo_turno_p18.py:37) [nao verificado]

## 11/12 20:19 · sessao ea2448bdf9c7 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: achado 1 | proximo: avaliar as perguntas 1 e 3 | onde: CLAUDE.md:222
LOTE-1-PENDENTES	27	30	51	330 (subtotal)	nao-medido	OBRA	CLAUDE.md:222 aplica o corte. Na saída fornecida, 6 IDs TXT_incomparavel aparecem nas duas competências, dando 27 + 30 − 6 = 51 distintos. As três classes somam 157 dias em 10 e 173 em 11. Total de dias do lote, cabeçalho do script e dinheiro exportado nos TXT incomparáveis [nao verificado].

## 11/12 20:18 · sessao 880fbf087401 · - · - · origem=Ronald (tmux)

C20 tem uma falha de produção reproduzida em memória. A publicação usa os carimbos locais do cartório para calcular a identidade, e a fila relê os mesmos instantes em UTC. O código real classificou a publicação como vigente no objeto original `(True, False)` e superada após a conversão `(True, True)`. A cura na serialização de `identidade_da_lavra` exige autorização fora do censo. A atribuição ao caso ORM permanece [nao verificado]. `app/ponto/services/cartorio.py:2262` · `app/ponto/portas/celula.py:1153,1180,1494,1595` · `app/chamados/reconciliador.py:1774,1815,1872`

O dublê das relavras sem frota precisa lidar com a ata inicialmente nula para que o teste chegue à escrita real. Nas falhas da nota e do S143, o reconciliador captura a falha estrutural e continua para outra fase que pode repetir o ato antes de efetuar o rollback. O primeiro ponto de captura fica fora do censo. `app/ponto/tests/test_folha_online_defasagem.py:376,380,382` · `app/chamados/reconciliador.py:1283,1821,2045,2049` · `app/chamados/signals.py:136,406`

## 11/12 20:17 · sessao 7c27ea7d64bb · - · - · origem=Ronald (tmux)

Reproduzi 23 erros em 47 testes. São 22 dublês `EC` sem `_state` e um dublê `Celula` sem `_state`. Os modelos reais herdam de `models.Model`, e a porta usa o alias para selecionar a conexão da consulta, do `atomic` e do marcador. `app/escala/models.py:871` · `app/escala/models.py:1646` · `app/ponto/portas/celula.py:319` · `app/ponto/portas/celula.py:363` · `app/ponto/portas/celula.py:831`

Com os dublês alinhados à interface e a asserção do INSERT atualizada para exigir o envelope completo da publicação, os 47 testes passaram em memória. A asserção de ausência de INSERT para o dia que volta a trabalhar foi preservada. Entreguei ao construtor as alterações verificadas sem editar arquivos. `app/ponto/tests/test_cadastro_futuro_sem_banco.py:143` · `app/ponto/tests/test_cadastro_futuro_sem_banco.py:269` · `app/ponto/tests/test_cadastro_futuro_sem_banco.py:294` · `app/ponto/tests/test_cadastro_futuro_sem_banco.py:320` · `app/ponto/tests/test_cadastro_futuro_sem_banco.py:472` · `app/ponto/portas/celula.py:1175`

## 11/12 20:16 · sessao d8d23530493b · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

**A9 verde em memória.** Passaram **155/155 testes e 54/54 selos**, sem falhas na candidata. O diff ficou nos três testes do censo. [Laudo e falhas da base](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:9) [nao verificado]

Os **sete mutantes da a8** falharam nas asserções esperadas, com zero erros. Eles restauram `pares=None`, indexam o mapa por instante, projetam a folga pelo dia civil, restauram o agrupador da autópsia, retiram a pré-adoção da impressão, forçam a releitura da grade ou esvaziam o conjunto de empresas guardadas. [Resultados por mutante](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:18)

O pareamento que produz **360/360 min** ficou registrado para **MOTOR-LE-O-TURNO**. A correção de negócio desse pareamento está [nao verificado]. [Registro](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:7)

O commit ficou pendente porque os metadados Git estão fora da área gravável. HEAD segue em `e30e71063`, e a mensagem do commit único está no fim do laudo. [Entrega](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:34)

## 11/12 20:15 · sessao c2504e8ccc13 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: comparar os TXT exportados de 10 e 11 com as rubricas corretas | onde: CLAUDE.md:223
JV1-MERGE-FILA	0	0	0	0	nao-medido	OBRA	DADO RASPADO:3–6 mostra 0 alvos, 0 afetados F2 na rubrica e 0 dias nas duas competências. Escopo do script e dinheiro já exportado [nao verificado]. O aval exige confirmar a ausência de dinheiro errado exportado para SAIDA-SIMPLES (CLAUDE.md:223).

## 11/12 20:15 · sessao 0ecc705f4a42 · PAR-PELO-TURNO · construtor · origem=Code

**P18 entregue na cópia. Resta um bloqueio fora do censo.** O selo E3 ainda proíbe a leitura de `intervalo_indenizavel` exigida pelo aval 2130. A asserção falhou em memória e o arquivo ficou fora do diff. [Laudo](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:1) · [Selo E3](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:179)

- **B1.** Motor, releitura e as duas lavras concordaram em **30 min descontados**, com **0 min indenizados na flag falsa** e **30 na verdadeira**, no 12×36 e no Comercial. O caso 14 publicou **60 devidos e zero indenizado**. O mutante restaura a derivação anterior e derruba cinco testes, com 15 falhas de asserção. [Provas e mutante](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:23) [nao verificado]
- **B5.** O calendário imprime **HE recusada** com o estado e o rótulo publicados pelo espelho. O mutante remove esse transporte, restaura **HE pendente** e derruba o teste do resumo. [Prova e mutante](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:24) [nao verificado]
- **Matriz B3.** A entrada às **06:00** conserva a colisão e os recortes de **29 e zero**. O mutante repõe **20:00** e o teste falha porque o C9 desaparece. [Prova e mutante](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:25) [nao verificado]

Em memória, passaram **70 testes no recorte PAR e 35 complementares**. O Django parou antes da coleta por falta de `django.core`. Persistência, suite integrada e produção seguem **[nao verificado]**. A certificação fica com Code e Opus. [Comandos e resultados](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:29) [nao verificado]

## 11/12 20:14 · sessao 552e4e820201 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: achado 1 | proximo: conferir os TXT ja exportados de 10 e 11 | onde: CLAUDE.md:223
JUIZ-DE-DONO-DO-DIA	1	1	1–2 (total exato [nao verificado])	0 reportados	nao-medido	OBRA	A saída fornecida registra `afetados 1`, `dias=0`, `valor=0` e `TXT_incomparavel` em cada mês. A ausência de erro no valor já exportado segue [nao verificado], condição para SAIDA-SIMPLES (CLAUDE.md:223). O ID vem do nome no cabeçalho (bin/sonda_leitura.sh:221). O comentário da primeira linha do script segue [nao verificado].

## 11/12 20:13 · sessao eda594ebe462 · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

Parei a c20 no censo fechado. O item 1 exige compartilhar duas guardas que hoje estão no corpo dos escritores. [app/r.md](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:9)

- O dedup por tipo e por chave exata roda antes do S148 em `registrar_batida`, arquivo fora da lista autorizada. [registro_batida.py:185](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/ponto/registro_batida.py:185)
- `DATA_EM_DISPUTA` combina a divergência de datas com `data_conferida_em` em um trecho fora dos intervalos de escrita enumerados, dentro de um arquivo autorizado. [materializacao.py:2161](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/chamados/services/materializacao.py:2161)

A única alteração foi `app/r.md`, com o MENOS-E-MAIS, o comando do recorte CI e a mensagem proposta. Cura, RED, GREEN e mutantes da c20 [nao verificado]. O commit está pendente, com os metadados Git fora das raízes graváveis. [app/r.md:16](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:16)

_12179 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
