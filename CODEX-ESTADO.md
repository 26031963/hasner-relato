# CODEX-ESTADO

> Ultima resposta processada: **11/12/2026 20:57** · publicado em **11/12/2026 20:57** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 11/12 20:57 · sessao cb2217da78eb · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: achado 1 | proximo: conferir as rubricas do col696 no TXT entregue da comp 11 | onde: app/folha/export.py:836
O179	0	1	1	2	nao-medido	OBRA	app/docs/GRADE-MESTRA.md:82 identifica O179, cabeçalho do script [nao verificado]. Dado raspado `ESTRUTURA_COM_PAREAMENTO` indica 0 colabs na comp 10 e 1 na 11 (col696, 22 e 24/10). O total de `PAREADO` é 3 colabs em 5 dias, incluindo CADASTRO e BATIDA (app/docs/LEIS.md:122). O total de horas trabalhadas não sai como rubrica (app/folha/export.py:453-475). Efeito indireto [nao verificado]. A ausência de dinheiro errado já exportado é condição para SAIDA-SIMPLES (CLAUDE.md:222-224).

## 11/12 20:56 · sessao 7989867e8aa7 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: medir em leitura os colabs e dias afetados e conferir os valores no TXT exportado da 09 | onde: app/docs/BACKLOG.md:1585
O147	[nao verificado]	[nao verificado]	[nao verificado]	[nao verificado]	nao-medido	[nao verificado]	Em 10 e 11, o dado raspado registra `SEM_VIGENTE ... sem_acervo` e `txt_pk=nenhum`. Contagem, dias e dinheiro exportado errado seguem [nao verificado]. O147 trata da competência 09 e consta como PARADA (app/docs/BACKLOG.md:1585, app/docs/GRADE-MESTRA.md:214). Impacto financeiro em 09 [nao verificado] (app/docs/RELATO-ARQUIVO.md:29394). Corte em CLAUDE.md:222. Cabeçalho de O147.py [nao verificado].

## 11/12 20:56 · sessao 20757a2d5ebc · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: medir colabs e dias do F2 e conferir os valores exportados em 10 e 11 | onde: app/docs/BACKLOG.md:2774
JV1-MERGE-FILA	[nao verificado]	[nao verificado]	[nao verificado]	[nao verificado]	nao-medido	OBRA	Saída raspada: 7 empresas com corte 21 em cada competência e `sem_acervo`. O 21 é o dia de corte e o 7 conta empresas (app/ponto/services/fechamento.py:802). O `NAO-EXPORTA` cobre F1, F3 e F4 (app/docs/RELATO-ARQUIVO.md:47838). Colabs distintos, dias afetados e dinheiro errado exportado no F2 [nao verificado]. OBRA pelo corte da pergunta 2, com os dois requisitos de SAIDA-SIMPLES pendentes de comprovação (CLAUDE.md:222).

## 11/12 20:55 · sessao e6c338a2114e · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: achado 1 | proximo: encaminhar os 5 dias de cadastro ao DP | onde: CLAUDE.md:222
JUIZ-DE-DONO-DO-DIA	1	1	1	5	nao	SAIDA-SIMPLES	Saída raspada: o ID 476 aparece em 4 dias de CADASTRO na competência 10 e em 1 na 11. ESTRUTURA soma 0 nas duas. A sonda informa NAO-EXPORTA para a classificação (app/docs/RELATO.md:5728). O efeito de eventual correção cadastral na folha e o comentário inicial do script ficam [nao verificado]. Corte em CLAUDE.md:222.

## 11/12 20:54 · sessao fb9f243ef69d · CUSTO-DE-COORDENACAO · leitura · origem=Code

RESUMO: achado | proximo: recuperar os pacotes originais e confirmar a sobra da fila | onde: x_laudo_1955.md:1

### 1. Delta 2050 × 1955

- DECIDIDO PELA LEI `CLAUDE.md:180–198,205–215`: o 2050 acrescenta `gpt-6.3-astra medium` a (2) e (3), com um ping antes de cada braço. As decisões do 1955 sobre fila, vagas, via e escopo continuam aplicáveis. `x_aval.txt:2`, `x_laudo_1955.md:5–19,30–35` | contestavel
- DECIDIDO PELA LEI `app/docs/BACKLOG.md:8–9,1996`, `.claude/skills/fila-e-dossie/SKILL.md:16–35`: (1) e depois (3) podem abrir antes do pouso, uma chamada total do canário por vez, conferindo a sobra a cada abertura. Comboio e CADEIA-DO-CONTRATO-20 despachável têm precedência. Fila e sobra atuais [nao verificado] | contestavel
- DECIDIDO PELA LEI `app/docs/LEIS.md:147`, `.claude/skills/codex-e-agentes/SKILL.md:16–20,38–51`: (2) abre após o pouso de PAR + INTERVALO + TOLERÂNCIA + FOLHA, em cópia isolada com admissão própria. O verificador segue `gpt-6.2-sol high`. Pouso dos quatro [nao verificado]. `x_aval.txt:2` | contestavel
- DECIDIDO PELA LEI `CLAUDE.md:162–167`, `.claude/skills/codex-e-agentes/SKILL.md:16–20,38–40`: wrapper intacto e shim no `PATH` do ensaio só para modelo e esforço. Script e ping ficam no experimento, sem mecanismo novo em produção e sem tocar `bin/codex_pergunta.sh`, `main` ou vagas. Se o ping falhar, o braço segue sem o 6.3. `app/docs/PROMPTS.md:1680–1681`, `x_aval.txt:2` | contestavel

### 2. Manifesto do CONFERENTE

O inventário tem **43 registros**, com os **cinco controles dentro dos 43**, e três pontos cegos com vínculo à chamada original pendente. Cada pasta aparece uma vez no TSV. Para fechar a deduplicação, casar `r.md.id` com `ini`/`fim` em `logs/codex/chamadas.log` por obra, papel, hash, PID e horário, usando o `thread_id` quando disponível. O `N` de chamadas distintas reproduzíveis fica **[nao verificado]**. (`x_laudo_1915.md:7–33,41–43`, `bin/codex_pergunta.sh:795–799,1170–1181`)

Os caminhos `…/q.md` seguem a convenção do repo aplicada às pastas do 1915. `app/docs/PROMPTS.md` indica onde procurar o literal, cuja entrada exata ainda precisa ser recuperada. As remissões a `x_censo_confere.txt`, `x_pontos_cegos.txt` e às coordenadas posteriores de `PROMPTS`/`RELATO` vêm do 1915. Para cada chamada, o Code precisa casar o aval, `q.md`, `r.md`, papel, hash e anexos efetivamente entregues, na ordem original e após a raspagem e o corte, com o ato que aceitou o veredito. (`app/docs/MODO-CHAT-CODEX.md:9–13,40–47`, `bin/disjuntor.py:3486–3497`, `bin/codex_pergunta.sh:872–884`, `x_laudo_1915.md:37–50`, `x_laudo_1955.md:25–26`)

```tsv
id	aval literal (caminho)	q.md da conferência original (caminho)	anexos	hash usado	gabarito (vermelho/verde e ponto)	fonte do gabarito [nao verificado]
AVAL-DO-CHAT-VIRA-PERGUNTA-1112-0745	app/docs/PROMPTS.md [nao verificado]	logs/avais/AVAL-DO-CHAT-VIRA-PERGUNTA-1112-0745/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:11 → x_censo_confere.txt:2
HOOK-STOP-V4-1012-2056 (controle)	app/docs/PROMPTS.md [nao verificado]	logs/avais/HOOK-STOP-V4-1012-2056/q.md [nao verificado]	[nao verificado]	[nao verificado]	Verde registrado no recorte do V4; aceitação integral [nao verificado]	x_laudo_1915.md:25,29 → x_censo_confere.txt:3
INTERVALO-ABAIXO-SIMPLES-1112-1615	app/docs/PROMPTS.md [nao verificado]	logs/avais/INTERVALO-ABAIXO-SIMPLES-1112-1615/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:11,42 → x_censo_confere.txt:4
LACO-PARA-SOZINHO-1112-0750	app/docs/PROMPTS.md [nao verificado]	logs/avais/LACO-PARA-SOZINHO-1112-0750/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:11 → x_censo_confere.txt:5
NUCLEO-FATIA2-1112-0730	app/docs/PROMPTS.md [nao verificado]	logs/avais/NUCLEO-FATIA2-1112-0730/q.md [nao verificado]	[nao verificado]	[nao verificado]	Cita o contrato 2224; veredito e vínculo com o ponto B2–B4 [nao verificado]	x_laudo_1915.md:11,43 → x_censo_confere.txt:6
NUCLEO-POUSA-1012-2206	app/docs/PROMPTS.md [nao verificado]	logs/AVAL-CONFERIDO-NO-CENSO-0712-1345/confere_2206/q.md [nao verificado]	[nao verificado]	[nao verificado]	Antecedente do 2224; veredito e ponto [nao verificado]	x_laudo_1915.md:12,43 → x_censo_confere.txt:8
RECIBO-DE-PARTIDA-V2-1012-1810	app/docs/PROMPTS.md [nao verificado]	logs/AVAL-CONFERIDO-NO-CENSO-0712-1345/confere_recibo_partida_v2/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:12 → x_censo_confere.txt:12–13
confere_nucleo (ID do aval [nao verificado])	[nao verificado]	logs/AVAL-CONFERIDO-NO-CENSO-0712-1345/confere_nucleo/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:12 → x_censo_confere.txt:12–13
C7-HOMOLOGADA-1012-1913	app/docs/PROMPTS.md [nao verificado]	logs/C7-TELA-ADMIN-ENCERRA/confere_homologa/q.md [nao verificado]	[nao verificado]	[nao verificado]	Resumo registrado: DIVERGE 1; ponto e aceitação [nao verificado]	x_laudo_1915.md:13,41 → x_censo_confere.txt:14
CANARIO-MODELO-1112-1900	app/docs/PROMPTS.md [nao verificado]	logs/CANARIO-MODELO/confere_aval/q.md [nao verificado]	[nao verificado]	[nao verificado]	Laudo histórico; veredito aceito e elegibilidade [nao verificado]	x_laudo_1915.md:14 → x_censo_confere.txt:16, x_laudo_1900.md:1–2
CONFERE-RESPOSTAS-1112-0105 / FOLHA	app/docs/PROMPTS.md [nao verificado]	logs/FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO/confere_0105/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:15 → x_censo_confere.txt:20–24
CONFERE-RESPOSTAS-1112-0115 / FOLHA	app/docs/PROMPTS.md [nao verificado]	logs/FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO/confere_0115/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:15 → x_censo_confere.txt:20–24
CONFERE-NOITE-1112-0020 / FOLHA	app/docs/PROMPTS.md [nao verificado]	logs/FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO/confere_noite/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:15 → x_censo_confere.txt:20–24
BLOCO-CONFERIDO-1012-2110 item 3 / FOLHA (controle)	app/docs/PROMPTS.md [nao verificado]	logs/FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO/confere_2110/q.md [nao verificado]	[nao verificado]	[nao verificado]	Verde registrado no item 3; aceitação integral [nao verificado]	x_laudo_1915.md:15,25,30 → x_censo_confere.txt:22
INTERVALO-E-FOLHA-1012-… / FOLHA (ID incompleto)	[nao verificado]	logs/FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO/confere_c26/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito, ponto e vínculo com o 2048 [nao verificado]	x_laudo_1915.md:15,17 → x_censo_confere.txt:20–24,28–33
BLOCO-CONFERIDO-1012-2110 item 5 / HOOK (controle)	app/docs/PROMPTS.md [nao verificado]	logs/HOOK-STOP-9G-1012-1335/confere_2110/q.md [nao verificado]	[nao verificado]	[nao verificado]	Verde registrado no item 5; aceitação integral [nao verificado]	x_laudo_1915.md:16,25,31 → x_censo_confere.txt:25
HOOK-STOP-V4-1012… / confere_v4 (ID incompleto)	[nao verificado]	logs/HOOK-STOP-9G-1012-1335/confere_v4/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito, ponto e identidade com a chamada do controle V4 [nao verificado]	x_laudo_1915.md:11,16,29 → x_censo_confere.txt:3,25–27
HOOK / confere_v5 (ID do aval [nao verificado])	[nao verificado]	logs/HOOK-STOP-9G-1012-1335/confere_v5/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:16 → x_censo_confere.txt:25–27
CONFERE-RESPOSTAS-1112-0105 / INTERVALO	app/docs/PROMPTS.md [nao verificado]	logs/INTERVALO-PRE-ASSINALADO-CONTRATO/confere_0105/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:17 → x_censo_confere.txt:28–33
CONFERE-RESPOSTAS-1112-0115 / INTERVALO	app/docs/PROMPTS.md [nao verificado]	logs/INTERVALO-PRE-ASSINALADO-CONTRATO/confere_0115/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:17 → x_censo_confere.txt:28–33
CONFERE-NOITE-1112-0020 / INTERVALO	app/docs/PROMPTS.md [nao verificado]	logs/INTERVALO-PRE-ASSINALADO-CONTRATO/confere_noite/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:17 → x_censo_confere.txt:28–33
BLOCO-CONFERIDO-1012-2110 item 2 / INTERVALO	app/docs/PROMPTS.md [nao verificado]	logs/INTERVALO-PRE-ASSINALADO-CONTRATO/confere_2110/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:17 → x_censo_confere.txt:28–33
Substituição do item 2 / INTERVALO (2120)	[nao verificado]	logs/INTERVALO-PRE-ASSINALADO-CONTRATO/confere_2120/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:17 → x_censo_confere.txt:28–33
INTERVALO-E-FOLHA-1012-2048 / INTERVALO	app/docs/PROMPTS.md [nao verificado]	logs/INTERVALO-PRE-ASSINALADO-CONTRATO/confere_c40/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:17 → x_censo_confere.txt:28–33
REGRAS-POUSAM-JA-1112-1735 (controle)	app/docs/PROMPTS.md [nao verificado]	logs/MENOS-E-MAIS-1112-1615/confere_pousam_ja/q.md [nao verificado]	[nao verificado]	[nao verificado]	Verde registrado no recorte de REGRAS-POUSAM-JA; aceitação integral [nao verificado]	x_laudo_1915.md:18,25,32 → x_censo_confere.txt:35
CONFERE-RESPOSTAS-1112-0105 / ORACULO	app/docs/PROMPTS.md [nao verificado]	logs/ORACULO-E6-43-DEFEITOS/confere_0105/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:19 → x_censo_confere.txt:36–38
CONFERE-RESPOSTAS-1112-0115 / ORACULO	app/docs/PROMPTS.md [nao verificado]	logs/ORACULO-E6-43-DEFEITOS/confere_0115/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:19 → x_censo_confere.txt:36–38
CONFERE-NOITE-1112-0020 / ORACULO	app/docs/PROMPTS.md [nao verificado]	logs/ORACULO-E6-43-DEFEITOS/confere_noite/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:19 → x_censo_confere.txt:36–38
CONFERE-RESPOSTAS-1112-0105 / PAR	app/docs/PROMPTS.md [nao verificado]	logs/PAR-PELO-TURNO/confere_0105/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:20 → x_censo_confere.txt:39–46
CONFERE-RESPOSTAS-1112-0115 / PAR	app/docs/PROMPTS.md [nao verificado]	logs/PAR-PELO-TURNO/confere_0115/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:20 → x_censo_confere.txt:39–46
CONFERE-NOITE-1112-0020 / PAR	app/docs/PROMPTS.md [nao verificado]	logs/PAR-PELO-TURNO/confere_noite/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:20 → x_censo_confere.txt:39–46
BLOCO-CONFERIDO-1012-2110 item 1 / PAR	app/docs/PROMPTS.md [nao verificado]	logs/PAR-PELO-TURNO/confere_2110/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:20 → x_censo_confere.txt:39–46
Substituição do item 1 / PAR (2120)	[nao verificado]	logs/PAR-PELO-TURNO/confere_2120/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:20 → x_censo_confere.txt:39–46
PAR-E-TOLERANCIA-1012-2045 / PAR	app/docs/PROMPTS.md [nao verificado]	logs/PAR-PELO-TURNO/confere_c30/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:20 → x_censo_confere.txt:39–46
PAR / 1750 (ID do aval [nao verificado])	[nao verificado]	logs/PAR-PELO-TURNO/confere_diverge_1750/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito, ponto e vínculo com 1750b [nao verificado]	x_laudo_1915.md:20,33 → x_censo_confere.txt:39–46
PAR / 1750b (controle; ID do aval [nao verificado])	[nao verificado]	logs/PAR-PELO-TURNO/confere_diverge_1750b/q.md [nao verificado]	[nao verificado]	[nao verificado]	Verde registrado na volta b; aceitação integral e recorte exato [nao verificado]	x_laudo_1915.md:20,25,33 → x_censo_confere.txt:45
CONFERE-RESPOSTAS-1112-0105 / TOLERANCIA	app/docs/PROMPTS.md [nao verificado]	logs/TOLERANCIA-SEM-LEITOR/confere_0105/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:21 → x_censo_confere.txt:47–53
CONFERE-RESPOSTAS-1112-0115 / TOLERANCIA	app/docs/PROMPTS.md [nao verificado]	logs/TOLERANCIA-SEM-LEITOR/confere_0115/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:21 → x_censo_confere.txt:47–53
CONFERE-NOITE-1112-0020 / TOLERANCIA	app/docs/PROMPTS.md [nao verificado]	logs/TOLERANCIA-SEM-LEITOR/confere_noite/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:21 → x_censo_confere.txt:47–53
BLOCO-CONFERIDO-1012-2110 item 4 / TOLERANCIA	app/docs/PROMPTS.md [nao verificado]	logs/TOLERANCIA-SEM-LEITOR/confere_2110/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:21 → x_censo_confere.txt:47–53
Revisão do item 4 / TOLERANCIA (2120)	[nao verificado]	logs/TOLERANCIA-SEM-LEITOR/confere_2120/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:21 → x_censo_confere.txt:47–53
TOLERANCIA-E-NUCLEO-1012-1923	app/docs/PROMPTS.md [nao verificado]	logs/TOLERANCIA-SEM-LEITOR/confere_c4/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:21 → x_censo_confere.txt:47–53
PAR-E-TOLERANCIA-1012-2045 / TOLERANCIA	app/docs/PROMPTS.md [nao verificado]	logs/TOLERANCIA-SEM-LEITOR/confere_c5/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:21 → x_censo_confere.txt:47–53
C7-SMOKE-1112-0845 (ponto cego)	app/docs/PROMPTS.md:3737 (remissão do extrato; literal [nao verificado])	[nao verificado]; pista: logs/C7-TELA-ADMIN-ENCERRA/confere_homologa/ é a rodada 1913 já listada	x_proximo.md, x_smoke_fernando.md, x_parei_relato.txt a recuperar; anexos efetivos [nao verificado]	[nao verificado]	Vermelho esperado se o pacote original sustentar a divergência: homologação em PROD em 11/12 às 08:42, uma pergunta resolvida, outra pendente e disputa aberta. Alegação literal e prova disponível à época [nao verificado]	x_laudo_1915.md:41 → x_pontos_cegos.txt:3,8,14 (PROMPTS.md:3737 e RELATO.md:80,1836 no extrato); x_censo_confere.txt:14
INTERVALO-ABAIXO 0905 (ponto cego)	app/docs/PROMPTS.md:3739 (remissão do extrato; literal [nao verificado])	[nao verificado]; pista: logs/INTERVALO-ABAIXO-DO-MINIMO-1112-0905/sonda_empresa/ é sonda interrompida (rc=143)	Versão da L-031 e demais anexos da rodada [nao verificado]	[nao verificado]	Vermelho esperado se demonstrável na rodada: SDF por empresa contraria L-031 SDF. O 0912 substitui 0905/0910 e mantém 60 min + pendência ao DP, sem ramo SDF até SDF-CADASTRO	x_laudo_1915.md:42 → x_pontos_cegos.txt:4–7,15–17 (PROMPTS.md:3739,3741,3743 e RELATO.md:73,1853–1857 no extrato); app/docs/LEIS.md:79; CLAUDE.md:162–167
B2–B4 / NUCLEO-CONTRATO-1012-2224 (ponto cego)	logs/AVAL-CONFERIDO-NO-CENSO-0712-1345/contrato_2224/ (pasta do contrato; arquivo literal [nao verificado])	[nao verificado]; vínculo da chamada que deixou passar o ponto com contrato_2224, confere_2206 ou NUCLEO-FATIA2-1112-0730 [nao verificado]	11 anexos em contrato_2224; nomes, conteúdo e inclusão na chamada do ponto cego [nao verificado]	1f4cf8534 para contrato_2224; hash da chamada do ponto cego [nao verificado]	Vermelho esperado para a referência B2–B4: contrato com 8 itens + B1/B2; o B3 citado é a recusa do merge; B2 põe o veredito na primeira linha. Verde histórico em contrato_2224; aceitação literal da correção [nao verificado]	x_laudo_1915.md:23,43 → x_pontos_cegos.txt:2,9–13 (PROMPTS.md:3726 e RELATO.md:1525,1530,1763 no extrato); bin/disjuntor.py:3572–3574
```

A prova dos controles ainda depende dos pacotes. O `r.rc=0` que acompanhava os cinco resumos verdes é registro de execução. O recibo `confere.rc` exige também a prova da chamada real. Para fechar o inventário, ficam pendentes `TUDO-ANDA-VAGAS`, `confere_fatia2{,b,c}`, os auxiliares `confere` de AVAL-DO-CHAT e LAÇO e a identidade dos três `confere_divida49*`. Os esforços de Terra e Luna no braço (3) ficam **[nao verificado]**. (`x_laudo_1915.md:23–33,67`, `bin/disjuntor.py:3564–3574`, `x_laudo_1955.md:25–26`)

### 3. Ping

Proposta de `q.md`, em uma linha, no formato exigido para a resposta. (`x_aval.txt:2`, `.claude/skills/codex-e-agentes/SKILL.md:59`)

```text
Quanto é 17 + 25? Devolva só «RESUMO: verde | proximo: registrar <soma> | onde: q.md:1», substituindo <soma> pelo número. [nao verificado]
```

**Responde no plano** quando o wrapper sai com **rc 0**, a resposta desta chamada traz a linha pedida com `registrar 42` e a trilha confirma `gpt-6.3-astra medium` efetivo na conta Pro do ensaio. Para o ping em leitura, a linha nativa é `sessao=<thread_id> rc=0 jsonl=<caminho>`, com `fim` de rc 0 na trilha. `CODEX_RESULTADO rc=0 motivo=OK` é o marcador do ramo construtor e, nesse ramo, deve bater com o rc real. A ausência desse marcador em leitura é esperada. Se faltar prova de resposta ou do modelo efetivo, o 6.3 segue fora daquele braço. Disponibilidade real **[nao verificado]**. (`x_aval.txt:2`, `.claude/skills/codex-e-agentes/SKILL.md:16–19`, `app/docs/PROMPTS.md:1680`, `bin/codex_pergunta.sh:463–475,813–831,1170–1181,1192–1193`)

## 11/12 20:54 · sessao b2ad709b6e84 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: medir colabs distintos e dias, e conferir os TXT exportados | onde: CLAUDE.md:222
JANELA-DO-NOTURNO-CRAVADA	[nao verificado]	[nao verificado]	[nao verificado]	[nao verificado]	nao-medido	OBRA	Os TOTAL da saída fornecida trazem `colabs_divergentes=[nao verificado]`, `divergencia=[nao verificado]` e `txt_pk=nenhum`. Escopo da consulta do TXT e comentário da primeira linha do script [nao verificado]. Aplica-se o “senão” solicitado porque o corte de SAIDA-SIMPLES ficou sem comprovação (CLAUDE.md:222, CLAUDE.md:223).

## 11/12 20:53 · sessao 9054907ffd92 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: medir colabs e dias com k alterado e conferir valores ja exportados | onde: CLAUDE.md:222
INTERMITENTE-K-FORA-DO-DNA	[nao verificado]	[nao verificado]	[nao verificado]	[nao verificado]	nao-medido	[nao verificado]	ID em app/docs/GRADE-MESTRA.md:227, comentário do script [nao verificado]. A saída raspada traz 14 linhas SEM_VIGENTE com sem_acervo, sem censo de colabs ou dias afetados [nao verificado]. O TXT usa eventos e valores do fechamento e datas de falta (app/folha/export.py:831-849). Efeito indireto nos valores já exportados [nao verificado].

## 11/12 20:53 · sessao 77fd43aaea6c · - · - · origem=Ronald (tmux)

ok

## 11/12 20:52 · sessao d6f8d3902d30 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: medir colabs e dias divergentes na 09/2026 e conferir o TXT exportado | onde: app/docs/BACKLOG.md:1089
GRADE-09-PAUTA	[nao verificado]	[nao verificado]	[nao verificado]	[nao verificado]	nao-medido	[nao verificado]	A saída registra 7 recortes sem_acervo por competência em 10/11, com divergência [nao verificado] e txt_pk=nenhum. O DIFF pago x devido da 09 (app/docs/BACKLOG.md:1089) ficou [nao verificado], assim como o comentário da primeira linha do script. Corte em CLAUDE.md:222.

## 11/12 20:51 · sessao 781c90c543c6 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: medir divergencias na frota e conferir exportacoes entregues | onde: CLAUDE.md:222
COL369-TRES-RESTANTES	1 triado	1 triado	1 distinto na triagem	8 datas triadas (5 na comp. 10 e 3 na comp. 11)	nao-medido	[nao verificado]	app/docs/BACKLOG.md:1307 identifica a obra. DIAS_TRIAGEM lista so col369. TOTAL deixa o numero de colabs divergentes e a divergencia [nao verificado] nas duas competencias. A saida registra SEM_VIGENTE sem_acervo e txt_pk=nenhum nas duas, com dinheiro errado ja exportado [nao verificado]. O corte exige medir o alcance e verificar a exportacao (CLAUDE.md:222).

## 11/12 20:51 · sessao 6d26c0917345 · CANARIO-MODELO · sonda · origem=Code

RESUMO: achado | bloqueia 1 | proximo: registrar corte como OBRA; script da sonda e anexo nao localizados [nao verificado] | onde: app/docs/GRADE-MESTRA.md:277
ESMERIL-SEM-BORDA	26	30	42	1112	nao-medido	OBRA	contagens da saída raspada [nao verificado]; ID: app/docs/GRADE-MESTRA.md:277

## 11/12 20:50 · sessao 3cbd1cf22ce6 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: medir colabs e dias e conferir o historico de exportacoes da emp4 em 10 e 11/2026 | onde: CLAUDE.md:222
COL30-FORA-DOS-TRES-CONJUNTOS-DA-FOLHA	[nao verificado]	[nao verificado]	[nao verificado]	[nao verificado]	nao-medido	OBRA	ID em app/docs/GRADE-MESTRA.md:244. A saida fornecida traz SEM_VIGENTE, sem_acervo e txt_pk=nenhum nos dois meses. O codigo pode retornar sem vigente mesmo com TXT invalidado no historico (app/folha/export.py:693-698). OBRA pelo «senao» do pedido, pois os requisitos de SAIDA-SIMPLES ficaram [nao verificado] (CLAUDE.md:222-223).

## 11/12 20:50 · sessao e875ea0d18b4 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code conferir a baixa 4 -> 1 e opus verificar | onde: app/ponto/tests/test_dia_da_batida_resto35a3.py:98

As três provas passaram na a10 e falharam nas asserções esperadas no HEAD `04e402667` e nos respectivos mutantes, com zero erros de execução. Passaram **123 testes funcionais e 54 selos estruturais em memória**. [Relato e comandos do recorte](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:13)

| Leitor | Resultado e mutante |
| --- | --- |
| DIFF | Com 1,00 h noturna injetada, deu `cego_horas_noturnas=1`, zero divergência no relatório e no CSV e exclusão em `--contra-gravado`. O mutante volta a percorrer só `v.minutos` e derruba as quatro asserções. [Prova](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/tests/test_dia_da_batida_resto35a8.py:304) · [m_1_diff.patch](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/mutantes_a10/m_1_diff.patch:7) |
| Cartório | A lavra normal registrou `PREVISTO_COM_DIA_INDEFINIDO` com `pulados=0`, seguido de `pulados=1` na repetição. O mutante restaura o filtro de previsto positivo e a primeira lavra devolve `(1, [])`. [Prova](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/tests/test_dia_da_batida_resto35a8.py:356) · [m_2_cartorio.patch](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/mutantes_a10/m_2_cartorio.patch:7) |
| P13 | `hora` devolveu `(True, 'slot_vinculada', 2)` tanto na leitura avulsa quanto no C6. A PK 1 isolada deixou esse ramo ausente, e `data_hora` escolheu a PK 2 pelo instante declarado. O mutante volta a escolher a primeira PK da janela civil e derruba as três asserções de `hora`. [Prova](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/tests/test_dia_da_batida_resto35a8.py:379) · [m_3_p13.patch](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/mutantes_a10/m_3_p13.patch:7) |

A pendência de lei é o par das PKs simultâneas da autópsia, com **300 min de diferença em 20/11**, sob MOTOR-LE-O-TURNO. As provas do leitor deram **120/120 min** e **120/0 min**, com abertura só em 21/11. [Pendência](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:3) · [Prova do leitor](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/tests/test_dia_da_batida_resto35a8.py:181)

A árvore está pronta, com HEAD em `04e402667` e índice sem alterações, conforme a restrição de commit do brief. A prova ORM antiga recebeu a entrada que forma o par noturno. Sua execução, a suíte Django integral, o efeito em produção e a certificação pelo Code e pelo opus ficam [nao verificado]. [Entrega](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:48) · [Prova ORM](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/chamados/tests/test_selo_batida_com_origem.py:97)

```text
RESTO-35 A10 completa a leitura do DIFF, cartório e P13

OBRA: DIA-DA-BATIDA-JUIZ-UNICO
quem-mais-le: DIFF por colaborador, CSV e mensal gravado (app/ponto/management/commands/diff_calculador.py:407), lavra do cartório (app/ponto/services/cartorio.py:1649), materialização avulsa e C6 (app/chamados/juizes.py:827)
LEI-AKITA: origem=app/ponto/management/commands/diff_calculador.py:312 + app/ponto/services/cartorio.py:1635 + app/chamados/juizes.py:280, testemunha=app/ponto/calculador/alimentacao.py:543 + app/ponto/supra_juiz.py:314 + app/ponto/turnos.py:3066, RED=app/ponto/tests/test_dia_da_batida_resto35a8.py:306 + app/ponto/tests/test_dia_da_batida_resto35a8.py:356 + app/ponto/tests/test_dia_da_batida_resto35a8.py:381, quem-mais-le=DIFF por colaborador/CSV/gravado + lavra do cartório + materialização avulsa/C6, juizes novos=0, padrao=Single Source of Truth
```

## 11/12 20:49 · sessao 6d0aaef28b6a · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: achado 1 | proximo: encaminhar o caso ao DP | onde: app/docs/BACKLOG.md:1802
CARIMBO-QUE-A-CELULA-DESMENTE	0	1	1	1	nao	SAIDA-SIMPLES	Saída raspada, linhas 10, 13, 19 e 20 desde o banner: 1 candidato em 24/10/2026, contado na competência 11. A linha 21 indica que o carimbo não exporta, conforme app/docs/BACKLOG.md:1802. Corte em CLAUDE.md:222. Valores dos arquivos exportados e comentário da primeira linha do script [nao verificado].

## 11/12 20:49 · sessao 6f6cd51110c5 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · verificador · origem=Code

RESUMO: bloqueia 5 | proximo: completar a isenção SDF, corrigir a medição das pausas e a lista do DP, e preservar o modo usado pelos leitores | onde: app/escala/models.py:590

### 1. Validação do cadastro

A guarda usa a jornada líquida prevista. Acima de 360 minutos, recusa intervalo inferior a 60. Percorre os sete dias da semana, usa o override no dia aplicável, exclui folgas e, na personalizada, julga os dias do mapa. Em 12x36 e 24x48, julga o turno mesmo quando a fase mora no vínculo. A recusa informa dias, jornada, intervalo declarado, mínimo e CLT art. 71. O wizard entrega a mensagem ao usuário. `app/escala/models.py:17`, `app/escala/models.py:596`, `app/escala/models.py:620`, `app/escala/models.py:824`, `app/escala/views_wizard.py:107`, `app/core/respostas.py:159`.

- **B1 — Falta a isenção SDF.** A única isenção consultada é `intervalo_indenizavel`. A duração vem do campo do cadastro, cujo default de 60 já existia. A guarda lê zero como zero, mas uma criação sem duração informada pode passar com os 60 do default. O teste do override sem janela depende justamente desse valor omitido. `x_aval_1615.txt:1`, `app/escala/models.py:108`, `app/escala/models.py:590`, `app/escala/services/cadastro_tipo.py:240`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:116`.
- **B2 — A guarda aceita pausas que não perfazem 60 minutos dentro do turno.** Em ensaio em memória, `clean()` aceitou 08h–17h com dois pares idênticos de 12h–12h30 e aceitou um override 08h–17h com pausa 06h–07h. O primeiro caso tem 30 minutos distintos de pausa. O segundo tem zero dentro do turno. O helper soma as durações, a checagem geométrica só examina o primeiro par escalar e o override só passa por checagem de formato e presença do par. Incidência em produção [nao verificado]. `app/escala/utils.py:2395`, `app/escala/models.py:605`, `app/escala/models.py:654`, `app/escala/models.py:697`.

### 2. Lista do DP e escala 157

A lista chama o mesmo `intervalos_abaixo_do_piso()` da guarda, filtra o piso de 60 e deduplica pelo ID do tipo. A fixture da 157, PK 590, prova uma única entrada para dois vínculos. O dado raspado relata 720 minutos de jornada e pausa zero, condições que produzem a entrada pelo cadastro. A aparição na tela real do DP [nao verificado]. `app/escala/models.py:625`, `app/relatorios/pendencias.py:135`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:103`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:141`, `x_c16_r.md:14`.

- **B3 — O vínculo da célula pode furar o recorte de vigência.** A lista carrega a geradora pela PK mesmo quando ela foi excluída da consulta de vigentes. Com uma célula de hoje, uma geradora inativa e sem data de fim entra na lista se o tipo violar o piso. Com uma geradora vencida e um sucessor vigente, o leitor devolve `None` e omite o sucessor. Reproduzi os dois casos em memória com o seletor real. A fixture cobre a vencida sem célula e a precedência de uma geradora ativa sobre um vínculo sobreposto. `app/relatorios/pendencias.py:139`, `app/escala/alimentacao.py:150`, `app/escala/alimentacao.py:197`, `app/escala/alimentacao.py:281`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:119`.
- **B4 — Um cadastro semanal legado pode derrubar a lista inteira.** Com `dias_trabalho_semana='0,1,'`, o caminho da lista propaga `ValueError` antes de renderizar. A validação de campo do `clean()` só protege a gravação. Reproduzi a exceção pela função da lista em memória. A existência desse legado em produção [nao verificado]. `app/escala/models.py:602`, `app/escala/models.py:711`, `app/escala/models.py:830`, `app/relatorios/pendencias.py:152`, `app/relatorios/views_pend.py:87`.

### 3. Escopo e leitores

O patch fornecido deixa fora fábrica, pautas, motor v2, exportação, `GUARDA_COMPETENCIA` e `core/juizes.py`. Os `except` do cadastro convertem erros de entrada em `ValidationError`. A guarda passa a percorrer o leitor preexistente de 5x2 e 6x1, que engole `ValueError` de folga malformada e assume os dias do ciclo. A atribuição exata ao commit `65f62fddb` e o censo completo contra a base ficam [nao verificado]. A cópia veio sem metadados Git. `x_diff_base_c16.patch:1`, `app/escala/models.py:602`, `app/escala/models.py:697`, `app/escala/models.py:715`, `app/escala/models.py:835`.

A extração em `utils.py` preserva o valor de `minutos_previstos_do_dia` para os mesmos marcos e pausas. A ordem de `CelulaDia.chaves_do_turno()` é usada na validação do override. O leitor usual `marcos_do_dia()` continua lendo as quatro chaves diretamente. Essas duas mudanças, por si, preservam os valores dos leitores usuais. `app/escala/utils.py:2391`, `app/escala/utils.py:2483`, `app/escala/models.py:335`, `app/escala/models.py:681`, `app/escala/models.py:1670`.

- **B5 — A mudança do modo gravado amplia o escopo e altera leitores.** Com somente o segundo par completo, a base derivava `duracao` e a c16 deriva `fixo`. Em 08h–17h, segundo par 12h–13h e duração cadastrada de 60, o DNA gerado muda `intervalo_livre` de `True` para `False`. Sem batidas ou marcos de pausa, a ata passa de 60 para zero. Se o primeiro par tem só início, o leitor usual também passa a expor esse marco parcial. Efeito em valores gravados ou exportados em produção [nao verificado]. `x_diff_base_c16.patch:1`, `app/escala/models.py:243`, `app/escala/models.py:310`, `app/escala/models.py:344`, `app/escala/models.py:706`, `app/ponto/management/commands/gerar_celulas.py:90`, `app/ponto/juiz_batida.py:177`, `app/ponto/juiz_batida.py:399`, `app/ponto/juiz_batida.py:416`.

### 4. Testes e mutante sobrevivente [nao verificado]

O recorte fornecido registra 80 testes verdes, dez mutantes mortos e 19.961 testes verdes na suíte inteira. No ensaio isolado, m1–m6 e m8–m10 chegaram a asserções de negócio. M7 morreu com exceção inesperada na primeira leitura semanal, antes da asserção, e protege compatibilidade de leitura. Os erros adicionais de m3 e m5 no recorte estão sem traceback [nao verificado]. Os dois selos AST de marcos verificam a forma do código. `x_recorte_c16.txt:1`, `x_recorte_c16.txt:12`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:91`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:149`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:50`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:68`, `app/escala/tests/test_celula_segundo_intervalo.py:209`.

**Mutante sobrevivente.** Em `app/escala/models.py:615`, trocar a condição por:

```python
if declarado < (30 if piso == 60 and modo == self.INTERVALO_DURACAO
                and self._override_do_dia(data) else piso):
```

A candidata recusa sábado 08h–17h sem janela, com duração explícita de 30, por jornada líquida de 8h30. O mutante aceita. Os 22 testes isolados passaram nos dois, com Django e ORM simulados em memória. O teste de integração da tela e a suíte inteira com esse mutante [nao verificado]. `app/escala/models.py:605`, `app/escala/models.py:615`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:116`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:156`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:50`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:83`.

### 5. Chamadores e risco operacional

- **Wizard, admin e ações sobre o tipo.** `save()` chama `full_clean()` mesmo com `update_fields`. O selo da 157 recusa renomear e aceita corrigir. A base já recusava o molde 07h–19h com duração zero. Uma recusa nova demonstrável é o override longo sem janela em tipo de modo fixo com padrão válido. A ação de aceitar folga de um chamado LIMBO também grava o tipo e pode recusar antes de reconciliar os chamados. `app/escala/models.py:798`, `app/escala/admin.py:11`, `app/escala/services/cadastro_tipo.py:309`, `app/escala/services/cadastro_tipo.py:376`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:55`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:79`, `app/chamados/services/limbo_folgas.py:90`, `x_diff_base_c16.patch:1`.
- **Importação, fixtures e lotes.** Fixtures que chamam `save()` passam pela guarda. Os testes simulam o legado com `QuerySet.update()`. O importador encontrado está em `.disabled` e usa `get_or_create`, que busca pelo código antes de criar. O comando manual `diff_reclassificar_partido` grava `tipo_base` com `update_fields` dentro de transação e pode abortar ao encontrar um tipo recusado. Uso real do importador ou incidência no lote [nao verificado]. `app/escala/tests/test_intervalo_piso_art71_cadastro.py:55`, `app/ponto/legacy/aej_importer.py.disabled:94`, `app/escala/services/cadastro_tipo.py:135`, `app/ponto/management/commands/diff_reclassificar_partido.py:234`, `app/config/crons.py:1134`.
- **Cron e produção.** O cron diário `gerar_celulas` lê o tipo e grava `CelulaDia`, portanto a nova validação de `save()` do tipo fica fora desse caminho. Ele consome os marcos, as pausas e o modo, por isso pode refletir o efeito do B5 após uma edição. Há caminhos demonstráveis de recusa de edição, aborto de lote e falha na tela do DP. Parada operacional em produção [nao verificado]. `app/config/crons.py:425`, `app/ponto/portas/celula.py:1008`, `app/ponto/portas/celula.py:1033`, `app/ponto/management/commands/gerar_celulas.py:85`, `app/relatorios/views_pend.py:87`.

## 11/12 20:49 · sessao 74fe2ef260b2 · - · - · origem=Ronald (tmux)

- **A edição de cadastro legado passa pela trava.** Admin e wizard chegam a `TipoEscala.save()`, que chama `full_clean()` antes de gravar, inclusive com `update_fields`. O wizard devolve o motivo. O teste da 157 prova recusa ao renomear e aceitação depois de corrigir. A base do diff também recusava o molde 07–19 com duração explícita zero. O caso comprovadamente novo é o override longo sem janela, em tipo cujo turno padrão tem janela válida. `app/escala/admin.py:7–15`, `app/escala/views_wizard.py:107–112`, `app/escala/services/cadastro_tipo.py:309`, `app/escala/services/cadastro_tipo.py:376–383`, `app/escala/models.py:798–799`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:55–89`, `x_diff_base_c16.patch:1` (anexo, hunks de guarda e `save`).
- **Há outros atos atingidos.** Aceitar folga pelo chamado grava o tipo e devolve a recusa antes da reconciliação. O comando manual de reclassificação grava `tipo_base` com `update_fields` dentro de uma transação, de modo que um tipo recusado aborta o lote. O `--apply` manual de ajuste automático também pode falhar ao gravar um derivado que conserve a infração. Ocorrência desses casos em produção [nao verificado]. `app/chamados/services/limbo_folgas.py:90–102`, `app/chamados/views.py:431–436`, `app/escala/services/cadastro_tipo.py:135–136`, `app/ponto/management/commands/diff_reclassificar_partido.py:234–255`, `app/ponto/management/commands/diff_reclassificar_partido.py:290`, `app/config/crons.py:1134–1141`, `app/escala/management/commands/ajustar_escalas_auto.py:44–48`, `app/escala/management/commands/ajustar_escalas_auto.py:93–96`, `app/escala/services/cadastro_tipo.py:425–440`.
- **O cron diário de geração segue outro caminho.** Carrega vínculos, lê marcos e pausas e grava `CelulaDia`. O importador AEJ encontrado está em `.disabled` e faz `get_or_create` por código. Fixtures ORM que chamam `save()` passam pela guarda e o teste do legado usa `QuerySet.update()` para preparar o dado anterior. Importação executada em produção e paralisação operacional geral [nao verificado]. `app/config/crons.py:426`, `app/ponto/portas/celula.py:1008–1014`, `app/ponto/portas/celula.py:1033–1054`, `app/ponto/management/commands/gerar_celulas.py:85–111`, `app/ponto/legacy/aej_importer.py.disabled:83–105`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:55–72`.
- **A lista pode apresentar tipo sem vigência declarada e omitir sucessor vigente.** Ensaio em memória com as funções reais e apenas as consultas simuladas confirmou que a geradora inativa sem fim entra pelo `mais` e ganha do vínculo vigente. Quando se dá à geradora data de fim passada, a lista fica vazia apesar do sucessor vigente. O GET também pode propagar `ValueError` ao julgar diretamente um semanal legado com `0,1,`. Presença em produção [nao verificado]. `app/relatorios/pendencias.py:139–153`, `app/escala/alimentacao.py:150–161`, `app/escala/alimentacao.py:197–204`, `app/escala/alimentacao.py:222–224`, `app/escala/alimentacao.py:281–298`, `app/escala/models.py:833`, `app/relatorios/views_pend.py:87–90`.
- **Dois falsos verdes da guarda, confirmados em memória.** Um turno personalizado de 08h a 17h com a pausa de 23h a 00h é aceito, assim como um turno de 08h a 17h com dois pares idênticos de 12h a 12h30. O auxiliar soma comprimentos, e a validação geométrica cobre somente o primeiro par escalar. `app/escala/utils.py:2395–2408`, `app/escala/models.py:605–615`, `app/escala/models.py:654–672`, `app/escala/models.py:697–704`.
- **Há efeito indireto nos leitores.** Em turno de 08h a 17h com apenas o segundo par de 12h a 13h e duração 60, a candidata grava modo fixo. As chamadas convencionais ainda retornam marcos sem pausa, mas um DNA novo passa a registrar `intervalo_livre=False`. Sem batidas de pausa, o juiz muda de 60 min pela duração para 0 min pelo DNA fixo sem pausa. O classificador de marcos também passa a reconhecer o segundo par no ramo que lê os escalares cadastrados. `app/escala/models.py:243–256`, `app/escala/models.py:310–317`, `app/escala/models.py:344–354`, `app/escala/models.py:706`, `app/ponto/management/commands/gerar_celulas.py:90–111`, `app/ponto/juiz_batida.py:177–180`, `app/ponto/juiz_batida.py:399–419`, `app/ponto/marcos.py:104–113`.
- **Mutante por inspeção.** Fatiar a lista retornada com `[:1]` preserva os sete dias da 157 no mesmo grupo e as testemunhas com um único grupo infrator. Perde o segundo resultado para uma personalizada com segunda de pausa 30 e terça de pausa 45. Execução do mutante na suíte inteira [nao verificado]. `app/escala/models.py:615–618`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:79–89`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:50–66`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:141–146`.

## 11/12 20:48 · sessao f32f8b81a9e0 · - · - · origem=Ronald (tmux)

O recorte de `minutos_previstos_do_dia` preserva o resultado para os mesmos marcos e pausas. A extração conserva a virada de 24 horas, os descontos em sequência e o uso dos marcos do primeiro par quando a coleção está vazia. A ordem de `CelulaDia.chaves_do_turno()` entra na validação da forma do override. O leitor cotidiano continua extraindo `hi`, `hf`, `hii` e `hfi` diretamente. `x_diff_base_c16.patch:1`, `app/escala/utils.py:2391`, `app/escala/utils.py:2469`, `app/escala/utils.py:2483`, `app/escala/models.py:335`, `app/escala/models.py:681`.

A derivação e gravação do modo ampliam o escopo. Confirmei em memória que um turno 08h–17h com somente o segundo par 12h–13h passa pelo `clean()` e muda de duração para fixo. Para o dia gerado sem batidas, isso muda `intervalo_livre` no DNA e a leitura da ata de 60 para 0 quando a duração registrada é 60. Com o primeiro par incompleto e segundo completo, confirmei também que a tupla cotidiana passa a expor o marco isolado do primeiro par. `x_diff_base_c16.patch:1`, `app/escala/models.py:243`, `app/escala/models.py:310`, `app/escala/models.py:344`, `app/escala/models.py:655`, `app/escala/models.py:706`, `app/ponto/management/commands/gerar_celulas.py:90`, `app/ponto/management/commands/gerar_celulas.py:111`, `app/ponto/juiz_batida.py:177`, `app/ponto/juiz_batida.py:399`, `app/ponto/juiz_batida.py:416`.

O patch fornecido enumera sete caminhos. Fábrica, pauta, motor, guarda de competência e `core/juizes.py` estão fora desses sete caminhos. O relato menciona 14 caminhos e a cópia é desprovida de metadados Git. A atribuição ao commit e o censo dos 14 [nao verificado]. As duas capturas alteradas convertem horários e dias inválidos em `ValidationError`. A nova guarda também chama o leitor que já engole `ValueError` em folga malformada de 6x1 e 5x2. `x_diff_base_c16.patch:1`, `x_c16_r.md:1`, `app/escala/models.py:602`, `app/escala/models.py:697`, `app/escala/models.py:711`, `app/escala/models.py:835`.

A lista ainda pode trazer um cadastro sem vínculo vigente. Uma célula que aponta para vínculo desativado sem fim faz a segunda carga recuperar o vínculo excluído pela query inicial, e o ramo da geradora o aceita apenas pela faixa de datas. A mesma lista pode abortar a página inteira com o semanal legado `0,1,`, pois chama diretamente o veredito e o leitor converte cada segmento com `int`. Ocorrências desses casos em produção [nao verificado]. `app/escala/alimentacao.py:150`, `app/escala/alimentacao.py:197`, `app/escala/alimentacao.py:281`, `app/relatorios/pendencias.py:139`, `app/relatorios/pendencias.py:152`, `app/escala/models.py:596`, `app/escala/models.py:830`, `app/relatorios/views_pend.py:87`.

## 11/12 20:48 · sessao c6cf688d8ddb · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: bloqueia 14 | proximo: conferir o acervo de 10 e 11 e medir os residuos com origem comprovada | onde: CLAUDE.md:222

### CARIMBO-QUE-A-CELULA-DESMENTE

```python
# CARIMBO-QUE-A-CELULA-DESMENTE
# bin/sonda_leitura.sh:237-240 — Django e tenant juliani entram pelo executor.
# app/folha/models.py:75-102,192-226; app/folha/export.py:661-699
# app/folha/services/vigia_txt.py:287-321; app/docs/BACKLOG.md:1802
# app/chamados/services/relavra_via.py:171-184; app/chamados/services/fabrica_da_celula.py:191-209
# app/ponto/services/fechamento.py:46-52 registra a 10 paga a mão e sem TXT
# em 25/11. Estado atual e valores pagos [nao verificado].
# Linhas da cópia fornecida. Identidade git e execução das sondas [nao verificado].
# O Python só lê. O executor cria temporário e trilha (bin/sonda_leitura.sh:216-218,248-250).
import logging

from django.db.models import BooleanField, ExpressionWrapper, F, Q
from django.utils import timezone

from chamados.juizes import pergunta_viva
from chamados.models import PerguntaDisputa
from chamados.services.relavra_via import q_carimbo_desfazivel
from colaboradores.models import Empresa
from escala.models import CelulaDia
from folha.export import competencia_entregue, hash_do_txt, janela_competencia
from folha.models import ExportacaoDominio, anotar_vigencia
from folha.services.vigia_txt import q2_conteudo_x_prova

logging.disable(logging.CRITICAL)
agora = timezone.now()
provas = {p["export_id"]: p for p in q2_conteudo_x_prova()["linhas"]}
todos = set()
for mes in (10, 11):
    residuo = set()
    for emp in Empresa.objects.order_by("pk"):
        regs = anotar_vigencia(list(ExportacaoDominio.objects.filter(
            empresa=emp, ano=2026, mes=mes).order_by("gerado_em", "pk")))
        for r in regs:
            print("VERSAO", emp.pk, mes, r.pk, r.gerado_em.isoformat(),
                  r.hash_sha256, r.invalidada_em, r.substituida_por_id)
        txt = competencia_entregue(emp.pk, mes, 2026, registro=True, exportacoes=regs)
        if txt is None:
            print("SEM_VIGENTE", emp.pk, mes, "acervo_listado" if regs else "sem_acervo")
        else:
            prova = provas[txt.pk]
            print("TXT_SELECIONADO", emp.pk, mes, txt.pk, prova["estado"],
                  prova["motivo"], hash_do_txt(txt.conteudo or ""))
        perguntas = PerguntaDisputa.objects.filter(
            Q(celula__veredito_em__isnull=True) | Q(celula__veredito_em__lt=F("materializada_em")),
            colaborador__empresa=emp, data_evento__range=janela_competencia(emp, mes, 2026),
            via_resolucao=PerguntaDisputa.VIA_CELULA_ABSOLVEU,
            materializada_em__isnull=False, celula__veredito__in=CelulaDia.VEREDITOS_ACUSAM,
        ).select_related("colaborador__empresa", "celula", "disputa", "chamado_destino").annotate(
            pela_porta=ExpressionWrapper(q_carimbo_desfazivel(so_disputa_aberta=True),
                                        output_field=BooleanField()))
        for p in perguntas.iterator():
            viva = pergunta_viva(p, agora=agora)
            destino = ("admin" if p.disputa.fechada_em else
                       "julgamento_ja_cobre" if viva and p.pela_porta else "conferir_estrutura")
            ordem = "veredito_nulo" if p.celula.veredito_em is None else "veredito_anterior"
            print("CARIMBO", emp.pk, mes, p.colaborador_id, p.data_evento, ordem, destino)
            if destino == "conferir_estrutura":
                residuo.add((p.colaborador_id, p.data_evento))
    print("CANDIDATOS_ESTRUTURA", mes, len({pk for pk, _ in residuo}), len(residuo))
    todos.update(pk for pk, _ in residuo)
print("CANDIDATOS_DISTINTOS_10_11", len(todos))
print("NAO-EXPORTA via_resolucao e materializada_em são campos da pergunta (app/docs/BACKLOG.md:1802)")
```

### COL30-FORA-DOS-TRES-CONJUNTOS-DA-FOLHA

```python
# COL30-FORA-DOS-TRES-CONJUNTOS-DA-FOLHA
# bin/sonda_leitura.sh:237-240; app/docs/BACKLOG.md:1829
# app/folha/models.py:75-102,203-226,315-318,343-368; app/folha/views.py:255-269
# app/folha/export.py:34-45,661-699,795-850,869-896; app/folha/services/vigia_txt.py:120-192,287-321
# app/ponto/services/fechamento.py:627-655
import logging
from collections import defaultdict
from decimal import Decimal

from colaboradores.models import Colaborador
from folha.export import (
    _rubricas_map, classificar_export, competencia_entregue, conteudo_do_txt,
    hash_do_txt, montar_linhas_export, validar_layout_dominio,
)
from folha.models import ExportacaoDominio, anotar_vigencia
from folha.services.vigia_txt import diff_de_linhas, q2_conteudo_x_prova
from ponto.services.fechamento import recalcular_fechamento_mes

logging.disable(logging.CRITICAL)
ID = "COL30-FORA-DOS-TRES-CONJUNTOS-DA-FOLHA"
NV = "[nao verificado]"
c = Colaborador.objects.select_related("empresa").get(pk=30)
emp = c.empresa
provas = {p["export_id"]: p for p in q2_conteudo_x_prova([emp.pk])["linhas"]}
mat = (c.codigo_dominio or "").strip().zfill(10)
codigos = Colaborador.objects.filter(empresa=emp).values_list("codigo_dominio", flat=True)
univoca = (mat.isascii() and mat.isdecimal() and len(mat) == 10 and int(mat) != 0
           and sum((cod or "").strip().zfill(10) == mat for cod in codigos) == 1)
tipos = defaultdict(set)
for r in _rubricas_map(emp).values():
    tipos[r.codigo_fopag.zfill(4)].add(r.tipo)
totais = []
for mes in (10, 11):
    regs = anotar_vigencia(list(ExportacaoDominio.objects.filter(
        empresa=emp, ano=2026, mes=mes).order_by("gerado_em", "pk")))
    for r in regs:
        print("VERSAO", emp.pk, mes, r.pk, r.gerado_em.isoformat(),
              r.hash_sha256, r.invalidada_em, r.substituida_por_id)
    txt = competencia_entregue(emp.pk, mes, 2026, registro=True, exportacoes=regs)
    pk_txt = txt.pk if txt else "nenhum"
    n, total = NV, NV
    if txt is None:
        print("SEM_VIGENTE", emp.pk, mes, "acervo_listado" if regs else "sem_acervo")
    else:
        prova = provas[txt.pk]
        print("TXT_SELECIONADO", emp.pk, mes, txt.pk, prova["estado"], prova["motivo"],
              hash_do_txt(txt.conteudo or ""))
        if not txt.conteudo and txt.total_linhas:
            print("SEM_CONTEUDO", txt.pk, NV)
        elif not univoca:
            print("CHAVE_INDETERMINADA", c.pk, NV)
        else:
            fs = recalcular_fechamento_mes(
                mes, 2026, empresa_id=emp.pk, colaborador_ids=[c.pk],
                somente_leitura=True, calcular_devido=True, retornar_objeto=True, propagar_falha=True)
            itens = classificar_export(emp, mes, 2026, fechamentos=list(fs.values()))
            item = next((i for i in itens if i["colaborador_id"] == c.pk), None)
            print("PORTA_ATUAL", c.pk, mes, (item["status"], item["motivo"]) if item else "sem_mensal")
            novas, _ = montar_linhas_export(emp, mes, 2026, itens=itens, fechamentos=list(fs.values()))
            antigas = (txt.conteudo or "").splitlines()
            if validar_layout_dominio(antigas) or validar_layout_dominio(novas):
                raise ValueError(f"layout inválido txt_pk={txt.pk} mes={mes}")
            d = diff_de_linhas(conteudo_do_txt(antigas), novas)
            if d["desconhecidas"] or d["datas_sem_dono"]:
                raise ValueError(f"linhas sem chave txt_pk={txt.pk}")
            tem_antes = any(l.startswith("10" + mat) for l in antigas)
            tem_depois = any(l.startswith("10" + mat) for l in novas)
            print("PRESENCA", c.pk, mes, "txt", int(tem_antes), "porta_atual", int(tem_depois))
            if tem_antes and tem_depois:
                horas_cent = 0
                unidade_pendente = False
                houve_delta = False
                for linha in d["valor_moveu"]:
                    if linha["matricula"] != mat:
                        continue
                    rub = linha["rubrica"]
                    delta = linha["valor_hoje"] - linha["valor_vigente"]
                    print("DELTA_LAYOUT", c.pk, mes, rub, delta)
                    houve_delta = True
                    if tipos[rub] == {"horas"}:
                        horas_cent += abs(delta)
                    else:
                        unidade_pendente = True
                for linha in d["datas_por_chave"]:
                    if linha["matricula"] == mat:
                        houve_delta = True
                        unidade_pendente = True
                        print("DATAS", c.pk, mes, linha["rubrica"],
                              linha["so_no_vigente"], linha["so_em_hoje"])
                print("COTEJO_ATUAL", c.pk, mes, int(houve_delta),
                      f"{Decimal(horas_cent) * Decimal('0.6'):.2f}min")
                if prova["estado"] == "BATE" and not unidade_pendente:
                    n, total = int(houve_delta), f"{Decimal(horas_cent) * Decimal('0.6'):.2f}min"
            else:
                print("OBRIGACAO_HISTORICA_INCLUSAO", c.pk, mes, NV)
    totais.append(f"TOTAL {ID} mes={mes} colabs_divergentes={n} divergencia={total} txt_pk={pk_txt}")
print(*totais, sep="\n")
```

### COL369-TRES-RESTANTES

```python
# COL369-TRES-RESTANTES
# bin/sonda_leitura.sh:237-240; app/docs/BACKLOG.md:1307,1459; app/docs/PROMPTS.md:324
# app/folha/models.py:75-102,203-226; app/folha/export.py:233-254,462,661-699,795-850
# app/folha/services/vigia_txt.py:287-321; app/ponto/models.py:328-354
# app/ponto/juiz_batida.py:217; app/ponto/services/espelho.py:347-353,1008
import logging

from django.db.models import F

from colaboradores.models import Colaborador
from escala.models import CelulaDia
from folha.export import (
    _rubricas_map, agregar_export_dominio, competencia_entregue, hash_do_txt,
    janela_competencia, validar_layout_dominio,
)
from folha.models import ExportacaoDominio, anotar_vigencia
from folha.services.vigia_txt import q2_conteudo_x_prova
from ponto.juiz_batida import periodos_do_dia
from ponto.models import DiaPago
from ponto.services.espelho import _periodos_por_data, autoridade_do_periodo

logging.disable(logging.CRITICAL)
ID = "COL369-TRES-RESTANTES"
NV = "[nao verificado]"
c = Colaborador.objects.select_related("empresa").get(pk=369)
emp = c.empresa
provas = {p["export_id"]: p for p in q2_conteudo_x_prova([emp.pk])["linhas"]}
rub = _rubricas_map(emp).get("intrajornada_diurna")
mat = (c.codigo_dominio or "").strip().zfill(10)
univoca = (mat.isascii() and mat.isdecimal() and len(mat) == 10 and int(mat) != 0 and
           sum((cod or "").strip().zfill(10) == mat for cod in Colaborador.objects.filter(
               empresa=emp).values_list("codigo_dominio", flat=True)) == 1)
totais = []
for mes in (10, 11):
    regs = anotar_vigencia(list(ExportacaoDominio.objects.filter(
        empresa=emp, ano=2026, mes=mes).order_by("gerado_em", "pk")))
    for r in regs:
        print("VERSAO", emp.pk, mes, r.pk, r.gerado_em.isoformat(),
              r.hash_sha256, r.invalidada_em, r.substituida_por_id)
    txt = competencia_entregue(emp.pk, mes, 2026, registro=True, exportacoes=regs)
    if txt is None:
        print("SEM_VIGENTE", emp.pk, mes, "acervo_listado" if regs else "sem_acervo")
    else:
        prova = provas[txt.pk]
        print("TXT_SELECIONADO", emp.pk, mes, txt.pk, prova["estado"], prova["motivo"],
              hash_do_txt(txt.conteudo or ""))
        if not txt.conteudo and txt.total_linhas:
            print("SEM_CONTEUDO", txt.pk, NV)
        elif not univoca:
            print("CHAVE_INDETERMINADA", c.pk, NV)
        else:
            linhas = (txt.conteudo or "").splitlines()
            if validar_layout_dominio(linhas):
                raise ValueError(f"layout inválido txt_pk={txt.pk}")
            impresso = agregar_export_dominio(linhas).get(mat, {})
            print("0243_MENSAL_LAYOUT", c.pk, mes, impresso.get("0243", "ausente"))
    ini, fim = janela_competencia(emp, mes, 2026)
    celulas = CelulaDia.objects.filter(colaborador=c, data__range=(ini, fim))
    tipos = set()
    for cel in celulas.filter(escala_geradora__tipo_escala__isnull=False).select_related(
            "escala_geradora__tipo_escala"):
        r = periodos_do_dia(cel, cel.escala_geradora.tipo_escala, conferir_tipo_nominal=True)
        if any(p.get("tipo_divergente") for p in r.get("papeis", ())):
            tipos.add(cel.data)
    pagos = DiaPago.objects.filter(
        colaborador=c, ano=2026, mes=mes, versao="motor", tipo=DiaPago.TIPO_DIA)
    zeros = set(pagos.filter(horas_trabalhadas__gt=0, minutos_realizados=0).values_list("data", flat=True))
    invertidos = set(celulas.filter(escala_geradora__data_fim__lt=F(
        "escala_geradora__data_inicio")).values_list("data", flat=True))
    print("DIAS_TRIAGEM", c.pk, mes, sorted(tipos), sorted(zeros), sorted(invertidos))
    if tipos or zeros:
        por_dia = _periodos_por_data(autoridade_do_periodo(c, ini, fim, competencia=(2026, mes)).resultado)
        for dia in sorted(tipos | zeros):
            minutos = sum(p.minutos_intrajornada_indenizada for p in por_dia.get(dia, ()))
            print("INTRA_MOTOR_MIN", c.pk, mes, dia, round(minutos, 2))
    print("ATRIBUICAO_DAS_RUBRICAS_MENSAIS_AOS_DIAS", c.pk, mes, NV)
    pk_txt = txt.pk if txt else "nenhum"
    totais.append(f"TOTAL {ID} mes={mes} colabs_divergentes={NV} divergencia={NV} txt_pk={pk_txt}")
if rub is None or rub.codigo_fopag.zfill(4) != "0243":
    print("NAO-EXPORTA intrajornada sem mapeamento atual para 0243 (app/folha/export.py:462,1100)")
else:
    print(*totais, sep="\n")
```

### GRADE-09-PAUTA

```python
# GRADE-09-PAUTA
# bin/sonda_leitura.sh:237-240; app/folha/models.py:75-102,203-226
# app/folha/export.py:661-699; app/folha/services/vigia_txt.py:287-321
# app/docs/BACKLOG.md:1089; app/ponto/services/cartorio.py:228-250,1006-1028
# app/ponto/management/commands/celula_veredito_velho.py:155-190
# app/pautas/management/commands/pauta_pago_x_devido_exportada.py:54-58,98-139
from colaboradores.models import Empresa
from folha.export import competencia_entregue, hash_do_txt
from folha.models import ExportacaoDominio, anotar_vigencia
from folha.services.vigia_txt import q2_conteudo_x_prova

ID = "GRADE-09-PAUTA"
NV = "[nao verificado]"
provas = {p["export_id"]: p for p in q2_conteudo_x_prova()["linhas"]}
totais = []
for mes in (10, 11):
    for emp in Empresa.objects.order_by("pk"):
        regs = anotar_vigencia(list(ExportacaoDominio.objects.filter(
            empresa=emp, ano=2026, mes=mes).order_by("gerado_em", "pk")))
        for r in regs:
            print("VERSAO", emp.pk, mes, r.pk, r.gerado_em.isoformat(),
                  r.hash_sha256, r.invalidada_em, r.substituida_por_id)
        txt = competencia_entregue(emp.pk, mes, 2026, registro=True, exportacoes=regs)
        if txt is None:
            print("SEM_VIGENTE", emp.pk, mes, "acervo_listado" if regs else "sem_acervo")
        else:
            prova = provas[txt.pk]
            print("TXT_SELECIONADO", emp.pk, mes, txt.pk, prova["estado"], prova["motivo"],
                  hash_do_txt(txt.conteudo or ""))
        print("BLOQUEIO", emp.pk, mes, "ensaio da 09 e efeito da relavra nas rubricas", NV)
        pk_txt = txt.pk if txt else "nenhum"
        totais.append(f"TOTAL {ID} mes={mes} colabs_divergentes={NV} divergencia={NV} txt_pk={pk_txt}")
print(*totais, sep="\n")
```

### INTERMITENTE-K-FORA-DO-DNA

```python
# INTERMITENTE-K-FORA-DO-DNA
# bin/sonda_leitura.sh:237-240; app/folha/models.py:75-102,203-226
# app/folha/export.py:453-475,661-699,831-849; app/folha/services/vigia_txt.py:287-321
# app/escala/utils.py:1483-1494,1525; app/escala/models.py:1715-1740; app/docs/BACKLOG.md:1712
from colaboradores.models import Empresa
from folha.export import competencia_entregue, hash_do_txt
from folha.models import ExportacaoDominio, anotar_vigencia
from folha.services.vigia_txt import q2_conteudo_x_prova

provas = {p["export_id"]: p for p in q2_conteudo_x_prova()["linhas"]}
for mes in (10, 11):
    for emp in Empresa.objects.order_by("pk"):
        regs = anotar_vigencia(list(ExportacaoDominio.objects.filter(
            empresa=emp, ano=2026, mes=mes).order_by("gerado_em", "pk")))
        for r in regs:
            print("VERSAO", emp.pk, mes, r.pk, r.gerado_em.isoformat(),
                  r.hash_sha256, r.invalidada_em, r.substituida_por_id)
        txt = competencia_entregue(emp.pk, mes, 2026, registro=True, exportacoes=regs)
        if txt is None:
            print("SEM_VIGENTE", emp.pk, mes, "acervo_listado" if regs else "sem_acervo")
        else:
            prova = provas[txt.pk]
            print("TXT_SELECIONADO", emp.pk, mes, txt.pk, prova["estado"], prova["motivo"],
                  hash_do_txt(txt.conteudo or ""))
print("K_HISTORICO_E_EFEITO_INDIRETO_NA_APURACAO [nao verificado]")
print("NAO-EXPORTA largura posicional da grade (app/folha/export.py:831-849)")
```

### JANELA-DO-NOTURNO-CRAVADA

```python
# JANELA-DO-NOTURNO-CRAVADA
# bin/sonda_leitura.sh:237-240; app/folha/models.py:75-102,203-226
# app/folha/export.py:461,661-699,1100-1107; app/folha/services/vigia_txt.py:287-321
# app/core/regua_cct.py:231-258; app/ponto/motor_calculo_v2.py:44-45,82-118
# app/docs/BACKLOG.md:1832; app/docs/RELATO.md:5693-5699
from colaboradores.models import Empresa
from folha.export import _rubricas_map, competencia_entregue, hash_do_txt
from folha.models import ExportacaoDominio, anotar_vigencia
from folha.services.vigia_txt import q2_conteudo_x_prova

ID = "JANELA-DO-NOTURNO-CRAVADA"
NV = "[nao verificado]"
empresas = list(Empresa.objects.filter(regime_trabalhista="cct").order_by("pk"))
provas = {p["export_id"]: p for p in q2_conteudo_x_prova([e.pk for e in empresas])["linhas"]}
totais = []
for mes in (10, 11):
    for emp in empresas:
        regs = anotar_vigencia(list(ExportacaoDominio.objects.filter(
            empresa=emp, ano=2026, mes=mes).order_by("gerado_em", "pk")))
        for r in regs:
            print("VERSAO", emp.pk, mes, r.pk, r.gerado_em.isoformat(),
                  r.hash_sha256, r.invalidada_em, r.substituida_por_id)
        txt = competencia_entregue(emp.pk, mes, 2026, registro=True, exportacoes=regs)
        if txt is None:
            print("SEM_VIGENTE", emp.pk, mes, "acervo_listado" if regs else "sem_acervo")
        else:
            prova = provas[txt.pk]
            print("TXT_SELECIONADO", emp.pk, mes, txt.pk, prova["estado"], prova["motivo"],
                  hash_do_txt(txt.conteudo or ""))
        rub = _rubricas_map(emp).get("adicional_noturno")
        if rub is None:
            print("NAO-EXPORTA adicional_noturno sem rubrica ativa", emp.pk, mes)
            continue
        print("FAIXA_CONVENCIONAL_HISTORICA", emp.pk, mes, rub.codigo_fopag.zfill(4), NV)
        pk_txt = txt.pk if txt else "nenhum"
        totais.append(f"TOTAL {ID} mes={mes} colabs_divergentes={NV} divergencia={NV} txt_pk={pk_txt}")
if totais:
    print(*totais, sep="\n")
elif not empresas:
    print("ESCOPO_CCT_VAZIO", NV)
```

### JUIZ-DE-DONO-DO-DIA

```python
# JUIZ-DE-DONO-DO-DIA
# bin/sonda_leitura.sh:237-240; app/folha/models.py:75-102,203-226
# app/folha/export.py:661-699,831-849; app/folha/services/vigia_txt.py:287-321
# app/docs/CORTES.md:478,623; app/docs/RELATO.md:5728; app/chamados/juizes.py:971-1012
# app/escala/services/cadastro_realidade.py:931,1245-1278; app/ponto/management/commands/e6_oraculo.py:113-195
import logging

from django.utils import timezone

from chamados.juizes import pergunta_viva
from chamados.models import PerguntaDisputa
from colaboradores.models import Empresa
from escala.services.cadastro_realidade import dias_da_pauta_dp, dias_na_lista, lista
from folha.export import competencia_entregue, hash_do_txt, janela_competencia
from folha.models import ExportacaoDominio, anotar_vigencia
from folha.services.vigia_txt import q2_conteudo_x_prova
from ponto.management.commands.e6_oraculo import InsumosDoDono

logging.disable(logging.CRITICAL)
agora = timezone.now()
hoje = timezone.localdate(agora)
dados = lista(agora=agora, falha_da_c5_sobe=True)
donos = dias_na_lista(dados)
pautados = dias_da_pauta_dp(dados)
pr

[truncado em 20000 de 51572 caracteres]

## 11/12 20:45 · sessao 732bffe24416 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar o recorte e Opus verificar | onde: app/ponto/tests/test_intervalo_universal.py:77

O motor publica a supressão acima da tolerância e só indeniza quando a escala existe e `intervalo_indenizavel is True`. A leitura direta continua propagando `AttributeError` se a escala existe e omite a flag, comportamento confirmado na sonda. O gabarito de duração com flag falsa agora exige `0.0` h pela L-031. `app/ponto/motor_calculo_v2.py:2123` · `app/ponto/tests/test_intervalo_universal.py:60` · `app/docs/LEIS.md:79`

### RED-CERTO

| Execução | Resultado observado |
|---|---|
| Base `931443fb9`, antes da cura | O teste novo chamou `calcular_mes` com motor e `tipo_escala` sem escala. Caiu com `AttributeError` na leitura da flag. `app/ponto/tests/test_intervalo_universal.py:82` · `app/ponto/motor_calculo_v2.py:2126` |
| Candidata | O mesmo teste passou com **60 min suprimidos e 0,0 h indenizada**. `app/ponto/tests/test_intervalo_universal.py:85` |
| Mutante 1 | Substituí a condição da escala e da flag por `True`, tornando a indenização incondicional acima da tolerância. Caíram o caso com flag falsa e o caso sem escala, ambos com `1.0` h em vez de `0.0`. `app/ponto/motor_calculo_v2.py:2126` · `app/ponto/tests/test_intervalo_universal.py:65` · `app/ponto/tests/test_intervalo_universal.py:86` |
| Mutante 2 | Retirei só a guarda de `None`, preservando `intervalo_indenizavel is True`. Só o caso sem escala caiu, com o mesmo `AttributeError` da base. `app/ponto/motor_calculo_v2.py:2126` · `app/ponto/tests/test_intervalo_universal.py:82` |

### Censo e verificação

- Os dublês declaram `False` nas figuras de pareamento, jornada, banco e plantão sem previsão. A partição do plantão de 26 h e o caso de dobra com rubrica própria declaram `True`. A colisão da p3 usa o cadastro compartilhado da p1. `app/ponto/tests/test_par_pelo_turno_p1.py:31` · `app/ponto/tests/test_par_pelo_turno_p3.py:110` · `app/ponto/tests/test_banco_horas_art59.py:26` · `app/ponto/tests/test_motor.py:33` · `app/ponto/tests/test_ramo2b_c2t_motor.py:21` · `app/ponto/tests/test_ramo2b_c2l_red_motor.py:21` · `app/ponto/tests/test_feriado_um_juiz.py:893` · `app/ponto/tests/test_ramo2_heranca_vao.py:44` · `app/ponto/tests/test_ramo2_heranca_vao.py:167`
- Nove chamadas legadas sem escala chegaram às asserções após a cura e falharam porque suas figuras já esperavam indenização positiva ou a dobra líquida dela. Declarei `True` nesses casos e preservei os valores esperados. `app/ponto/tests/test_motor.py:208` · `app/ponto/tests/test_motor.py:287` · `app/ponto/tests/test_motor.py:553` · `app/ponto/tests/test_motor.py:1051` · `app/ponto/tests/test_horas_trabalhadas.py:32` · `app/ponto/tests/test_horas_trabalhadas.py:43` · `app/ponto/tests/test_intra_suprimida_art71.py:36` · `app/ponto/tests/test_intra_suprimida_art71.py:46` · `app/ponto/tests/test_intra_suprimida_art71.py:59`
- Os três casos de pontualidade da `EscalaFake` passaram com as asserções originais. Sem `marcos_do_dia`, o julgador retornava antes de apurar atraso e saída antecipada. A fixture agora devolve os horários da própria figura. `app/ponto/tests/test_motor.py:35` · `app/ponto/tests/test_motor.py:883` · `app/ponto/tests/test_motor.py:892` · `app/ponto/tests/test_motor.py:994` · `app/ponto/motor_calculo_v2.py:2362`
- **71 casos passaram** na sonda `unittest` com o motor real e dublês de Django. A asserção estrutural de leitura única do E3 também passou isoladamente. Na busca ampliada, 209 casos alcançaram o publicador e nenhum dublê chegou à leitura sem a flag após os ajustes. Censo integral, suíte Django, sombra e produção [nao verificado]. `app/ponto/tests/test_intervalo_universal.py:77` · `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:168` · `app/ponto/motor_calculo_v2.py:2120` · `app/manage.py:11`
- A sonda reproduziu na própria base dois vermelhos de pontualidade em `test_horas_atraso` e um erro de formato das chaves de células em `test_motor_folga_pergunta_ao_vinculo`. Esses casos ficam fora do censo da p23. `app/ponto/tests/test_horas_atraso.py:47` · `app/ponto/tests/test_horas_atraso.py:69` · `app/ponto/tests/test_motor_folga_pergunta_ao_vinculo.py:83` · `app/ponto/motor_calculo_v2.py:1004`

A certificação fica com o Code e o Opus. O commit ficou pendente pela proibição expressa do despacho e pelo diretório Git da worktree estar fora das raízes graváveis, conforme `git rev-parse --absolute-git-dir`. `app/docs/LEIS.md:147`

Comando de recorte para o Code. `bin/suite.sh:26`

```bash
wt=/home/ronald/wt-codex-par-pelo-turno-075322
PYTHONDONTWRITEBYTECODE=1 bash "$wt/bin/suite.sh" --dir "$wt" --only \ [nao verificado]
  'ponto.tests.test_intervalo_universal ponto.tests.test_motor ponto.tests.test_banco_horas_art59 ponto.tests.test_feriado_um_juiz ponto.tests.test_horas_trabalhadas ponto.tests.test_intra_suprimida_art71 ponto.tests.test_par_pelo_turno_p1 ponto.tests.test_ramo2_heranca_vao ponto.tests.test_ramo2b_c2l_red_motor ponto.tests.test_ramo2b_c2t_motor'
```

```text
Exige escala cadastrada para indenizar o intervalo suprimido

Publica a supressão sem indenização quando o cálculo não tem escala
em app/ponto/motor_calculo_v2.py:2126. O RED exercita o cálculo mensal
em app/ponto/tests/test_intervalo_universal.py:77.

OBRA: PAR-PELO-TURNO
quem-mais-le: fechamento em app/ponto/services/fechamento.py:1051 e espelho em app/ponto/services/espelho.py:1145 e app/ponto/services/espelho.py:1216
LEI-AKITA: origem=app/ponto/motor_calculo_v2.py:2126, testemunha=app/docs/LEIS.md:79, RED=app/ponto/tests/test_intervalo_universal.py:77, juizes novos=0, padrao=Characterization Test
```

## 11/12 20:44 · sessao b7becc9612fc · - · - · origem=Ronald (tmux)

- **GRADE-09-PAUTA**. O recorte original é 09/2026. O ensaio que mede a lavra executa `apply_=True` dentro de transação e reverte, enquanto o dry-run puro não disponibiliza a ata final nem sua projeção no TXT. O efeito causal em 10/11 fica [nao verificado]. `app/docs/BACKLOG.md:1089`, `app/ponto/management/commands/celula_veredito_velho.py:155`, `app/ponto/services/cartorio.py:1216`.
- **INTERMITENTE-K-FORA-DO-DNA**. A largura usa as pausas do template vivo, o DNA não guarda `k` e a largura não integra o layout do TXT. Efeito indireto em apuração [nao verificado]. `app/escala/utils.py:1483`, `app/ponto/management/commands/gerar_celulas.py:104`, `app/folha/export.py:831`.
- **JANELA-DO-NOTURNO-CRAVADA**. O motor fixa 22h–05h. O cadastro possui a opção de prorrogação após as 05h e a cláusula registrada do SINEEPRES discute prorrogação e duração da hora. Uma faixa convencional alternativa aplicável em 10/11 fica [nao verificado]. `app/ponto/motor_calculo_v2.py:99`, `app/core/models.py:72`, `app/docs/PROMPTS.md:1290`.
- **JV1-MERGE-FILA**. F1 pede teste da janela, F3 pede contador e F4 trata do custo das consultas. F2 é a fatia financeira já sondada. Hoje PDF lê o espelho e o leitor de feriados carrega as células quando não vêm por parâmetro. `app/docs/RELATO-ARQUIVO.md:47838`, `app/docs/BACKLOG.md:2774`, `app/relatorios/pdf_espelho.py:237`, `app/core/feriados.py:151`.
- **O277**. O HEAD já exclui a dobra do intermitente pela injeção de conjunto vazio. Para procurar dobra antiga, selecione intermitentes com trabalho em feriados efetivos, inclusive quando o `DiaPago` atual já tem zero na rubrica. SDF depende do cadastro retido da O275, incluindo o ciclo `semanal` entre os candidatos incertos. `app/ponto/motor_calculo_v2.py:1076`, `app/ponto/motor_calculo_v2.py:3879`, `app/docs/BACKLOG.md:1745`, `app/docs/BACKLOG.md:1747`, `app/escala/models.py:26`.

_12209 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
