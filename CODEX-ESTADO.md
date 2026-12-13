# CODEX-ESTADO

> Ultima resposta processada: **13/12/2026 00:34** · publicado em **13/12/2026 00:34** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 13/12 00:34 · sessao 6a2452020f50 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: achado | proximo: fixar TMPDIR do wrapper em $T e acusar dependência ausente | onde: bin/tests/test_codex_limite.sh:35

1. **Perguntas antigas.** O selo ainda executa a cópia do wrapper real e importa o contador real da árvore. Confere os dois retornos de limite, duas linhas no total, a presença da obra, a falha genérica com `rc=1` sem linha extra e `janela/total=2 3`. A checagem de `gerar_estado.py` continua sendo uma busca textual pelo import. Saiu o `git rev-parse HEAD` na árvore original, substituído pela criação com commit do repo de teste. A ausência de pasta temporária, wrapper, log de limite ou contador leva a vermelho. O selo já aceitava uma única linha com a obra e exercitava `error` e `turn.failed` juntos, então não prova a obra em cada linha nem cada tipo de evento isoladamente. `x_delta.patch:24` · `bin/tests/test_codex_limite.sh:11–23` · `bin/tests/test_codex_limite.sh:29–62`

2. **Dependências da raiz temporária.** Para esse caminho, a lista fecha com `recursos.sh`, `raspar_publico.py` e o import `nome_no_texto.py`. Os nomes vêm do fixture e a chamada segue sem `--sonda` ou `--anexo`. A lista é fixa. Se um novo helper for obrigatório, a falta pode dar vermelho por `rc` divergente com o diagnóstico do wrapper oculto. Se faltar na raspagem da pergunta, o wrapper pode gravar `[pergunta retida: raspagem indisponivel]` e seguir. O selo pode ficar verde porque não confere `chamadas.log`. `bin/tests/test_codex_limite.sh:19–20` · `bin/tests/test_codex_limite.sh:35–51` · `bin/codex_pergunta.sh:835–873` · `bin/codex_pergunta.sh:1022–1023` · `bin/raspar_publico.py:15–16`

3. **Escrita e limpeza.** Na jaula, `$T` nasce sob `/tmp`, mas o wrapper herda `TMPDIR=/tmp` e cria `DADOS` e `CAB` como irmãos de `$T`. O wrapper apaga os dois no próprio `EXIT`, portanto há escrita e remoção fora de `$T`. O `trap` do selo opera sobre o `$T` validado e resolvido. Fora da jaula, um `TMPDIR` apontado para a árvore real põe a criação de `$T` dentro dela. `bin/suite_impacto_host.sh:47–48` · `bin/tests/test_codex_limite.sh:14–16` · `bin/tests/test_codex_limite.sh:35–36` · `bin/codex_pergunta.sh:826` · `bin/codex_pergunta.sh:856` · `bin/codex_pergunta.sh:888`

4. **`CODEX_PERGUNTA_ALVO`.** Continua valendo. O selo copia o arquivo indicado, lê `LIMITE` dessa cópia e executa essa mesma cópia. Na árvore fornecida, só o selo referencia a variável. Os anexos mostram os efeitos dos quatro mutantes do wrapper. O comando exato que os lançou fica [nao verificado]. `bin/tests/test_codex_limite.sh:11` · `bin/tests/test_codex_limite.sh:18–20` · `bin/tests/test_codex_limite.sh:35–41` · `x_mutantes_saida.txt:1–21`

5. **Contrato `75`.** O selo fixa o mesmo número que o wrapper declara e retorna. A igualdade nova pega a troca coordenada da constante e do retorno, que as comparações com `$LIM` aceitariam. O selo de vagas exige `75 LIMITE` com evidência de limite. O disjuntor reconhece o literal `rc 75` no despacho para Sonnet, com `falha do Codex` como outra causa aceita, conforme o contrato em `CLAUDE.md`. O contador também publica `75` no texto do ESTADO. `bin/tests/test_codex_limite.sh:39–44` · `bin/codex_pergunta.sh:108` · `bin/codex_pergunta.sh:1157` · `bin/tests/test_codex_n_vagas.sh:620–621` · `bin/disjuntor.py:3949` · `bin/disjuntor.py:4052–4062` · `CLAUDE.md:277–278` · `bin/codex_limite_estado.py:246–249`

6. **Mutantes.** Os seis saíram `rc=1` nos anexos e cada um atingiu a asserção anunciada. `x_mutantes_saida.txt:1–29`

   | Mutante | O que o derrubou |
   |---|---|
   | M1, `LIMITE=76` | Só a igualdade nova com `75`. `bin/tests/test_codex_limite.sh:41` · `x_mutantes_saida.txt:1–4` |
   | M2, evento ignorado | O evento voltou `1` e faltou uma linha. A mensagem sobre a genérica é efeito do total já estar em `1` antes dela. `bin/tests/test_codex_limite.sh:44–51` · `x_mutantes_saida.txt:5–11` |
   | M3, linha sem obra | Só a busca pela obra falhou. O mutante remove a obra das duas linhas. `bin/tests/test_codex_limite.sh:47` · `x_mutantes_saida.txt:12–15` |
   | M4, genérica contada | A genérica voltou `75` e acrescentou a terceira linha. A falha no contador veio desse registro extra. `bin/tests/test_codex_limite.sh:49–61` · `x_mutantes_saida.txt:16–21` |
   | M5, janela errada | `5 3`. O mutante inclui a linha antiga na janela e conta as duas recentes duas vezes. `bin/codex_limite_estado.py:41–44` · `bin/tests/test_codex_limite.sh:61` · `x_mutantes_saida.txt:22–25` |
   | M6, total removido | `2 0`. A janela bateu e o total zerou. `bin/codex_limite_estado.py:41–45` · `bin/tests/test_codex_limite.sh:61` · `x_mutantes_saida.txt:26–29` |

7. **Selo da sonda.** A linha 12 tem a mesma forma antiga do selo de limite. Na mesma jaula, `mktemp` tenta criar em `$R/logs` somente leitura. Com `T` vazio, o caso positivo segue com caminhos absolutos como `/vivo` e `/log`, fora da raiz de logs exigida pelo wrapper. Pelo código, o caso positivo falha e o selo prevê `rc=1`. Execução da sonda nessa jaula [nao verificado]. `x_delta.patch:15` · `bin/tests/test_codex_sonda.sh:9–20` · `bin/tests/test_codex_sonda.sh:54–60` · `bin/tests/test_codex_sonda.sh:72–77` · `bin/tests/test_codex_sonda.sh:296–297` · `bin/codex_pergunta.sh:229–236` · `bin/suite_impacto_host.sh:47–48`

O blob do selo na cópia bate com o pós-diff do anexo. A identidade dos commits e a execução da bateria inteira ficam [nao verificado]. `x_delta.patch:2` · `x_entrega.md:8` [nao verificado]

## 13/12 00:32 · sessao 91272039dcf1 · RAIOX-DIAS-DERIVA · construtor · origem=Code

Recompus a c4 sobre `07659dc8a1e28b35f52f50ba4f314a3a8640c048`. Preview, PDF e retrato passaram a usar a mesma contagem de dias retidos. Lista vazia fica sem número. A matriz usa as datas do retentor, e `furos_por_dia` fornece os horários e o indicador de dia inteiro em branco. [Contagem](/home/ronald/wt-codex-raiox-dias-deriva-001916/app/folha/fora_da_folha.py:181) · [Matriz](/home/ronald/wt-codex-raiox-dias-deriva-001916/app/folha/views.py:594)

O `r.md` registra o censo de leitores e a resolução dos quatro conflitos. Ajustei também a fixture do destino residual da OS6 para incluir em `itens` o retido que ela já declarava. [r.md](/home/ronald/wt-codex-raiox-dias-deriva-001916/app/r.md:9) · [Fixture OS6](/home/ronald/wt-codex-raiox-dias-deriva-001916/app/folha/tests/test_os6_botao_do_dia_c6.py:70)

**RED-CERTO local.** Os cinco testes falharam por asserção na base e passaram com a cura. Cada patch foi aplicado e revertido individualmente e fez o teste correspondente falhar com `rc=1`. A execução usou dublês de Django e ReportLab em memória. [Resultados em r.md](/home/ronald/wt-codex-raiox-dias-deriva-001916/app/r.md:29) [nao verificado]

- **A** devolve `0` para lista vazia e falha na asserção de `None`. [Patch A](/home/ronald/wt-codex-raiox-dias-deriva-001916/app/mutantes_c5/a-lista-vazia.patch:9)
- **B** faz o preview contar motivos e exibir `1` para dois dias retidos. [Patch B](/home/ronald/wt-codex-raiox-dias-deriva-001916/app/mutantes_c5/b-preview-motivos.patch:9)
- **C** faz o PDF exibir o mesmo `1` no lugar de `2`. [Patch C](/home/ronald/wt-codex-raiox-dias-deriva-001916/app/mutantes_c5/c-pdf-motivos.patch:9)
- **D** escolhe as datas pela ata. Entra `06/10`, que só a ata marcou, e sai `07/10`, retido por discordância. [Patch D](/home/ronald/wt-codex-raiox-dias-deriva-001916/app/mutantes_c5/d-matriz-datas-da-ata.patch:14)
- **E** marca como total as datas omitidas pelas guardas de `furos_por_dia`. O dia sem âncora e a folga ficam vermelhos. [Patch E](/home/ronald/wt-codex-raiox-dias-deriva-001916/app/mutantes_c5/e-total-sem-guarda.patch:9)

A suíte oficial, o PDF renderizado e a verificação pelo Code e pelo opus seguem **[nao verificado]**. [Pendências](/home/ronald/wt-codex-raiox-dias-deriva-001916/app/r.md:43) [nao verificado]

## 13/12 00:32 · sessao 74cb4153e0a7 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · leitura · origem=Code

RESUMO: vermelho | proximo: curar o selo de baixa em bin/tests/ e registrar a atomicidade como parada pelo aval | onde: bin/tests/test_baixa_diferida_host.sh:27

**1. Quem escreve e quem lê os pacotes**

| Artefato | Antes da Limpeza 1 | Depois do patch |
|---|---|---|
| `pronta.json` | `entregar.sh` copia o carimbo de `molde.contrato` e grava o JSON por troca de nome. O `esteira.sh` gerado pelo molde chama a entrega. O conversor também regrava o JSON, se já existir e se chamado com `--aplicar`. `bin/entregar.sh:21–32`, `bin/molde_fatia/esteira.sh:24–26`, `bin/converter_baixa.py:99–103`, `bin/converter_baixa.py:117–123`. | A entrega pelo molde continua. O patch remove o conversor e mantém o gerador que escreve o carimbo. `bin/converter_baixa.py:68` (arquivo removido no anexo), `bin/molde_fatia/gerar.py:18–35`, `bin/molde_fatia/esteira.sh:26`. |
| `registro.baixa` | O prompt manda quem fabrica a fatia gravar `família`, `arquivo` e `impressão`, separados por TAB. `fabricante.sh` entrega esse prompt ao Code. O conversor também grava a baixa sob `--aplicar`. `bin/fabricante_prompt.md:27–34`, `bin/fabricante.sh:158–163`, `bin/converter_baixa.py:96–103`. | O patch remove `fabricante.sh`, o serviço, o timer e o conversor. A instrução de escrita fica no prompt, agora histórico. Um escritor efetivo de novas baixas após a limpeza está [nao verificado]. `bin/fabricante.sh:158`, `bin/hasner-fabricante.service:14`, `bin/hasner-fabricante.timer:8`, `bin/converter_baixa.py:102` (arquivos removidos no anexo), `bin/fabricante_prompt.md:27–34`. |

- **Leitores de `pronta.json` que ficam:** o integrador carrega o JSON, o vigia verifica a entrega, a esteira e o painel consultam prontidão, o portão cruza os arquivos de duas fatias, o placar lê declarações via `censo_registro.py` → `fabricante_alvo.declarados`, e o helper do selo lê `contrato` e `mudados`. Saem as leituras do conversor e da trava A do fabricante. `app/core/integrador_lote.py:286–287`, `app/core/esteira_vigia.py:235–237`, `bin/esteira.sh:42–44`, `bin/esteira_status.sh:54`, `bin/fim_de_fatia.sh:53–68`, `bin/placar_code.sh:336`, `bin/censo_registro.py:43–48`, `bin/fabricante_alvo.py:168–173`, `bin/tests/_baixa_ofensores.py:19–29`, `bin/converter_baixa.py:118`, `bin/fabricante.sh:66–89`.
- **Leitor de `registro.baixa` que fica:** o integrador delega a leitura a `registro_baixa.ler` e aplica a baixa em `core/juizes.py` durante `_copiar`, antes da suíte. `_desfazer` e `_commitar` também consultam a existência da declaração. `app/core/integrador_lote.py:325–339`, `app/core/integrador_lote.py:421–442`, `app/core/integrador_lote.py:470–474`, `app/core/registro_baixa.py:23–41`.
- **Chamador da entrega:** há um caminho executável que sobrevive. O timer versionado do vigia chama `vigia_esteira.sh`, que chama `esteira_vigia.py`. No relance, ele executa o `esteira.sh` da fatia, e o molde chama `entregar.sh`. O timer do fabricante tinha serviço próprio e consta como desabilitado no histórico. O acionamento efetivo desses timers hoje, o uso manual do conversor e chamadas por cron ou hook fora da cópia estão [nao verificado]. `bin/hasner-esteira.timer:7`, `bin/hasner-esteira.service:15`, `bin/vigia_esteira.sh:11`, `app/core/esteira_vigia.py:975`, `app/core/esteira_vigia.py:994`, `app/core/esteira_vigia.py:1581–1584`, `bin/molde_fatia/esteira.sh:26`, `app/docs/RELATO-ARQUIVO.md:9941`, `bin/converter_baixa.py:127–133`.

**2. O que o selo guarda**

O alvo é o **contrato da baixa diferida**. Um pacote com `contrato: baixa-diferida` reprova se trouxer `core/juizes.py` em `mudados`. O selo também confere a presença da porta de baixa, sua referência no integrador, a instrução no prompt e o carimbo do molde até a entrega. Esses alvos sobrevivem ao patch. A cópia sem `.esteira/` dispara a guarda de ausência do selo. `.gitignore:63`, `app/docs/RELATO.md:2565`, `bin/tests/test_baixa_diferida_host.sh:23–38`, `bin/tests/_baixa_ofensores.py:9–29`, `app/core/integrador_lote.py:330`, `bin/fabricante_prompt.md:30–34`, `bin/entregar.sh:21–28`, `bin/molde_fatia/gerar.py:23`.

**3. Quem chama o selo e o helper**

O selo entra pelo glob `test_*.sh` de `bin/regua.sh` e de `bin/suite_impacto_host.sh`. A bateria é chamada pela volta inteira, por `bin/suite.sh --volta` e pelo modo host de `suite_impacto.py` quando o escopo manda rodar. Na cópia, a única chamada direta localizada ao helper está no próprio selo. `vigia_logins_conta.py` só o cita. `bin/regua.sh:138–145`, `bin/suite_impacto_host.sh:5–18`, `bin/volta_intermediaria.sh:43–52`, `bin/suite.sh:269`, `bin/suite_impacto.py:291–305`, `bin/tests/test_baixa_diferida_host.sh:23`, `bin/vigia_logins_conta.py:5`.

**4. Pelo aval, curar**

A menor mudança fica nos dois arquivos do selo. O shell resolve a raiz pela localização do próprio script, passa ao helper o diretório a varrer e cobra falha se a execução do helper falhar. Na cópia limpa, faz uma prova obrigatória em diretório temporário fora da árvore, com três pacotes e resultado exato: só o pacote **carimbado com `core/juizes.py` em `mudados`** pode aparecer como ofensor. O pacote carimbado regular e o legado sem carimbo ficam fora da lista. Mantêm-se as checagens da porta, do prompt, da entrega e do molde. Com `.esteira/` disponível, roda também a varredura real. Se a varredura real for pedida explicitamente e o diretório faltar, dá vermelho. O resultado da cópia identifica a prova com dados de teste. `x_aval.txt:11–12`, `bin/tests/test_baixa_diferida_host.sh:18–44`, `bin/tests/_baixa_ofensores.py:9–34`, `bin/tests/test_atomicidade_da_porta.sh:17–23`, `bin/suite_impacto_host.sh:36–48`.

O anexo da Limpeza 1 toca `bin/fabricante_prompt.md`, que o selo lê. Isso já impede usar a exceção do aval para esse selo nesse diff, mesmo com vermelho idêntico. Os SHAs, os dois códigos de saída e a igualdade byte a byte na mesma montagem estão [nao verificado]. `x_aval.txt:3–8`, `bin/tests/test_baixa_diferida_host.sh:34`, `bin/fabricante_prompt.md:3` (linha alterada no anexo).

**5. Atomicidade da porta**

A cura mora em **`app/`**. A parte (a) pede transação explícita no escopo que faz a trava, com allowlist zero. A parte (b) pede `TransactionTestCase` por porta. A redução da dívida declarada acompanha a fatia que a paga. Na cópia, o varredor leu 55 chamadas em 27 arquivos, marcou 36 cobertas e 19 violações. Pela métrica do selo, 17 arquivos ficaram sem teste que nomeie o módulo, contra o teto declarado de 5. O aval deixa essa cura parada por exigir escrita em `app/`. `bin/atomicidade_da_porta.py:61–81`, `bin/atomicidade_da_porta.py:92–103`, `bin/tests/test_atomicidade_da_porta.sh:27–35`, `bin/tests/test_atomicidade_da_porta.sh:90–125`, `app/docs/RELATO.md:2522`, `x_aval.txt:12`.

| Família | Violações marcadas pelo AST |
|---|---|
| Chamados **(5)** | `trava_na_ordem` — `app/chamados/models.py:3178`, `app/chamados/models.py:3194`, `app/chamados/models.py:3203`, `app/chamados/models.py:3216`, `app/chamados/models.py:3220` |
| Colaboradores **(1)** | `aplicar_marca` — `app/colaboradores/services/feriado_do_posto.py:325` |
| Escala **(1)** | `_travar_correcao` — `app/escala/views_plano_folgas.py:123` |
| Férias **(4)** | `_travar_ciclos_do_colaborador` — `app/ferias/services.py:485`. `_travar_periodo` — `app/ferias/services.py:495`. `_travar_agendamento` — `app/ferias/services.py:636`, `app/ferias/services.py:639` |
| Folha **(2)** | `travar_entrega` — `app/folha/export.py:607`. `_linha_do_dia_travada` — `app/folha/porta_export.py:1165` |
| Pautas **(1)** | `travar_contador` — `app/pautas/services.py:374` |
| Ponto **(5)** | `_travar` — `app/ponto/services/ausencia.py:1673`. `alcance_celulas_geradas` — `app/ponto/services/cadastro_futuro.py:21`. `recalcular_fechamento_mes` — `app/ponto/services/fechamento.py:1165`. `pendentes_do_vinculo` — `app/ponto/services/justificativa.py:306`. `travar_batidas_do_sinal` — `app/ponto/services/par_relampago_na_lista.py:185` |

São 19 marcações de cobertura lexical. Por exemplo, `_cunhar` chama `_linha_do_dia_travada` dentro de `atomic`, e o helper de ausência é definido e chamado dentro do mesmo `atomic`. A ocorrência de falhas em produção nesses 19 pontos está [nao verificado]. `bin/atomicidade_da_porta.py:67–80`, `app/folha/porta_export.py:1191–1192`, `app/ponto/services/ausencia.py:1671–1678`.

## 13/12 00:26 · sessao 53487d6aa664 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: verde | proximo: registrar a conferência e validar a pasta-base antes de fechar o censo e a primeira fatia | onde: x_aval_corrigido.txt:11,17–19, x_vivo.txt:1–4 [nao verificado]

**1. Pontos da terceira conferência.** Resolvidos na redação. O aval pai conserva a expiração por item no pouso da respectiva dona e a regra do `Fatia2RegistroTest`, que exige o mesmo teste e o mesmo assert. O fecho “Segue a fila; PAREI só em lei ou `!`” voltou. A vigência atual de cada item do pai está [nao verificado]. `x_conferencia_3.md:10,12`, `x_aval_corrigido.txt:14,19`, `app/docs/PROMPTS.md:3613,3616,3659`.

- O `PROXIMO` raspado às 00:19 aponta para esta conferência e para o censo da LIMPEZA-1. O `BACKLOG` confirma a obra registrada desde 30/10. O `RELATO` da cópia registra a c6 e o pouso da CRON em `8efc5be9a`, com efeito ainda pendente naquele registro. A revalidação da c6 após esse pouso está [nao verificado]. `x_conferencia_3.md:14`, `x_vivo.txt:1–7`, `app/docs/BACKLOG.md:876,1191`, `app/docs/RELATO.md:958–964,3824`.
- A prova exige o mesmo selo, montagem, rc e saídas byte a byte, além do diff com remoções e do universo de leitura fechado. O `124` fica fora, e o `TETO-HOST` conserva a prova integral sem teto no SHA de cada pouso coberto. O executor junta stdout e stderr e retorna `1` no primeiro vermelho. Nesse caminho, a volta deixa de chamar a inteira. A pasta-base completa com seu SHA, o censo contra a main atual e a prova por selo acompanhada da inteira certificada no mesmo SHA estão [nao verificado]. `x_aval_corrigido.txt:4–9,16`, `app/docs/PROMPTS.md:3804,3807`, `bin/suite_impacto_host.sh:7–18`, `bin/volta_intermediaria.sh:41–54`, `x_base.txt:1–37`.

**2. Ampliação ou afrouxamento.** Nenhum identificado. “Este aval não reabre item que já expirou” fecha a brecha do pai. “A única escrita em app/ por este aval é a que o PRONTO dele manda” limita as escritas aos registros em `PROMPTS.md` e `RELATO.md`. A linha do `BACKLOG` já existe. O prazo continua sendo 15/12 às 07:15 ou o momento em que a obra zerar os vermelhos de host da main, o que vier antes. `x_aval.txt:1`, `x_aval_corrigido.txt:10–14,17`, `CLAUDE.md:262–265`, `app/docs/BACKLOG.md:1191`, `x_vivo.txt:6–7`.

**3. Comando faltante.** Nenhum. Estão expressos a vaga imediata, o registro dos itens (1) e (2) junto do pai, o censo e a primeira fatia no `RELATO`, a conferência prévia dos três registros e o fecho. `x_aval.txt:1`, `x_aval_corrigido.txt:15–19`.

**4. Decisão do Ronald.** Nenhuma decisão nova identificada para registrar a conferência e abrir o censo. Divergência de mérito volta ao chat. Cura que exija outro arquivo de `app/` fica parada com o motivo registrado. Aceitar saída diferente ou prorrogar o prazo exige novo `!`. `x_aval.txt:1`, `x_aval_corrigido.txt:12–13,17–19`.

## 13/12 00:22 · sessao e38dc9abea12 · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

A reabertura voltou a entregar a lista literal a `DecisaoPergunta.registrar`, usando a mesma projeção da escrita do lote. As sondas sem banco produziram as mesmas fotos da c41. [disputa_emissao.py](/home/ronald/wt-codex-saida-noturna-no-dia-certo-213907/app/chamados/services/disputa_emissao.py:1719)

Corrigi a expectativa da foto da recusa, mantive a comparação da auditoria com a coluna anterior ao ato e completei a expectativa do modal com o autor da validação e a data da reabertura. [Teste da recusa](/home/ronald/wt-codex-saida-noturna-no-dia-certo-213907/app/chamados/tests/test_e4c_f5_voltaB_sitios.py:137) · [Teste do modal](/home/ronald/wt-codex-saida-noturna-no-dia-certo-213907/app/chamados/tests/test_a27_recusa_com_dono.py:1054) [nao verificado]

Os dois casos do selo falharam antes e passaram depois na execução por AST. Os três patches passaram em `git apply --check` a partir da raiz. [r.md](/home/ronald/wt-codex-saida-noturna-no-dia-certo-213907/app/r.md:11)

1. **Foto da resposta só da coluna.** A foto perde o instante quando a coluna está vazia. [Patch 01](/home/ronald/wt-codex-saida-noturna-no-dia-certo-213907/app/mutantes_c42/01_foto_resposta_so_coluna.patch:4)
2. **Foto da validação só das vazias.** A foto perde a validação registrada apenas no ato quando a pergunta tem texto. [Patch 02](/home/ronald/wt-codex-saida-noturna-no-dia-certo-213907/app/mutantes_c42/02_foto_validacao_so_vazias.patch:4)
3. **Ramo de fato ocupado sem carimbo.** A pergunta sem carimbo passa a entrar nas corrigíveis. [Patch 03](/home/ronald/wt-codex-saida-noturna-no-dia-certo-213907/app/mutantes_c42/03_ramo_sem_carimbo.patch:4)

**[nao verificado]** Testes com banco, falhas efetivas dos RED sob os patches, contagem real de SQL e nova renderização do modal. [r.md](/home/ronald/wt-codex-saida-noturna-no-dia-certo-213907/app/r.md:41) [nao verificado]

## 13/12 00:20 · sessao 62e47d7a11cf · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: verde | proximo: registrar a conferência e abrir o censo após validar o log-base e seus SHAs | onde: x_aval_corrigido.txt:17–19, x_vivo.txt:1–4 [nao verificado]

**1. Pontos da terceira conferência.**

- **Aval pai e fecho resolvidos.** “Nos termos dele próprio, inclusive a expiração por item no pouso da dona de cada um” preserva a expiração e remete à regra específica do `Fatia2RegistroTest`. “Segue a fila” e “PAREI só em lei ou `!`” voltaram. A vigência atual de cada item do pai está [nao verificado]. `x_aval_corrigido.txt:14,19`, `x_aval.txt:1`, `app/docs/PROMPTS.md:3613,3616,3659`.
- **`app/`, vaga e conferência prévia resolvidos na redação.** As escritas previstas são os registros do `PRONTO` em `PROMPTS.md` e `RELATO.md`. A obra já tem item no BACKLOG, na linha 1191 da cópia e 1192 do raspado vivo. A vaga imediata, a conferência dos três registros e a forma do log-base estão expressas. `x_aval_corrigido.txt:12,14–18`, `CLAUDE.md:262–265`, `app/docs/BACKLOG.md:1191`, `x_vivo.txt:6–7`.
- **Saída, timeout, bateria e inteira resolvidos na redação.** O texto exige mesmo rc, stdout e stderr byte a byte, universo de leitura fechado, exclui `124` e preserva o `TETO-HOST` nos termos próprios. O executor junta as duas saídas e retorna `1` no primeiro vermelho. Nesse caminho a volta deixa de chamar a inteira. A prova por selo e a inteira certificada no mesmo SHA estão [nao verificado]. `x_aval_corrigido.txt:4–9,16`, `app/docs/PROMPTS.md:3804,3807`, `bin/suite_impacto_host.sh:7–18`, `bin/volta_intermediaria.sh:43–54`.
- **PROXIMO conferido no raspado de 00:19.** O topo aponta para esta conferência e para o censo pela bateria selo a selo da LIMPEZA-1. A cópia registra o pouso da CRON (`8efc5be9a`) com efeito pendente. A revalidação da c6, a completude do log-base e o censo contra a main atual estão [nao verificado]. `x_vivo.txt:1–4`, `x_base.txt:1–36`, `app/docs/BACKLOG.md:876`, `app/docs/RELATO.md:958–964,3824`.

**2. Ampliação ou afrouxamento.** Nenhum identificado. A frase “este aval não reabre item que já expirou” fecha a brecha do aval pai. A frase “A única escrita em app/ por este aval é a que o PRONTO dele manda” limita a escrita aos dois registros expressos. A menção ao BACKLOG aponta para uma obrigação já satisfeita pela linha existente. `x_aval.txt:1`, `x_aval_corrigido.txt:12–14,17`, `app/docs/BACKLOG.md:1191`, `x_vivo.txt:6–7`.

**3. Comando faltante.** Nenhum. O texto preserva a vaga imediata, o `PRONTO`, a conferência antes de executar e o fecho. `x_aval.txt:1`, `x_aval_corrigido.txt:15–19`.

**4. Decisão do Ronald.** Nenhuma identificada antes do registro e da abertura do censo dentro do aval. Volta ao chat se a validação revelar divergência de mérito, se a cura exigir outro arquivo de `app/`, ou se alguém pedir aceitação de saída diferente ou prorrogação. `x_aval.txt:1`, `x_aval_corrigido.txt:12–13,18`.

## 13/12 00:17 · sessao 12c49a1ba17b · PAR-PELO-TURNO · construtor · origem=Code

Entreguei a c16 com **103 testes dirigidos passando em memória** e **oito mutantes falhando por asserção**. A catraca voltou a **53 derivações**, e o registro por sítio passou. [Relato da entrega](/home/ronald/wt-codex-par-pelo-turno-000442/app/r.md:1) [nao verificado]

O G voltou a **60 minutos, aberto e igual em duas lavras**. As duas fixtures fecharam em **722 min 08 s** e **722 min 54 s**. A ata legada deu **419 minutos nas duas entradas de produção**, com a guarda de col868 preservada. Na virada, o par deu **40 trabalhados, 40 noturnos, base 0 e ponta de 40**. No 4b, os gabaritos passaram de **146 para 236 trabalhados** e de **90 para 0 recortados**, com base **146** e ponta **90**, pela L-097 emendada. [Decisões e leitores](/home/ronald/wt-codex-par-pelo-turno-000442/app/r.md:3)

| Mutante | Asserção que caiu |
|---|---|
| `X` incondicional | G subiu de 60 para 550. Foto ausente, sobra publicada e marcas extras trocaram `Si` por `X`. [Prova](/home/ronald/wt-codex-par-pelo-turno-000442/app/r.md:19) | [nao verificado]
| `X` nunca | As duas fixtures perderam o par fechado esperado. [Prova](/home/ronald/wt-codex-par-pelo-turno-000442/app/r.md:20) |
| Papéis suprimidos | As duas entradas passaram `None` ao pareador. A geometria do DNA ainda entregou 419, e a asserção sobre os papéis detectou a supressão. [Prova](/home/ronald/wt-codex-par-pelo-turno-000442/app/r.md:21) |
| Guarda de col868 retirada | Mudou o fim do primeiro par de col868 e substituiu o par protegido no sintético de 345. [Prova](/home/ronald/wt-codex-par-pelo-turno-000442/app/r.md:22) |
| Datas civis de volta | O registro apontou dois sítios novos. [Prova](/home/ronald/wt-codex-par-pelo-turno-000442/app/r.md:23) |
| Saída precoce na virada | A base zero virou `None`. [Prova](/home/ronald/wt-codex-par-pelo-turno-000442/app/r.md:24) |
| Corte de 90 no trabalhado | O 4b caiu de 236 para 146 trabalhados. [Prova](/home/ronald/wt-codex-par-pelo-turno-000442/app/r.md:25) |
| Vazamento de 90 para a base | A base do 4b subiu de 146 para 236. [Prova](/home/ronald/wt-codex-par-pelo-turno-000442/app/r.md:26) |

A execução local usou suporte em memória para Django e os modelos. Suíte oficial, selos com banco, DIFF de frota na sombra e certificação pelo Code e pelo opus [nao verificado]. [Escopo da verificação](/home/ronald/wt-codex-par-pelo-turno-000442/app/r.md:28) [nao verificado]

## 13/12 00:15 · sessao 55d82f1ec0dc · CADEIA-DO-CONTRATO-20 · sonda · origem=Code

RESUMO: achado 1 | proximo: corrigir RAIOX-DIAS-DERIVA e repetir o censo pareado | onde: app/folha/views.py:386

**Abre RAIOX-DIAS-DERIVA.** A fecha como obra separada porque já foi absorvida pela porta do chamado. Os dois contadores de férias já chegam ao DP. O anexo traz contagens, sem o script, o recorte de competências ou a trilha dos atos. A execução original, o vínculo com o hash informado e eventual dinheiro errado já exportado ficam [nao verificado]. `app/docs/BACKLOG.md:2338`, `app/ferias/management/commands/tripwire_status_ferias.py:41–67`, `CLAUDE.md:225–230`.

## A — DESLIGAR-LIQUIDA-TUDO-NAO-REABRE · FECHA, absorvida

- **Medida.** O anexo informa 325 chamados, com 189 colaboradores vivos no recorte, 307 dias e 10 linhas sem dia [nao verificado]. A leitura correta é **189 colaboradores com chamado vivo**. `VIVOS` inclui `registrado`, enquanto o auditor I5a conta `COBRANCA`, que só inclui `aberto` e `em_analise`. O desligamento ainda cria o chamado S89 para o DP e pode deixar chamado vivo quando há pergunta com resposta sem veredito. Um estoque, inclusive zero, descreve o estado no instante da consulta. A quantidade que nunca fechou, a que reabriu e a autoria da reabertura ficam [nao verificado]. O escritor limpa a via de encerramento ao reabrir. `app/chamados/catalogo/motor.py:22–32`, `app/chamados/management/commands/auditar_invariantes_chamados.py:658–670`, `app/colaboradores/services/desligamento.py:202–246`, `app/chamados/models.py:261–263`.
- **Três perguntas.** A cópia já veta desligado e cascata em nascentes específicas. O gate comum `recusa_da_reabertura` ainda aceita pedidos automáticos sem perguntar diretamente pelo desligamento ou pela via de cascata. O impacto específico dessa brecha é [nao verificado]. A correção cabe na porta comum, com exceção humana motivada e trilha. O BACKLOG já atribui essa entrega a **DESLIGADO-PORTA-DO-CHAMADO**. O estoque do anexo serve para conferir o passivo da obra dona. `app/chamados/models.py:1071–1086`, `app/chamados/services/adesao.py:89–94`, `app/chamados/models.py:1385–1427`, `app/docs/BACKLOG.md:741`, `app/docs/BACKLOG.md:2338`.

## B — RAIOX-DIAS-DERIVA · ABRE

- **Matriz.** O anexo informa **146 colaboradores e 620 dias na divergência** [nao verificado]. O confronto correto parte dos itens `fora/furo_espelho` de `classificar_export` e calcula a diferença simétrica das datas por colaborador e competência. A matriz recorta na demissão e chama `furos_por_dia`, que lê marcos apagados na ata e aplica as guardas de dia sem âncora e de trabalho ou ausência parcial que ainda cobra. A lista de retenção vem de `motivos_retencao_celula(com_dias=True)` e pode incluir dia sem célula ou com outro veredito que acusa. Os 620 devem ser separados em dias só na matriz e dias só no juiz. A divisão e a chave de deduplicação original ficam [nao verificado]. `app/folha/views.py:574–608`, `app/relatorios/furos.py:211–237`, `app/folha/fora_da_folha.py:119–126`, `app/folha/export.py:1419–1436`.
- **Preview e PDF de retidos.** O anexo informa **148 colaboradores com contagem divergente**, associados a **864 dias** [nao verificado]. As duas superfícies usam `classificar_export` e a mesma fórmula. Para férias com batida ela conta datas. Para `furo_espelho` conta os **motivos distintos** e exibe o resultado como dias. Os 864 descrevem o conjunto de dias dos colaboradores divergentes, conforme o rótulo do anexo. O tamanho e o sentido do erro numérico ficam [nao verificado]. Um zero nesse confronto mostraria coincidência das contagens no recorte, inclusive quando cada dia tiver um motivo distinto. `app/folha/views.py:317–328`, `app/folha/views.py:384–391`, `app/folha/views.py:847–849`, `app/folha/retidos_pdf.py:83–95`, `app/folha/export.py:1403–1409`, `app/folha/export.py:1436`.
- **Três perguntas.** A cópia já produz a lista de datas, mas matriz, preview e PDF ainda divergem dessa autoridade. As duas contagens informadas passam de dez colaboradores separadamente [nao verificado]. Cadastro e aviso não corrigem a derivação das três saídas. A obra pode seguir na fila existente. O retrato lavrado já usa a lista de datas para contar. `CLAUDE.md:225–230`, `app/docs/BACKLOG.md:745`, `app/folha/fora_da_folha.py:258–264`, `app/folha/retrato_folha.py:1240–1256`.
- **Contrato.** Por empresa e competência, usar `classificar_export` para o universo e o motivo, e `motivos_retencao_celula(com_dias=True)` para as datas de `furo_espelho`, em colaborador × data. A matriz exibe essas datas e aproveita `furos_por_dia` para os detalhes de marcos disponíveis. Preview e PDF contam a lista de retenção, usam as datas próprias para `ferias_com_batida` e deixam traço quando a fonte não fornece dias. Isentos, desligados e informativo de rescisão ficam fora dos dias de retenção. `app/folha/views.py:574–608`, `app/relatorios/furos.py:211–237`, `app/folha/export.py:988–998`, `app/folha/export.py:1322–1353`.
- **RED e arquivos.** Montar um colaborador com dois dias retidos pelo mesmo motivo, um dia que só a ata pinta e um retido sem marco na matriz atual. Exigir as datas exatas na matriz e `2` no preview e no PDF. Cobrir também férias com batida e motivo sem lista de dias. Arquivos propostos `app/folha/fora_da_folha.py:119`, `app/folha/views.py:386`, `app/folha/views.py:593`, `app/folha/retidos_pdf.py:88` e `app/folha/tests/test_classificar_export.py:133–145`.

## B — DESLIGADOS-RETIDOS-UNIVERSO · FECHA pelo censo atual

O anexo informa **contador 0, divergência 0 e zero desligados com dias que retêm** [nao verificado]. São perguntas diferentes. Na cópia, `dias_que_seguram` conta o desligado que caiu em `furo_espelho` mesmo se a lista dele vier vazia. O vigia soma **colaborador × competência** nas empresas visíveis em operação e nas competências do retrato de HE. A referência da lei é o desligado com **dia efetivamente retido**. Nesse caminho o juiz devolve lista vazia para desligados por construção. Rescisão, cadastro e outros motivos fora do TXT ficam fora do indicador. A paridade entre o valor realmente publicado e o recálculo fica [nao verificado]. `app/folha/fora_da_folha.py:150–178`, `app/folha/export.py:1322–1338`, `app/chamados/services/vigia_fio.py:556–587`, `app/chamados/management/commands/vigiar_fio_morto.py:296`.

**Três perguntas.** A retenção por dia já aplica a regra. A paridade do contador ainda tem uma lacuna na cópia, mas o anexo dá zero impacto [nao verificado]. Cadastro e aviso não corrigem a paridade. A decisão registrada conserva a chave e já tem RED para o caso de desligado no balde com lista vazia. Fecho a abertura pelo censo, preservando o teste da fila existente. `CLAUDE.md:225–230`, `app/docs/PROMPTS.md:3405`, `app/docs/RELATO.md:5805`, `app/docs/RELATO.md:5811–5815`.

## C — RETRATO-DOIS-RELOGIOS · FECHA pelo censo atual

O anexo informa **zero mudanças de `furo_espelho` na virada** [nao verificado]. A cópia já usa o dia da borda para a lista de dias e o informativo de rescisão. O balde ainda chama `classificar_export` sem esse dia e pode reler `localdate()`. O teste precisa manter os dados e a competência fixos e comparar a passagem de um dia para o seguinte. Também precisa conferir **datas divergentes com o mesmo balde**. Uma célula sem decisão pode passar a reter enquanto a pessoa já estava em `furo_espelho` por outro dia. Essa segunda medida, a data simulada e o efeito publicado ficam [nao verificado]. `app/folha/fora_da_folha.py:141–151`, `app/folha/fora_da_folha.py:303–329`, `app/folha/export.py:1084–1089`, `app/folha/export.py:1382–1385`, `app/folha/export.py:1424–1434`.

**Três perguntas.** A borda já fornece um dia à lista, e o classificador ainda tem relógio próprio. O anexo mede zero no balde [nao verificado]. Validação de cadastro ou aviso não unificam relógios. O zero encerra a abertura com o dado disponível e a consulta abaixo completa o teste. `CLAUDE.md:225–230`, `app/docs/BACKLOG.md:748`, `app/folha/fora_da_folha.py:141–151`.

## D — HJ-091

| Obra | Medida, limite e veredito |
|---|---|
| **FILA-3 — SAÍDA SIMPLES** | **54 colaboradores e 59 dias** de ausência sem origem válida, e **2 colaboradores e 5 dias** de agendamento sem aprovada, segundo o anexo [nao verificado]. O primeiro contador usa **PK de ausência** de férias não rejeitada e confere FK, status, titular e janela. O segundo usa **agendamento × dia**, janela inteira inclusive, e considera coberto o par FK/data com status aprovado. Uma rejeitada do próprio agendamento é preservada pelo escritor e ainda aparece como dia sem aprovada. Uma aprovada ligada à FK errada pode invalidar a linha no primeiro sentido e cobrir o par no segundo. A ocorrência desse caso, a sobreposição dos grupos, os totais nas unidades originais e o histórico antes/depois do backfill ficam [nao verificado]. **Três perguntas:** os leitores já contam o acervo inteiro e o publicam com esperado zero, fora de `ALARMA_*`. O primeiro grupo supera o corte [nao verificado]. A saída prevista é conferir origem e decisão na lista do DP. `app/ferias/services.py:135–165`, `app/ponto/turnos.py:2608–2616`, `app/ponto/services/ausencia.py:1364–1397`, `app/chamados/management/commands/vigiar_fio_morto.py:107–114`, `app/chamados/management/commands/vigiar_fio_morto.py:275–298`, `app/ferias/management/commands/tripwire_status_ferias.py:41–67`, `CLAUDE.md:225–230`. |
| **FILA-1 — FECHA** | O anexo informa **zero veto protegido no universo do dry** [nao verificado]. A pergunta de dados é a interseção do dry **vinculável** com chamados encerrados pelo admin, no mesmo colaborador e dia forte, com `resolvido_em` e sem fato novo. O gate pode recusar primeiro pelo veto do dia. O zero esvazia a interseção atual e deixa o antes/depois do apply em produção [nao verificado]. **Três perguntas:** o leitor verdadeiro é `houve_fato_novo`. A escrita da origem já preserva o carimbo e há teste da reação do leitor no apply e na reversão. O impacto informado é zero [nao verificado]. A referência desatualizada da fila cabe em correção documental. `app/docs/BACKLOG.md:755`, `app/ponto/services/ausencia.py:1599–1609`, `app/ponto/services/ausencia.py:1662–1670`, `app/ponto/services/cartorio.py:383–411`, `app/chamados/models.py:1404–1414`, `app/ponto/tests/test_hj091_ferias_derivadas.py:650–668`, `CLAUDE.md:225–230`. |
| **OPUS3-FILA — SAÍDA SIMPLES** | O anexo informa **zero rejeitada com marca igual à janela única e zero candidata fora de `STATUS_QUE_ESPELHAM`** [nao verificado]. O dry hoje só lê férias com FK nula. Para rejeitadas, a janela vem de `ferias_na_janela`, que exclui `cancelado`. Uma janela única pode vincular com marca ausente ou igual **antes** da guarda de status. Essa guarda atua no caminho pela marca. Os status válidos do modelo tornam os conjuntos equivalentes no cadastro regular. O zero do dry atual deixa o legado já vinculado e a execução anterior [nao verificado]. **Três perguntas:** a marca igual já é aceita e há uma lacuna de defesa para status fora do catálogo na janela única. O impacto informado é zero [nao verificado]. Antes de reutilizar o backfill, registrar o teste dos dois ramos e usar a validação de origem para status inválido. Os demais itens do opus, como cobertura na sombra e hash da suíte, ficam [nao verificado]. `app/docs/BACKLOG.md:760`, `app/ferias/models.py:296–319`, `app/ferias/services.py:49–56`, `app/ferias/services.py:131–132`, `app/ponto/services/ausencia.py:1523–1530`, `app/ponto/services/ausencia.py:1551–1586`, `app/ponto/services/ausencia.py:1662–1670`, `CLAUDE.md:225–230`. |

## Consulta corrigida inteira

A falha verificável está no alcance do anexo. A mede estoque, C só publica a mudança de balde e D agrega por pessoa e dia sem mostrar as unidades originais dos contadores. B mede saídas com unidades diferentes e precisa informar as duas direções da divergência da matriz. Sem `sonda.py` no anexo, a linha exata do erro da consulta original fica [nao verificado]. A consulta abaixo reproduz as funções da cópia, imprime só contagens e fixa uma fotografia de leitura. Em A ela acrescenta o que o gate **aceitaria hoje**. Em B ela recalcula o valor do contador sem acessar o carimbo. Em C ela simula a virada com a mesma fotografia. `app/chamados/models.py:1385–1427`, `app/folha/views.py:593–608`, `app/chamados/services/vigia_fio.py:580–590`, `app/folha/fora_da_folha.py:141–151`, `app/ferias/services.py:143–165`.

O padrão usa as competências do vigia para B e C. `SONDA_RECORTE` aceita `[[empresa_id, mes, ano], ...]` para repetir um recorte de tela conhecido. A e D usam o acervo do banco selecionado. Sintaxe Python conferida em memória. Execução Django e resultados em produção [nao verificado]. `app/chamados/services/vigia_fio.py:556–587`, `app/ponto/services/he_pendente_lavrado.py:328–344`, `app/folha/views.py:569–577`, `app/ferias/services.py:146–165`.

```bash
PYTHONDONTWRITEBYTECODE=1 python3 manage.py shell -i python <<'PY'
from collections import defaultdict
from datetime import timedelta
from functools import partial
from json import loads
from os import environ
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone

from chamados.catalogo.motor import COBRANCA, ENCERRADOS, VIA_ADMIN, VIVOS
from chamados.juizes import dia_do_fato
from chamados.models import ChamadoColaborador
from chamados.services.vigia_fio import _em_operacao
from colaboradores.models import Colaborador, Empresa
from colaboradores.queries import empresas_visiveis
from colaboradores.services.desligamento import esta_desligado
from ferias.models import AgendamentoFerias
from ferias.services import STATUS_QUE_ESPELHAM, ferias_espelho_x_agendamento
from folha import export
from folha.fora_da_folha import dias_que_seguram
from ponto.models import Ausencia
from ponto.services import ausencia
from ponto.services.cartorio import houve_fato_novo
from ponto.services.he_pendente_lavrado import competencias_a_lavrar
from relatorios.furos import furos_por_dia


def contagem(rotulo, linhas):
    linhas = set(linhas)  # (chave da unidade original, colaborador, data)
    print(rotulo, "linhas", len(linhas),
          "colaboradores", len({cid for _, cid, _ in linhas}),
          "dias", len({(cid, dia) for _, cid, dia in linhas if dia is not None}),
          "linhas_sem_dia", sum(dia is None for _, _, dia in linhas))


def chamado(ch, dia=None):
    return ch.pk, ch.colaborador_id, dia if dia is not None else dia_do_fato(ch, fortes=True)


def estado_folha(empresa, mes, ano, dia_do_classificador, dia_da_borda):
    original = export.motivos_retencao_espelho
    with patch.object(export, "motivos_retencao_espelho",
                      partial(original, hoje=dia_do_classificador)):
        return dias_que_seguram(empresa, mes, ano, hoje=dia_da_borda)


def datas(estado, cid):
    return {linha["data"] for linha in estado["dias"].get(cid, ((), ()))[1]}


with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
    agora = timezone.now()
    hoje = timezone.localdate(agora)
    amanha = hoje + timedelta(days=1)

    chamados = ChamadoColaborador.objects.select_related("colaborador", "celula")
    desligados = esta_desligado(lote=chamados, relacao="colaborador")
    vivos = list(desligados.filter(status_local__in=VIVOS))
    print("A chamados_no_acervo", desligados.count())
    contagem("A vivos", (chamado(ch) for ch in vivos))
    contagem("A S89 vivos", (chamado(ch) for ch in vivos
                            if ch.modulo_origem == "desligamento_revisao"))
    contagem("A I5a", (chamado(ch) for ch in vivos if ch.status_local in COBRANCA))
    contagem("A encerrados que o gate aceitaria em modo automatico",
             (chamado(ch) for ch in desligados.filter(status_local__in=ENCERRADOS)
              if ch.recusa_da_reabertura()[0] is None))

    vigia = {(e.pk, m, a): e for e in _em_operacao(empresas_visiveis())
             for m, a in competencias_a_lavrar(e, hoje)}
    pares = environ.get("SONDA_RECORTE")
    tela = ({(eid, m, a): Empresa.objects.get(pk=eid) for eid, m, a in loads(pares)}
            if pares else vigia)
    print("referencia", agora.isoformat(), "recortes_tela", len(tela),
          "recortes_vigia", len(vigia))
    medidas = defaultdict(list)
    publicado = esperado = 0 [nao verificado]
    for chave, e in (vigia | tela).items():
        _, mes, ano = chave
        u = estado_folha(e, mes, ano, hoje, hoje)
        ini, fim = export.janela_competencia(e, mes, ano)
        if chave in vigia:
            encontrados = set(u["desligados_retidos"])
            colabs = Colaborador.objects.filter(pk__in={it["colaborador_id"] for it in u["itens"]})
            com_dias = {}
            for c in esta_desligado(lote=colabs):
                _, dias = export.motivos_retencao_celula(c, ini, fim, hoje=hoje, com_dias=True)
                if dias:
                    com_dias[c.pk] = {d["data"] for d in dias}
            publicado += len(encontrados) [nao verificado]
            esperado += len(com_dias)
            medidas["B contador divergente"].extend(
                (chave, cid, None) for cid in encontrados ^ com_dias.keys())
            medidas["B desligados com dia"].extend(
                (chave, cid, d) for cid, dias in com_dias.items() for d in dias)
        if chave not in tela:
            continue

        for cid, c in u["colabs"].items():
            certos = datas(u, cid)
            fim_matriz = min(fim, c.data_demissao) if c.data_demissao else fim
            matriz = {d for d, *_ in furos_por_dia(c, ini, fim_matriz)} if fim_matriz >= ini else set()
            medidas["B so matriz"].extend((chave, cid, d) for d in matriz - certos)
            medidas["B so juiz"].extend((chave, cid, d) for d in certos - matriz)
        for item in u["itens"]:
            if item["status"] != "fora":
                continue
            cid = item["colaborador_id"]
            ferias = item.get("dias_ferias_com_batida") or ()
            exibido = len(ferias or item.get("motivos_espelho") or ()) or None
            certos = datas(u, cid) if item["motivo"] == "furo_espelho" else set(ferias)
            if exibido != (len(certos) or None):
                medidas["B preview/PDF pessoas"].append((chave, cid, None))
                medidas["B preview/PDF dias do juiz"].extend((chave, cid, d) for d in certos)

        v = estado_folha(e, mes, ano, amanha, amanha)
        mista = estado_folha(e, mes, ano, amanha, hoje)
        for cid in set(u["furo"]) ^ set(v["furo"]):
            diferenca = datas(u, cid) ^ datas(v, cid)
            medidas["C muda o balde"].extend((chave, cid, d) for d in diferenca or {None})
        for cid in v["furo"]:
            medidas["C dias divergentes no balde da manha"].extend(
                (chave, cid, d) for d in datas(v, cid) ^ datas(mista, cid))

    print("B contador recalculado", publicado, "universo de dias do juiz", esperado) [nao verificado]
    medidas["B matriz divergente"] = medidas["B so matriz"] + medidas["B so juiz"]
    for bloco in (
        "B matriz divergente", "B so matriz", "B so juiz", "B preview/PDF pessoas",
        "B preview/PDF dias do juiz", "B contador divergente", "B desligados com dia",
        "C muda o balde", "C dias divergentes no balde da manha",
    ):
        contagem(bloco, medidas[bloco])

    espelho = ferias_espelho_x_agendamento()
    sem_origem = espelho["ferias_ausencia_sem_agendamento"]
    faltantes = espelho["ferias_dia_sem_ausencia"]
    contagem("D FILA-3 sem origem valida",
             Ausencia.objects.filter(pk__in=sem_origem).values_list("pk", "colaborador_id", "data"))
    donos = dict(AgendamentoFerias.objects.filter(pk__in={g for g, _ in faltantes})
                 .values_list("pk", "periodo_aquisitivo__colaborador_id"))
    contagem("D FILA-3 dia sem aprovada", ((g, donos[g], d) for g, d in faltantes))

    linhas = list(Ausencia.objects.filter(tipo="ferias", agendamento_ferias__isnull=True)
                  .order_by("pk").val

[truncado em 20000 de 21992 caracteres]

## 13/12 00:14 · sessao 52c45a366c0e · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: explicitar a expiração por item do aval pai e registrar a conferência do PROXIMO vivo | onde: x_aval_corrigido.txt:14

**1. Pontos da segunda conferência**

- **`app/` — resolvido.** “Vale como está escrito, por caminho, para qualquer arquivo” restabelece a proibição. As escritas autorizadas pelo `PRONTO` são os registros em `PROMPTS.md` e `RELATO.md`. A regra permanente do `CLAUDE.md` exige que a obra tenha item no `BACKLOG`. O item já existe na linha 1191 da cópia, então essa regra, por si só, já está satisfeita. `x_conferencia_2.md:3,9`, `x_aval.txt:1`, `x_aval_corrigido.txt:12,17`, `CLAUDE.md:262–265`, `app/docs/BACKLOG.md:1191`.
- **Vaga, conferência prévia e log-base — repostos.** O texto dá vaga imediata, manda conferir `BACKLOG`, `RELATO` e `PROXIMO` vivos, distingue correção de redação de decisão de mérito e exige o log na forma de `host_p1_base`. A referência ao aval pai também voltou, com a ressalva do item 2 abaixo. `x_conferencia_2.md:5`, `x_aval_corrigido.txt:14–18`.
- **Saída idêntica e timeout — resolvidos.** Mesmo rc, stdout e stderr byte a byte, mesmo ambiente de montagem e universo de leitura fechado. O `124` por tempo fica fora. Para os três selos lentos, o `TETO-HOST` mantém as condições próprias, inclusive prova integral sem teto no SHA de cada pouso. `x_conferencia_2.md:10`, `x_aval_corrigido.txt:4–7`, `app/docs/PROMPTS.md:3804,3807`.
- **Bateria e inteira — resolvido na redação.** O texto exige os dois resultados. Na cópia, o executor junta stdout e stderr e devolve `1` no primeiro vermelho. Nesse caminho, a volta nem chama a inteira. Um pouso com a prova por selo e a inteira certificada para o mesmo SHA está [nao verificado]. `x_conferencia_2.md:12`, `x_aval_corrigido.txt:8–9,16`, `bin/suite_impacto_host.sh:7–18`, `bin/volta_intermediaria.sh:48–54`.

**2. Frase que pode ampliar o aval.** “Segue valendo para os dois testes dele durante toda a vigência deste” pode manter um item do pai dispensado após o pouso da respectiva dona. O pai expira por item. A redação deve dizer que o pai segue valendo **nos seus próprios termos, inclusive a expiração por item**, com a regra específica já registrada para `Fatia2RegistroTest`. `x_aval_corrigido.txt:14`, `x_aval.txt:1`, `app/docs/PROMPTS.md:3613,3616`.

**3. Comando que falta.** Repor o fecho literal “Segue a fila” e “PAREI so em lei ou !”. A cláusula `ANTES de executar` foi reposta. `x_aval.txt:1`, `x_aval_corrigido.txt:18`.

**4. Decisão do Ronald.** Nenhuma decisão nova é necessária para corrigir a redação. O `PROXIMO` anexado ainda espera o pouso da CRON, mas `BACKLOG` e `RELATO` da cópia registram o merge `8efc5be9a`, com efeito pendente. A revalidação da c6, o `PROXIMO` vivo e o censo atual da main estão [nao verificado]. Se a conferência viva exigir mudar de rumo, devolver o mérito ao chat. Qualquer permissão para tocar outro arquivo de `app/`, aceitar saída diferente ou prorrogar o prazo também depende do Ronald. `x_vivo.txt:59–62`, `app/docs/BACKLOG.md:876`, `app/docs/RELATO.md:3824`, `x_aval.txt:1`, `x_aval_corrigido.txt:12–13,18`.

## 13/12 00:11 · sessao fefc254b83d7 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: fechar o escopo de app/ e repor as exigências omitidas antes de executar | onde: x_aval_corrigido.txt:12

1. **Amplia a redação.** A frase “PROIBIDO tocar app/ = nenhuma mudança de código, teste ou template em app/” troca uma proibição por caminho por uma lista de tipos de arquivo. A linha do `BACKLOG` também entra como registro obrigatório no corrigido. A cópia mostra essa linha como acompanhamento e localiza o aval pai em `PROMPTS.md`. O `PRONTO` literal manda registrar junto ao aval pai e levar o censo e a primeira fatia ao `RELATO`. `x_aval.txt:1`, `x_aval_corrigido.txt:12,14`, `app/docs/PROMPTS.md:3613`, `app/docs/BACKLOG.md:2889`, `x_conferencia_1.md:11`.

2. **Omite comandos do aval.** Faltam a vaga imediata da obra e a cláusula **ANTES de executar**. Essa cláusula manda conferir contra `BACKLOG`, `RELATO` e `PROXIMO` vivos, corrigir e registrar divergência de redação e devolver mérito ao chat. Também cabe explicitar que o aval pai segue valendo para seus dois testes durante a vigência do filho. A prova por selo deve ficar identificada como log da base, na forma de `host_p1_base`, conforme o literal. `x_aval.txt:1`, `x_aval_corrigido.txt:3–11,14`, `app/docs/PROMPTS.md:3613,3616`, `x_base.txt:1–35`.

3. **Os dois pontos de mérito têm leitura executável dentro da letra.**

   - **`app/`.** O `PRONTO` já manda fazer os registros específicos em `PROMPTS.md` e `RELATO.md`. Qualquer outra alteração em `app/`, inclusive no `BACKLOG`, precisa de autorização expressa para entrar por este aval. Sem ela, ficam parados esses atos e as curas que dependem deles. A obra continua dona dos vermelhos. Para o alarme, o `PROXIMO` fornecido ainda aponta o pouso da `CRON-NAO-CABE-SOMBRA-87-MIN` antes de revalidar c6. `x_aval.txt:1`, `x_aval_corrigido.txt:11–12,14`, `app/docs/PROMPTS.md:3613`, `x_vivo.txt:59–60`.
   - **`MESMA saída` e `rc=124`.** Comparar stdout e stderr brutos, byte a byte, exigir o mesmo rc e excluir o `124` por corte de tempo cabe na leitura restritiva. Hora, caminho ou PID impressos pelo selo entram na comparação. Aceitar saída parcial ou normalizar bytes impressos exigiria decisão nova. Os três selos lentos têm somente a dispensa por teto já prevista para o comboio, com prova integral sem teto por SHA de pouso. `x_aval.txt:1`, `x_aval_corrigido.txt:4–7`, `x_conferencia_1.md:12`, `app/docs/PROMPTS.md:3804,3807`.

4. **Sobra um bloqueio de escopo no texto executável, além das omissões de redação.** A correção literal do item `app/` dispensa decisão nova. Na aplicação, a cópia ainda combina as saídas, devolve `1` no primeiro vermelho e só chama a inteira quando a bateria retorna zero. A prova por selo e a inteira certificada precisam aparecer no pouso. O censo da main de hoje e a prova completa para um SHA de pouso ficam [nao verificado]. `x_aval.txt:1`, `x_aval_corrigido.txt:4–9,12,14`, `bin/suite_impacto_host.sh:13–15`, `bin/volta_intermediaria.sh:48–54`, `x_vivo.txt:26–29`.

## 13/12 00:08 · sessao dd8ba1afd1f1 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: devolver ao Ronald o alcance de app/ e qualquer ampliação de MESMA saída | onde: x_aval.txt:1

### Divergências de REDAÇÃO

- **BACKLOG e dona.** Texto corrigido: “SELOS-DE-HOST-VERMELHOS-NO-MAIN está registrada desde 30/10 e recebe por este aval os vermelhos de host da main que o censo comprovar.” Na cópia, a linha é **1191**. O trecho vivo confirma a data e vem sem numeração. O RELATO histórico cita 1188, portanto 1189 no vivo fica **[nao verificado]**. O aval anterior já atribuía o alarme a essa obra. A atribuição dos demais vem do aval novo. `app/docs/BACKLOG.md:1191`, `x_vivo.txt:4`, RELATO vivo:904, `app/docs/PROMPTS.md:3613`, `x_aval.txt:1`.
- **Prova de base.** Texto corrigido: “Gravar por selo a identidade da base e da candidata, o rc e a saída bruta de cada execução, mais a conferência do diff.” O recorte de `host_p1_base` mostra um `ponteiro` de worktree e dois `.out`, de `test_atomicidade_da_porta` e `test_baixa_diferida_host`. O SHA `b6f833100` e a igualdade das saídas constam do RELATO vivo. O anexo não traz o SHA no ponteiro, os rc individuais, os pares de saída da candidata ou o censo inteiro. O RELATO também menciona o alarme nessa pasta. O `.out` do alarme fica **[nao verificado]**. `x_base.txt:1–35`, RELATO vivo:3695, 3762–3763.
- **Prazo.** Texto corrigido: “Este atalho acaba em 15/12 às 07:15 ou quando a dona zerar os vermelhos de host da main, o que vier primeiro. Entre pai e filho, volta a valer só o 0612-2210, nos limites de cada teste. O TETO-HOST segue seu próprio prazo e escopo.” O TETO-HOST vale para três selos que saiam só por tempo, nas voltas e inteiras do comboio, com prova integral sem teto uma vez por SHA de pouso. Expira no pouso da SELOS-LENTOS ou em 72 h. O RELATO registra o mesmo limite de relógio, com outra condição de saída. `x_aval.txt:1`, `app/docs/PROMPTS.md:3613,3804,3807`, `app/docs/RELATO.md:60`.

### Divergências de MÉRITO — voltam ao Ronald

1. **Alcance de `app/`.** O `PRONTO` manda registrar (1) e (2) junto ao aval pai, que mora em **`app/docs/PROMPTS.md:3613`**. O `PROIBIDO tocar app/` alcança esse caminho literalmente. Também alcança a cura na origem se a fatia de atomicidade precisar corrigir transações em `app/`, como o próprio selo indica. Ronald precisa definir se autoriza a escrita em `app/docs/` e como encaminhar as curas que exigirem código em `app/`. A linha do BACKLOG é acompanhamento. O censo e a primeira fatia vão ao RELATO conforme o `PRONTO`. `x_aval.txt:1`, `app/docs/PROMPTS.md:3613`, `app/docs/BACKLOG.md:2889`, `x_base.txt:24–32`, `bin/tests/test_atomicidade_da_porta.sh:21–30`.
2. **Identidade da saída e timeout.** A letra permite comparar o `stdout` e o `stderr` capturados do mesmo selo, byte a byte. Hora, PID, caminho e duração que pertencem ao invólucro do log ficam fora dessa saída. Se o próprio selo os imprime, fazem parte da comparação. Guardar os rc originais também importa, pois a bateria devolve `1` para qualquer falha individual. O `124` comprova que houve corte por tempo. Mesmo `124` dos dois lados, com saída parcial igual, deixa a falha do selo sem prova. Normalizar campos impressos pelo selo ou aceitar o timeout como prova no aval novo exige decisão expressa do Ronald. Para os três nomes no comboio, aplica-se o TETO-HOST nas suas condições. `x_aval.txt:1`, `bin/suite_impacto_host.sh:13–15`, `bin/volta_intermediaria.sh:5`, `app/docs/PROMPTS.md:3804,3807`, RELATO vivo:2973.

### O que confere

- **O item (1) é o `!` que a PARADA 2 exige.** Dispensa somente o efeito bloqueante, no pouso, de cada vermelho de host com saída idêntica provada na main e diff sem interseção com o que o selo lê ou testa. Continuam exigidas a execução da bateria, a inteira certificada da árvore de pouso, a prova dos demais resultados e as travas aplicáveis de B3, DINHEIRO 1 e revisão final. Na pétrea, continuam obrigatórios mão única, opus final completo e `APROVA-DIFF` antes do merge. O aval pai conserva seus dois testes, a prova de mesma mensagem no mesmo dia e a expiração por dona. `x_aval.txt:1`, `CLAUDE.md:163–165,181–184,289–299`, `app/docs/CORTES.md:638`, `app/docs/PROMPTS.md:3613`, `.claude/skills/suite-e-pistas/SKILL.md:18–24`.
- **Prova por selo.** Liste os caminhos do diff que pousa entre os SHAs da base e da candidata com `git diff --name-status --no-renames`, incluindo remoções. Leia o selo e siga scripts chamados, fixtures, globs e caminhos montados. Registre o conjunto com `arquivo:linha` e demonstre que a interseção é vazia. Em atomicidade, o universo inclui a varredura de `app/` e os testes `TransactionTestCase`. Em baixa diferida, inclui o helper, `.esteira` e os arquivos consultados por `grep`. O `HOST executa|dispensa` decide pela faixa de caminhos da volta. A prova individual vem da leitura do selo e de suas dependências. Leitura dinâmica cujo universo ficou aberto deixa a condição **[nao verificado]**. `bin/disjuntor.py:2488–2496`, `bin/suite_impacto.py:199–217,289–305`, `bin/tests/test_atomicidade_da_porta.sh:20–28,107–120`, `bin/tests/test_baixa_diferida_host.sh:23–38`.
- **A bateria para no primeiro vermelho.** A régua também para. O pre-push chama selos nomeados, sem percorrer a pasta. A forma já demonstrada no censo de base é percorrer `bin/tests/test_*.sh` selo a selo, guardar saída e rc de cada um e continuar após rc diferente de zero. Para usar o resultado como prova de pouso, reproduza a montagem e o ambiente da bateria na base e na candidata. Os selos posteriores ao primeiro vermelho precisam de resultado próprio. A volta com motivo de pouso, na cópia, só chama a inteira depois de a bateria retornar zero. `bin/suite_impacto_host.sh:5–18,36–55`, `bin/regua.sh:138–145`, `bin/pre-push.sh:12–19,35–38`, `bin/volta_intermediaria.sh:48–54`, `x_base.txt:36`, RELATO vivo:2973,3695.
- **Censo e construção.** O log mais novo **identificado no dado** como rodada da pasta inteira é `logs/AVAL-CONFERIDO-NO-CENSO-0712-1345/construtor_o7b/pasta_host_base.log`. São **116 verdes, 16 falhas `rc=1` e um `rc=124`**, total de 17 resultados não verdes. Nas fatias pétreas desta obra, **Opus constrói**, pois a obra já estava aberta antes do aval 0950. O juiz olha o texto do selo na candidata **e na base**, inclusive quando ele é apagado. `test_codex_n_vagas.sh` é um exemplo, pois nomeia o wrapper, a configuração de vagas e o disjuntor. RELATO vivo:904,2973, `CLAUDE.md:285–297`, `bin/codex_pergunta.sh:293–303,343–350`, `bin/tests/test_codex_n_vagas.sh:3–6,27–29`.
- **Apagar um selo.** Prove no SHA a ausência do arquivo que ele guarda e confira quem ainda chama o selo e quais outras guardas ele exerce. A ausência de `.esteira` naquele ambiente, por exemplo, é uma falha prevista pelo selo. Se a exclusão atingir a pétrea, seguem opus final e `APROVA-DIFF`. Se o próprio arquivo removido for usado em produção, a PARADA 2 exige `!` literal para esse ato. `x_aval.txt:1`, `bin/tests/test_baixa_diferida_host.sh:23–38`, `bin/pre-push.sh:12–16`, `bin/codex_pergunta.sh:347–350`, `CLAUDE.md:181–184,293–294`.

## 13/12 00:05 · sessao 8ef169d195a8 · CADEIA-DO-CONTRATO-20 · leitura · origem=Code

RESUMO: achado 6 | proximo: medir a divergencia do Raio-X e recompor a C4 sobre a copia atual | onde: app/folha/views.py:604

Na cópia, quatro obras têm mudança identificável, duas pedem medição e três fecham. Os números de produção abaixo vêm do anexo. A incidência atual e a correspondência da cópia com o SHA informado ficam `[nao verificado]`.

## Vereditos

**1. DESLIGAR-LIQUIDA-TUDO-NAO-REABRE — ABRE dentro de DESLIGADO-PORTA-DO-CHAMADO.** A regra ainda falta na porta comum. `recusa_da_reabertura` aplica o veto do dia a certos módulos, mas não consulta `esta_desligado`, não trata `VIA_CASCADE` e não recebe motivo humano. O motor de chamados permite `resolvido/fechado → em_analise`. As duas guardas locais continuam no renascimento e na adesão. A transição humana genérica também tem caminho próprio até a escrita. A obra que absorveu o complemento tem B3 do Ronald registrado. A correção usa o motor **de estados do chamado**. `cartorio.py` é uma dependência de leitura do veto de fato novo já existente. A guarda de desligamento pode ser implementada sem mudar o motor de ponto ou esperar a PAR. Cadastro e aviso não substituem a recusa na porta. O anexo mede **47 chamados vivos em 14/11, 36 nunca fechados e 11 reabertos**. Colaboradores e dias `[nao verificado]`. Consulta A. `app/docs/BACKLOG.md:741`, `app/docs/BACKLOG.md:2338`, `app/docs/RELATO.md:318`, `app/chamados/models.py:1072`, `app/chamados/models.py:1385`, `app/chamados/models.py:1411`, `app/chamados/models.py:477`, `app/chamados/services/adesao.py:92`, `app/chamados/catalogo/motor.py:113`.

- **Leitores e escritores do recorte.** O juiz lê `esta_desligado`, via de encerramento e os vetos existentes. Os leitores explícitos da recusa são `reabrir`, a emissão de disputa e `cluster_espurio`. Os pedidos automáticos entram por renascimento, adesão, dois pontos de emissão de disputa e pelos comandos `reabrir_chamados_ausencia_aberta`, `detectar_ausencias` e `reconciliar_grade`. `abrir`, resposta tardia e `cluster_espurio` também chegam pelo renascimento. Os pedidos humanos explícitos são desarquivar, reabrir disputa e reabrir competência. A transição genérica chega por `fecho_runtime`; os pontos relevantes são `fio.py` e `acoes_chamado.py`. As escritas de estado do recorte convergem em `_gravar_estado`, por `reabrir`, pela transição humana e, no fechamento por cascata, por `encerrar`. `app/colaboradores/services/desligamento.py:26`, `app/colaboradores/services/desligamento.py:225`, `app/chamados/models.py:989`, `app/chamados/models.py:1086`, `app/chamados/models.py:1457`, `app/chamados/models.py:1509`, `app/chamados/models.py:1785`, `app/chamados/services/adesao.py:94`, `app/chamados/services/disputa_emissao.py:2020`, `app/chamados/services/disputa_emissao.py:2233`, `app/chamados/services/resposta_tardia.py:46`, `app/ponto/services/cluster_espurio.py:261`, `app/ponto/services/cluster_espurio.py:289`, `app/ponto/management/commands/reabrir_chamados_ausencia_aberta.py:49`, `app/ponto/management/commands/detectar_ausencias.py:302`, `app/ponto/management/commands/reconciliar_grade.py:530`, `app/chamados/tests/test_o261_veto_na_porta.py:60`, `app/chamados/services/fecho_runtime.py:178`, `app/chamados/services/fio.py:993`, `app/chamados/services/acoes_chamado.py:241`, `app/chamados/services/acoes_chamado.py:325`.
- **RED.** Desligado fechado com e sem selo de cascata, inclusive chamado sem dia ou fora do universo do veto atual. Pedido automático, humano sem motivo, humano autorizado com motivo e controle de cadastro ativo. Repetir pelos pontos de entrada, testar a transição humana genérica, exigir `VIA_CASCADE` na porta e confirmar que os crons mantêm em zero os vivos automáticos após o fechamento do passivo. O registro pede 11 nascentes. A correspondência individual com as 11 históricas fica `[nao verificado]`. `app/docs/BACKLOG.md:741`, `app/docs/RELATO.md:6230`, `app/chamados/models.py:1204`, `app/chamados/models.py:1439`.

**2. DESLIGADOS-RETIDOS-CONTADOR — FECHA (já resolvida).** A LEI-DESLIGADO já ligou `dias_que_seguram` ao `censo_alcance`. O vigia soma a lista por empresa e competência e grava `desligados_retidos` no carimbo com esperado zero. Zero é o valor esperado, e a medição real fica `[nao verificado]`. Consulta B, compartilhada com a obra seguinte. A inclusão da chave já está entregue. Cadastro, aviso, novo aval ou mudança na PAR são dispensáveis para essa inclusão. `app/docs/BACKLOG.md:743`, `app/chamados/services/vigia_fio.py:584`, `app/chamados/management/commands/vigiar_fio_morto.py:110`, `app/chamados/management/commands/vigiar_fio_morto.py:296`.

**3. RAIOX-DIAS-DERIVA — ABRE.** O Raio-X oficial ainda recorta por demissão e monta datas com `furos_por_dia`, que lê marcos apagados. Preview e PDF contam `motivos_espelho`, que contém motivos distintos. O retrato lavrado já usa datas e contagens do retentor, mas está em outra rota. A C4 aparece na worktree e a OS6 tem pouso registrado. A cópia ainda mostra a deriva. Colaboradores e dias `[nao verificado]`. Consulta B. A correção é de leitura, com a fonte de dias já disponível. O classificador também lê `turnos.py` para férias com batida, mas o recorte da correção dispensa mudanças nessa regra, no motor e nos arquivos da PAR. O desenho tem resposta registrada. `app/folha/views.py:386`, `app/folha/views.py:597`, `app/folha/retidos_pdf.py:90`, `app/relatorios/furos.py:211`, `app/folha/export.py:501`, `app/folha/export.py:1436`, `app/folha/retrato_folha.py:1240`, `app/folha/urls.py:26`, `app/docs/RELATO.md:4197`, `app/docs/RELATO.md:5630`, `app/docs/RELATO.md:509`.

- **Leitores.** `raiox_export`, `preview_exportacao`, `retidos_pdf` e seu renderizador. Reusar `dias_que_seguram` e a lista de férias com batida. Na matriz, `furos_por_dia` fornece os detalhes de marcos para os dias que os têm. **Escritores persistentes.** Nenhum nesse recorte. **RED.** Dois dias com o mesmo motivo contam dois em preview e PDF. Dia retido sem marco apagado aparece na matriz. Marco apagado fora da lista de retenção não aparece como dia retido. Cobrir lista vazia, dia pós-demissão e preservação da contagem de férias com batida. `app/folha/views.py:300`, `app/folha/views.py:556`, `app/folha/views.py:830`, `app/folha/retidos_pdf.py:41`, `app/folha/fora_da_folha.py:129`, `app/folha/export.py:988`, `app/folha/export.py:1386`.

**4. DESLIGADOS-RETIDOS-UNIVERSO — ABRE.** O corte mantém o nome e pede igualdade com o universo de desligados **com dias que retêm**. A cópia conta todo desligado no balde `furo_espelho`, inclusive se a lista de dias vier vazia. O teste atual exige essa conta antiga ao simular o balde. A C5 corrigiu a diferença na worktree, segundo o RELATO. Na execução normal, o retentor devolve vazio para desligado. Isso explica o esperado zero e deixa a divergência observada em produção `[nao verificado]`. Consulta B. O corte já resolve a escolha do nome. Cadastro ou aviso não garantem igualdade, e a correção dispensa motor e PAR. `app/docs/RELATO.md:4185`, `app/docs/RELATO.md:5813`, `app/folha/fora_da_folha.py:160`, `app/folha/fora_da_folha.py:176`, `app/folha/export.py:1332`, `app/folha/tests/test_lei_desligado_nao_trava.py:172`.

- **Leitores e escritor.** `dias_que_seguram` produz a lista, `censo_alcance` agrega, `vigiar_fio_morto` escreve o carimbo e `fio_estado.py` publica a comparação com o esperado. **RED.** Export classifica desligado como `furo_espelho` com lista vazia, contador zero. Com lista simulada não vazia, conta um desligado, mesmo com vários dias. Ativo com dias fica fora desse contador. Conferir a igualdade até o carimbo. `app/folha/fora_da_folha.py:169`, `app/chamados/services/vigia_fio.py:587`, `app/chamados/management/commands/vigiar_fio_morto.py:277`, `bin/fio_estado.py:192`.

**5. RETRATO-DOIS-RELOGIOS — ABRE.** A lavra já fixa `agora` e `hoje`. `dias_que_seguram` e `o_que_segura` passam esse dia à lista de retenção, mas chamam `classificar_export` sem ele. O classificador chega a `_dias_sem_decisao`, que consulta `localdate()` quando falta `hoje`. Uma virada pode alterar `sem_celula` entre a classificação e a lista. Colaboradores e dias `[nao verificado]`. Consulta C mede a exposição a uma virada com o mesmo acervo. A correção é passar o `hoje` da borda pela assinatura existente do retentor. Cadastro ou aviso não resolvem. A propagação dispensa lei nova, motor e alterações da PAR. `app/folha/management/commands/lavrar_retrato_folha.py:48`, `app/folha/fora_da_folha.py:141`, `app/folha/fora_da_folha.py:305`, `app/folha/export.py:1084`, `app/folha/export.py:1385`, `app/folha/export.py:1425`.

- **Leitores e escritor do recorte.** `dias_que_seguram` e `o_que_segura` passam a data a `classificar_export`, que a repassa a `motivos_retencao_espelho` e ao retentor. `montar_linhas` consome o resultado e `lavrar_retrato_folha` grava `RetratoFolha`. `fechamento.py` é outro chamador do retentor e serve de controle de compatibilidade da assinatura. **RED.** A borda lê D antes da meia-noite e o retentor roda em D+1 com um dia D sem decisão. Status, motivo e datas obedecem todos a D, tanto na lavra quanto em `o_que_segura`. Na rodada seguinte obedecem a D+1. Cobrir também a chamada sem data explícita. `app/folha/fora_da_folha.py:151`, `app/folha/fora_da_folha.py:308`, `app/folha/export.py:1439`, `app/folha/retrato_folha.py:1220`, `app/folha/management/commands/lavrar_retrato_folha.py:77`, `app/ponto/services/fechamento.py:1312`.

**6. HJ-091-FILA-1 — FECHA (já resolvida).** A porta nominal hoje identifica `cartorio.houve_fato_novo` como leitor, e esse leitor consulta `Ausencia.atualizado_em`. O backfill e sua reversão gravam a FK pela porta que deixa o carimbo parado. Há teste explícito. O corte HJ-091-G já define a exceção, e a implementação depende da leitura de `cartorio.py`, sem precisar mudá-lo. Cadastro ou aviso não corrigiriam metadado de commit. O `padrao=` e a referência histórica no commit ficam `[nao verificado]`. A exposição atual de chamados ao cenário hipotético de o backfill mover o carimbo também fica `[nao verificado]`. Consulta D. `app/docs/BACKLOG.md:755`, `app/ponto/services/cartorio.py:409`, `app/ponto/services/ausencia.py:1599`, `app/ponto/services/ausencia.py:1610`, `app/ponto/tests/test_hj091_ferias_derivadas.py:630`.

**7. HJ-091-FILA-3 — MEDIR.** Os dois instrumentos leem a mesma autoridade. O vigia publica os desvios com esperado zero fora de `ALARMA_*`. O tripwire das 06:17 emite `LISTA-DP` para divergência de espelho e deixa o código de alarme reservado às outras condições escritas. Uma ausência viva sem FK ainda entra na conta. O estado atual do acervo, o resultado do apply e o tamanho da fila em colaboradores e dias ficam `[nao verificado]`. Consulta D. O aviso simples já existe e encaminha o cadastro ao DP. A medição depende de `_pelo_efeito(..., 'folha')` em `turnos.py`, que conta apenas aprovada. Pode rodar na regra atual, sem esperar mudança da PAR ou novo aval. `app/chamados/management/commands/vigiar_fio_morto.py:110`, `app/chamados/management/commands/vigiar_fio_morto.py:275`, `app/ferias/management/commands/tripwire_status_ferias.py:41`, `app/ferias/management/commands/tripwire_status_ferias.py:62`, `app/config/crons.py:494`, `app/ferias/services.py:147`, `app/ponto/turnos.py:2608`.

**8. HJ-091-FILA-4 — FECHA (não passa na entrada).** A linha pede conferência documental de B.2–B.6. O RELATO confirma a referência aos anexos, mas o anexo fornecido não traz o conteúdo dos cinco itens. A correspondência item a item, eventual defeito residual, dependência de lei, `!` ou PAR e alcance em colaboradores e dias ficam `[nao verificado]`. Consulta Django não mede cobertura documental. A conferência pede as cinco descrições originais e a linha correspondente de cada uma. Cadastro ou aviso não completam esse inventário. `app/docs/BACKLOG.md:758`, `app/docs/RELATO-ARQUIVO.md:46160`, `app/docs/RELATO-ARQUIVO.md:46161`.

**9. HJ-091-OPUS3-FILA — MEDIR.** A marca tem testes de backfill. Na sequência da rejeitada, os casos legíveis cobrem sem marca, marca conflitante, cancelado, duas janelas e outro colaborador. O caso explícito **marca igual à única janela** segue sem prova `[nao verificado]`. A diferença de filtros existe no código: `ferias_na_janela` exclui `cancelado`, enquanto `STATUS_QUE_ESPELHAM` lista os três outros valores declarados no modelo. Divergência requer status fora dos valores declarados. A consulta D conta esse acervo e as rejeitadas alcançadas. A execução histórica da sombra, a discrepância do `red.log` e o texto do commit ficam `[nao verificado]`. `espelhar_ferias` está em `ponto/services/ausencia.py`. A esteira atual tem emissão de SHA, e a retirada da porta temporária continua condicionada ao apply provado pela L-111. Validação de status pode ajudar na origem se aparecer dado legado. Ela não cobre a lacuna de teste. A medição atual dispensa novo aval e PAR. Mudar o juiz compartilhado de janela alcançaria também a folha, que usa `turnos.py` para batidas em férias. `app/docs/BACKLOG.md:760`, `app/ponto/tests/test_hj091_ferias_derivadas.py:317`, `app/ponto/tests/test_hj091_ferias_derivadas.py:891`, `app/ponto/tests/test_hj091_ferias_derivadas.py:926`, `app/ponto/services/ausencia.py:1563`, `app/ponto/services/ausencia.py:1339`, `app/ferias/services.py:49`, `app/ferias/services.py:132`, `app/ferias/models.py:296`, `app/folha/export.py:500`, `app/core/tests/test_ambiente_do_run.py:52`, `app/ponto/management/commands/vincular_ausencias_ferias.py:11`.

**10. RESPOSTA-AUTOMATICA-SOBRE-VALIDADA — FECHA (não passa na entrada).** O risco latente segue. Sob trava, o escritor relê texto e disputa aberta, grava resposta e preserva a validação. O chamador de foto exige `batida_origem` e só depois pede a validação ao dono. No anexo, **8.709 validadas sem texto, zero com `batida_origem`, zero colaboradores e dias alcançáveis naquela sonda**. O alcance atual fica `[nao verificado]`. Se a entrada se tornar alcançável, a guarda cabe no escritor da resposta, sem cadastro, mecanismo novo ou alteração da PAR. O aval registrado é só registrar. `app/docs/BACKLOG.md:751`, `app/api/foto_recebida.py:44`, `app/api/foto_recebida.py:83`, `app/api/foto_recebida.py:93`, `app/chamados/services/disputa_emissao.py:1783`, `app/chamados/services/disputa_emissao.py:1796`, `app/chamados/services/validacao.py:783`.

## Consultas de leitura

Executar no shell Django, a partir da raiz, com a competência e a data de virada desejadas. As saídas têm só contagens. `dias` significa pares distintos colaborador–data. A conta de chamados também informa quantos têm dia desconhecido. A simulação de relógio mede exposição, cuja ocorrência histórica fica `[nao verificado]`. `app/manage.py:7`, `app/chamados/juizes.py:90`, `app/folha/export.py:1385`, `app/ponto/services/ausencia.py:1662`.

```bash
cd app
PYTHONDONTWRITEBYTECODE=1 python manage.py shell <<'PY'
from datetime import date, timedelta
import re
from unittest.mock import patch

from django.utils import timezone

from chamados.catalogo.motor import ENCERRADOS, VIA_ADMIN, VIVOS
from chamados.juizes import dia_do_fato
from chamados.models import ChamadoColaborador
from colaboradores.models import Colaborador, Empresa
from colaboradores.services.desligamento import esta_desligado
from ferias.models import AgendamentoFerias
from ferias.services import STATUS_QUE_ESPELHAM, ferias_espelho_x_agendamento, ferias_na_janela
from folha import export
from folha.fora_da_folha import dias_que_seguram
from ponto.models import Ausencia
from ponto.services.ausencia import vincular_ausencias_ferias
from ponto.services.cartorio import houve_fato_novo
from relatorios.furos import furos_por_dia

MES, ANO = 11, 2026
VIRADA = date(2026, 11, 14)
agora = timezone.now()
hoje = timezone.localdate(agora)

def contar(rotulo, pares):
    pares = list(pares)
    print(rotulo, "colaboradores", len({c for c, _ in pares}),
          "dias", len({(c, d) for c, d in pares if d is not None}),
          "linhas_sem_dia", sum(d is None for _, d in pares))

# A. Estoque atual de chamados vivos de desligados.
vivos = ChamadoColaborador.objects.filter(
    esta_desligado(filtro=True, relacao="colaborador"), status_local__in=VIVOS
).select_related("celula")
pares = [(ch.colaborador_id, dia_do_fato(ch, fortes=True)) for ch in vivos]
print("A chamados", len(pares))
contar("A vivos", pares)

# B. Diferenças de datas, de contagem e de universo na competência.
matriz, coluna, publicado, com_dias = set(), set(), set(), set() [nao verificado]
coluna_errada, dif_contador = set(), set()
for emp in Empresa.objects.all():
    ini, fim = export.janela_competencia(emp, MES, ANO)
    u = dias_que_seguram(emp, MES, ANO, hoje=hoje)
    esperado = set()
    for cid, c in u["colabs"].items():
        datas = {d["data"] for d in u["dias"][cid][1]}
        limite = min(fim, c.data_demissao or fim)
        visiveis = {d for d, *_ in furos_por_dia(c, ini, limite)} if limite >= ini else set()
        matriz.update((cid, d) for d in datas ^ visiveis)
        if esta_desligado(c) and datas:
            esperado.add(cid)
            com_dias.update((cid, d) for d in datas)
    publicado.update((cid, None) for cid in u["desligados_retidos"]) [nao verificado]
    dif_contador.update((cid, None) for cid in esperado ^ set(u["desligados_retidos"]))
    for it in u["itens"]:
        cid = it["colaborador_id"]
        if it["motivo"] != "furo_espelho" or cid not in u["dias"]:
            continue
        datas = {d["data"] for d in u["dias"][cid][1]}
        if len(it.get("motivos_espelho") or ()) != len(datas):
            coluna_errada.add(cid)
            coluna.update((cid, d) for d in datas)
contar("B matriz divergente", matriz)
print("B preview/PDF colaboradores com contagem divergente", len(coluna_errada))
contar("B preview/PDF dias dos colaboradores com contagem divergente", coluna)
print("B contador publicado", len(publicado), [nao verificado]
      "colaboradores em divergencia", len(dif_contador))
contar("B desligados com dias que retem", com_dias)

# C. Diferença entre os relógios com o mesmo estado do banco.
retentor = export.motivos_retencao_espelho
def classificar_em(emp, dia):
    def com_data(*args, **kwargs):
        return retentor(*args, **dict(kwargs, hoje=dia))
    with patch.object(export, "motivos_retencao_espelho", side_effect=com_data):
        return {i["colaborador_id"]: i["motivo"]
                for i in export.classificar_export(emp, MES, ANO)}

virada = set()
for emp in Empresa.objects.all():
    antes = classificar_em(emp, VIRADA)
    depois = classificar_em(emp, VIRADA + timedelta(days=1))
    virada.update((cid, VIRADA) for cid in antes.keys() & depois.keys()
                  if antes[cid] != depois[cid]
                  and "furo_espelho" in (antes[cid], depois[cid]))
contar("C virada muda o balde furo_espelho", virada)

# D. HJ-091. Passivo atual, exposição ao carimbo e lacunas do opus.
r = ferias_espelho_x_agendamento()
contar("D FILA-3 ausencia sem origem valida", Ausencia.objects.filter(
    pk__in=r["ferias_ausencia_sem_agendamento"]).values_list("colaborador_id", "data"))
donos = dict(AgendamentoFerias.objects.filter(
    pk__in={pk for pk, _ in r["ferias_dia_sem_ausencia"]}
).values_list("pk", "periodo_aquisitivo__colaborador_id"))
contar("D FILA-3 dia de agendamento sem aprovada",
       ((donos[pk], d) for pk, d in r["ferias_dia_sem_ausencia"]))

dry = vincular_ausencias_ferias(aplicar=False)
a_vincular = set(Ausencia.objects.filter(pk__in=[pk for pk, _ in dry["vincular"]])
                .values_list("colaborador_id", "data"))
protegidos = set()
for ch in ChamadoColaborador.objects.filter(
    colaborador_id__in={c for c, _ in a_vincular}, status_local__in=ENCERRADOS,
    via_encerramento=VIA_ADMIN, resolvido_em__isnull=False
).select_related("celula"):
    d = dia_do_fato(ch, fortes=True)
    if (ch.colaborador_id, d) in a_vincular and not houve_fato_novo(
        ch.colaborador_id, d, ch.resolvido_em, ate=agora
    ):
        protegidos.add((ch.colaborador_id, d))
contar("D FILA-1 veto prot

[truncado em 20000 de 22675 caracteres]

## 13/12 00:05 · sessao 635984c5c320 · SELOS-LENTOS · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: restaurar as provas, fechar a fila e o cancelamento, medir os três inteiros em série | onde: bin/tests/test_censo_antes_da_vaga.sh:155

## Bloqueia

1. **O forno serializa a prova de concorrência do censo.** `casos_topo` lança seis `_pre` e cobra um único `PAREI`. Na origem, os seis usam `python3`. No controle e nos mutantes, o forno faz `fork`, espera o filho terminar e só então atende o pedido seguinte. Uma regressão que duplica a faixa apenas quando duas negativas se sobrepõem pode sobreviver a essa passagem. Além disso, os seis solicitantes leem o mesmo FIFO de respostas, que transmite só o rc, e escrevem o mesmo `pre.rc`. O protocolo permite que um solicitante recolha o rc de outro. A ocorrência dessa troca nas rodadas anexadas é [nao verificado]. A prova precisa de seis chamadas realmente concorrentes e de um resultado identificado por chamada. `bin/tests/test_censo_antes_da_vaga.sh:144–160`, `:188–199`, `:1107–1110`, `:1462–1467`, `:1814–1835`

2. **O censo perdeu dois pré-requisitos que a ordem antiga fornecia.** `casos_rc` cria um brief **existente e conforme** fora da raiz. `casos_pretool` cita esse arquivo e aceita qualquer negativa de censo com `PAREI`. Se os lotes separam as famílias, um leitor sem confinamento pode negar pelo arquivo ausente e passar na prova de confinamento. Em `casos_linha`, a primeira chamada pretende medir negativas seguidas de aprovação na trilha produzida pelas famílias anteriores. Num lote fresco, o leitor aceita trilha inexistente como zero, imprime `0.0 h` e satisfaz a expressão que exige apenas um número. As duas sondas posteriores com dados fabricados continuam cobrando valores exatos. Cada família precisa montar os próprios pré-requisitos. `bin/tests/test_censo_antes_da_vaga.sh:499–503`, `:1135–1137`, `:1175–1176`, `:1507–1521`, `:1546–1551`, `:1570–1574`, `:1815–1823`; `bin/disjuntor.py:4571–4575`, `:4606–4619`

3. **Os pais provam conclusão da fila, com lacunas na prova de execução e na atribuição do vermelho.** B3 e censo conferem rc 3, declarações iguais e ID no `res` publicado por `mv`. A falta do resultado ou uma unidade deixada aberta vira falha. No `n_vagas`, o pai confere rc 3, `fim`, teto do shim e somas, mas recebe apenas o **tipo** da unidade, aceita a troca de dois resultados do mesmo tipo e ignora o rc de `c_*` na passagem original. Um nome errado em `CASOS` pode produzir `command not found`, passar pela limpeza e ser contado com zero falhas. No censo, o executor aceita qualquer rc não zero do mutante, inclusive rc 1 de uma falha ao reabrir um descritor no forno, antes de executar o disjuntor. A origem também fecha a unidade pelo contador sem conferir o rc da família. Os totais do B3 vêm das próprias declarações, os 168 do censo vêm das próprias linhas `_mutante` e os casos do `n_vagas` vêm do próprio `CASOS`. Uma omissão comum pode encolher a fila e o esperado juntos. A conferência de `#V` protege a presença das guardas na tabela. Para o aval, é preciso conferir o inventário contra o da base, exigir o ID inteiro no resultado e distinguir asserção, falha de preparo e falha do executor. `bin/tests/test_b3_solta_sozinho.sh:39–74`, `:1687–1695`; `bin/tests/test_censo_antes_da_vaga.sh:40–55`, `:161–175`, `:1815`, `:1840–1860`; `bin/tests/test_codex_n_vagas.sh:1298–1346`

4. **O teto de host pode encerrar o pai e deixar trabalho vivo.** O chamador usa `timeout --foreground -k 5 300`. Os três pais guardam PIDs diretos. Mesmo quando o `EXIT` roda, a limpeza sinaliza esses PIDs e faz `wait` sem prazo próprio. Os lotes têm descendentes, inclusive wrappers e titulares no `n_vagas`. No censo, `setpriv --pdeathsig KILL` protege o forno direto, mas o filho aberto pelo `fork` fica sem essa proteção e chamadas sem `_dj_teto` recebem alarme zero. Fora do ramo com namespace PID do `bwrap`, o código não garante a colheita da árvore de processos após o corte. A presença de órfãos nos recortes é [nao verificado]. `bin/suite_impacto_host.sh:13`, `:36–58`; `bin/tests/test_b3_solta_sozinho.sh:35–37`, `:56–57`; `bin/tests/test_censo_antes_da_vaga.sh:36–38`, `:155–186`; `bin/tests/test_codex_n_vagas.sh:30–38`, `:242–246`, `:307–310`, `:1326–1333`

## Causas de morte e diferenças do forno

- **Das 74 mudanças do TSV, uma morte nova é espúria por inspeção: `aval-ilegivel-calada`.** A substituição usa `(lambda *a: None)` numa chamada que conserva `sobe=True`. Ela levanta `TypeError` em vez de simplesmente calar o diagnóstico. O recorte mostra `Traceback` e rc 1 em `aval-linha-de-tabela-nao-nega`, antes da asserção que procura a linha na trilha. A mutação já tinha esse defeito e a causa anterior também era alheia, `cli-citado-na-pergunta`. Fica na fila corrigir a mutação para aceitar o argumento nomeado e comprovar a ausência do diagnóstico com rc 0. `bin/tests/test_censo_antes_da_vaga.sh:480`, `:817–819`, `:2052`; `bin/disjuntor.py:3639–3646`
- **As outras 73 mudanças são compatíveis com as respectivas costuras pelo código e pelos recortes, com alcance limitado em dois casos.** `prova-papel-ignorado` e `prova-ini-ignorado` provam a perda do **diagnóstico específico**, pois a chave de verificador e as validações seguintes ainda podem recusar. `_recusa_prova` exige rc 2, recibo ausente e a mensagem certa. `juiz-aval-sem-embrulho`, por sua vez, atinge a costura de propagação do erro, e a asserção cobra traceback visível, `_trilha_ilegivel` e ausência de veredito. As mortes anteriores em `cli-citado-na-pergunta` falhavam no brief, antes de chegar ao juiz do aval. `bin/tests/test_censo_antes_da_vaga.sh:478–480`, `:615–618`, `:625–634`, `:955–965`, `:1996–2169`; `bin/disjuntor.py:3523–3577`, `:3797–3808`
- **A alternância de `caminho-duas-obras-vale-uma` muda o sintoma.** O mutante escolhe um elemento arbitrário do `set`. Se a obra escolhida passa, falha `agent-caminho-duas-obras`. Se a obra escolhida recebe uma negativa comum, falha `agent-caminho-duas-obras-motivo`. Um brief de OBRA-Q deixado por `casos_rc` pode alterar esse ramo. Os dois sintomas atingem a exigência de recusar a ambiguidade. Alternância entre uma asserção da costura e uma falha de preparo, descritor ou relógio enfraquece a prova. Frequência dessas alternâncias é [nao verificado]. `bin/tests/test_censo_antes_da_vaga.sh:952–954`, `:1299–1301`, `:1910`; `bin/disjuntor.py:3235–3243`
- **O filho do forno começa com outro estado de processo.** Herda módulos padrão já importados, caches de `re` aquecidos, memória congelada pelo GC e a mesma semente de hash por forno. Repõe `argv`, `cwd`, `__file__`, `sys.path[0]` e duas variáveis de ambiente. O restante do ambiente e do `sys.path` vem da partida do forno. A limpeza de `__main__` conserva `__loader__` e `__spec__`, e `sys.orig_argv` continua sendo o do forno. Assim, uma falha de importação a frio pode desaparecer no controle. A sonda `casos_import` ainda injeta um `raise ImportError` explícito e a origem roda com intérprete novo. `bin/tests/test_censo_antes_da_vaga.sh:91–133`, `:147–175`, `:1473–1503`, `:1814–1824`; `bin/disjuntor.py:103–138`
- **Descritores, sinais e saída também diferem.** Reabrir `/proc/.../fd` cria novas descrições de arquivo, perde posição e `O_APPEND` em arquivos regulares e equipara `stderr` a `stdout` pelo inode, mesmo quando foram abertos separadamente. Só 0/1/2 são reconstruídos. O forno troca o `timeout` com TERM e rc 124 por SIGALRM e rc 142, captura `BaseException` como rc 1 e faz `atexit` e `flush` antes de `os._exit`. Uma falha de infraestrutura pode satisfazer uma negativa que cobra só rc 1. Os anexos não identificam quais chamadas sofreram essas diferenças [nao verificado]. `bin/tests/test_censo_antes_da_vaga.sh:105–123`, `:155–199`, `:353–369`

## Estado, espera e interfaces

- **Modelos Git.** No censo, a chave cobre mensagem, sequência das linhas do pouso, `_UM_PAI` e `_SEM_PROMPTS_NO_POUSO`. `_GIT_ACIMA` desvia antes do cache. Para os argumentos presentes, a chave cobre as variações do fixture observadas. Ela pode colidir se um argumento contiver `\x1f` e ignora configuração Git externa que `_git` ainda herda. A publicação também deveria ocorrer só após montagem e cópia bem-sucedidas. No B3, `_arv` copia `.git`, recria raiz e transcript e reescreve o RELATO. As refs e datas dos quatro vínculos passam a ser compartilhadas entre os casos do lote. As trocas de `SUB` inspecionadas ficam dentro do caso, e o rastro do controle passa por arquivo com nome do caso. Falha ao publicar esse rastro não vira falha explícita no controle. Um consumidor posterior pode esperar até 120 s. `bin/tests/test_censo_antes_da_vaga.sh:232–273`, `:907–916`; `bin/tests/test_b3_solta_sozinho.sh:94–110`, `:1009–1021`, `:1323–1326`, `:1903–1906`, `:1931–1950`
- **Estado remanescente.** No censo, cada lote tem `.git`, RELATO, trilha e recibos próprios. `_base_aval` refaz recibos, enquanto `_PROVA_N` e `chamadas.log` continuam acumulando por lote. No `n_vagas`, `T`, worktrees, refs e os globais `N`, `WTN`, `RC` e `BGP` são do lote. `_limpa_vagas` limpa trilha de vagas, projeções e capturas, mas preserva respostas e `chamadas.log`. Vale pôr na fila a vinculação da linha `fim` à chamada atual, pois `c_fim_motivo` usa a última linha pela obra. `bin/tests/test_censo_antes_da_vaga.sh:202–204`, `:290–331`; `bin/tests/test_codex_n_vagas.sh:30–45`, `:94–103`, `:210–246`, `:294–299`, `:635–645`, `:753–779`
- **Espera do `n_vagas`.** `_roda` termina em primeiro plano, `_bg` grava `rc_bg` e os cenários de fundo inspecionados usam `_fim_bg`. As asserções de fecho em `trilha_fecha`, `publica` e `fecho_meta` conservam `_solta`. A espera retirada procurava `rc_<obra>` sem produtor para capturas de `_roda` e `_bg`. A lacuna de limpeza é o caminho de 30 s que só imprime aviso, esquece o PID e segue removendo marcadores. Isso deve ir para a fila com o teste de encerramento. As quatro diferenças do anexo preservam a asserção nomeada, com variação de caminho, carimbo ou duração de FIFO. `bin/tests/test_codex_n_vagas.sh:234–262`, `:294–297`, `:516–553`, `:685–710`, `:753–779`, `:1140–1147`; `x_nv_mortes.diff.txt:1–14`
- **Brief com mtime futuro.** O leitor do brief usa `fstat` e escolhe o maior mtime, aceitando empate. Portanto, `+10 years` mantém o ruim vivo nas sondas de seleção. O limite temporal do escritor vale para `r.md` da conferência. O limite de `--linha` vale para carimbos da trilha e para `ini`. Nenhum desses dois limites é aplicado ao mtime do brief no caminho auditado. `bin/tests/test_censo_antes_da_vaga.sh:359–362`, `:464–466`; `bin/disjuntor.py:3048–3060`, `:3098–3119`, `:3576–3577`, `:4548–4553`, `:4584–4586`
- **Chamadores.** `suite_impacto_host.sh` e `regua.sh` chamam sem argumentos e decidem pelo rc. `pre-push.sh` chama diretamente outros dois selos de host e usa o carimbo da régua no atalho. O B3 mantém `0/2` com pasta `bin/` explícita, mas a última linha verde do modo completo mudou de lista de casos para contagens. Censo mantém a frase verde e `0/2` no completo, e `SO_CASOS` mantém `SO_CASOS falhas=N`, rc 3 em ambos os resultados. `n_vagas` mantém última linha e `0/1` no completo, e `3/1` em `SO_CASOS`. Outros lançadores externos e consumidores da frase antiga do B3 são [nao verificado]. `bin/suite_impacto_host.sh:7–17`; `bin/regua.sh:138–145`; `bin/pre-push.sh:16–19`, `:65–73`; `bin/tests/test_b3_solta_sozinho.sh:33–53`, `:1686–1695`; `bin/tests/test_censo_antes_da_vaga.sh:56–61`, `:1808–1812`; `bin/tests/test_codex_n_vagas.sh:1172–1176`, `:1347–1351`; `x_diff.patch`

## Prazo e recursos

O anexo comprova **B3 inteiro em 151 s, rc 0**. `n_vagas` inteiro parou aos **280 s, rc 124**. No censo, o inteiro de 280 s é de versão anterior e os recortes somam **1.004 CPU-s**. Divididos por quatro vCPU, dão piso projetado de **251 s**, com 49 s entre esse piso e o teto. Os recortes sob carga somam 344 s no `n_vagas` e 649 s no censo. O tempo final dos três em série, o pico de memória e o pico de processos são [nao verificado]. `x_recortes.txt.txt:2–15`

A máscara de teste padrão é `4–7`, mas todos os lotes do `n_vagas` escolhem o primeiro CPU permitido para o executor falso. A rota `bwrap` põe as áreas temporárias em `tmpfs`, e o censo cria quatro fornos e quatro cópias compiladas de `bin/`. Quatro lotes, portanto, não demonstram quatro CPUs efetivamente aproveitados nem cabimento em 3 GB. Há dois cortes concretos sem retirar casos. No censo, executar uma vez a busca de escritor único, que sempre varre `$R` mesmo dentro de um mutante, e reaproveitar seu resultado. No `n_vagas`, distribuir o CPU do executor falso entre lotes, preservando um segundo CPU distinto para a prova de afinidade. O ganho em segundos é [nao verificado]. O aceite precisa dos três comandos completos pelo chamador de host, em série, com rc, duração e picos medidos por selo. `bin/recursos.sh:37–42`; `bin/suite_impacto_host.sh:13`, `:47–49`; `bin/tests/test_codex_n_vagas.sh:81–85`, `:411–424`; `bin/tests/test_censo_antes_da_vaga.sh:1087–1090`, `:179–181`, `:1824–1830`

## 13/12 00:03 · sessao 5c99dbeb4cd1 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: vermelho | proximo: restringir D1, provar a ata legada pela entrada real do juiz e retirar a data civil da saída de HE | onde: app/ponto/motor_calculo_v2.py:2013

## 1. Caso G: 60 minutos, turno aberto

1. O DNA do G é **08:00 / 12:00 / 13:00 / 17:00**. O alinhamento põe **08:50** no `hi`, **15:00** no `hfi` e **16:00** no `hf`. A ida da pausa fica apagada. **19:00** passa do raio de 90 min do `hf` e a montagem a carrega como órfã da linha. A grade fornece essas lâmpadas e órfãs ao pareador. `app/ponto/tests/test_bateria_lavratura.py:1354`, `app/ponto/tests/test_bateria_lavratura.py:1378`, `app/escala/utils.py:650`, `app/escala/utils.py:1974`, `app/escala/utils.py:2031`
2. A linha que muda o fato é **`turnos.py:1947`**. Ela troca a volta `Ei` das 15:00 por `X`. O pareador absorve a batida como interna ao trecho **08:50–16:00** e deixa a entrada das **19:00** aberta. Com 08:50 agora como entrada do trecho fechado, passa a guarda da primeira batida. O único vão interior candidato, **15:00–16:00**, vira pausa posicional. O fecho é carimbado em `:1521` e o **550** sai em **`:697`**, pela conta **08:50–19:00 = 610 − 60**. `app/ponto/turnos.py:1295`, `app/ponto/turnos.py:1375`, `app/ponto/turnos.py:1463`, `app/ponto/turnos.py:656`, `app/ponto/turnos.py:660`, `app/ponto/turnos.py:1521`, `app/ponto/turnos.py:694`
3. **L-115** exige pausa fechada antes de promover a última marca a saída. Com o `Ei` preservado, o trecho fechado é **15:00–16:00**. A batida anterior de 08:50 impede o fecho posicional pela condição 2b e a entrada de 19:00 continua aberta. Resultado **60 min**, pausa descontada **0**, fecho posicional **não**. **L-087** manda ler `Ei` e `S` da ata e os instantes das batidas. **L-099** põe a divergência original do dado na lista do admin e atribui à estrutura a promoção indevida de 60 para 550. O enquadramento efetivo na lista Cadastro × Realidade fica `[nao verificado]`. As distâncias do G tampouco demonstram o gatilho das duas pontas acima de 180 min da L-084. `app/docs/LEIS.md:158`, `app/docs/LEIS.md:121`, `app/docs/LEIS.md:124`, `app/docs/LEIS.md:118`, `app/ponto/turnos.py:597`, `app/ponto/turnos.py:656`, `app/ponto/tests/test_bateria_lavratura.py:1394`

**Menor mudança:** restringir o `X` novo ao envelope com duas bordas, uma única marca interna e foto da ata sem sobra. Usar a sobra que a célula já fornece e as marcas que o laço já distinguiu em `_resto` e `_orfas`. Assim, uma batida de outro turno no lote não veta D1. No G, a quarta marca consta da linha. Nas duas fixtures D1, as três marcas são as duas bordas e a única luz interna. A ausência de foto em ata antiga não prova ausência de sobra. `app/ponto/turnos.py:1752`, `app/ponto/turnos.py:1847`, `app/ponto/turnos.py:1943`, `app/ponto/juiz_batida.py:240`, `app/escala/services/leitor_celula.py:207`, `app/ponto/tests/test_par_pelo_turno_he_c14.py:25`, `app/ponto/tests/test_par_pelo_turno_he_c14.py:65`

Com essa guarda, o **G volta a 60, aberto**. As duas fixtures D1 ficam fechadas com **722 min 08 s** e **722 min 54 s** no motor da fixture, que desliga a janela de HE e mede zero pausa batida. Com a pausa fixa de 60 min informada ao leitor de realizado, a conta por minuto desse leitor é **662** e **663**. O desconto da pausa pré-assinalada e a eventual indenização seguem o cadastro e a flag. Os números do motor da fixture não certificam a lavratura desse desconto. `app/ponto/tests/test_bateria_lavratura.py:1394`, `app/ponto/tests/test_par_pelo_turno_he_c14.py:65`, `app/ponto/tests/test_par_pelo_turno_he_c14.py:86`, `app/ponto/turnos.py:705`, `app/ponto/turnos.py:725`, `app/docs/LEIS.md:79`, `app/docs/LEIS.md:82`

## 2. Caso 4b: 236 trabalhados, base diária de 146, ponta de 90

A L-115 fecha **16:00–17:30**. Só uma ponta do dia está a mais de 180 min do cadastro, **334** na entrada e **130** na saída, portanto a L-084 mantém a janela aplicável. Pela L-097 emendada, o segundo par dá **90 trabalhados, 0 recortados, base automática 0 encerrada às 16:00**, com uma ponta **90 min depois do marco de 15:20**, identificada pela batida das 17:30. O primeiro par dá **146 trabalhados e 146 de base**. O dia dá **236 trabalhados, 146 de base e zero HE automática**. A ocorrência acima do teto registra **90**, limitada à duração real do par. `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:191`, `app/docs/LEIS.md:117`, `app/docs/LEIS.md:118`, `app/docs/LEIS.md:158`, `app/ponto/motor_calculo_v2.py:2008`, `app/ponto/motor_calculo_v2.py:2040`, `app/ponto/motor_calculo_v2.py:2066`, `app/ponto/tests/test_par_pelo_turno_p1.py:108`

**Os textos históricos divergem e a sequência resolve a divergência.** O bloqueio original e o item 7 de 24/11 às 08:15 excluíam a saída do trabalhado. O corte das 08:30 substitui esse item expressamente e manda contar **trecho ou par** pós-marco, em linha com o de 23/11 às 17:35 e com a emenda da L-097. NOTURNO-A explicita também a saída após meia-noite em turno que não cruza. Já o `!` da RAMO2 c2 limitava a intervenção e o DIFF aos cruzados, recebeu ampliação para a base e deixou o Partido fora daquele pouso. A c3 tem autorização separada para a cauda do turno que não cruza. O corte posterior manda conservar o comportamento da main no intermitente. O resultado do Comercial 4b tem resposta na lei vigente. `app/docs/PROMPTS.md:2843`, `app/docs/PROMPTS.md:2846`, `app/docs/PROMPTS.md:2868`, `app/docs/PROMPTS.md:2869`, `app/docs/PROMPTS.md:2928`, `app/docs/PROMPTS.md:3052`, `app/docs/PROMPTS.md:3065`, `app/docs/PROMPTS.md:3078`, `app/docs/PROMPTS.md:3087`, `app/docs/PROMPTS.md:3160`, `app/docs/LEIS.md:117`

- **Asserções antigas.** Em `test_bob_dia_pago_se_contradiz.py`, `:200` espera **146 trabalhados** e deve esperar **236**. `:202` espera **90 em `fora_janela`** e deve esperar **0**. A docstring em `:191` descreve a regra anterior. O **236** do juiz em `:201`, a propriedade em `:203` e as quatro leituras da ponta em `:228–231` continuam válidos. `test_par_pelo_turno_p1.py:108–135` já exige **236/0** e ponta **90** para as mesmas batidas. Outra asserção do **mesmo caso** que exija 146 trabalhados `[nao verificado]`. Os **166/101** do 4 vizinho, os **60/60** do controle c14 e os **210/20** do controle NOTURNO-A são de pares que **começam antes** do marco. São controles do alcance desta mudança, com a cauda diurna atribuída à c3. `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:184`, `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:191`, `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:228`, `app/ponto/tests/test_par_pelo_turno_p1.py:108`, `app/ponto/tests/test_par_pelo_turno_he_c14.py:166`, `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:348`, `x_brief_c15.md:32`
- **Publicação.** Motor e `DiaPago` levam **236 trabalhados**. O calculador lê os instantes efetivos e a base publicada. Espelho e PDF levam o realizado de **236** e a indicação de **90 depois de 15:20**. O calendário leva a mesma ponta, com a identidade da batida. O riscado exige recorte geométrico correspondente, que neste caso é **zero**. Gestão e leitura lavrada levam **90** com o estado da decisão. O export recebe a ponta e aplica a trava conforme decisão, limite e habilitação da empresa. A recusa registra ciência e deixa **0 pendente de decisão**. `app/ponto/services/dia_pago.py:205`, `app/ponto/calculador/alimentacao.py:98`, `app/ponto/calculador/alimentacao.py:178`, `app/ponto/services/espelho.py:788`, `app/ponto/services/espelho.py:813`, `app/relatorios/pdf_espelho.py:629`, `app/colaboradores/services/calendario.py:719`, `app/colaboradores/services/calendario.py:825`, `app/ponto/janela_he.py:233`, `app/ponto/janela_he.py:262`, `app/ponto/services/he_pendente_lavrado.py:96`, `app/folha/porta_export.py:205`, `app/folha/porta_export.py:720`

## 3. Ata legada: 419 minutos

A guarda em **`motor_calculo_v2.py:763–767`** causa o 359. O teste chama `parear_turnos(batidas)` sem os papéis da ata e entrega o trio a `_periodos_pelo_marco`. O trecho **07:01–13:00**, de **359 min**, sobrepõe o envelope no mesmo dia e dispara o `continue`. A **13:59** fica órfã e a **14:59** fica aberta nesse trio. Com os papéis legados, as duas bordas e as duas luzes da pausa dão **07:01–14:59 = 478 − 59 = 419**. A perda é o trecho **13:59–14:59**, de **60 min**. O par vizinho **01:00–03:00**, de **120 min**, fica separado. `app/ponto/motor_calculo_v2.py:763`, `app/ponto/tests/test_atela_pergunta_sem_par.py:681`, `app/ponto/tests/test_atela_pergunta_sem_par.py:708`, `app/ponto/tests/dia_batida_c1_apoio.py:162`, `app/ponto/adaptador_motor.py:72`, `app/ponto/juiz_batida.py:317`, `app/ponto/juiz_batida.py:380`

A L-087 foi escrita para essa sequência. A ata é legível por posição e hora contra o DNA, incluindo a saída com tipo legado invertido. R2b e V6 preservam a pausa provada pelas duas luzes. A menor mudança comprovável é **alimentar a ata ao juiz no teste pela entrada real**, mantendo o gabarito **419** e a guarda D2. A cópia já fornece esses papéis tanto em `turnos_via_autoridade` quanto em `_turnos_do_juiz`. O mapa dá **E, Xi, Xi, S**. Inserir o envelope só em `_periodos_pelo_marco` ainda o sujeitaria à recusa mensal se o par faltasse no mapa julgado. A perda de 60 pela entrada normal em produção fica `[nao verificado]`. `app/docs/LEIS.md:71`, `app/docs/LEIS.md:121`, `app/docs/PROMPTS.md:193`, `app/docs/PROMPTS.md:2852`, `app/ponto/turnos.py:1948`, `app/ponto/motor_calculo_v2.py:584`, `app/ponto/motor_calculo_v2.py:1051`, `app/ponto/motor_calculo_v2.py:2740`

**O fato que separa D2:** no noturno da fixture de col868, há **três luzes para quatro batidas**, com a volta órfã. A guarda anterior à sobreposição já preserva os dois pares **503 min 01 s + 133 min 44 s = 636,75 min**, fora os **56 min 36 s** de pausa. A legada tem **quatro luzes para as quatro marcas** e o fragmento veio da entrada que omitiu esses papéis. O teste sintético de D2 prova uma condição distinta: conservar o par do mesmo dia com sua própria pausa, **360 − 15 = 345**, e deixar passar a candidata da ata de **480 min líquidos** quando o par sobreposto pertence a outro dia. A fixture intermitente conserva **644,45 min** com o trecho comum uma vez. Instantes, papéis e totais de produção de col975 e col841 `[nao verificado]`. `app/ponto/motor_calculo_v2.py:755`, `app/ponto/motor_calculo_v2.py:763`, `app/ponto/tests/test_par_pelo_turno_he_c14.py:94`, `app/ponto/tests/test_par_pelo_turno_he_c14.py:111`, `app/ponto/tests/test_par_pelo_turno_he_c14.py:205`

## 4. Dia julgado e catracas

**O dia já chega como `j.dia`.** O mensal encontra o par no mapa do juiz, passa o `data_jornada` resolvido e também o guarda por entrada crua localizada. `_janela_do_dia` lê o argumento ou esse mapa e ancora `j.marco_saida` nesse dia, com o deslocamento do turno que cruza. O 12x36, o Partido e o Comercial repassam `dia_jornada`. O Plantão delega ao 12x36, o 12x36 com escala repassa ao `super`, e Intermitente e Partido Noturno herdam a implementação. A folga-feriado C9 passa `dia`, e o crédito de trecho encerrado em turno aberto passa `_d_a`. Na chamada direta vale o argumento ou o mapa já alimentado. Sem ambos, a janela devolve `None`, sem classificar ponta contra marco. No mensal, par sem dia recebe a anomalia **“Par sem dia julgado”** e fica fora da apuração. `app/ponto/motor_calculo_v2.py:1668`, `app/ponto/motor_calculo_v2.py:1832`, `app/ponto/motor_calculo_v2.py:1856`, `app/ponto/motor_calculo_v2.py:1892`, `app/ponto/motor_calculo_v2.py:2740`, `app/ponto/motor_calculo_v2.py:2843`, `app/ponto/motor_calculo_v2.py:2855`, `app/ponto/motor_calculo_v2.py:2944`, `app/ponto/motor_calculo_v2.py:3169`, `app/ponto/motor_calculo_v2.py:3327`, `app/ponto/motor_calculo_v2.py:3635`, `app/ponto/motor_calculo_v2.py:3950`, `app/ponto/motor_calculo_v2.py:3964`, `app/docs/CORTES.md:654`, `app/docs/PROMPTS.md:3699`

Para D3, a pergunta é **se a entrada ocorreu no marco efetivo de saída ou depois dele**. No ramo de saída ativa e sem autorização, basta **`marco <= entrada`**. O marco já incorpora o dia julgado e a extra declarada. O par carrega esse mesmo dia para os leitores de trabalho, base e ponta. A igualdade de datas civis em `:2013` é dispensável. O anexo relata **54 contra 53** na catraca e duas ocorrências no selo por sítio. O RED estrutural deve matar a reinserção dos dois `.date()`. `app/ponto/motor_calculo_v2.py:1990`, `app/ponto/motor_calculo_v2.py:2002`, `app/ponto/motor_calculo_v2.py:2013`, `app/ponto/motor_calculo_v2.py:2040`, `app/ponto/janela_he.py:191`, `app/core/tests/test_medida_turno_do_par.py:137`, `app/core/tests/test_medida_turno_do_par.py:509`, `app/ponto/tests/test_contract_no_batida_date.py:472`

**Há um segundo ponto para o par inteiro que sai após meia-noite.** O helper já preserva o trabalho nessa situação, mas retorna `fora=0` antes de fornecer a classificação. O motor sai em `:2005` com a base cheia. Assim, remover os `.date()` resolve a catraca e preserva os **236** do 4b, mas sozinho deixa incompleto o caso **23:40–00:20**, marco **23:30**. Para completar esse caso, usar o mesmo corte efetivo do helper para entregar a classificação quando o par inteiro começa após o marco, inclusive na virada. O RED é **40 trabalhados, 40 noturnos de relógio, base 0 e uma ponta de 40** no dia julgado. A cauda de par que começou antes pertence ao alcance próprio da RAMO2 c3 e dos cortes NOTURNO-A. `app/ponto/janela_he.py:182`, `app/ponto/janela_he.py:191`, `app/ponto/motor_calculo_v2.py:2005`, `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:339`, `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:350`, `app/docs/PROMPTS.md:2869`, `app/docs/PROMPTS.md:2928`, `app/docs/PROMPTS.md:3065`

## 5. Leitores, REDs e relação com a c15

| Mudança | Leitores e controles | RED e mutante |
|---|---|---|
| Restringir o `X` de D1 | Mapa lido pelo juiz de turno, motor, fechamento e grade da lavra. Preservar o col736 com uma perna apagada e outra marca interna, o A com **550** e o C6 com última entrada solta aberto. Com pausa provada, C6b/C6c fecham em **660**. `app/ponto/turnos.py:2020`, `app/ponto/motor_calculo_v2.py:590`, `app/ponto/motor_calculo_v2.py:1075`, `app/ponto/services/fechamento.py:405`, `app/escala/utils.py:2039`, `app/ponto/tests/test_o68b_papel_da_ata_no_motor.py:459`, `app/ponto/tests/test_bateria_lavratura.py:1385`, `app/ponto/tests/test_o280_bateria_da_lei.py:3139` | **60, aberto, duas lavras iguais** mata o `X` incondicional, que dá **550**. As fixtures **722:08 / 722:54** matam a reversão integral de D1. G fecha às 16:00 antes do marco de 17:00, então seu trecho creditado fornece **0 ponta de saída** à c15. `app/ponto/tests/test_bateria_lavratura.py:1466`, `app/ponto/tests/test_bateria_lavratura.py:1496`, `app/ponto/tests/test_par_pelo_turno_he_c14.py:65`, `app/ponto/motor_calculo_v2.py:2944`, `x_brief_c15.md:30` |
| Alimentar a ata legada antes de parear | A porta é usada por 12x36, Comercial e Plantão, e pelo Partido com a troca pela ata desabilitada. Preservar os **636,75** do noturno, o controle de mesmo/outro dia, o selo invertido e os **240** válidos com o par de 20 s ainda em pendência. `app/ponto/motor_calculo_v2.py:649`, `app/ponto/motor_calculo_v2.py:3157`, `app/ponto/motor_calculo_v2.py:3316`, `app/ponto/motor_calculo_v2.py:3624`, `app/ponto/motor_calculo_v2.py:3948`, `app/ponto/tests/test_par_pelo_turno_he_c14.py:94`, `app/ponto/tests/test_selo_motor_nao_pareia_pelo_tipo_gravado.py:104`, `app/ponto/tests/test_par_pelo_turno_p1.py:454` | **419 líquidos, 59 de pausa e 120 do vizinho** mata a supressão dos papéis na entrada do juiz. **345** com a pausa própria mata a retirada indiscriminada da guarda D2. A c15 publica a jusante dos pares já julgados. `app/ponto/tests/test_atela_pergunta_sem_par.py:713`, `app/ponto/tests/test_par_pelo_turno_he_c14.py:111`, `app/ponto/motor_calculo_v2.py:2932`, `x_brief_c15.md:30` |
| Preservar o pós-marco e retirar a data civil | Exercitar os quatro valores sem pedir base e os cinco com base. Controles: cruzado **750 trabalhados / 720 base / 570 noturnos / 0 recorte**, Intermitente avulso com marcos **720/540/30**, e L-084 de uma ponta **267 trabalhados / 184,32 fora**. Preservar também o C9 e os leitores de base e ponta descritos acima. `app/ponto/tests/test_par_pelo_turno_he_c14.py:139`, `app/ponto/tests/test_par_pelo_turno_he_c14.py:174`, `app/ponto/tests/test_par_pelo_turno_he_c14.py:183`, `app/ponto/tests/test_ramo2b_motor_reds.py:73`, `app/ponto/motor_calculo_v2.py:2046` | **236/146/90** mata tanto a volta ao corte de 90 trabalhados quanto o mutante que deixa os 90 vazarem à base. **40/0/40** na virada mata a saída precoce que preserva trabalho e perde a ponta. B-I28 exige o dia julgado original, base **0** e ponta **11** no segundo par. A correção restrita é compatível com o desenho da c15, que reserva a cauda iniciada antes do marco à c3 e mantém 90 no arredondamento. `app/ponto/tests/test_par_pelo_turno_p1.py:108`, `app/ponto/tests/test_o280_bateria_da_lei.py:4922`, `app/ponto/janela_he.py:182`, `x_brief_c15.md:29`, `x_brief_c15.md:32` |

## 6. Onde a lei termina

- **Ata parcial sem foto confiável de sobras.** L-020 congela o DNA. L-087 identifica papéis e instantes. L-115 limita a saída posicional depois de pausa fechada. L-031/L-032 regem desconto e indenização. L-099 exige coerência e atribui o dono. R2b/V6 confirmam a pausa de duas pontas. Nenhuma dessas regras transforma uma foto ausente ou defasada em prova de que a luz interna era a única marca. O G montado e as duas fixtures D1 têm dados para distingui-los. Alcance em atas históricas incompletas `[nao verificado]`. `app/docs/LEIS.md:71`, `app/docs/LEIS.md:79`, `app/docs/LEIS.md:82`, `app/docs/LEIS.md:121`, `app/docs/LEIS.md:124`, `app/docs/LEIS.md:158`, `app/docs/PROMPTS.md:193`, `app/docs/PROMPTS.md:2852`, `app/escala/services/leitor_celula.py:207`
- **Conflito genuíno após alimentar a mesma ata.** L-087 e R2b respondem ao caso dos 419, em que faltou alimentação. L-085 decide o dia. L-102/L-103 tratam ausência de par e o corte A-TELA trata o furo e sua pergunta. L-099 e o juiz único exigem que a cura vá à origem. Esses textos não elegem vencedor por mera sobreposição entre dois julgamentos válidos e contraditórios já alimentados. Tal conflito nos dias de D2 em produção `[nao verificado]`. `app/docs/LEIS.md:119`, `app/docs/LEIS.md:121`, `app/docs/LEIS.md:124`, `app/docs/LEIS.md:130`, `app/docs/LEIS.md:131`, `app/docs/CORTES.md:650`, `app/docs/PROMPTS.md:193`, `CLAUDE.md:11`, `CLAUDE.md:191`

A leitura foi sem escrita. Uma janela de subagente abriu **172 linhas** de `turnos.py` sem aviso prévio, fora da dieta pedida. Execução dos REDs e mutantes propostos, aplicação conjunta com a c15 e efeito em produção `[nao verificado]`. `app/docs/PROMPTS.md:3802`

## 13/12 00:02 · sessao 1b3d0cbfcd37 · - · - · origem=Ronald (tmux)

**4b dá 236 min trabalhados, base diária de HE 146 min e uma ponta pendente de 90 min.** A L-115 fecha a saída posicional às 17:30. A L-084 conserva a janela porque só a entrada fica a mais de 180 min do marco. O primeiro par conta 146 min. O segundo, 16:00–17:30, conta inteiro no trabalho, com base zero encerrada às 16:00 e HE automática zero. A ponta é de 90 min, a duração do par. Os 130 min entre o marco e a batida incluem 40 min sem trabalho. O teto ainda acusa Cadastro × Realidade. `app/docs/LEIS.md:117–118,158` · `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:191–203` · `app/ponto/motor_calculo_v2.py:2002–2014,2040–2063,306–310` · `app/ponto/tests/test_par_pelo_turno_p1.py:108–135`

A redação de setembro excluía a saída do trabalhado. O texto de 24/11 às 08:15 ainda dizia que o par pós-marco ficava fora, mas a versão das 08:30 o substituiu por inteiro. A decisão de 23/11 às 17:35, sua reafirmação de 24/11 e a emenda de 25/11 concordam que trecho ou par após o marco entra em trabalho e no recorte de noturno, com a HE classificada separadamente. O corte da madrugada de turno que não cruza aplica a mesma lei. Os avais de 26/11 distinguem escopo da c2, de sua base e do Partido, e a c3 nomeia expressamente a cauda do turno que não cruza. A emenda de feriado e a leitura das decisões de HE têm outras premissas. `app/docs/PROMPTS.md:32,2841–2846,2868–2869,2928,3052,3065,3078,3087,3176,3303,3699,3717` · `app/docs/LEIS.md:117`

- **Asserções antigas do 4b.** No `test_bob`, trocar 146 por 236 na linha 200 e 90 por zero em `fora_janela` na linha 202, além da explicação das linhas 191–196. O 236 do juiz, a identidade `trabalhado + recorte = realizado` e as quatro asserções da ponta de 90 permanecem. O outro teste localizado com as mesmas batidas já exige 236 trabalhados, zero de recorte e ponta 90. `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:119–125,191–203,225–231` · `app/ponto/tests/test_par_pelo_turno_p1.py:108–135`
- **Controles da cauda iniciada antes do marco.** O próprio Bob mantém 166/101 e um achado separado de pausa no juiz, 207. A c14 mantém 60/60, a c2 mantém 720/30 sem decisão ou recusado, e a primeira fatia NOTURNO-A mantém 210/20 no próprio dia. Esses números são controles de alcance da intervenção. A c3 é a fatia escrita para generalizar a preservação em turno que não cruza. `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:180–189` · `app/ponto/tests/test_par_pelo_turno_he_c14.py:166–172` · `app/ponto/tests/test_ramo2b_turno_que_cruza.py:90–98` · `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:323–329,348–351` · `app/docs/PROMPTS.md:3065`
- **Leitores.** DiaPago, espelho, PDF e app leem 236 min de trabalho no dia lavrado. Espelho, PDF e calendário publicam a mesma ponta de 90, com batida 17:30 e marco 15:20. O recorte geométrico é zero, por isso espelho e calendário exibem o aviso sem riscar a batida como tempo retirado do trabalho. Gestão, ponta pequena e porta do export leem os mesmos 90. A trava física depende do limite, da ausência de decisão e da flag de exportação. A fixture conserva o padrão de 15 min para decisão e a trava desligada. `app/ponto/services/dia_pago.py:205–214` · `app/ponto/services/espelho.py:415–424,788–802,813–835` · `app/relatorios/pdf_espelho.py:598–599,629–643` · `app/api/views.py:1489–1490,1507–1511` · `app/colaboradores/services/calendario.py:719–734,825` · `app/ponto/janela_he.py:233–266` · `app/ponto/services/he_pendente_lavrado.py:71,88–108` · `app/folha/porta_export.py:181–217,721–728` · `app/colaboradores/models.py:82–89,113–116` · `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:54–55,88–91`

**A igualdade civil é dispensável.** A janela já recebe `j.dia`, a mesma resposta que ancora `j.marco_saida`. A menor preservação do par inteiro usa `marco <= entrada` com o marco efetivo devolvido pelo helper, incluindo a extra declarada. Para reproduzir apenas a pergunta antiga, o limite superior seria a meia-noite ancorada no dia do juiz (`+1` quando não cruza, `+2` quando cruza), comparada como instante. Essa condição não vem da L-097. Sem dia julgado, o caminho mensal registra a anomalia e o avulso fica sem julgamento de janela. `app/ponto/motor_calculo_v2.py:1832–1834,1854–1856,1892–1894,1992–2018,2740–2750` · `app/ponto/janela_he.py:41–61,85–99,191–199` · `app/docs/LEIS.md:117,119` · `app/docs/PROMPTS.md:3699`

Há um controle adicional obrigatório se a correção prometer todos os pares inteiros pós-marco. O helper puro já devolve `fora=0` ao passar da meia-noite de turno que não cruza. O motor sai cedo e deixa base cheia. No par 23:40–00:20 após o marco 23:30, o teste cobre 40 de trabalho e 40 de noturno, mas falta exigir base zero e ponta 40. Só retirar `.date()` não atinge esse retorno anterior. O cruzado B-I28 prova que 11 trabalhados e ponta 11, com base zero, continuam pertencendo ao mesmo D julgado. `app/ponto/janela_he.py:182–199` · `app/ponto/motor_calculo_v2.py:2002–2018` · `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:329,338–360,415–436,450–451` · `app/ponto/tests/test_o280_bateria_da_lei.py:4922–4939`

O RED exato de 4b deve cobrar trabalho 236, recorte zero, base do segundo par zero, HE50/100 zero e ponta única 90. Retirar a preservação devolve 146/90. Usar a batida como fim da base devolve base 90 e elimina a ponta. Generalizar para par iniciado antes do marco derruba o controle c14 de 60 trabalhados/60 recortados, que passaria a 120 trabalhados com base 60. O brief c15 reserva esse último caso para a c3 e atua nos escritores/leitores de pontas, como arredondamento e transporte de trechos fechados do turno aberto. A compatibilidade é com o brief fornecido, e o diff efetivo da c15 fica `[nao verificado]`. `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:191–203,225–231` · `app/ponto/tests/test_par_pelo_turno_he_c14.py:139–172` · `app/ponto/motor_calculo_v2.py:2039–2063` · `x_brief_c15.md:29–33`

## 13/12 00:02 · sessao 8d914853aa4c · - · - · origem=Ronald (tmux)

**G deve conservar 60 min, aberto.** O DNA é 08:00–17:00, com pausa 12:00–13:00. A montagem dá `hi=08:50`, `hfi=15:00`, `hf=16:00` e publica 19:00 como órfã da célula, pois a batida está além de `hf+90 min`. Essa ata é entregue ao juiz antes de apurar o realizado. `app/ponto/tests/test_bateria_lavratura.py:1354–1356,1378–1379` · `app/escala/utils.py:650–675,1956–1979,2031–2042,2180–2195`.

A regressão nasce em `app/ponto/turnos.py:1947`: substitui `Ei` de 15:00 por `X`. A batida é absorvida como interna e 16:00 fecha o turno iniciado às 08:50, com 19:00 ainda aberto. Assim a entrada do par fechado passa indevidamente pela condição 2b. O único vão interior candidato, 15:00–16:00, é aceito como pausa, 19:00 é carimbada como fecho posicional e a linha 697 devolve `610−60=550`, fechado. Conservado o `Ei`, 15:00 abre o par fechado por 16:00, a batida anterior de 08:50 faz a condição 2b recusar e o laço soma apenas 60, com o dia aberto. `app/ponto/turnos.py:656–667,692–706,879–881,1296–1297,1369–1374,1399–1416,1463–1469,1521,1947`.

**Mudança mínima:** limitar a conversão para `X` à figura completa de duas bordas acesas e uma única marca interna, sem sobra publicada pela própria ata. O discriminante direto de G é a quarta batida registrada como órfã, que já chega em `r['orfas']`. Não é preciso procurar outra batida no lote ou derivar outra data. O caso de ata histórica sem a lista, ou com a lista anterior à quarta marca, não ganha prova de completude com a guarda [nao verificado]. `app/ponto/juiz_batida.py:242–245` · `app/ponto/turnos.py:1820–1825,1847–1864,1942–1950` · `app/escala/utils.py:1974,2039`.

O caso G fica **60 aberto**. As duas fixtures de D1 continuam fechadas, com **722 min 08 s** e **722 min 54 s** no motor, com pausa batida descontada zero e janela de HE desativada na fixture. O leitor de realizado com janela de pausa fixa declarada trunca as pontas por minuto e desconta 60 min, dando respectivamente **662** e **663**, por leitura estática. O caso A, com as quatro batidas de G e o DNA 08:00/14:00/15:00/16:00, continua **550 fechado** com pausa de 60. O controle col736 preserva o par fechado 08:49–16:46 e sua quarta batida de pausa. `app/ponto/tests/test_par_pelo_turno_he_c14.py:65–90` · `app/ponto/turnos.py:705–736` · `app/ponto/tests/test_bateria_lavratura.py:1360–1363,1385–1396` · `app/ponto/tests/test_o68b_papel_da_ata_no_motor.py:439–476`.

A L-115 exige pausa fechada para promover a última batida e conserva a última E solta quando falta a prova. A L-087 dá os papéis pela ata/DNA e os instantes pela batida. A L-099 exige que realizado e lavra sejam coerentes e idempotentes, com defeitos de dados tratados pelo admin. L-084 conserva o limiar das duas pontas e não demonstra entrada automática de G na lista Cadastro × Realidade. O corte R2b só declara o par de pausa com os dois marcos acesos. Essas leis resolvem as fixtures, sem determinar o predicado completo para toda ata histórica com a foto de sobras ausente. `app/docs/LEIS.md:118,121,124,158` · `app/docs/PROMPTS.md:191–193,1116`.

Os REDs de G são **60** na autoridade e nas duas lavras, e **aberto**. A atribuição irrestrita de `X` retorna a **550**. Remover só a guarda 2b permite **180** no caminho 15:00–19:00 menos 60 de pausa. O mutante de remoção integral de D1 perde o par único e os **722,13/722,90** das fixtures. Leem o mapa o histórico, a porta de turno, o motor e o fechamento. A grade publica o valor do juiz na ata e o espelho lê o realizado. A c15 D2 opera a publicação das pontas de trechos fechados de turno aberto, que é posterior a esta decisão de pareamento. O trecho fechado de G termina às 16:00, antes de `hf=17:00`, portanto a cura não cria ponta de saída. `app/ponto/tests/test_bateria_lavratura.py:1416–1434,1466–1468,1492–1511` · `app/ponto/tests/test_par_pelo_turno_he_c14.py:79–90` · `app/ponto/turnos.py:2020,2435` · `app/ponto/motor_calculo_v2.py:590,1075` · `app/ponto/services/fechamento.py:405` · `app/escala/utils.py:2180–2195` · `app/ponto/services/cartorio.py:779–783` · `app/ponto/services/espelho.py:276–278` · `x_brief_c15.md:26`.

## 13/12 00:01 · sessao 6021548370cc · - · - · origem=Ronald (tmux)

A guarda em `app/ponto/motor_calculo_v2.py:763–767` produz os **359 min**. O teste entrega ao juiz de turno as batidas sem os papéis da ata. O adaptador conserva 07:01–13:00 como fechado, 13:59 como órfã e 14:59 como aberta. A primeira faixa sobrepõe o envelope da ata e aciona a guarda. O trecho 13:59–14:59 perde **60 min**. `app/ponto/tests/test_atela_pergunta_sem_par.py:681–720` · `app/ponto/tests/dia_batida_c1_apoio.py:132–165` · `app/ponto/turnos.py:1375–1380`, `:1415–1468` · `app/ponto/adaptador_motor.py:62–84`

A L-087 foi escrita para essa sequência. A ata legada tem hora e posição alinhadas ao DNA, duas bordas e pausa batida completa, apesar da divergência no tipo nominal da lâmpada de saída. O juiz da ata confirma 07:01–14:59 e 13:00–13:59, portanto **478 − 59 = 419 min**. O par vizinho soma **120 min** e permanece distinto, totalizando **539 min no trio**. L-020 fixa o DNA e R2b/V6 preservam a pausa declarada. A L-085 resolve o dia julgado. L-102/L-103 tratam a ausência total de par. O corte de A-TELA regula a pergunta e o estado do furo. `app/docs/LEIS.md:71`, `:119`, `:121`, `:130–131` · `app/docs/PROMPTS.md:193`, `:2852` · `app/docs/CORTES.md:650` · `app/ponto/juiz_batida.py:109–121`, `:317–353`, `:380–393` · `app/ponto/tests/test_atela_pergunta_sem_par.py:698–720`

A mudança mínima comprovável é alimentar o teste pela mesma porta real que já fornece os papéis canônicos ao juiz, preservando o gabarito de 419 e a guarda D2. A produção monta o mapa em `turnos_via_autoridade` e também em `_turnos_do_juiz`. Na fixture, as quatro marcas se resolvem em E, Xi, Xi, S, independentemente dos dois tipos invertidos. Autorizar a substituição apenas em `_periodos_pelo_marco` deixaria o par recomposto sujeito à recusa mensal por falta de dia julgado. O mutante que suprime o mapa de papéis volta a produzir **359** no teste de composição. Execução do mutante e comportamento em produção `[nao verificado]`. `app/ponto/motor_calculo_v2.py:584–596`, `:1051–1076`, `:2740–2750` · `app/ponto/turnos.py:1295–1305`, `:1744–1761`, `:1798–1825`, `:1948–1950`

O noturno c14 tem **três luzes e uma volta órfã**, enquanto a legada tem quatro luzes para quatro marcas. A guarda anterior de cobertura já conserva os dois pares noturnos de **503:01 + 133:44 = 636,75 min**, com **56:36** de pausa fora do trabalhado. O teste sintético que mata a retirada da guarda D2 é o par sobreposto **07:00–13:00** do mesmo dia, com a pausa própria de 15 min, **345 líquidos**. Se o par é de outro dia, o teste preserva os dois objetos e a ata candidata contém **480 min líquidos**. Preservar também o selo de inversão com mapa vazio, **419 min**, e o caso degenerado de 20 s, **240 min** no trecho válido com pendência de dia para o degenerado. Totais de col975/col841 em produção `[nao verificado]`. A fixture intermitente do col975 valida **644,45 min** sem duplicar o trecho comum. `app/ponto/motor_calculo_v2.py:755–785` · `app/ponto/tests/test_par_pelo_turno_he_c14.py:94–137`, `:205–215` · `app/ponto/tests/test_selo_motor_nao_pareia_pelo_tipo_gravado.py:88–118` · `app/ponto/tests/test_par_pelo_turno_p1.py:454–481`

A porta de alimentação tem como leitores 12x36, Intermitente por herança, Partido, Comercial e Plantão. O Partido usa essa porta com a troca pela ata desativada. A c15 trabalha a publicação a jusante do crédito de trechos fechados de turno aberto, em `_pares_a`, e não disputa o trecho da alimentação. Compatibilidade de patches `[nao verificado]`. `app/ponto/motor_calculo_v2.py:649–660`, `:2932–2950`, `:3157`, `:3302`, `:3316`, `:3624`, `:3948`, `:3982`.

## 12/12 23:58 · sessao 9004cbf3846a · TIPOESCALA-SEM-TRILHA · leitura · origem=Code

RESUMO: achado | proximo: medir colabs e dias na fonte e conferir o pouso da clonagem c19 antes de abrir | onde: app/docs/BACKLOG.md:870

Li a árvore entregue para `07659dc8a1e28b35f52f50ba4f314a3a8640c048`. O diretório veio sem `.git`, então a correspondência da árvore com o commit fica **[nao verificado]**. A leitura foi somente leitura. Duas janelas iniciais excederam ~120 linhas. `app/escala/services/cadastro_tipo.py:1`, `app/escala/services/cadastro_tipo.py:334`

## 1–2. Portas, trilha e o que sobra

| Porta | O que grava e o que dá para reconstituir |
|---|---|
| **Wizard, criar** → `salvar_tipo` | Persiste o cadastro, sem autor, instante de criação, foto do ato ou motivo. A linha atual permite ler os valores que sobreviveram e o pai, se houver. O access log pode identificar a chamada de criação, cujo caminho nem contém o ID novo. `app/escala/views_wizard.py:95`, `app/escala/services/cadastro_tipo.py:147`, `app/escala/services/cadastro_tipo.py:309`, `app/escala/models.py:47`, `app/escala/models.py:147`, `app/escala/urls.py:26` |
| **Wizard, editar** → `salvar_tipo` | Sobrescreve o cadastro sem trilha própria. O histórico de vínculo identifica **quem usava o tipo**, e a célula pode mostrar **o desenho que chegou ao dia**. A regeneração pode gravar em `core_logauditoria` por PK do **vínculo**, com instante, janela, quantidade e a descrição técnica `salvar_tipo te=<id>`. A célula reescrita conserva o DNA atual, o imediatamente anterior, o último instante e o contador. Isso recupera parte dos horários e do efeito no dia, sem recuperar o cadastro inteiro, a sequência de edições ou a justificativa humana. Uma edição sem mudança de célula pode deixar zero linhas de regeneração. `app/escala/services/cadastro_tipo.py:309`, `app/escala/services/cadastro_tipo.py:334`, `app/ponto/portas/celula.py:344`, `app/ponto/portas/celula.py:427`, `app/escala/models.py:1717`, `app/ponto/management/commands/gerar_celulas.py:104` |
| **Catálogo, copiar** → `copiar_tipo` | Cria outro tipo sem registrar autor, instante, motivo, foto da origem ou ID da origem. `template_pai` aponta para o **mesmo pai** da origem. O nome com `(copia)` e a URL com o ID de origem são indícios. O access log sozinho deixa o ID da cópia em aberto. `app/escala/views.py:143`, `app/escala/services/cadastro_tipo.py:391`, `app/escala/urls.py:34`, `app/gunicorn.conf.py:48` |
| **Catálogo, excluir** → `excluir_tipo` | Apaga sem linha própria. Perdem-se a foto do tipo, seus blocos e o motivo da exclusão. O access log pode dar o ID solicitado, a identidade da requisição e o horário. O status HTTP sozinho é insuficiente para distinguir exclusão de recusa. `app/escala/views.py:158`, `app/escala/services/cadastro_tipo.py:415`, `app/escala/models.py:1524`, `app/gunicorn.conf.py:48` |
| **Django Admin, criar e editar**, inclusive editar `tipo_base` | `TipoEscalaAdmin.save_model` chama `salvar_tipo_no_admin`. O Django grava em `django_admin_log` usuário, instante, ID, representação do objeto e ato. Na edição, a mensagem traz os **nomes** dos campos alterados, sem seus valores anterior e posterior nem motivo do operador. O serviço também pode deixar rastros de células futuras, pela mesma trilha de vínculo. No SaaS, `django.contrib.admin` é compartilhado e `escala` é do tenant. A atribuição de linhas reais do log nativo ao tenant fica **[nao verificado]**. `app/escala/admin.py:7`, `app/escala/services/cadastro_tipo.py:376`, `app/config/settings/saas.py:22`, `app/requirements.txt:13`. [Django 5.2.14, options.py:1755](https://github.com/django/django/blob/5.2.14/django/contrib/admin/options.py#L1755), [utils.py:510](https://github.com/django/django/blob/5.2.14/django/contrib/admin/utils.py#L510), [models.py:99](https://github.com/django/django/blob/5.2.14/django/contrib/admin/models.py#L99) |
| **Django Admin, excluir individualmente ou em lote** | O Admin herda as duas exclusões do Django e grava `LogEntry` de exclusão. Sobram usuário, instante, ID e o texto de representação anterior. Faltam a foto completa, os blocos e o motivo. Os dois caminhos herdam a proteção das relações. `app/escala/admin.py:7`, `app/escala/models.py:874`, `app/requirements.txt:13`. [Django 5.2.14, exclusão individual, options.py:2076](https://github.com/django/django/blob/5.2.14/django/contrib/admin/options.py#L2076), [exclusão em lote, actions.py](https://github.com/django/django/blob/5.2.14/django/contrib/admin/actions.py), [modelo do log, models.py:99](https://github.com/django/django/blob/5.2.14/django/contrib/admin/models.py#L99) |
| **Chamado LIMBO-FOLGAS, aceitar folga fixa** → `salvar_tipo` | **Já tem trilha do ato** em `core_logauditoria`, modelo `TipoEscala`. Grava usuário, instante, folga fixa antes/depois e o chamado que motivou o ato. Também acrescenta nota ao fio dos chamados que reconciliou. Lacuna: a auditoria roda depois de `salvar_tipo` e em best-effort. Se a auditoria falhar, a mudança do tipo pode ficar gravada. `app/chamados/views.py:432`, `app/chamados/services/limbo_folgas.py:74`, `app/core/auditoria.py:8`, `app/core/models.py:295` |
| **`diff_reclassificar_partido`** → `reclassificar_base` | A porta registra em `logger.info` o ID, a base antes/depois, motivo e ator opcional. O comando omite o ator e usa o texto “ensaio … (rollback)” inclusive no caminho `--aplicar`. O `INFO` fica abaixo do limiar configurado para esse logger no SaaS. O ensaio reverte a alteração. No apply, `--antes` preserva o plano ID/de/para e a foto dos fechamentos em arquivo. `--json` pode preservar o comparativo. Esses arquivos recuperam os valores se estiverem disponíveis. A retenção e autoria de execuções reais ficam **[nao verificado]**. `app/escala/services/cadastro_tipo.py:118`, `app/ponto/management/commands/diff_reclassificar_partido.py:125`, `app/ponto/management/commands/diff_reclassificar_partido.py:183`, `app/ponto/management/commands/diff_reclassificar_partido.py:253`, `app/ponto/management/commands/diff_reclassificar_partido.py:274`, `app/ponto/management/commands/diff_reclassificar_partido.py:353`, `app/config/settings/saas.py:183` |
| **`ajustar_escalas_auto --apply`** → `derivar_template` → `derivar_tipo` | A derivação isolada grava tipo e blocos sem evento próprio. Pelo comando, o ato inteiro está numa transação e deixa trilha indireta em `colaboradores_historicovinculo`. Sobram instante, códigos antigo/novo, vigência, IDs de vínculos, evidência e aval no texto de até 400 caracteres. O comando passa `autor=None`, então falta o operador. Vínculos e DNA ajudam a recuperar o desenho aplicado ao dia. Falta a foto completa do tipo no ato. `--desfazer` mexe na linha do tempo do vínculo, sem apagar o tipo derivado. `app/escala/services/cadastro_tipo.py:425`, `app/escala/services/escala_auto_executor.py:87`, `app/escala/services/escala_auto_executor.py:118`, `app/escala/management/commands/ajustar_escalas_auto.py:95`, `app/colaboradores/services/historico_vinculo.py:7`, `app/colaboradores/services/vinculo.py:1129` |

O censo encontrou as escritas operacionais do cadastro em `cadastro_tipo.py`, com a exceção das exclusões herdadas do Admin. O selo existente declara a porta e verifica escritas fora dela. O preview instancia em memória. Os sinais de escala observam `EscalaColaborador`, e os sinais conferidos de ponto e core tratam outros fatos. Nenhum `post_save`, `pre_delete` ou `post_delete` de `TipoEscala` apareceu na árvore lida. O `ContextoDaTrilhaMiddleware` fornece contexto a quem chama o escritor. O cron declara expressamente que nenhum agendamento chama `ajustar_escalas_auto`. Execuções externas ou em shell de produção ficam **[nao verificado]**. `app/core/portas.py:477`, `app/escala/tests/test_chokepoint_escala_gate.py:53`, `app/escala/services/cadastro_tipo.py:420`, `app/escala/signals.py:18`, `app/ponto/signals.py:84`, `app/core/signals.py:14`, `app/core/middleware.py:57`, `app/config/crons.py:1284`

O access log persistido dá horário da linha, método, caminho, status, IP e `colab=<id>` ou `u<id>` para identidade reconhecida. O comando de rotação guarda sete dias. Payload, motivo, fotos e confirmação de commit ficam fora desse registro. Para as bordas do catálogo, esse é o limite da reconstituição pelo acesso. `app/core/middleware.py:112`, `app/core/middleware.py:150`, `app/gunicorn.conf.py:48`, `app/gunicorn.conf.py:85`, `app/core/management/commands/rotacionar_access_log.py:31`, `app/escala/views.py:152`

## 3. Exclusão com vínculo passado ou vigente

**Enquanto existir qualquer `EscalaColaborador` apontando para o tipo, a exclusão é impedida.** A tela conta `ativa=True` e `ativa=False` separadamente e devolve a recusa. O ORM aplica `PROTECT` à FK sem condição de data ou estado, inclusive no Admin e no serviço direto. Filho e ordem de substituição com esse tipo também têm `PROTECT`. A tela ainda barra raiz e tipo não editável. Essas duas restrições são da tela, pois o Admin herda permissões e o serviço direto chama `delete()`. Batida tem `SET_NULL` e bloco tem `CASCADE`. `app/escala/views.py:158`, `app/escala/models.py:147`, `app/escala/models.py:874`, `app/escala/models.py:1524`, `app/ponto/models.py:32`, `app/ponto/models.py:1110`, `app/escala/admin.py:7`, `app/escala/services/cadastro_tipo.py:415`

## 4. Escritor da casa

**`core.observ.evento`**, em `core_logauditoria`. Já aceita ação, modelo, PK, descrição com motivo, JSON antes/depois, usuário, IP e instante automático. A requisição fornece usuário e IP. Um `manage.py` fornece `sistema:<comando>`, inclusive por `tenant_command`. `estrito=True` deixa a falha subir e permite reverter o cadastro junto com a trilha na transação da porta. **A API e a tabela atendem o caso sem mudança.** A porta ainda precisa fornecer motivo e fotos serializáveis. Em particular, `registrar_log` é um adaptador best-effort. `app/core/observ.py:22`, `app/core/observ.py:94`, `app/core/observ.py:120`, `app/core/models.py:285`, `app/core/auditoria.py:8`

Já usam esse escritor a aplicação de convenção, pautas, a lavra da célula e, pelo adaptador, o próprio LIMBO-FOLGAS. `HistoricoVinculo` serve à linha do tempo por colaborador. O histórico nativo do Admin serve aos atos daquela interface. `app/core/services/aplicacao_convencao.py:89`, `app/pautas/services.py:403`, `app/ponto/portas/celula.py:1247`, `app/chamados/services/limbo_folgas.py:95`, `app/colaboradores/services/historico_vinculo.py:7`, `app/escala/admin.py:7`

## 5. Entrada de obra

- **Já faz? Parcialmente.** A edição do LIMBO tem os quatro elementos, com a lacuna de atomicidade. As demais evidências demonstram atos ou efeitos específicos. Criar, copiar e excluir pelo catálogo ainda carecem de trilha do próprio tipo. `app/chamados/services/limbo_folgas.py:92`, `app/core/auditoria.py:8`, `app/escala/services/cadastro_tipo.py:309`, `app/escala/services/cadastro_tipo.py:391`
- **Quanto afeta?** O BACKLOG registra **359 templates, 175 sem uso e 113 de uma pessoa** em 16/11. São números de estoque, sem contagem de atos ou dias por porta. O RELATO também registra **21 vínculos ajustados, cada um com seu derivado**, no lote histórico de ESCALA-AUTO. Esse lote demonstra uso da derivação, sem medir a incidência atual das outras lacunas. O total atual de colaboradores e dias afetados e a existência de dinheiro errado já exportado ficam **[nao verificado]**. `app/docs/BACKLOG.md:870`, `app/docs/RELATO-ARQUIVO.md:16670`, `app/escala/services/escala_auto_executor.py:101`
- **Cabe na origem.** A mudança mínima proposta é gravar uma linha estrita no ato de `cadastro_tipo.py`, com foto lida sob trava para alteração/exclusão, foto persistida depois, motivo e identidade da borda. Na cópia/derivação, registrar também o ID de origem. Para o LIMBO, deslocar o evento existente para dentro da porta e manter o motivo do chamado. Encaminhar as duas exclusões do Admin à porta e preservar seu registro nativo. A validação de motivo cabe no próprio cadastro. `app/core/portas.py:477`, `app/escala/services/cadastro_tipo.py:142`, `app/escala/services/cadastro_tipo.py:376`, `app/chamados/services/limbo_folgas.py:92`, `app/core/observ.py:94`, `CLAUDE.md:167`
- **Trilha devida e limite.** A **L-007 / LEI-AKITA 7** exige trilha em ação crítica. O próprio `CLAUDE.md` sujeita tocar dado de escala a `!`. O corte de simplificação preserva o núcleo da LEI-AKITA, e o corte de entrada exige medir antes de abrir. Minha leitura é que **abaixo de 10 colabs, sem dinheiro errado já exportado**, se aplica à decisão de **abrir a obra**. A obrigação do ato crítico permanece. O texto diz *abaixo de 10*, portanto 10 fica fora dessa condição. A evidência disponível ainda deixa a abertura em **MEDIR**. `app/docs/LEIS.md:65`, `app/docs/CORTES.md:634`, `app/docs/CORTES.md:638`, `CLAUDE.md:26`, `CLAUDE.md:182`, `CLAUDE.md:225`, `app/docs/PROMPTS.md:3759`

**Consulta exata de produção, proposta e não executada.** No shell Django do tenant, o recorte abaixo é de 16/11 a 12/12/2026, inclusivo. O estoque usa vínculos de qualquer estado. Para o alcance observado, a consulta lista as trilhas por tipo e as janelas por vínculo, depois conta colaboradores e dias distintos nas células cuja **última** regeneração ainda aparece no recorte para os tipos identificáveis. É uma medida de evidência sobrevivente. Atos sem trilha, células sem foto anterior e fotos sobrescritas ficam fora dessa contagem. `app/escala/models.py:874`, `app/escala/models.py:1717`, `app/ponto/portas/celula.py:427`, `app/core/models.py:295`

```python
import re
from datetime import date
from django.db.models import Count, Q
from core.models import LogAuditoria
from escala.models import CelulaDia, TipoEscala

periodo = (date(2026, 11, 16), date(2026, 12, 12))
estoque = TipoEscala.objects.filter(is_template=True).annotate(
    pessoas=Count("escalas__colaborador_id", distinct=True)
)
print("estoque", estoque.count(),
      "sem nenhum vínculo", estoque.filter(pessoas=0).count(),
      "uma pessoa", estoque.filter(pessoas=1).count())

logs = LogAuditoria.objects.filter(criado_em__date__range=periodo)
atos = logs.filter(modelo="TipoEscala")
regens = logs.filter(
    modelo="EscalaColaborador", acao="regenerar_celulas_vinculo",
    descricao__contains="(salvar_tipo te=",
)
print(list(atos.values("acao").annotate(n=Count("pk")).order_by("acao")))
vestigios = list(regens.values_list(
    "criado_em", "objeto_id", "descricao", "valor_depois"
))
print(vestigios)
ids = set(atos.exclude(objeto_id=None).values_list("objeto_id", flat=True))
ids.update(int(m[1]) for _, _, texto, _ in vestigios
           if (m := re.search(r"\(salvar_tipo te=(\d+)\)", texto)))
celulas = CelulaDia.objects.filter(regenerada_em__date__range=periodo).filter(
    Q(dna__tipo_escala_id__in=ids) | Q(dna_anterior__tipo_escala_id__in=ids)
)
print(celulas.aggregate(colabs=Count("colaborador_id", distinct=True),
                        dias_colab=Count("pk")))
```

Para medir **dinheiro errado já exportado**, a presença de um TXT vigente é consultável por `competencia_entregue(empresa_id, mes, ano, registro=True)`, usando a competência do dia pela `janela_atual(data, empresa)`. A diferença de valor exige o cadastro anterior comprovado. Com essa foto, o comparativo da casa é `diff_frota.medir` em sombra, por competência, contra o devido pelo escritor real, conferindo o TXT efetivamente entregue. `medir` aplica a mutação dentro de transação revertida, por isso ficou fora desta leitura. Onde a foto anterior se perdeu, o valor causal fica **[nao verificado]**. `app/ponto/janelas.py:72`, `app/folha/export.py:661`, `app/ponto/services/diff_frota.py:45`, `app/ponto/services/diff_frota.py:84`, `CLAUDE.md:29`

## 6. Se abrir

- **Escritores fechados.** `salvar_tipo` para wizard e LIMBO, `salvar_tipo_no_admin` para inclusão/edição do Admin, `copiar_tipo`, `reclassificar_base`, `derivar_tipo` e `excluir_tipo` para catálogo e exclusões individual/em lote do Admin. A lista de bordas é `views_wizard`, `views`, `TipoEscalaAdmin`, `limbo_folgas`, `diff_reclassificar_partido` e o executor de `ajustar_escalas_auto`. `core.observ.evento` é o único escritor da trilha proposta. `app/escala/services/cadastro_tipo.py:118`, `app/escala/services/cadastro_tipo.py:142`, `app/escala/services/cadastro_tipo.py:376`, `app/escala/services/cadastro_tipo.py:391`, `app/escala/services/cadastro_tipo.py:415`, `app/escala/services/cadastro_tipo.py:425`, `app/core/observ.py:94`
- **Leitores fechados da trilha.** Consulta por `modelo='TipoEscala'` e PK em `LogAuditoria`, e a tela `/auditoria/`. A tela lê usuário, instante, ação, ID e descrição. Para o plano mínimo, motivo aparece na descrição e fotos ficam consultáveis no modelo. Histórico nativo do Admin, histórico do vínculo e DNA continuam como fontes auxiliares. Para validar o complemento da cópia, os leitores de efeito a conferir são catálogo/dropdown, padrão de folga no novo vínculo, marcos e pausas no DNA, janela de HE, triagem de batida e apuração. `app/core/urls.py:32`, `app/core/views.py:682`, `app/templates/core/log_auditoria.html:53`, `app/escala/models.py:479`, `app/colaboradores/services/vinculo.py:158`, `app/ponto/management/commands/gerar_celulas.py:73`, `app/escala/models.py:1221`, `app/ponto/services/triagem_batida.py:308`, `app/ponto/motor_calculo_v2.py:3928`
- **RED antes da cura.** Um caso por borda, incluindo Admin individual e em lote, deve exigir exatamente uma linha por tipo alterado, com identidade, instante, motivo e fotos corretas. Cobrir motivo vazio, ato sem mudança, ensaio revertido, falha do escritor revertendo tipo e blocos, e exclusão recusada com vínculo encerrado/vigente, filho e ordem. Para LIMBO, provar uma única linha com a folga anterior e a nova. Para cópia, provar horário por dia, duração e flag do intervalo, HE, calendário e blocos, e forçar falha num bloco para provar ausência de cópia parcial. O selo de porta precisa alcançar as exclusões herdadas do Admin. `CLAUDE.md:22`, `app/core/observ.py:94`, `app/escala/tests/test_chokepoint_escala_gate.py:53`, `app/escala/tests/test_cadastro_tipo_service.py:9`, `app/escala/tests/test_escala_auto_executor.py:66`, `app/escala/models.py:874`, `app/ponto/models.py:1110`
- **Arquivos da proposta.** `app/escala/services/cadastro_tipo.py`, `app/escala/views_wizard.py`, `app/escala/views.py`, `app/escala/admin.py`, `app/chamados/services/limbo_folgas.py`, `app/escala/services/escala_auto_executor.py` e `app/ponto/management/commands/diff_reclassificar_partido.py`. Para colher motivo humano, os formulários ficam em `app/templates/escala/wizard_tipo_escala.html`, `app/templates/escala/tipos_lista.html` e nas confirmações de exclusão do `TipoEscalaAdmin`. A bateria cabe nos testes de cadastro, executor e selo de escala já citados. A lista pressupõe manter a leitura das fotos pelo modelo de auditoria. `app/escala/services/cadastro_tipo.py:142`, `app/escala/views_wizard.py:98`, `app/escala/views.py:143`, `app/escala/admin.py:7`, `app/chamados/services/limbo_folgas.py:74`, `app/escala/services/escala_auto_executor.py:87`, `app/ponto/management/commands/diff_reclassificar_partido.py:253`, `app/templates/escala/wizard_tipo_escala.html:15`, `app/templates/escala/tipos_lista.html:92`, `app/core/models.py:298`

**Complemento da cópia.** O ID literal `COPIAR-TIPO-PERDE-HORARIO` fica **[nao verificado]** no BACKLOG entregue. O complemento técnico aparece no RELATO, que atribui à c19 `a82b6813c`, em cópia de trabalho, a clonagem comum e atômica. Na árvore entregue, a cópia ainda usa lista manual. **Cabe na mesma origem técnica**, pois tipo, blocos e trilha podem entrar numa transação. Para esta volta, eu aproveitaria a c19 se ela pousar primeiro. Se continuar fora, incluir a clonagem exige escopo explícito e RED próprio, pois muda o cadastro que a cópia entrega e o que um vínculo posterior poderá usar. O pouso da c19 fica **[nao verificado]**. `app/docs/RELATO.md:2832`, `app/docs/RELATO.md:2836`, `app/docs/RELATO.md:2844`, `app/escala/services/cadastro_tipo.py:391`, `app/escala/services/cadastro_tipo.py:425`, `CLAUDE.md:31`

A cópia passaria a levar `horarios_por_dia`

[truncado em 20000 de 21159 caracteres]

## 12/12 23:56 · sessao e361d418cda8 · PAR-PELO-TURNO · construtor · origem=Code

Entreguei a cura c15 e o [relato da obra](/home/ronald/wt-codex-par-pelo-turno-234634/app/r.md:1). Ponta e recorte usam a mesma conversão. Frações que arredondam para zero ficam sem ponta, 35 s valem 1 min e 8 + 8 somam 16. O turno aberto publica os 125 min do trecho fechado uma vez por apuração, e a entrada isolada deixa a lista vazia. [Testes c15](/home/ronald/wt-codex-par-pelo-turno-234634/app/ponto/tests/test_par_pelo_turno_he_c15.py:13) [nao verificado]

Os três REDs falharam por asserção na base. Na cópia curada, passaram os três e outros sete testes dirigidos em memória. Os cinco mutantes aplicaram isoladamente e derrubaram as asserções documentadas. [Verificação local](/home/ronald/wt-codex-par-pelo-turno-234634/app/r.md:36) [nao verificado]

- **Guarda antes do arredondamento** publica pontas de 0 min para 0,04 e 0,24 min. [Patch](/home/ronald/wt-codex-par-pelo-turno-234634/app/mutantes_c15/d1-guarda-antes-da-conversao.patch:1)
- **Conversão própria no recorte** deixa o recorte em 1 quando a conversão compartilhada, substituída no teste, dá 2 à ponta. [Patch](/home/ronald/wt-codex-par-pelo-turno-234634/app/mutantes_c15/d1-conversao-propria-no-recorte.patch:1) [nao verificado]
- **Cópia das pontas retirada** deixa vazia a lista do período aberto, que deveria conter 125 min. [Patch](/home/ronald/wt-codex-par-pelo-turno-234634/app/mutantes_c15/d2-sem-copiar-as-pontas.patch:1)
- **Publicação sem trecho fechado** faz a entrada isolada gerar uma ponta de 125 min. [Patch](/home/ronald/wt-codex-par-pelo-turno-234634/app/mutantes_c15/d2-publica-sem-trecho-fechado.patch:1)
- **Leitor volta a excluir o aberto** perde a ponta de 125 min que o motor publicou. [Patch](/home/ronald/wt-codex-par-pelo-turno-234634/app/mutantes_c15/d2-leitor-exclui-o-aberto.patch:1)

A execução normal parou no import de `django.conf`. Suíte oficial, DIFF de frota e certificação pelo Code e pelo opus ficam **[nao verificado]**. [Import do motor](/home/ronald/wt-codex-par-pelo-turno-234634/app/ponto/motor_calculo_v2.py:14) [nao verificado]

## 12/12 23:45 · sessao f39b3e41a94e · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

A foto da reabertura agora preserva os instantes presentes na coluna e busca os ausentes na leitura composta, com prefetch das decisões por lote. Se a composta também não tiver o instante, a foto fica sem ele. [disputa_emissao.py:1720](/home/ronald/wt-codex-saida-noturna-no-dia-certo-213907/app/chamados/services/disputa_emissao.py:1720)

O POST HTMX ganhou asserções para o instante gravado e a data em **Respostas anteriores**. O caso de validação só no ato compara as fotos e as consultas de uma e cinco perguntas. A matriz inclui `fato_ocupado` sem carimbo. [Teste do POST:1054](/home/ronald/wt-codex-saida-noturna-no-dia-certo-213907/app/chamados/tests/test_a27_recusa_com_dono.py:1054) · [Teste do lote:1060](/home/ronald/wt-codex-saida-noturna-no-dia-certo-213907/app/chamados/tests/test_a27_recusa_com_dono.py:1060) · [Matriz:1102](/home/ronald/wt-codex-saida-noturna-no-dia-certo-213907/app/chamados/tests/test_a27_recusa_com_dono.py:1102) [nao verificado]

Os três mutantes fazem a foto da resposta ler só a coluna, limitam a leitura da validação às perguntas de colunas vazias e retiram a exigência do carimbo de materialização do ramo SQL. Os patches passaram em `git apply --check`. Execução dos REDs, falhas sob mutação, contagem real de consultas e suite **[nao verificado]**. [Relato e falhas esperadas em r.md:9](/home/ronald/wt-codex-saida-noturna-no-dia-certo-213907/app/r.md:9) [nao verificado]

_2640 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
