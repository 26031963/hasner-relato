# CODEX-ESTADO

> Ultima resposta processada: **02/01/2027 11:38** · publicado em **02/01/2027 11:38** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 02/01 11:38 · sessao 214b0a05c104 · O-PROJECOES · verificador · origem=Code

RESUMO: vermelho | divergencias 2 | proximo: acertar o registro e preparar a largada | onde: CLAUDE.md:31

**a) Conferência item por item**

- Registro: o CHECK-DESEMPENHO continua aberto separadamente no x_2, contrariando a emenda que o incorpora à obra. Corrigir também a condição antiga de entrada da O-PROJECOES. (BACKLOG.md:830,869; x_1_aval.txt:18)
- Medida com gente inventada, somente contagens de produção e nenhum juiz novo: conforme. (CLAUDE.md:29,33; LEIS.md:140,144)
- Teto de 200 linhas de teste, zero de programa e duas voltas: emenda expressamente autorizada. (CLAUDE.md:277; x_1_aval.txt:20) [nao verificado]
- Rito do teste: conforme, incluindo a volta intermediária canônica antes do verificador. Opus final conforme a classificação da mão. (CLAUDE.md:150,177) [nao verificado]
- Etapas posteriores: escritor único, tabuleiro e L-121 preservados. (LEIS.md:144; app/core/tests/test_contract_tabuleiro.py:25)

**b) Não.** Pelo escopo literal, construir o cenário já executa parte da etapa 1. A conferência preparatória pode anteceder o c81. Para antecipar a construção, é preciso esclarecer essa condição com Ronald. (CLAUDE.md:31; x_1_aval.txt:16)

**c) Diferenças dos passos 2 e 3**

- Acrescentam a porta `sonda_leitura.sh`, um único arquivo e um `test_` pequeno. São escolhas técnicas compatíveis com o aval. (bin/sonda_leitura.sh:4; bin/tests/test_selo_nao_nasce_vazio.sh:40)
- Falta explicitar a quebra pelo intervalo da grade, além da interrupção aos 60 minutos. Badge e placar têm intervalo de cinco minutos; consumidor, um minuto. (x_1_aval.txt:15; app/config/crons.py:430,436,454)
- Preservar o cenário completo, as proporções de produção, a saída 2 do vigia e a entrega parcial quando estourar o teto. (x_1_aval.txt:12-15,20)
- Usar contador sem limite, por exemplo `execute_wrapper`. O molde emprega `CaptureQueriesContext`. (app/chamados/tests/test_resolver_lavrado.py:574,891)

**d) Efeitos externos**

- **vigiar_fio_morto** grava JSON fora do banco. Isolar `VIGIA_FIO_CARIMBO`; o settings de CI já fornece caminho temporário. (app/chamados/management/commands/vigiar_fio_morto.py:123-156,281-287; app/config/settings/ci.py:33)
- Chamar diretamente os comandos Django. O envelope da grade grava logs e sinais e os encadeados esperam arquivos anteriores. (bin/cron_run.sh:7-25; bin/encadeado.sh:78-107)
- O consumidor também refaz o retrato nos minutos múltiplos de cinco. Registrar essa condição na medida. (app/chamados/management/commands/consumir_eventos_celula.py:40-42)
- Outros efeitos externos indiretos: [nao verificado].

Estado do c81, pista livre, proporções atuais de produção e registro diário no RELATO: [nao verificado].

## 02/01 11:38 · sessao 128e79ddd48b · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: vermelho | divergencias 7 | proximo: corrigir e repetir o ensaio | onde: x_3_troca.txt:88-477

**Divergências**

1. **(a)** Um apply de folha direto pode passar pelos impedimentos enquanto executa consultas curtas. A troca pode interrompê-lo. `x_3_troca.txt:88-119; app/folha/management/commands/regerar_txt_dominio.py:66-135`
2. **(c)** A falha de reconexão deixa a rede diferente da anterior, contrariando o aval. O ensaio confirma esse resultado. Manter o banco assim exige autorização. `x_1_aval.txt:5; x_3_troca.txt:339-349; x_5_ensaio.txt:76-83`
3. **(d/e)** Depois da primeira resposta, `segura` verifica somente a porta. Consultas SQL podem ficar sem resposta por minutos, sem volta e sem contabilizar esses segundos. `x_3_troca.txt:383-387,460-464`
4. **(d)** O prazo pode vencer dentro de `liga_redes`, sem acionar a volta. Em caso de exceção, `caiu` concede outros 120 segundos. `x_3_troca.txt:44-47,339-349,432-441`
5. **(d)** Se o banco sumir na segunda pergunta de `encerra_sonda`, termina com erro sem voltar. Basta uma queda nesse instante. `x_3_troca.txt:404-412`
6. **(e)** A sonda para antes de uma eventual volta final. O tempo de reconexão da rede pode ser contado como indisponibilidade mesmo com o banco já respondendo. `x_3_troca.txt:362-380,404-409`
7. **(e)** A exceção depois do ato encerra sem informar os segundos fora nem as rotinas caídas. O ensaio reproduz essa omissão. `x_3_troca.txt:44-50; x_5_ensaio.txt:63-67`

**Demais pontos**

- (b) Cópias integrais, conferência por `pg_restore -l`, contagem, hora e tamanho contemplados. `x_3_troca.txt:122-139`
- (c) Nenhum comando apaga volume, baixa versão ou para outro serviço. A janela inicial e a marca exclusiva impedem repetir o ato. `x_3_troca.txt:159-162,304-329`
- (d/e) Filtro da batida de aparelho corrigido. Vigia pela porta dos crons e tratamento do rc 2 corretos. `x_4_alvo.txt:56-58; app/ponto/models.py:50-60; bin/cron_run.sh:22-25`

**O que segura hoje**

- Revisão vermelha impede a largada. `x_6_lancador.txt:8-9`
- Às 11:34 ainda havia `sombra.sh` e um contêiner excedente. `x_5_ensaio.txt:88-90`
- Ensaio efetivo a 256 MB com vigia completo, reserva às 20:30 e publicação imediata do AVISO no RELATO [nao verificado].
- Anexos examinados pelo dado raspado. Presença física dos arquivos `x_*` na cópia [nao verificado].

## 02/01 11:38 · sessao 24956254185b · O280 · construtor · origem=Code

RESUMO: achado | proximo: guardar a peça e conferir RED e mutantes | onde: app/ponto/calculador/noturno.py:117

**Cura construída**, dentro do teto, usando as duas linhas de x_3. `app/ponto/calculador/he_diaria.py:176`.

### R-1 a R-4

| Regra | Conferência |
|---|---|
| R-1 | 60 − 40 = 20 minutos à espera, todos noturnos. `he_diaria.py:176-177`. |
| R-2 | Sem atraso: 60/60. Recusa: 0/0. Atraso de 20: 40/40. `he_diaria.py:154-177`. |
| R-3 | Contas dos cinco vizinhos abaixo. |
| R-4 | Comparações por `sobra`, retenção semanal preservada e expectativas anteriores intactas no diff. `he_diaria.py:173-180`. |

### Vizinhos do R-3

Contas por leitura, sem execução independente.

| Vizinho | Resultado |
|---|---|
| HE50 e HE100 | 180 minutos noturnos à espera = 120 a 50% + 60 a 100%, ambos integralmente noturnos. `test_o280_fechamento.py:207`. |
| Hora reduzida convencional | Uma ponta noturna de 60 minutos de relógio corresponde a 68,571429 legais. O recorte usa o fator 8/7 e devolve os 60 de relógio na parcela noturna. `he_diaria.py:138-140`, `176-177`. |
| Folga e feriado sem decisão | Folga de 240 minutos, dos quais 180 noturnos, conserva sua rubrica própria. Feriado de dobra com 420 minutos trabalhados integralmente noturnos conserva a cota de 420. Ambos retornam antes da alteração. `he_diaria.py:98-119`. |
| Duas jornadas | No exemplo existente, 630 minutos normais + 420 de folga = 1.050. Cada jornada é julgada separadamente. `test_v3_he_diaria_dos_julgados.py:128-136`, `noturno.py:96-118`. |
| Pausa indenizada | Os 45 minutos à espera continuam com parcela noturna indeterminada. Na recusa, a espera continua zero. Caso expressamente reservado pelo aval, conforme x_4. `he_diaria.py:171-177`. |

### Achado adicional da mesma família

O leitor do descanso do horista ainda recebe os **60 minutos retidos**, embora apenas 20 estejam à espera. `_extras_do_dia` converte essa ponta inteira em 68,571429 minutos legais, quando a espera corresponde a 22,857143. `noturno.py:117`, `ajustes_semanais.py:118-124`.

Contraexemplo por conta manual, com o mesmo gesto noturno num horista, quatro outros dias diurnos de 480 minutos e carga semanal de 2.520:

- Trabalho legal: 500 × 8/7 + 1.920 = 2.491,428571.
- Excedente semanal: zero.
- Descanso pela espera efetiva: (2.491,428571 − 22,857143) / 6 = **411,428571**.
- Descanso pela ponta inteira: (2.491,428571 − 68,571429) / 6 = **403,809524**.
- Diferença: **7,619047 minutos**.

A fórmula consumidora está em `ajustes_semanais.py:161`. Execução do contraexemplo e ocorrência em produção [nao verificado].

Esse achado recomenda guardar a peça conforme x_1, item 2, para a leitura da tabela de minutos por decisão.

### RED e defeitos a plantar

Novo teste em `app/ponto/tests/test_v3_ajustes_semanais.py:158-161`.

Na BASE, o resultado previsto pela leitura é `(20, 20, None, 0)`. A asserção exige `(20, 20, 20, 0)`. RED efetivamente executado [nao verificado].

**Mutante 1 — `he_diaria.py:176`**

Trocar:

```python
esperados = _retidos(retidos,janela,pendencia or 0,fator,minimo=1e-7)
```

Por:

```python
esperados = retidos
```

Resultado esperado do mutante: parcela noturna `None`.

**Mutante 2 — `he_diaria.py:177`**

Trocar o trecho:

```python
_medida(_dentro(esperados,janela))*v/pendencia
```

Por:

```python
_medida(_dentro(retidos,janela))*v/pendencia
```

Resultado esperado do mutante: parcela noturna 60, superior à espera de 20.

Morte dos mutantes [nao verificado].

### Teto conferido

| Arquivo | Entradas | Teto |
|---|---:|---:|
| `he_diaria.py:176` | 2 | 2 |
| `test_v3_ajustes_semanais.py:158` | 4 | 4 |

`git diff --check` limpo. Novos `except`: **0**. Novos `fallback`: **0**. Somente os dois arquivos autorizados alterados.

LEI-AKITA: origem=he_diaria.py:84, testemunha=_retidos:62, RED=test_v3_ajustes_semanais.py:158, quem-mais-le=noturno.py:99-120, fechamento.py:59-67, ajustes_semanais.py:118-124, diff_calculador.py:74, juizes novos=0, padrao=Single Source of Truth.

Suíte, certificação do RED e mutantes ficam com a sessão e o opus verificador. [nao verificado]

## 02/01 11:33 · sessao 2b1742a0b7e2 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: abrir os dois RED | onde: CLAUDE.md:22 [nao verificado]

**a) Conferência das regras**

- S-1 respeita a fonte única do recorte. S-2 atende à regra de feedback. S-3 impede envio com supervisor divergente. S-4 preserva permissões. `app/docs/LEIS-UI.md:23`, `:56`, `:68`; `app/docs/CORTES.md:4807`.
- R-1 e R-2 respeitam a L-097. R-3 preserva os casos vizinhos. R-4 executa o limite literal autorizado pelo Ronald. `app/docs/LEIS.md:117`; `CLAUDE.md:31`; `x_1_aval.txt:3`.
- O rito contempla RED, verificação independente, suite, prova da folha e deploy. `CLAUDE.md:150`, `:175`; `app/docs/CORTES.md:5009`, `:5012`.

**b) Conferência dos pedidos fornecidos**

- Supervisor — caso de origem, três gestos, prévia tardia e campo devolvido estão cobertos. Teto correto, 158+10=168 e 285+20=305. Pronto e Proibido preservados. `x_3_pedido_do_supervisor.md:11`, `:32-43`.
- Motor — caso de origem, RED de 20/20, teto de 2/4 e proteção do motor vigente estão escritos. `x_4_pedido_do_motor.md:9`, `:13`, `:36`, `:40`.
- R-4 contempla os dois estados do segundo caso, recusado e sem decisão, com destino à bateria anterior à troca. `x_4_pedido_do_motor.md:34`; `x_8_lista_da_bateria.txt:4-5`.

**c) Os minutos batem com a regra**

- Previsto 480 min. Trabalhado 240+260=500 min. Excedente de 20 min à espera de decisão. A saída tardia integra o trabalhado pela L-097. `app/docs/LEIS.md:117`; `app/ponto/calculador/he_diaria.py:126-137`.
- Os 20 minutos são noturnos pela prorrogação da jornada comum CLT, pois houve trabalho entre meia-noite e 05h. `app/docs/LEIS.md:85`; `app/docs/CORTES.md:4991`; `app/ponto/calculador/noturno.py:23`.

**Observações**

1. Os cortes de 02/01 e os arquivos das peças mais recentes não foram encontrados na cópia. Conferência desses textos feita pelos anexos fornecidos. [nao verificado]
2. As referências internas aos anexos em `x_3_pedido_do_supervisor.md:7` e `x_4_pedido_do_motor.md:7` diferem da numeração deste pacote.
3. R-4 deixa implícitos o retorno ao Ronald e a espera das duas partes seguintes. Ambos estão expressos no aval e no rito da sessão. `x_4_pedido_do_motor.md:34`; `x_1_aval.txt:3`.
4. A prova de 358 testes informa 23 falhas esperadas. A execução consta do anexo, sem confirmação independente. `x_6_ensaio_do_motor.txt:8-10`. [nao verificado]
5. Na classificação da Central, conferir também a exigência de opus final por concorrência. `CLAUDE.md:176-177`.

## 02/01 11:29 · sessao cc8245127dd8 · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: vermelho | divergencias 5 | proximo: corrigir e repetir o ensaio | onde: x_3_troca.txt:333-459

**Divergências**

1. **(c)** Se a reconexão da rede falhar, o roteiro acusa a diferença, mas mantém o banco alterado e sem a rede anterior. `x_3_troca.txt:333-335,377-384,431-432`
2. **(d)** Entre a última chamada de `segura()` e a última sondagem, o banco pode desaparecer. O roteiro termina com erro sem iniciar a volta. O ensaio prevê essa queda. `x_3_troca.txt:391-409,453-459; x_5_ensaio.txt:17`
3. **(e)** Na volta, `fixos` transforma todo o intervalo desde o ato em indisponibilidade, inclusive segundos em que o banco respondia. Pode inflar os segundos e a lista de rotinas caídas. `x_3_troca.txt:348-367,417`
4. **(c/d)** Uma exceção ao iniciar o Compose depois de trocar o arquivo deixa a configuração nova instalada. Uma recriação posterior poderá aplicar a troca fora da janela. `x_3_troca.txt:35-46,149-158`
5. **(d)** A consulta aceita qualquer novo ID de batida, inclusive uma marcação retroativa plantada por disputa, como prova da próxima batida de verdade. `x_4_alvo.txt:56-57; app/ponto/models.py:17-24`

**Demais pontos**

- (a) Impedimentos, espera pelo contador e exigência do ensaio contemplados. `x_3_troca.txt:84-115,298-314`
- (b) Cópia integral dos dois bancos, conferência e registro de tamanho contemplados. `x_3_troca.txt:118-135`
- (d/e) Serviços, vigia pela porta dos crons e tratamento do rc 2 contemplados. `x_3_troca.txt:421-459; bin/cron_run.sh:22-25`
- Nenhum comando explícito apaga volume, baixa versão ou para outro serviço. A janela inicial e a marca exclusiva impedem repetição. `x_3_troca.txt:155-158,318-323`

**O que segura hoje**

- Esta revisão vermelha impede a largada. `x_6_lancador.txt:8-9`
- Às 11:24 havia `sombra.sh` e um contêiner excedente. `x_5_ensaio.txt:61-64`
- Ensaio efetivo a 256 MB com vigia completo, reserva às 20:30, exclusão de todo apply de folha e publicação imediata do AVISO no RELATO [nao verificado].
- Os anexos foram analisados pelo dado raspado. Sua presença física na cópia [nao verificado].

## 02/01 11:28 · sessao 7cffb20bd37c · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | proximo: corrigir R-4 do motor; supervisor segue | onde: x_4_pedido_do_motor.md:34

**1. Supervisor — verde** [nao verificado]

- S-1, S-2 e S-3 cumprem o aval e as leis de recorte único, contador e ação. LEIS-UI.md:12,23,68.
- Teto correto: 158 + 10 = 168 de produto; 285 + 20 = 305 de teste. x_3_pedido_do_supervisor.md:39. [nao verificado]
- Caso de origem, RED, Pronto e Proibido contemplados. x_3_pedido_do_supervisor.md:11,37,43.
- Ordem do comboio compatível com CORTES.md:3240-3246. Posição efetiva do c81 [nao verificado].
- Explicitar no RED a chegada tardia da prévia e o retorno do campo após falha, já previstos em S-3. x_3_pedido_do_supervisor.md:34,37.

**2. Motor novo — uma divergência no pedido**

- R-4 exclui a pausa indenizada com saída tardia **recusada**. O defeito conhecido ocorre **sem decisão**: 45 minutos pendentes e parcela noturna indeterminada. Corrigir essa linha. x_4_pedido_do_motor.md:34; x_6_ensaio_do_motor.txt:5.
- Acrescentar em R-4 o destino do segundo caso e a parada com tabela de minutos diante de outro defeito da família. A sessão já contempla essa ordem. x_1_aval.txt:3.
- Teto, caso de origem, RED e proteção do motor vigente conferem. x_4_pedido_do_motor.md:9,13,36,40.
- O CONTEXTO e R-3 devem apontar para os anexos x_5 e x_6. x_4_pedido_do_motor.md:7,33.

**3. Conta pela regra**

- Previsto 480; trabalhado 240 + 260 = 500; excedente pendente 20. Confere com a L-097 emendada e o teto diário da L-093. app/docs/LEIS.md:113,117.
- Os 20 são noturnos pela prorrogação da jornada CLT comum, com trabalho na madrugada. app/docs/LEIS.md:85; app/ponto/calculador/noturno.py:15.
- Recusa deixa zero à espera, preservando o trabalhado e o noturno real. app/docs/LEIS.md:117.

**4. Rito e limites da conferência**

- RED, cópia própria, volta intermediária, verificador, inteira, selos e opus na mão única conferem. CLAUDE.md:22,33,150,162-178.
- Preservar a prova de dinheiro antes do pouso. app/docs/CORTES.md:3934.
- Os anexos existem no dado fornecido, mas a cópia não contém os arquivos x_1 a x_7 nem a versão ensaiada do motor. Tetos reais, registro dos avais recentes e lista da bateria [nao verificado].

## 02/01 11:25 · sessao b65d244d6475 · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: verde | proximo: certificar RED, mutantes e suite | onde: app/chamados/services/fila_por_causa.py:248

Diff entregue na cópia, sem commit. [nao verificado]

### Decisões

- **P-1:** delegação a `feriado_vira_folga`. `app/chamados/services/fila_por_causa.py:248`.
- **P-2:** reaproveitamento do vínculo e dos feriados carregados em lote. Mesmo número de consultas exigido pelo teste. `app/chamados/services/fila_por_causa.py:230`, `app/chamados/tests/test_fila_por_causa.py:336`.
- **P-3:** ausência de vínculo segue para o próximo degrau. `app/chamados/services/fila_por_causa.py:248`.
- **P-4:** preservados os demais degraus, rótulos e total. `app/chamados/services/fila_por_causa.py:96`, `:236`, `:250`.
- **P-5:** retirada exclusivamente a linha do passivo da base. `app/core/juizes.py:483`.

### Mutantes a plantar

Em `app/chamados/services/fila_por_causa.py:248`, substituir:

```python
if dia and vinculo is not None and vinculo.feriado_vira_folga(dia, feriados=feriados):
```

- **P-1:** `if dia and vinculo is not None and dia in feriados:` — esperado vermelho no plantão (`app/chamados/tests/test_fila_por_causa.py:338`).
- **P-2:** `if dia and vinculo is not None and vinculo.feriado_vira_folga(dia):` — esperado vermelho na contagem de consultas (`:336`).
- **P-3:** `if dia and (dia in feriados if vinculo is None else vinculo.feriado_vira_folga(dia, feriados=feriados)):` — esperado vermelho no chamado sem vínculo (`:339`).

**RED:** na base, o plantão cai indevidamente em `feriado_nao_lido`, devendo falhar a asserção de `ausencia_sustentada` (`app/chamados/tests/test_fila_por_causa.py:338`). Execução do RED e dos mutantes [nao verificado].

### Teto conferido

| Item | Entradas | Teto |
|---|---:|---:|
| Produto | 8 | 25 |
| Teste | 39 | 40 | [nao verificado]
| `except` novos | 0 | 0 |
| `fallback` novos | 0 | 0 |

Sintaxe dos três arquivos e `git diff --check` conferidos. Suíte e banco [nao verificado], conforme o rito solicitado. [nao verificado]

LEI-AKITA: origem=app/chamados/services/fila_por_causa.py:248, testemunha=EscalaColaborador.feriado_vira_folga, RED=app/chamados/tests/test_fila_por_causa.py:315, quem-mais-le=placar, robô, pauta do DP e da supervisão, juizes novos=0, padrao=Single Source of Truth.

## 02/01 11:21 · sessao 9b5bda69c5cb · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: vermelho | divergencias 5 | proximo: corrigir o roteiro e repetir o ensaio | onde: x_3_troca.txt:149-152,229-237,318-366

**Divergências**

1. A comparação das portas presume TCP e a das redes verifica apenas nomes. A reconexão da rede `sonda_leitura` também ignora o retorno do comando. Pode mudar a configuração existente. `x_3_troca.txt:229-237,329-330`, `x_4_alvo.txt:13-15`.
2. Se a recriação falhar e o contêiner antigo continuar respondendo, o roteiro deixa o arquivo alterado e anuncia 512 MB. Uma recriação futura poderá aplicar a troca fora da janela. `x_3_troca.txt:318-324,369-389`.
3. Se o banco responder inicialmente e depois desaparecer, o roteiro segue conferindo sem voltar ao arquivo anterior. O próprio ensaio reproduziu o desaparecimento. `x_3_troca.txt:381-419`, `x_5_ensaio.txt:50-58`.
4. Se o banco terminar sem resposta, `conta()` prolonga a queda pelo tempo gasto lendo o registro, até 60 segundos além do fim da medida. O AVISO pode informar segundos e rotinas errados. `x_3_troca.txt:35-39,343-366`.
5. A gravação do compose sobrescreve o original diretamente. Uma falha durante a escrita pode deixá-lo truncado. O tratamento de exceção não restaura o arquivo. `x_3_troca.txt:42-46,149-152`.

**Demais pontos do aval**

- (a) Impedimentos, espera pelo contador e exigência do ensaio contemplados. `x_3_troca.txt:87-115,292-308`.
- (b) Duas cópias integrais, conferidas por lista, tabelas, hora e tamanho. `x_3_troca.txt:118-135`.
- (d/e) Serviços, batida gravada, vigia e recorte das religadas contemplados. `x_3_troca.txt:348-419`.
- Nenhum comando identificado apaga volume, baixa versão ou recria outro serviço. O início está limitado às 21:35 e a marca exclusiva impede repetição. `x_3_troca.txt:149-152,312-328`.
- Observação: o registro da volta é imediato, mas `r.rc` só sai depois da tentativa de recuperação. `x_3_troca.txt:324-328,379-380`. Publicação imediata do AVISO [nao verificado].

**O que segura hoje**

- A revisão vermelha impede o lançamento. Às 11:17 havia ainda `sombra.sh` e um contêiner excedente. `x_6_lancador.txt:8-10`, `x_5_ensaio.txt:59-62`.
- Resultado efetivo do ensaio a 256 MB e reserva da VM às 20:30 [nao verificado].
- Os anexos foram conferidos pelo texto raspado. Sua presença física na cópia [nao verificado].

## 02/01 11:19 · sessao c96767e019aa · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: seguir com os dois itens, condicionando o banco à segunda revisão verde | onde: CLAUDE.md:31 [nao verificado]

**a) Aval contra as regras vivas**

- BANCO — verde. A intervenção possui autorização expressa, limitada ao `saas_db`, preservando os demais parâmetros e serviços. x_1_aval.txt:2-7; .claude/skills/infra-operacional/SKILL.md:14.
- ESMERIL-V2 — verde. Registrar a dívida da cópia respeita a autorização anterior de somente desenhar o conserto. app/docs/CORTES.md:3769,3786.
- ROBÔ — verde. A emenda autoriza expressamente esta correção apesar do fechamento da P4. x_1_aval.txt:9-10; app/docs/CORTES.md:4701,4714.
- Reutilizar o predicado existente respeita a autoridade única e a proibição de criar outro juiz. app/docs/LEIS.md:59-60; app/escala/models.py:1668.

**b) Plano e lançador**

- O lançador exige as duas conferências verdes e compara os arquivos revisados com os que serão executados. x_6_lancador.txt:6-9.
- A reserva da VM e a trava da sombra atendem ao isolamento pretendido. x_6_lancador.txt:10-20; bin/sombra_trava.sh:28.
- O rito do robô atende ao RED, construção em cópia, volta do meio, verificação, suíte e deploy. CLAUDE.md:22,33,150,175-177. [nao verificado]

**c) Pedido ao construtor**

- P-1 a P-5 correspondem ao aval. O carregador existente inclui `tipo_escala` e município, permitindo reutilizar o predicado sem consulta adicional por pessoa. x_7_pedido_do_robo.md:31-35; app/escala/alimentacao.py:158,354-376.
- Pronto e Proibido estão contemplados nos testes e restrições. x_7_pedido_do_robo.md:37-41; x_1_aval.txt:12-13. [nao verificado]
- A retirada da dívida corresponde ao defeito registrado. app/core/juizes.py:501.

**Observações**

1. Os anexos foram lidos pelo texto fornecido. Os arquivos locais e o corte PIRAMIDE-CADA-JUIZ-SE-JUSTIFICA-0201-0040 ficaram [nao verificado].
2. A cópia antecede o código em lote anexado. A identificação FERI-01 e a numeração definitiva no c81 ficaram [nao verificado].
3. A revisão separada deve confirmar ensaio prévio, impedimentos, janela após aquisição das travas, hora e tamanho das cópias no RELATO, verificações dos serviços e retorno em dois minutos. x_1_aval.txt:3-7; x_6_lancador.txt:19-20. Execução [nao verificado].
4. A correção factual sobre `public` é compatível com o código de backup. scripts/backup_all.sh:7-23; scripts/backup_tenant.sh:10. A medição e o registro do tamanho do conserto ficam [nao verificado].
5. O x_7 deixa o AVISO quantitativo da subida e a escolha do topo do c81 a cargo da sessão, conforme o plano. x_7_pedido_do_robo.md:9,47; x_1_aval.txt:9,13. Nenhuma divergência por essa divisão.

## 02/01 11:15 · sessao fc51181ed885 · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: vermelho | divergencias 3 | proximo: corrigir o roteiro do banco e liberar o robô | onde: x_3_troca.txt:229-237,324-328,348-365

**a) Regras vivas**

- Banco expressamente autorizado. `.claude/skills/infra-operacional/SKILL.md:14`.
- ESMERIL-V2 permite o registro sem construção. `app/docs/CORTES.md:3751,3769`.
- A emenda da Pirâmide autoriza este conserto. `app/docs/CORTES.md:4702,4715`, `x_1_aval.txt:10`.
- PIRAMIDE-CADA-JUIZ-SE-JUSTIFICA-0201-0040 [nao verificado].

**b) Roteiro do banco**

- (a) Impedimentos, trava da sombra e espera pelo contador contemplados. `x_6_lancador.txt:8-17`, `x_3_troca.txt:292-308`.
- (b) Duas cópias integrais, conferidas por lista, tabelas, hora e tamanho. `x_3_troca.txt:118-135`.
- (c) **Divergência 1:** ambiente corrigido, mas a comparação dos volumes considera apenas nome e destino. Uma diferença de modo de montagem, como leitura exclusiva, passa antes do ato. Também ficam sem comparação prévia parâmetros internos do healthcheck, como `StartPeriod`. `x_3_troca.txt:62-75,229-237`, `x_1_aval.txt:5`.
- (d) A espera pelo banco agora pergunta até o último instante. `x_3_troca.txt:177-182`.
- **Divergência 2:** após os 120 segundos, a leitura do registro pode consumir outros 60 antes de iniciar a volta. Isso atrasa a reversão determinada pelo aval. `x_3_troca.txt:35-39,185-186,324-328`, `x_1_aval.txt:6`.
- Serviços, próxima batida e vigia contemplados. `x_3_troca.txt:389-419`, `x_4_alvo.txt:28-58`.
- (e) A segunda religação agora entra na conta das rotinas e deixa o resultado vermelho. Os quatro casos constam do ensaio. `x_3_troca.txt:185-199,354-365`, `x_5_ensaio.txt:19-22`.
- **Divergência 3:** os intervalos do registro não são recortados pela janela medida. Uma religação ocorrida depois de terminar o vigia, durante a leitura final do registro, ainda entra na conta. Se a recriação falhar deixando o contêiner antigo, religadas anteriores ao ato também podem entrar. `x_3_troca.txt:185-199,348-365,413-419`, `x_1_aval.txt:7`.
- O registro antigo está previsto junto às cópias. `x_3_troca.txt:121-122`.
- (f) O código confirma que public é copiado quando consta na lista de schemas. `scripts/backup_all.sh:7-22`, `scripts/backup_tenant.sh:10`. As 12 tabelas efetivamente copiadas [nao verificado].

**c) Proibidos**

- Nenhum comando encontrado apaga volume, baixa versão ou recria outro serviço. A marca exclusiva impede repetir o ato e o início está limitado às 21:35. `x_3_troca.txt:149-152,312-328`, `x_4_alvo.txt:9,25-27`.

**d) Robô — verde** [nao verificado]

- Predicado FERI-01, alimentação em lote, teto, retirada do passivo, controles do Pronto e Proibido contemplados. `app/docs/BACKLOG.md:3403`, `app/escala/alimentacao.py:354-380`, `app/escala/models.py:1662-1693`, `x_7_pedido_do_robo.md:9-43`.
- Observação: nesta cópia, a linha do passivo está em `app/core/juizes.py:501`.
- A contagem para o AVISO pertence à sessão, conforme descrito no pedido. Sua execução, o topo efetivo do c81 e a reserva pelos lançadores [nao verificado].
- Anexos conferidos pelo texto raspado. Presença física na cópia [nao verificado].

## 02/01 11:07 · sessao bbe8fb9206fe · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: vermelho | divergencias 3 | proximo: corrigir roteiro do banco e liberar o robô | onde: x_3_troca.txt:169-174,204-213,300-335

**a) Regras vivas**

- Banco autorizado expressamente. `.claude/skills/infra-operacional/SKILL.md:14`.
- ESMERIL-V2 contempla registro sem construção. `app/docs/CORTES.md:3751,3769`.
- Pirâmide contempla a emenda expressa deste conserto. `app/docs/CORTES.md:4702,4715`, `x_1_aval.txt:10`.

**b) Roteiro do banco**

- (a) Reserva, trava, impedimentos e espera pelo contador contemplados. `x_6_lancador.txt:8-17`, `x_3_troca.txt:264-285`.
- (b) Duas cópias integrais, conferidas com hora, tamanho e quantidade de tabelas. `x_3_troca.txt:112-127`.
- (c) **Divergência 1:** a conferência do ambiente aceita variáveis adicionais no contêiner antigo. Uma variável removida do compose pode desaparecer na recriação, contrariando a exigência de manter os parâmetros. A conferência posterior chega tarde. `x_3_troca.txt:204-213,348-357`, `x_1_aval.txt:5`.
- (d) Serviços e próxima batida contemplados. `x_3_troca.txt:348-380`.
- **Divergência 2:** `responde()` encerra as tentativas quando falta um segundo. Pode iniciar a reversão mesmo que o banco responda dentro dos 120 segundos autorizados. `x_3_troca.txt:169-174,290-299`, `x_1_aval.txt:6`.
- (e) A última pergunta após encerrar a sonda corrige o ponto da conferência anterior. Os dois novos casos estão no ensaio. `x_3_troca.txt:324-332`, `x_5_ensaio.txt:17-18`.
- **Divergência 3:** a referência de subida é colhida depois da resposta inicial e da reconexão da rede. Uma religação despercebida nesse intervalo escapa também da comparação final. Além disso, uma religação detectada apenas pelo horário não entra nos intervalos usados para identificar rotinas caídas. O AVISO pode omitir essas rotinas. `x_3_troca.txt:147-166,290-335,383-387`, `x_1_aval.txt:7`.
- (f) O código confirma a inclusão de public quando consta na lista de schemas. `scripts/backup_all.sh:7-22`, `scripts/backup_tenant.sh:10`. As 12 tabelas efetivamente copiadas estão [nao verificado].

**c) Proibidos**

- Nenhum comando encontrado apaga volume, baixa versão ou recria outro serviço. A marca exclusiva impede repetição e o início está limitado às 21:35. `x_3_troca.txt:141-144,284-300`, `x_4_alvo.txt:25-27`.

**d) Robô — verde** [nao verificado]

- Predicado FERI-01, carregamento em lote, teto, retirada do passivo, Pronto e Proibido contemplados. `app/docs/BACKLOG.md:3403`, `app/escala/alimentacao.py:354-380`, `app/escala/models.py:1662-1693`, `x_7_pedido_do_robo.md:9-43`.
- Observação: nesta cópia, o passivo está em `app/core/juizes.py:501`.
- Topo efetivo do c81, respeito à reserva pelos lançadores e emissão dos AVISOS [nao verificado].
- Anexos x_1 a x_9 conferidos pelo texto fornecido. Sua presença física na cópia está [nao verificado].

## 02/01 11:01 · sessao 0c4067e244a8 · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | proximo: conferir a resposta do banco ao encerrar a sonda e liberar o robô | onde: x_3_troca.txt:320-325

**a) Regras vivas**

- Banco: autorização expressa suficiente. `.claude/skills/infra-operacional/SKILL.md:14`, `x_1_aval.txt:2`.
- ESMERIL-V2: registro autorizado, sem construção. `app/docs/CORTES.md:3751,3769`, `x_1_aval.txt:8`.
- Pirâmide: emenda expressa para este conserto. `app/docs/CORTES.md:4702,4715`, `x_1_aval.txt:10`.

**b) Roteiro do banco**

- (a) Reserva, trava, impedimentos e espera pelo contador contemplados. `x_6_lancador.txt:8-17`, `x_3_troca.txt:258-286`.
- (b) Duas cópias integrais, conferidas por lista e quantidade de tabelas, com hora e tamanho. `x_3_troca.txt:112-127`.
- (c) Arquivo guardado, parâmetros conferidos e recriação isolada. `x_3_troca.txt:141-144,190-214,258-262`.
- (d) Reversão, serviços e próxima batida contemplados. `x_3_troca.txt:291-300,340-373`.
- (e) O teto apontado na décima segunda conferência foi corrigido. A conta definitiva sucede o vigia. `x_3_troca.txt:374-380`.
- **Divergência:** durante a folga de um segundo entre sondagens, o banco pode cair definitivamente e o vigia terminar. `encerra_sonda` manda parar a thread e aceita a última amostra boa, sem confirmar nova resposta. Nesse caminho, o resultado pode sair verde, omitindo a segunda queda. Contraria o AVISO exigido em `x_1_aval.txt:7`. `x_3_troca.txt:239-242,320-325,360,374-380`. [nao verificado]
- Os quatro ensaios apresentados não cobrem essa queda entre a última amostra boa e o encerramento. `x_5_ensaio.txt:13-16`.
- (f) O código confirma que public é copiado se estiver na lista de schemas. `scripts/backup_all.sh:7-22`, `scripts/backup_tenant.sh:10`. A presença efetiva das 12 tabelas no backup está [nao verificado].

**c) Proibidos**

- Nenhum comando encontrado apaga volume, baixa versão ou recria outro serviço. A marca exclusiva impede repetição e o início está limitado às 21:35. `x_3_troca.txt:141-144,285-300`, `x_4_alvo.txt:25-27`.

**d) Robô — verde** [nao verificado]

- Predicado FERI-01, vínculo e feriados em lote, teto, retirada do passivo, controles do Pronto e Proibido contemplados. `app/docs/BACKLOG.md:3403`, `app/escala/alimentacao.py:354-380`, `app/escala/models.py:1662-1693`, `x_7_pedido_do_robo.md:9-43`.
- Observação: o passivo nesta cópia está em `app/core/juizes.py:501`.
- Topo efetivo do c81, respeito à reserva pelos lançadores e emissão dos AVISOS [nao verificado].

## 02/01 10:56 · sessao eb26d3ca7d59 · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | proximo: corrigir a saída por tempo da sonda e liberar o robô | onde: x_3_troca.txt:301-319

**a) Regras vivas — verde nos três itens** [nao verificado]

- Banco: autorização expressa suficiente. `.claude/skills/infra-operacional/SKILL.md:14`, `x_1_aval.txt:2`.
- ESMERIL-V2: somente registro, conforme autorizado. `app/docs/CORTES.md:3768`, `x_1_aval.txt:8`.
- Pirâmide: emenda expressa para este conserto. `app/docs/CORTES.md:4702,4715`, `x_1_aval.txt:10`.

**b) Roteiro do banco**

- (a) Reserva, trava, impedimentos e espera pelo contador contemplados. `x_6_lancador.txt:8-17`, `x_3_troca.txt:258-284`.
- (b) Duas cópias integrais, conferidas por lista e quantidade de tabelas, com hora e tamanho. `x_3_troca.txt:112-127`.
- (c) Configuração guardada, comparada e recriação isolada. `x_3_troca.txt:141-144,190-214`.
- (d) Limite de dois minutos, reversão, serviços e batida contemplados. `x_3_troca.txt:291-366`.
- (e) A falha da conferência anterior foi corrigida nos três casos ensaiados. A amostra precisa começar depois de `recuperou`, e o `join` precede a soma. `x_3_troca.txt:301-319`, `x_5_ensaio.txt:13-15`.
- **Divergência restante:** o teto de dez segundos permite encerrar a sonda sem essa amostra boa. Se o banco responder, cair novamente e recuperar depois do teto, as verificações seguintes podem passar e o AVISO subestimar os segundos fora. Contraria `x_1_aval.txt:7`. `x_3_troca.txt:303-319,329-366`.
- (f) A inclusão do public depende da lista de schemas, conforme o código. `scripts/backup_all.sh:7-22`, `scripts/backup_tenant.sh:10`. A medição das 12 tabelas em produção está [nao verificado].

**c) Proibidos**

- Nenhum comando encontrado apaga volume, baixa versão ou recria outro serviço. Marca exclusiva e início limitado às 21:35. `x_3_troca.txt:141-144,285-300`, `x_4_alvo.txt:25-27`.

**d) Robô — verde** [nao verificado]

- FERI-01, predicado canônico, carregamento em lote, teto, passivo, controles e Proibido contemplados. `app/docs/BACKLOG.md:3403`, `app/ponto/precedencia.py:439-445`, `x_7_pedido_do_robo.md:9-44`.
- Observação: o passivo está na linha 501 desta cópia. `app/core/juizes.py:501`.

Anexos originais ausentes da cópia, conferidos pelo texto fornecido. Topo efetivo do c81, reserva nas portas de lançamento e emissão dos AVISOS [nao verificado].

## 02/01 10:52 · sessao 323507782830 · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | proximo: corrigir o encerramento da sonda e liberar o robô | onde: x_3_troca.txt:301-316

**a) Regras vivas — verde nos três itens** [nao verificado]

- Banco: autorização expressa suficiente. `.claude/skills/infra-operacional/SKILL.md:14`, `x_1_aval.txt:2`.
- ESMERIL-V2: somente registro da diferença encontrada na cópia noturna. `scripts/backup_all.sh:7-22`, `x_1_aval.txt:8`.
- Pirâmide: a emenda autoriza expressamente este conserto. `app/docs/CORTES.md:4702,4715`, `x_1_aval.txt:10`.

**b) Roteiro do banco**

- (a) Reserva, impedimentos e espera pelo contador contemplados. `x_6_lancador.txt:8-17`, `x_3_troca.txt:258-293`.
- (b) Duas cópias integrais, conferidas, com hora e tamanho. `x_3_troca.txt:112-127`.
- (c) Configuração guardada, comparada e recriação isolada. `x_3_troca.txt:141-144,190-214`.
- (d) Reversão, serviços e batida contemplados. `x_3_troca.txt:291-353`.
- (e) Os dois novos casos ensaiados fecham corretamente. `x_5_ensaio.txt:12-13`.
- **Divergência restante:** a espera aceita qualquer última amostra positiva, inclusive anterior à queda. Se uma sondagem estiver pendente enquanto `responde()` confirma a recuperação por outra conexão, `para.set()` pode encerrar a medição sem registrar aquela queda. A espera precisa garantir uma amostra posterior à recuperação, encerrando a sonda antes de somar. Contraria `x_1_aval.txt:7`. `x_3_troca.txt:239-242,301-316`.
- A espera das 20:30 foi corrigida para meio segundo. `x_6_lancador.txt:8`.

**c) Proibidos**

- Nenhum comando explícito apaga volume, baixa versão ou recria outro serviço. A marca exclusiva impede outra troca e o início fica limitado às 21:35. `x_3_troca.txt:141-144,285-293`, `x_4_alvo.txt:25-27`.

**d) Robô — verde** [nao verificado]

- FERI-01, predicado, carregamento em lote, teto, passivo, Pronto e Proibido contemplados. `app/docs/BACKLOG.md:3403`, `x_7_pedido_do_robo.md:9-44`, `app/escala/models.py:1662-1694`, `app/escala/alimentacao.py:158,354`.
- Rito compatível com `CLAUDE.md:29,150-177`.
- Observação: o passivo está na linha 501 desta cópia. `app/core/juizes.py:501`.

Originais dos anexos ausentes da cópia, topo efetivo do c81, cortes ausentes de 02/01 e emissão dos AVISOS [nao verificado]. Conferência dos anexos feita pelo texto fornecido.

## 02/01 10:48 · sessao a84e6031af7b · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | proximo: corrigir o encerramento da medição e liberar o robô | onde: x_3_troca.txt:291-320

**a) Regras vivas**

- Banco: ato expressamente autorizado. `.claude/skills/infra-operacional/SKILL.md:14`, `x_1_aval.txt:2`.
- ESMERIL-V2: registro da situação da cópia permitido. `scripts/backup_all.sh:7-22`, `x_1_aval.txt:8`.
- Pirâmide: emenda expressa suficiente para este conserto. `app/docs/CORTES.md:4702,4715`, `x_1_aval.txt:10`.

**b) Roteiro do banco**

- (a) Impedimentos, reserva e espera pelo contador contemplados. `x_3_troca.txt:258-293`, `x_6_lancador.txt:8-17`.
- (b) Duas cópias integrais, com tamanho, hora e conferência. `x_3_troca.txt:112-127`.
- (c) Arquivo guardado, configuração comparada e recriação isolada. `x_3_troca.txt:141-144,190-214`.
- (d) Reversão, serviços e batida contemplados. `x_3_troca.txt:291-329`.
- (e) **O defeito da nona conferência foi corrigido.** Os 100 segundos saudáveis ficam fora da soma e da seleção das rotinas caídas. `x_3_troca.txt:147-167,304-315`, `x_5_ensaio.txt:7-11`.
- **Divergência restante:** após `responde()` confirmar a recuperação, `para.set()` pode encerrar a sonda antes de ela registrar a resposta. A última quebra fica sem o instante de recuperação, subestimando os segundos parados e o intervalo das rotinas caídas. Contraria `x_1_aval.txt:7`. `x_3_troca.txt:291-320`.
- A reserva pode ser criada alguns segundos depois das 20:30, pela espera de cinco segundos. O cumprimento efetivo pela sessão está [nao verificado]. `x_6_lancador.txt:8-15`.

**c) Proibidos**

- Nenhum caminho explícito apaga volume, baixa versão, para outro serviço ou permite segunda troca. Início limitado até 21:35. `x_3_troca.txt:141-144,285-293`, `x_4_alvo.txt:25-27`.

**d) Robô — verde** [nao verificado]

- Predicado, carregamento em lote, teto, passivo, Pronto e Proibido contemplados. `x_7_pedido_do_robo.md:9-44`, `app/escala/models.py:1662-1694`, `app/escala/alimentacao.py:158,354`.
- Rito e medição pela função real compatíveis. `CLAUDE.md:29,150-177`.
- Observação: o passivo nesta cópia está em `app/core/juizes.py:501`.

Originais dos anexos, topo efetivo do c81, cortes ausentes de 02/01 e emissão dos AVISOS [nao verificado].

## 02/01 10:44 · sessao f20c6a306249 · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | proximo: corrigir a medição do banco e liberar o robô | onde: x_3_troca.txt:147-167,291-305

**a) Regras vivas**

- Banco autorizado expressamente. `.claude/skills/infra-operacional/SKILL.md:14`, `x_1_aval.txt:2`.
- ESMERIL-V2: registrar a situação da cópia por schema está dentro do aval. `scripts/backup_all.sh:7-22`, `x_1_aval.txt:8`.
- Pirâmide: emenda expressa para este conserto. `app/docs/CORTES.md:4702,4715`, `x_1_aval.txt:10`.

**b) Roteiro do banco**

- (a) Preparo, impedimentos, reserva e trava contemplados. `x_3_troca.txt:258-293`, `x_6_lancador.txt:8-17`.
- (b) As duas cópias integrais são conferidas. `x_3_troca.txt:112-127`.
- (c) Configuração comparada, arquivo guardado e recriação isolada. `x_3_troca.txt:141-144,190-214`.
- (d) Reversão, serviços e próxima batida contemplados. `x_3_troca.txt:291-329`.
- (e) O achado anterior foi corrigido. `ruins` exclui amostras anteriores a `t0`. Os dois novos ensaios confirmam essa correção. `x_3_troca.txt:304-305`, `x_5_ensaio.txt:7-9`.
- **Divergência restante:** se a porta voltar a responder, mas a conferência SQL falhar e provocar a reversão, pode haver duas interrupções separadas. `parado` conta todo o intervalo entre elas, inclusive os segundos com resposta. `quedas()` também inclui rotinas que caíram nesse intervalo saudável. O aval exige os segundos efetivamente parados e as rotinas daquele instante. `x_3_troca.txt:147-175,291-305`, `x_1_aval.txt:7`.

**c) Proibidos**

- Nenhum caminho explícito apaga volume, baixa versão, recria outro serviço ou permite segunda troca. Início limitado até 21:35. `x_3_troca.txt:141-144,285-293`, `x_4_alvo.txt:25-27`.

**d) Robô — verde** [nao verificado]

- Predicado, carregamento em lote, teto, passivo, Pronto e Proibido contemplados. `x_7_pedido_do_robo.md:9-44`, `app/escala/models.py:1662-1694`, `app/escala/alimentacao.py:158,354`.
- Rito e medição pela função real compatíveis. `CLAUDE.md:29,150-177`.
- Observação: o passivo nesta cópia está em `app/core/juizes.py:501`.

Originais dos anexos, topo do c81, cortes posteriores ausentes, reserva efetiva e emissão dos AVISOS [nao verificado].

## 02/01 10:43 · sessao a69c11a03ab0 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | proximo: B, guardar e pedir uma volta restrita ao defeito | onde: app/templates/chamados/painel_gestao.html:88

**1. Fato.** Existe e já ocorria no c81. A medida mostra lista com uma pessoa, prévia com três e envio no recorte de Todos, nas duas versões. `x_5_medida.txt:1` (anexo fornecido).

O código atual conserva o corpo da cobrança até a confirmação. `painel_gestao.html:72-90`.

**2. Mesma classe? SIM.** Estado antigo usado durante a troca assíncrona do recorte.

- Anterior: “Quando a primeira chegar, encontrará o novo `fe` e sobrescreverá Equipe.” `x_2_leitura_anterior.md:5`.
- Atual: “O envio conserva o recorte de Todos e pode cobrar B.” `x_1_leitura_desta_volta.md:3`.
- Mesmo arquivo e mesma contagem de bloqueios também disparam o laço. `CLAUDE.md:216-227`.

**3. O aval cobre o gesto? SIM.**

- “O que a lista mostra e o que Cobrar todos, Validar em lote e Arquivar em lote alcancam sao sempre o supervisor que esta no campo”. `x_3_aval.txt:2`.
- Pronto: “o campo em A, a lista em A e os tres atos em lote so em A”. `x_3_aval.txt:8`.

**4. Cura candidata. Melhora o gesto medido, mas deixa casos abertos.**

- Cobrar passa de três para uma pessoa. Validar pede B. Arquivar levaria A no POST. `x_6_medida_lida.txt:2-7`. Execução integral dos três atos durante a pendência [nao verificado].
- X: esvazia o campo e dispara a escolha. A cura passa a enviar Todos. `core/_vendo_so.html:5`, `painel_gestao.html:314-316`.
- Supervisor fora da lista: o servidor acrescenta a opção com o próprio valor. O recorte sem postos fica vazio. `app/core/views_supervisao_campo.py:93-95`, `app/colaboradores/services/estrutura.py:260-269`.
- Campo ausente durante pendência: a cura acessa `.value` diretamente e pode lançar erro. Ocorrência desse estado [nao verificado]. `x_4_cura_candidata.patch`, `painel_gestao.html:378`.
- Lista falha: a pendência permanece e o lote pode agir sobre A enquanto a lista ainda mostra Todos. `painel_gestao.html:308-325,378`, `x_4_cura_candidata.patch`.
- Caixa aberta: escolher B depois de abrir a prévia de A conserva o corpo e as referências de A. `painel_gestao.html:88-90`, `_lote_preview.html:21-23`. Troca por teclado atrás da caixa [nao verificado].
- Voltar pelo navegador com escolha pendente continua sem prova. `test_supervisor_grudado.py:121-137`.
- Resolver: a ida retira o supervisor do endereço e depende da sessão. Se a escolha ainda não foi gravada, pode levar o anterior. `painel_gestao.html:610-628`, `app/core/filtro.py:75-82`.
- Arquivados: abertura e nova busca passam a usar a escolha pendente. `painel_gestao.html:382`, `_busca_arquivados.html:72-75`.
- As sondas vermelhas terminaram por limitação do teste. Os 17 testes verdes não certificam esses gestos restantes. `x_5_medida.txt:2-17`, `x_6_medida_lida.txt:8`. [nao verificado]

**5. DECIDIDO PELA LEI — B | contestável.**

- Impacto declarado: 0 colabs, 0 min, nenhuma competência. Dano real em produção [nao verificado]. `x_3_aval.txt:6`.
- A volta foi consumida. Passar de 159 para 160 linhas cabe na metragem, mas uma nova correção após o verificador exige outra volta. `CLAUDE.md:231-233,277-281`, `x_3_aval.txt:2`.
- A não serve: o PRINCIPIO bloqueia bug provado no caminho da fatia e Pronto descumprido, inclusive defeito preexistente. `CLAUDE.md:166-169`.
- C não serve: o corte excepcional das telas abrangia as peças enumeradas, já registradas no ar. Extensão à volta atual [nao verificado]. `app/docs/CORTES.md:4932-4942`, `app/docs/BACKLOG.md:3125`.
- Guardar a peça e pedir ao Ronald uma volta somente para este defeito, partindo das três linhas candidatas e exigindo a prova até a confirmação. `CLAUDE.md:277-281`.

## 02/01 10:39 · sessao a9c75375e3c1 · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | proximo: corrigir a medição do banco e liberar o robô | onde: x_3_troca.txt:239-305

**a) Regras vivas**

- Banco expressamente autorizado. `.claude/skills/infra-operacional/SKILL.md:14`, `x_1_aval.txt:2`.
- ESMERIL-V2 tem registro compatível com o funcionamento da cópia por schema. `scripts/backup_all.sh:7,22`.
- Pirâmide tem emenda expressa para este conserto. `x_1_aval.txt:10`, `app/docs/CORTES.md:4702,4715`.

**b) Banco**

- (a) O achado da sétima conferência foi resolvido. Preparo dentro da espera, nova conferência do contador imediatamente antes do ato e seis casos de ensaio. `x_3_troca.txt:258-293`, `x_5_ensaio.txt:1-7`.
- (b) As duas cópias integrais são conferidas. `x_3_troca.txt:112-127`.
- (c) Arquivo guardado, configuração comparada e recriação isolada. `x_3_troca.txt:141-144,190-214,258-262`.
- (d) Reversão após dois minutos sem resposta e conferência posterior contempladas. `x_3_troca.txt:291-329`.
- **(e) Divergência nova:** se uma tentativa for recusada, a sonda continua coletando até a próxima tentativa. Uma falha de conexão nesse intervalo pode fazer a medição incluir minutos em que o banco funcionava, além de atribuir rotinas caídas antes do ato à troca. O aval exige os segundos efetivamente parados e as rotinas daquele instante. `x_3_troca.txt:147-167,239-251,277-281,304-305`, `x_1_aval.txt:7`.
- Corrigir o intervalo das amostras para a tentativa aceita e usar esse mesmo intervalo na identificação das rotinas caídas.

**c) Proibidos**

- Nenhum caminho explícito apaga volume, baixa versão, recria outro serviço ou permite segunda troca. A janela de início está protegida. `x_3_troca.txt:141-144,285-293`.

**d) Robô — verde** [nao verificado]

- Predicado, carregamento em lote, teto, passivo, Pronto e Proibido contemplados. `x_7_pedido_do_robo.md:9-44`, `app/escala/models.py:1663-1694`, `app/escala/alimentacao.py:158,354`.
- Rito e medição pela função real compatíveis. `CLAUDE.md:29,150-177`.
- Observação: nesta cópia, o passivo está em `app/core/juizes.py:501`.

Originais dos anexos, topo do c81, cortes posteriores ausentes, reserva efetiva da VM e emissão dos AVISOS [nao verificado].

## 02/01 10:33 · sessao ceb9ae8ddd04 · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | proximo: fechar a espera do banco e liberar o robô | onde: x_3_troca.txt:234-265

**a) Regras vivas**

- Banco expressamente autorizado. `.claude/skills/infra-operacional/SKILL.md:14`.
- ESMERIL-V2: registro do public coerente com o dado fornecido. `scripts/backup_all.sh:7,22`.
- Pirâmide: a emenda autoriza o conserto específico. `x_1_aval.txt:10`, `app/docs/CORTES.md:4702,4715`.

**b) Banco**

- Os três pontos da sexta conferência foram corrigidos.
- A espera interna termina com a janela. `x_3_troca.txt:234-245`.
- Troca e volta percorrem a mesma conferência posterior. `x_3_troca.txt:266-323`.
- `foto()` faz uma leitura e registra contêiner ausente. O terceiro ensaio confirma o tratamento. `x_3_troca.txt:59-69`, `x_5_ensaio.txt:21-31`.
- **Divergência:** entre o fim da espera e o ato ainda há conferência de configuração e checkpoint com teto de 60 segundos. Outra `lavrar_badge_navbar` pode começar nesse intervalo, pois roda a cada cinco minutos. Falta conferir sua ausência imediatamente antes do ato, conforme o item (a). `x_3_troca.txt:234-265`, `app/config/crons.py:436`, `x_1_aval.txt:3`.
- (b) As duas cópias são integrais e conferidas. `x_3_troca.txt:109-124`.
- (c) Arquivo guardado, configuração comparada e recriação isolada. `x_3_troca.txt:138-141,187-209,255-256`.
- (d)-(e) Reversão, serviços, batida, vigia e rotinas caídas contemplados. `x_3_troca.txt:266-323`.

**c) Proibidos**

- Nenhum caminho explícito apaga volume, baixa versão, recria outro serviço ou autoriza segunda troca. O início tem guarda de horário. `x_3_troca.txt:138-141,260-265`.

**d) Robô — verde** [nao verificado]

- Predicado, vínculo do dia em lote, teto, passivo, Pronto e Proibido contemplados. `x_7_pedido_do_robo.md:9-45`, `app/escala/models.py:1662-1694`, `app/escala/alimentacao.py:158,354`.
- Rito e contagem pela função real compatíveis. `CLAUDE.md:29,150-177`.
- A linha do passivo está em `app/core/juizes.py:501` nesta cópia.

Originais dos anexos, topo do c81, cortes posteriores ausentes, reserva efetiva da VM e emissão dos AVISOS [nao verificado].

## 02/01 10:32 · sessao 238f3bf8783f · O280 · leitura · origem=Code

RESUMO: achado | proximo: B — guardar com AVISO e registrar os casos antes da fatia 13 | onde: app/ponto/calculador/he_diaria.py:173

**1. Os fatos**

- Caso 1: base 440, ponta 60, saldo −40, espera calculada 20, retenção 60. Conta confirmada. `app/ponto/calculador/he_diaria.py:143–174`.
- x_1 erra ao afirmar que a espera noturna devolve 60. `sobra(20−60)` devolve −40, verdadeiro na condição. A resposta é `None`, exatamente como x_7 informa. O mês recebe dúvida na parcela noturna. `app/ponto/calculador/pontualidade.py:73`, `app/ponto/calculador/he_diaria.py:177`, `app/ponto/calculador/fechamento.py:64–65`.
- A L-097 manda manter os 60 minutos da ponta pendentes. Os 20 representam o excedente líquido. A legitimidade dos 20 como quantidade da rubrica à espera precisa de prova própria. [nao verificado]. `app/docs/LEIS.md:117`.
- Caso 2: excedente semanal = 330+270/7+2.280−2.520 = 128,571429. A regra dos trechos físicos dá 128,571429−60 = **68,571429**. `app/docs/CORTES.md:4997–5003`.
- Hoje saem 15 indenizados, 45 da ponta livre e outros 15×8/7 retidos. Restam **51,428571**, como em x_7. O defeito precede esta volta. `app/ponto/calculador/he_diaria.py:169–174`, `app/ponto/calculador/ajustes_semanais.py:31–39`.

**2. Mesma classe? Sim.**

- x_2: «minutos recusados voltem pela semana». x_1: «ponta já descontada pela indenização provoca retenção de outros minutos». Ambos erram a destinação dos trechos físicos entre dia e semana, em sentidos opostos. `app/ponto/calculador/he_diaria.py:171–174`. Laudos fornecidos no enunciado [nao verificado na árvore].
- O defeito da espera noturna é adicional. `app/ponto/calculador/he_diaria.py:176–178`.

**3. A cura candidata reprova**

- Caso 1 permanece em `None`, pois a troca conserva a condição de `sobra` que produz a dúvida. `app/ponto/calculador/he_diaria.py:177`.
- Caso 2 passa a 68,571429, mas a troca libera minutos no teste existente de pausa indenizada e espera distintas. `app/ponto/tests/test_v3_ajustes_semanais.py:121–125`.
- Nesse teste, excedente 120, indenização 60 e espera 60. A cura deixa retenção zero e libera 60 na semana, contra o zero exigido pelo teste. É a regressão apontada em x_7. [nao verificado]
- Pausa maior que a ponta: nesse mesmo teste, saída às 05:30. Indenização 60, ponta 30. A cura zera a retenção e libera 25,714286 minutos semanais, por conta manual. `app/ponto/calculador/he_diaria.py:26–34,171–174`, `app/ponto/tests/test_v3_ajustes_semanais.py:121–125`.
- Cota declarada: seus trechos pertencem à base. A retirada da cota protege a autorização, mas a regressão da indenização continua possível. `app/ponto/calculador/he_diaria.py:136–170`.
- Hora reduzida: a subtração candidata usa a unidade legal correta. No partido do laudo, 60×8/7 = 68,571429 retidos. `app/ponto/calculador/he_diaria.py:137–141,173`.
- Feriado recusado pode reproduzir o caso 2: ponta 60 e saldo adicional 15. A cura sequer alcança esse retorno. Folga recusada retém todo o trabalho. `app/ponto/calculador/he_diaria.py:101–119`.
- Duas jornadas: cálculo separado por jornada e soma posterior. A regressão pode nascer em qualquer uma delas. `app/ponto/calculador/noturno.py:93–120`.
- Entrada excluída: a subtração dos minutos já retirados permanece correta. `app/ponto/calculador/pausa_janela.py:121–126`, `app/ponto/calculador/he_diaria.py:173`.

**4. Custo**

- Troca ensaiada: 2 linhas de produto substituídas, 0 de teste, insuficientes. Ainda exige acertar a condição de espera noturna e resolver a divergência entre o caso 2 e o teste existente. Custo exato da cura completa [nao verificado]. [nao verificado]
- Testes necessários: espera noturna com atraso no dia e no mês, indenização menor, igual e maior que a ponta, cota declarada, hora reduzida, feriado, folga, duas jornadas e entrada excluída. Preservar a asserção de `app/ponto/tests/test_v3_ajustes_semanais.py:125`.

**5. DECIDIDO PELA LEI — B | contestável**

- Impacto pago informado: zero colaboradores, zero minutos, nenhuma competência. Ocorrência desses casos na produção [nao verificado]. `app/docs/CORTES.md:4985–4987`.
- O aval fornecido determina guardar com AVISO. O teto de voltas acabou. A ENTRADA-DE-OBRA manda usar a saída existente, e a MENOS-E-MAIS impede ampliar o mecanismo por casuísmo. `CLAUDE.md:179–184,250–281`.
- Guardar a peça sem pouso e acrescentar os casos à O280-FILA, para resolução antes da troca do motor. `app/docs/BACKLOG.md:3616`.

_3579 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
