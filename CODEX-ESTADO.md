# CODEX-ESTADO

> Ultima resposta processada: **02/01/2027 10:04** · publicado em **02/01/2027 10:05** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 02/01 10:04 · sessao 4aa092127c72 · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: vermelho | divergencias 7 | proximo: corrigir o roteiro do banco e liberar o robô | onde: x_6_lancador.txt:6

**a) Conferência do aval**

- Banco: intervenção expressamente autorizada. `.claude/skills/infra-operacional/SKILL.md:14`.
- ESMERIL-V2: correção sobre o schema public compatível com `scripts/backup_all.sh:7,22` e `scripts/backup_tenant.sh:10`.
- Pirâmide: a emenda autoriza este conserto específico. `app/docs/CORTES.md:4702,4715`. O corte PIRAMIDE-CADA-JUIZ-SE-JUSTIFICA-0201-0040 está [nao verificado].

**b) Divergências restantes no banco**

1. **Reserva:** a espera pela conferência pode ultrapassar 20:30. A tomada da reserva admite corrida entre verificar e escrever. O impedimento de comboio também ignora alterações fora de `app` e `mensageria`. `x_6_lancador.txt:6-12`, `x_3_troca.txt:74-76`.
2. **Configuração:** houve segunda conferência, mas o comando efetivo, o entrypoint e outros parâmetros capturados em `foto()` somente são comparados depois da troca. `x_3_troca.txt:50-55,168-176,246-249`.
3. **Janela:** o dia fixo foi corrigido. Falta conferir a hora após `confere_config` e o checkpoint, imediatamente antes da recriação. `x_3_troca.txt:153-155,207-230`.
4. **Dois minutos:** os 110 segundos limitam somente o compose. A conexão à rede pode consumir outros 60 segundos e a última tentativa de conexão também pode ultrapassar o prazo. `x_3_troca.txt:127-141,228-240`.
5. **Serviços:** as consultas sequenciais podem ultrapassar 60 segundos. O vermelho somente sai depois da espera pela batida e pelo vigia; um timeout pode impedir até a gravação do RC. `x_3_troca.txt:144-150,251-277`.
6. **Contagem:** a conferência posterior conta objetos de `pg_class` somente no banco do sistema. Pode passar com número de tabelas diferente na mensageria. `x_3_troca.txt:192-194,250`.
7. **Rotinas caídas:** a sobreposição foi corrigida, mas os horários do placar têm precisão de segundos e a indisponibilidade é medida em frações. Ainda pode atribuir uma queda fora do intervalo. `bin/cron_run.sh:7,13`, `x_3_troca.txt:242-243,271-275`.

**c) Demais condições**

- Cópia integral dos dois bancos conferida por `pg_restore -l`, com horário, tamanho e tabelas. `x_3_troca.txt:98-113`.
- Nenhum comando explícito apaga volume, baixa imagem ou para outro serviço. A repetição é barrada pelo marcador exclusivo. `x_3_troca.txt:127-132,211-214`.
- A próxima batida agora usa o maior ID lido após o retorno do banco. O vigia usa a porta correta dos crons. `x_3_troca.txt:263-269`, `bin/cron_run.sh:19-25`.
- O resultado verde do ensaio com 256 MB, o respeito à reserva pelos demais lançadores e a emissão dos AVISOS pela sessão estão [nao verificado]. [nao verificado]

**d) Robô — verde** [nao verificado]

- Pedido cobre predicado, vínculo do dia, carga em lote, teto, passivo, controles do Pronto e Proibido. `x_7_pedido_do_robo.md:9,33-43`, `app/escala/models.py:1668-1694`, `app/escala/alimentacao.py:158,354-379`.
- O passivo correspondente está em `app/core/juizes.py:501` nesta cópia. Sua posição no c81 está [nao verificado].
- O rito informado é compatível com `CLAUDE.md:150-177`. A contagem para o AVISO fica a cargo da sessão [nao verificado].

Os anexos foram conferidos pelo texto raspado. Os arquivos correspondentes e o topo efetivo do c81 estão [nao verificado].

## 02/01 09:58 · sessao 3522f79d1da3 · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: vermelho | divergencias 7 | proximo: corrigir o roteiro do banco e liberar o robô separadamente | onde: x_3_troca.txt:126

**a) Conferência do aval**

- (1) O aval autoriza expressamente a intervenção de infraestrutura. Compatível com `.claude/skills/infra-operacional/SKILL.md:14`.
- (1)(f) A correção sobre o schema public é compatível com `scripts/backup_all.sh:7,22` e `scripts/backup_tenant.sh:10`. A cópia efetiva das 12 tabelas consta do dado fornecido.
- (2) A emenda da Pirâmide é suficiente para este conserto. `app/docs/CORTES.md:4702,4715`.
- O corte PIRAMIDE-CADA-JUIZ-SE-JUSTIFICA-0201-0040 está [nao verificado].

**b) Divergências do roteiro do banco**

1. A reserva pode começar depois das 20:30. A busca de impedimentos também não garante ausência de comboio em curso. `x_6_lancador.txt:5-11`, `x_3_troca.txt:64-92`.
2. A conferência da configuração ocorre antes da espera e da cópia, sem repetição imediatamente antes da troca. Uma alteração intermediária pode passar despercebida. `x_3_troca.txt:154-203`.
3. O dia é conferido somente na entrada do lançador. O roteiro recalcula a janela pela data corrente, permitindo execução em outro dia após espera prolongada. `x_6_lancador.txt:5-7`, `x_3_troca.txt:149-151`.
4. O comando de recriação pode esperar 170 segundos antes de iniciar a recuperação. Contraria os dois minutos do aval. `x_3_troca.txt:126,217-227`.
5. Falhas nos serviços ou diferenças na contagem de tabelas são apenas registradas. O roteiro ainda pode terminar verde. `x_3_troca.txt:141-146,237-258`. [nao verificado]
6. A batida usada como prova pode ter sido gravada entre a leitura do maior ID e a interrupção do banco. `x_3_troca.txt:197,246`.
7. A identificação de rotinas caídas inclui as iniciadas até 60 segundos depois do retorno do banco. Pode atribuir quedas alheias à troca. `x_3_troca.txt:255`.

**c) Demais conferências**

- As duas cópias completas são exigidas e conferidas. Hora e tamanho ficam em passos.txt. Registro no RELATO e emissão imediata do AVISO pela sessão [nao verificado]. `x_3_troca.txt:22-24,95-110`.
- Nenhum comando explícito apaga volume, baixa imagem ou para outro serviço. A repetição é barrada pelo arquivo exclusivo ato_feito. `x_3_troca.txt:124-129,199-201`.
- O vigia entra pela porta correta, inclusive com o tratamento do RC 2. `x_3_troca.txt:250,258`, `bin/cron_run.sh:19-25`.
- A cura real da sombra com 256 MB e o vigia completo ainda são condição pendente no dado fornecido. `x_5_ensaio.txt:3`.

**d) Robô — verde** [nao verificado]

- O pedido cobre o predicado, o vínculo do dia, o carregamento em lote, os controles, o teto, o passivo e o Proibido. `x_7_pedido_do_robo.md:9,33-43`, `app/escala/models.py:1668-1694`, `app/escala/alimentacao.py:354-379`.
- O AVISO com a quantidade de causas alteradas fica a cargo da sessão, conforme o plano informado. Sua execução está [nao verificado].
- Os anexos foram conferidos pelo texto raspado, pois os respectivos arquivos não existem na cópia. O topo efetivo do c81 está [nao verificado].

## 02/01 09:58 · sessao 03afe002547c · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 2 | proximo: executar o roteiro | onde: x_4_roteiro_curto.txt:12 [nao verificado]

**a)** Nenhuma divergência encontrada. A emenda resolve D1, mantendo a trava da casa (x_1:2-4, bin/sombra_trava.sh:21-38).

**b)** Conferência do roteiro:

- Preserva o volume, inclusive se o login falhar (x_4:13-26).
- Produção recebe somente as leituras previstas pelo ensaio (bin/sombra.sh:335-348).
- Larga o ensaio somente após o vigia verde. RC 2 é alarme de negócio aceito pela casa (x_4:30-36, bin/sombra.sh:514-519).
- Executa as duas etapas do ensaio pelo comando oficial (x_4:36).

**Observações:** lançamento destacado e registro do AVISO/RELATO pela sessão ainda [nao verificado].

Anexos físicos, documentos posteriores e estado vivo [nao verificado]. Conferência feita pelos anexos colados e código da cópia.

## 02/01 09:56 · sessao c012c8f489c5 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED e mutantes | onde: app/templates/chamados/painel_gestao.html:308

Diff entregue na cópia.

**V-1 — Cura construída.** O pedido da lista leva uma única ocorrência do supervisor, com o valor do campo. `painel_gestao.html:310-314`.

- Mutante: trocar `document.getElementById('f-supervisor')?.value` pelo supervisor de `#filtros-efetivos`.

**V-2 — Cura construída.** A marca acompanha a escolha pendente até o swap da lista. `painel_gestao.html:315-325`.

- Mutante: retirar `if (escolhaSupervisorPendente) e.detail.headers['X-Supervisor-Escolha'] = '1';`.
- Mutante do controle: retirar `escolhaSupervisorPendente = false;` do `afterSwap`.

**V-3 — RED escrito.** Cobre a ida, o X, a página 2, o supervisor fora da lista e o controle sem escolha pendente. Confere prévia, envio e destinatários dos lotes. `test_supervisor_grudado.py:155-174`.

- Mutante: trocar `supervisor_id: filtros.supervisor_id || ''` por `supervisor_id: ''`. `painel_gestao.html:72`.
- Arquivar em lote tem somente a porta de envio. A prévia pedida está ausente no código da base. `views_arquivar.py:114-169`. O teste exercita o POST existente. [nao verificado]

**V-4 — F2 continua aberto.** Resolver navega diretamente, sem outro pedido da lista. Não há cura desta regra para plantar mutante. `painel_gestao.html:610-628`.

**Teto por linhas que entram**

| | Anterior | Acrescentadas | Total | Teto |
|---|---:|---:|---:|---:|
| Produto | 152 | 7 | 159 | 160 |
| Teste | 263 | 22 | 285 | 285 | [nao verificado]

`git diff --check` e AST Python conferidos. RED no navegador, mutantes e suíte **[nao verificado]**, conforme o rito de certificação reservado ao Code. [nao verificado]

## 02/01 09:56 · sessao 11fa9f341dad · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | proximo: fechar D1 | onde: x_3_o_que_vai_rodar.txt:57-59

**a)** A recriação está autorizada. Resta uma divergência com o cumprimento literal do passo (2) do aval (CLAUDE.md:31-32, app/docs/LEIS.md:62).

**b)** D1 melhorou, mas continua aberta.

- Marcadores antigos conferidos, parada limitada a 15 segundos e validade da porta conferida duas vezes (x_3:35,54-57).
- Remoção e criação continuam sem teto de duração. Se excederem o tempo restante da porta, uma sonda poderá entrar enquanto o contêiner estiver ausente (x_3:57-59).
- Nesse intervalo, a sonda pode acionar o criador da main, que ainda cria sem `--shm-size` (bin/sonda_leitura.sh:104, bin/sombra_db.sh:91-95).
- Os 2 segundos medidos no ensaio de mentira não garantem o prazo máximo [nao verificado].
- D2 permanece fechada (x_3:78-83).

**c)** Volume preservado, inclusive na falha de login. Produção recebe as leituras previstas pelo ensaio. O ensaio inteiro depende do vigia verde (x_3:58-59,83-87, x_5:82-88, bin/sombra.sh:335-336).

**d)** Recriar antes do merge é compatível com a main atual. Seus ajustes preservam a memória compartilhada (bin/sombra_db.sh:98-99, bin/recursos.sh:181-183).

**Observação:** `desiste` não confirma o sucesso do retorno do banco antigo antes de anunciá-lo (x_3:53).

[nao verificado] Anexos físicos, estado vivo, prazo real do kernel, lançador do c78, composição do c81 e publicação do AVISO. A conferência usou os anexos fornecidos no texto.

## 02/01 09:53 · sessao c6c4e4deec36 · O280 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e suite; opus final | onde: app/ponto/calculador/he_diaria.py:172

**O280 — cura entregue na cópia, sem commit.** O produto reproduz as seis linhas ensaiadas em x_4. O teste foi reforçado para conferir também o trabalhado, o excedente bruto e a pendência semanal. [nao verificado]

## R-1 a R-6

| Regra | Resultado pela conta | Referência |
|---|---|---|
| R-1 | A ponta física recusada ou indecisa estabelece o mínimo da retenção semanal. | `he_diaria.py:172–174` |
| R-2 | Dia comum: 32, 62 e 32 min. | `test_v3_ajustes_semanais.py:145–151` |
| R-3 | Feriado com recusa expressa: 32, 62 e 32 min. | `he_diaria.py:102–105` |
| R-4 | Entrada diurna: 32 min. Entrada noturna: 177,142857 min. | `test_v3_ajustes_semanais.py:146–157` |
| R-5 | Vizinhos conferidos pelas contas abaixo. | `he_diaria.py:102–105`, `:170–174` |
| R-6 | Comparação final por `sobra`, expectativas anteriores preservadas no diff. | `he_diaria.py:105`, `:174` |

### Contas da regra

Carga semanal de 2.520 minutos e quatro jornadas de 528 minutos.

| Batidas da segunda | Conta | HE semanal |
|---|---|---:|
| 07:00 / 12:00 / 16:40 / 20:20 | 460 + 2.112 − 2.520 − 20 | 32 |
| 07:00 / 12:00 / 16:10 / 21:00 | 530 + 2.112 − 2.520 − 60 | 62 |
| 08:00 / 12:00 / 16:40 / 21:00 | 500 + 2.112 − 2.520 − 60 | 32 |
| 07:00 / 12:00 / 16:40 / 20:00 | 440 + 2.112 − 2.520 | 32 |
| 07:00 / 12:00 / 16:45 / 20:30 | 465 + 2.112 − 2.520 − 30 | 27 |
| 07:00 / 12:00 / 17:10 / 20:20 | 430 + 2.112 − 2.520 − 20 | 2 |

As seis linhas são exercitadas tanto em dia comum quanto em feriado expressamente recusado. `app/ponto/tests/test_v3_ajustes_semanais.py:145–151`.

Na jornada noturna, a entrada de 60 minutos permanece no trabalhado e é integralmente retida. `(440 + 4 × 480) × 8/7 + 60 − 2.520 − 60 = 177,142857`. `app/ponto/tests/test_v3_ajustes_semanais.py:152–157`.

## R-5 — vizinhos

| Caso | Conta pela leitura | Referência |
|---|---|---|
| Folga recusada | 240 trabalhados − 240 retidos = 0 extras. | `app/ponto/calculador/he_diaria.py:102–105` |
| Duas jornadas | Normal recusada de 630, abaixo dos 660 previstos, mais folga autorizada de 420 = 1.050 trabalhados e 420 de folga. | `app/ponto/calculador/noturno.py:96–107`, `app/ponto/tests/test_v3_he_diaria_dos_julgados.py:129–137` |
| 12x36 | 14 × 660 = 9.240 trabalhados. Dobra cadastrada de 660. | `app/ponto/tests/test_o280_fechamento.py:86–92`, `app/ponto/calculador/ajustes_semanais.py:19–23` |
| Hora reduzida CCT | Entrada diurna excluída de 60. Saída noturna retida de 60 × 8/7 = 68,571 legais. Semana: 540 + 60/7 + 2.112 − 2.520 − 68,571 = 72. | `app/ponto/calculador/he_diaria.py:138–145`, `:173` |
| Pausa suprimida e saída tardia recusada | 600 trabalhados, 60 indenizados e 60 retidos. Semana: 600 + 2.112 − 2.520 − 60 − 60 = 72. | `app/ponto/calculador/he_diaria.py:143`, `:170–174`, `app/ponto/calculador/ajustes_semanais.py:35–41` |
| Extra declarada antes da entrada | 70 minutos antecipados, 60 declarados e 10 retidos. | `app/ponto/tests/test_v3_he_diaria_dos_julgados.py:12–25`, `app/ponto/calculador/he_diaria.py:170–174` |
| Extra declarada depois da saída | 67 minutos tardios, 60 declarados e 7 retidos. | `app/ponto/tests/test_v3_he_diaria_dos_julgados.py:12–25`, `app/ponto/calculador/he_diaria.py:170–174` |

Execução desses vizinhos na cópia [nao verificado].

## RED-CERTO

Teste único de 15 linhas em `app/ponto/tests/test_v3_ajustes_semanais.py:143–157`.

Na BASE, a primeira asserção deve receber `(460, 52, 52, 0)` em lugar de `(460, 52, 32, 0)`. A retenção antiga resulta em `max(0, 40 − 60) = 0`. `app/ponto/calculador/he_diaria.py:173–174`, comparado à BASE.

### Mutantes a plantar

**R-2 — apagar o mínimo físico da retenção.** Em `app/ponto/calculador/he_diaria.py:172–173`, trocar:

```python
pontas = _dentro(livres,ponta) if not autorizada else ()
retido = max(medida(pontas),sem_aval-sum(r.fora_entrada for r in rs if r.entrada_excluida))
```

por:

```python
retido = max(0,sem_aval-sum(r.fora_entrada for r in rs if r.entrada_excluida))
pontas = _retidos(_dentro(livres,ponta),janela,retido,fator)
```

RED previsto: 52 em lugar de 32.

**R-3 — apagar a ponta do feriado.** Em `app/ponto/calculador/he_diaria.py:102`, trocar:

```python
pontas = _fora(trabalho,base)
```

por:

```python
pontas = ()
```

RED previsto: 52 em lugar de 32.

**R-4 comum — reter novamente a entrada excluída quando não há ponta.** Em `app/ponto/calculador/he_diaria.py:173`, trocar:

```python
retido = max(medida(pontas),sem_aval-sum(r.fora_entrada for r in rs if r.entrada_excluida))
```

por:

```python
retido = max(medida(pontas),sem_aval-sum(r.fora_entrada for r in rs if r.entrada_excluida and pontas))
```

RED previsto: 12 em lugar de 32.

**R-4 noite — descartar a entrada física da retenção.** Em `app/ponto/calculador/he_diaria.py:172`, trocar:

```python
pontas = _dentro(livres,ponta) if not autorizada else ()
```

por:

```python
pontas = _dentro(livres,tuple((a,z) for a,z in ponta if a >= e)) if not autorizada else ()
```

RED previsto: 214,285714 em lugar de 177,142857.

Execução dos quatro mutantes e do RED na BASE [nao verificado].

## Teto e verificações realizadas

| Arquivo | Linhas que entram | Teto |
|---|---:|---:|
| `app/ponto/calculador/he_diaria.py:102` | 6 | 8 |
| `app/ponto/tests/test_v3_ajustes_semanais.py:143` | 15 | 15 |

- `git diff --numstat` conferido.
- Sintaxe Python e `git diff --check` passaram nos dois arquivos.
- Novos `except` = **0**. Novos `fallback` = **0**.
- Suíte da entrega e certificação pelo Code [nao verificado]. [nao verificado]

## AVISO remanescente

No terceiro caso de R-2, a espera diária continua sendo `60 − 40 = 20`, embora a retenção física semanal seja de 60 minutos. É a classe de defeito já apontada em x_3, fora da cura autorizada nesta volta. `app/ponto/calculador/he_diaria.py:154–155`, `:172–180`.

O feriado misto possui ainda um retorno próprio anterior a `he_diaria`, sujeito à limitação registrada em `app/ponto/calculador/noturno.py:79–91`.

**LEI-AKITA:** origem=app/ponto/calculador/he_diaria.py:102,172, testemunha=os trechos do trabalho fora da grade já julgados no dia, RED=test_v3_ajustes_semanais.py:143, quem-mais-le=a semana, o mês fechado e diff_calculador, juizes novos=0, padrao=Single Source of Truth (`app/docs/GLOSSARIO.md:11`).

## 02/01 09:52 · sessao c5e128aea4d4 · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | proximo: fechar D1 | onde: x_3_o_que_vai_rodar.txt:50-67

**a) Regra viva.** A recriação está autorizada. Resta uma divergência com o cumprimento literal do aval (CLAUDE.md:31-32, app/docs/LEIS.md:62).

**b) Cumprimento do aval**

- D1 continua aberta. A porta pode vencer após 45 segundos, mas o roteiro permite até 20 minutos para a parada e só confere a validade da porta depois da recriação. Uma sonda pode entrar durante a troca (x_3:50-67, x_8:24-30).
- A remoção dos marcadores antigos da própria porta também ficou sem conferência (x_3:34-36).
- D2 fechada. O marcador antigo do vigia precisa desaparecer antes da execução (x_3:72-77).

**c) Proteções**

- Volume preservado, inclusive se o login falhar (x_3:52-53, x_5:82-88).
- Produção recebe somente as leituras previstas pelo ensaio (bin/sombra.sh:335-336).
- O ensaio inteiro depende do vigia verde (x_3:77-81). [nao verificado]

**d) Recriação antes do merge.** Compatível com o código atual, que preserva o tamanho da memória compartilhada nos ajustes (bin/sombra_db.sh:98-99, bin/recursos.sh:181-183).

[nao verificado] Anexos físicos, estado dos contêineres, prazo real da porta no kernel, lançador do c78, composição do c81 e publicação do AVISO.

## 02/01 09:48 · sessao 0e576d91de61 · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: vermelho | divergencias 2 | proximo: fechar D1 e D2 | onde: x_3_o_que_vai_rodar.txt:41-46,65-70

**a) Regra viva**

O aval cobre a recriação. As duas divergências restantes ferem o cumprimento literal do aval (app/docs/LEIS.md:62).

**b) Cumprimento do aval**

- D1: uma sonda pode entrar após a segunda contagem, perder uma conexão durante a parada e sair antes da terceira contagem. A proteção ainda permite interrompê-la (x_3:32-44, bin/sonda_leitura.sh:30,191-193).
- D2: a conferência da lavra melhorou. Porém, se `rm -f` falhar, um marcador verde anterior pode ser aceito, pois a remoção não tem retorno conferido (x_6:9-20, x_3:65-70). [nao verificado]

**c) Proteções**

- Volume preservado, inclusive na falha de login (x_3:46-47, x_5:82-88).
- O `saas_db` recebe somente as leituras exigidas pelo ensaio (bin/sombra.sh:335-336).
- O ensaio inteiro depende do marcador verde, com a ressalva D2 (x_3:70-74). [nao verificado]

**d) Recriação antes do merge**

Compatível com a main da cópia. Os ajustes existentes preservam o tamanho da memória compartilhada (bin/sombra_db.sh:98-99, bin/recursos.sh:181-183).

[nao verificado] Anexos físicos, estado do banco, crontab instalado, lançador do c78, publicação do AVISO e composição do c81. Anexos conferidos pelo texto raspado.

## 02/01 09:46 · sessao 3848370a84eb · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 4 | proximo: seguir a fila autorizada | onde: CLAUDE.md:277 [nao verificado]

**a) Conferência item por item**

- Supervisor: volta e teto autorizados. Sobram 8 linhas de produto e 22 de teste. x_1_aval.txt:2, x_4_pedido_do_supervisor.md:39. [nao verificado]
- Motor novo: volta compatível com a L-097, preservando o motor que paga. x_1_aval.txt:3, CLAUDE.md:123.
- Import: três curas autorizadas, último da fila, em pouso próprio. x_1_aval.txt:4, app/docs/LEIS.md:133.
- Rito compatível com RED, verificação, suíte inteira e pouso. CLAUDE.md:150-178,352-358. [nao verificado]

**b) Pedido do supervisor**

- V-2 corrigido: retransmite somente escolha explícita pendente. x_4_pedido_do_supervisor.md:31.
- V-3 e RED corrigidos: cobrem os três atos, na prévia e no envio. x_4_pedido_do_supervisor.md:32,35.
- Pronto e Proibido preservados, inclusive a exceção restrita ao teste da folha. x_4_pedido_do_supervisor.md:35-39, x_1_aval.txt:5-8. [nao verificado]
- Observação 1. A expressão «a única» merece ajuste editorial, pois o X também grava a escolha. x_4_pedido_do_supervisor.md:26,31.
- Observação 2. Incluir expressamente no RED o supervisor fora da lista, já exigido em V-3. x_4_pedido_do_supervisor.md:32,35.

**c) Motor novo — contas pela L-097**

- 07:00/12:00/16:40/20:20 → 460 + 2.112 − 2.520 − 20 = **32 min**. app/docs/LEIS.md:117.
- 07:00/12:00/16:10/21:00 → 530 + 2.112 − 2.520 − 60 = **62 min**. app/docs/LEIS.md:117.
- 08:00/12:00/16:40/21:00 → 500 + 2.112 − 2.520 − 60 = **32 min**. app/docs/LEIS.md:117.
- Feriado com recusa expressa: mesmas contas. A dobra automática permanece para o feriado elegível. app/ponto/calculador/pausa_janela.py:72-74.
- Observação 3. Os exemplos de 27 e 2 minutos do estudo são adicionais. O RED deve provar os casos literais e a entrada antecipada recusada, inclusive noturna. x_6_estudo_do_motor.md:9-11, x_1_aval.txt:3,8.

**d) Conferente de import**

- A ferramenta está fora da lista fechada. Seu selo pertence ao residual por nomear exclusivamente `bin/deploy.sh`. bin/codex_pergunta.sh:345-356, bin/tests/test_import_tardio_contra_o_ar.sh:14,28.
- **Opus constrói a peça**, com leitura final e APROVA-DIFF. CLAUDE.md:296-298,348-353.

Observação 4. Anexos conferidos pelo texto fornecido. Hash independente, árvores posteriores, registros ausentes e execução das provas [nao verificado].

## 02/01 09:44 · sessao c4c95556839c · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: vermelho | divergencias 2 | proximo: fechar D1 e D2 | onde: x_3_o_que_vai_rodar.txt:26,47

**a) Regra viva**

- O `pgrep` saiu. A trava respeita `bin/sombra_trava.sh:2-7`. As duas divergências restantes ferem a L-004 (`app/docs/LEIS.md:62`).

**b) Cumprimento do aval**

- **D1:** a parada espera conexões abertas, mas a sonda usa várias conexões sucessivas. Pode ser interrompida entre elas. `bin/sonda_leitura.sh:143-193`, `x_3_o_que_vai_rodar.txt:26`.
- **D2:** a lavra separada confere o retorno, mas `--rodar` repete a lavra e prossegue mesmo se ela falhar. O retorno do contêiner continua mascarado pelo `echo`. `bin/sombra.sh:624-628`.

**c) Proteções**

- Nenhum comando de remoção de volume é executado. `x_3_o_que_vai_rodar.txt:28-29`.
- O `saas_db` recebe as leituras previstas pelo ensaio obrigatório. `bin/sombra.sh:329-336`.
- O ensaio depende do marcador verde do vigia, com a ressalva D2. `x_3_o_que_vai_rodar.txt:50-55`. [nao verificado]

**d) Recriação antes do merge**

- Compatível com a main da cópia. O ajuste preserva o ShmSize. `bin/sombra_db.sh:98-99`, `bin/recursos.sh:181-183`.

**[nao verificado]** Anexos físicos, identidade do commit aprovado, estado real do banco, lançador do c78 e publicação do AVISO. Os anexos foram conferidos pelo texto raspado. [nao verificado]

## 02/01 09:43 · sessao a2085b967e0e · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: vermelho | divergencias 2 | proximo: acertar x_4; demais itens seguem pela fila | onde: x_4_pedido_do_supervisor.md:31

**a) Conferência item por item**

- Supervisor: teto e volta autorizados, com 8 linhas de produto e 22 de teste restantes. Duas divergências no pedido, abaixo. CLAUDE.md:28-29,277-281; x_1_aval.txt:2. [nao verificado]
- Motor novo: nenhuma divergência encontrada. A volta respeita a L-097 e a zona inviolável do motor que paga. app/docs/LEIS.md:117; CLAUDE.md:123.
- Import: nenhuma divergência encontrada. As três curas têm autorização expressa. Instrumento exige pouso próprio. x_1_aval.txt:4; app/docs/LEIS.md:133.
- Rito compatível com a regra vigente. CLAUDE.md:150-176,344-358.

**b) Pedido do supervisor**

- **Divergência 1:** V-2 manda marcar outro pedido pela simples diferença entre campo e lista. Limitar à retransmissão de uma escolha explícita ainda pendente. O aval anterior conserva somente dois gestos que gravam a escolha. x_4_pedido_do_supervisor.md:31; x_9_avais_emendados.txt:8.
- **Divergência 2:** V-3 e RED exigem prova somente da prévia de Cobrar todos. Faltam Validar em lote, Arquivar em lote e o alcance efetivo dos três atos. x_4_pedido_do_supervisor.md:32,35; x_1_aval.txt:8.
- O Proibido cabe nos dois arquivos indicados. A exceção autorizada para o teste de folha deve ser preservada, caso necessária. x_4_pedido_do_supervisor.md:15-16,37; x_1_aval.txt:2,5. [nao verificado]

**c) Motor novo**

- Primeiro caso confirmado: 460 + 4×528 − 2.520 − 20 = **32 minutos**. app/docs/LEIS.md:117; x_5_leitura_do_motor.md:7-9.
- Os demais fecham aritmeticamente em 72−10=62 e 72−40=32. As batidas originais desses dois casos estão [nao verificado].
- No feriado com recusa expressa, a mesma retenção se aplica aos mesmos trechos. A dobra automática permanece para o feriado elegível. app/ponto/calculador/pausa_janela.py:72-74; app/ponto/calculador/he_diaria.py:86-90.
- Atenção: os exemplos adicionais do estudo dão 27 e 2. É preciso provar também os casos literais do AVISO. x_6_estudo_do_motor.md:9-11.

**d) Quem constrói o import**

- A ferramenta está fora da lista fechada. O selo pertence ao residual porque nomeia exclusivamente `bin/deploy.sh`. bin/codex_pergunta.sh:344-356; bin/tests/test_import_tardio_contra_o_ar.sh:14,28.
- **Opus constrói a peça**, pela presença do selo residual, com leitura final e APROVA-DIFF. CLAUDE.md:296-298,348-353.

Os anexos foram conferidos pelo dado fornecido. Hash da cópia, árvores posteriores, execução dos testes e registros ausentes de 31/12 a 02/01 [nao verificado]. [nao verificado]

## 02/01 09:41 · sessao 877bd1fc0500 · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: vermelho | divergencias 2 | proximo: corrigir roteiro e reconferir | onde: x_3_o_que_vai_rodar.txt:17

**a) Regra viva**
- A espera usa `pgrep`, contrariando a exclusão por arquivo determinada em `bin/sombra_trava.sh:2-12`.

**b) Cumprimento do aval**
- D1. A sonda de leitura não adquire a trava. Pode entrar entre a segunda contagem zero e o `docker stop`. O item (2) exige ausência de usuários. `bin/sonda_leitura.sh:94-108`, `x_3_o_que_vai_rodar.txt:17-25`.
- D2. `--rodar` pode prosseguir após falha na lavra e mascarar o retorno do contêiner. O roteiro aceita o marcador mesmo assim, contrariando a condição de parada. `bin/sombra.sh:624-628`, `x_3_o_que_vai_rodar.txt:44-46`, `app/docs/LEIS.md:62`.
- O rc 2 do vigia é corretamente aceito como alarme de negócio. `vigiar_fio_morto.py:326`, `app/config/crons.py:1883`.

**c) Proteção dos dados**
- Nenhum comando executado pelo roteiro apaga o volume. `x_3_o_que_vai_rodar.txt:21-27`.
- O acesso ao `saas_db` é a leitura prevista pelo comando obrigatório de ensaio. `bin/sombra.sh:329-336`.
- O ensaio inteiro depende do marcador verde do vigia, ressalvada D2. `x_3_o_que_vai_rodar.txt:46-50`. [nao verificado]

**d) Recriação antes do merge**
- Compatível com o código da cópia. O ajuste existente preserva o ShmSize. `bin/sombra_db.sh:98-99`, `bin/recursos.sh:181-183`.

**Pendências de confirmação**
- Comboio c78, publicação do AVISO em caso de queda, estado real do banco e identidade dos arquivos aprovados [nao verificado].
- Anexos conferidos pelo texto fornecido. Arquivos físicos e registro do novo aval na cópia [nao verificado].

## 02/01 09:35 · sessao d05e5a0d8150 · ESMERIL-V2 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | proximo: aprovar a peça | onde: app/folha/tests/test_gestao_folha.py:1025

1. Sim. Uma consulta extra por linha produziria 49 consultas de diferença entre 1 e 50 pessoas. Cairia `self.assertEqual(*medidas)` em `app/folha/tests/test_gestao_folha.py:1052`. A comparação de 1 com 5.000 linhas também permanece na linha 1062.

2. A carga permanece igual. Datas das pessoas, início das escalas, competência, lavra e quantidade de linhas são preservados (`app/colaboradores/models.py:327-331`, `app/folha/tests/test_gestao_folha.py:657-671`, `:1027-1034`).

3. O `setUp` já fixava `timezone.now` no mesmo `LAVRADO`, com limpeza por `addCleanup`. O novo decorador vale apenas para R14. Não há conflito aparente (`app/folha/tests/test_gestao_folha.py:629-633`, `:1025`). A restauração do relógio foi conferida por leitura. Execução do teste seguinte [nao verificado].

4. Fila para o mesmo risco dos 30 segundos (`app/pautas/context_processors.py:13-33`):
   - `CustoTest.test_consultas_nao_crescem_por_pessoa` (`app/folha/tests/test_gestao_folha.py:615-623`).
   - `RecolherTest.test_A2_R9_sql_e_tempo_por_estado` (`app/folha/tests/test_gestao_folha.py:1327-1332`).

5. Sim. A mensagem corresponde à única linha acrescentada e ao resultado da prova apresentada. Duas falhas sem a cura e quatro sucessos com ela, nas duas imagens (anexos `x_1_diff.txt:5-28`, `x_2_prova.txt:1-7`). A identificação individual das duas consultas extras [nao verificado].

## 02/01 09:27 · sessao efc0401f13a7 · ESMERIL-V2 · construtor · origem=Code

RESUMO: achado | proximo: prova RED pelo Code | onde: app/folha/tests/test_gestao_folha.py:1025

- **Cura aplicada:** `@freeze_time(LAVRADO)`. Diff de uma linha adicionada, nenhuma removida. [nao verificado]
- **R2 preservada:** igualdade exata das consultas em `app/folha/tests/test_gestao_folha.py:1052,1062`.
- **R3:** o freezegun congela `time.time()`, utilizado pelo `LocMemCache` para calcular e verificar a expiração. Assim, os 30 segundos do selo não transcorrem durante a medida (`app/pautas/context_processors.py:13,24-33`). Código-fonte das duas bibliotecas indisponível localmente [nao verificado].
- **Mutante RED:** remover o decorador da linha 1025 e inserir a pausa de 31 segundos após o aquecimento. Resultado esperado de 18 contra 16 [nao verificado].

Diff conferido e sintaxe válida. Sem execução da suíte, acesso ao banco ou commit. [nao verificado]

PERGUNTAS DE LEI: 0

## 02/01 09:25 · sessao 9c39f6a08af9 · ESMERIL-V2 · leitura · origem=Code

RESUMO: achado | proximo: congelar o relógio do R14 | onde: app/folha/tests/test_gestao_folha.py:1025

**1. De onde podem vir as duas consultas**

- O teste mede a página inteira, incluindo middlewares e processadores de contexto. `app/folha/tests/test_gestao_folha.py:78-83,1054-1061`, `app/config/settings/base.py:54-86`.
- **Selo de pautas — 30 segundos**, em memória por processo e usuário. `app/pautas/context_processors.py:13-33`, `app/core/models.py:509-511`.
- Quando vence, consulta `ContadorPauta` e `Setor`. O superusuário do teste não tem grupos e `remetentes_de` retorna diretamente. **Soma exatamente +2.** `app/pautas/services.py:42-48,418-422,499-505`, `app/folha/tests/test_gestao_folha.py:73`.
- Estado da IA — 60 segundos. O vencimento provoca HTTP, sem SQL direto. `app/core/context_processors_ia.py:13-29`, `app/core/views_ia.py:39-63`.
- Catálogo de ausências — 60 segundos, uma consulta quando vence. Participação nesta abertura [nao verificado]. `app/ponto/catalogo/ausencias.py:247-286`.
- `lru_cache` da criptografia — sem prazo, máximo de 64 entradas, zero SQL. `app/core/crypto_fields.py:10-29`.
- Sessão no banco e autenticação por requisição. Carimbo gravado no login. `app/config/settings/base.py:144`, `app/core/signals.py:77-98`.
- Placar de chamados — leitura por requisição, lavra a cada cinco minutos. `app/core/context_processors.py:106-120`, `app/core/models.py:514-520`.
- Consultas internas de tipos do Django (`ContentType`, `pg_type`), seus caches e eventual carimbo periódico de presença [nao verificado].

**2. O relógio**

- Sim. R14 fixa somente `timezone.now`. O selo de pautas pode vencer mesmo após o aquecimento, pois uma leitura válida não renova seus 30 segundos. `app/folha/tests/test_gestao_folha.py:629-633`, `app/pautas/context_processors.py:24-33`.
- O runner permite congelamento global por `CONGELAR_EM`. Sua ativação na queda e o relógio interno do cache [nao verificado]. `app/core/runner_quarentena.py:137-144`.

**3. Bibliotecas**

- Django 5.2.20 é a biblioteca alterada diretamente envolvida em sessão, ORM e renderização. Mudança efetiva na quantidade de consultas pela atualização [nao verificado]. `app/requirements.txt:13`, `app/folha/views_gestao.py:331-356`.

**4. Conclusão**

- A expiração do selo de pautas explica precisamente 18 → 16. A ocorrência efetiva desse vencimento na suíte permanece [nao verificado]. [nao verificado]
- Cura mínima proposta — acrescentar `@freeze_time(LAVRADO)` ao R14, preservando a igualdade exata das consultas. `app/folha/tests/test_gestao_folha.py:1025,1061`. Validação da cura [nao verificado].

PERGUNTAS DE LEI: 0

## 02/01 09:25 · sessao ea1cd406de76 · - · - · origem=Ronald (tmux)

O vencimento do selo de pautas em 30 segundos explica exatamente duas consultas extras para o superusuário sem grupos (`app/pautas/context_processors.py:13-33`, `app/pautas/services.py:42-48,418-422,499-505`).

A biblioteca Django participa diretamente do caminho. Mudanças internas de SQL, OIDs e `ContentType` entre versões permanecem [nao verificado].

A menor correção proposta é congelar o relógio do método R14, em `app/folha/tests/test_gestao_folha.py:1025`, preservando a igualdade das medidas.

## 02/01 09:24 · sessao 93ef9f82a679 · - · - · origem=Ronald (tmux)

O cache de `badge_pautas` explica exatamente duas consultas adicionais. Tem prazo de 30 segundos, por usuário, em memória do processo. O superusuário sem setores paga um SELECT em `ContadorPauta` e outro em `Setor`, enquanto `remetentes_de` retorna sem SQL. `app/pautas/context_processors.py:13-33`, `app/pautas/services.py:42-47,418-422,499-505`, `app/core/models.py:509-511`.

A confirmação da causa da falha exige o SQL capturado ou o relógio da execução [nao verificado]. O teste só simula `timezone.now`; o runner pode congelar a suíte inteira por `CONGELAR_EM`. `app/folha/tests/test_gestao_folha.py:629-633`, `app/core/runner_quarentena.py:137-144`.

Sugestão local: estabilizar o prazo da cache durante o R14, mantendo seu `assertEqual` integral. `app/folha/tests/test_gestao_folha.py:1025,1061`.

## 02/01 09:24 · sessao 0efa32059ca0 · - · - · origem=Ronald (tmux)

- Cache de selo de pautas de 30 segundos, por usuário e processo. Em falta do cache, +2 SQL no superusuário sem grupos do teste, uma leitura de `ContadorPauta` e uma de `Setor`. `remetentes_de` retorna imediatamente para superusuário. `app/pautas/context_processors.py:13-35`, `app/pautas/services.py:42-48`, `418-422`, `499-505`, `app/folha/tests/test_gestao_folha.py:45-76`.
- IA tem cache de 60 segundos, vencimento provoca HTTP GET, sem SQL diretamente. `app/core/context_processors_ia.py:13-29`, `app/core/views_ia.py:39-63`.
- Badge de chamados consulta `PlacarNavbar` uma vez por request, com lavra a cada cinco minutos, sem cache TTL. `app/core/context_processors.py:104-120`, `app/core/models.py:509-520`.
- R14 congela somente `timezone.now`, permitindo vencer TTL real. `app/folha/tests/test_gestao_folha.py:629-633`. Runner pode também congelar tudo por `CONGELAR_EM`, desconhecido na queda. `app/core/runner_quarentena.py:137-144`.
- Cura mínima sugerida: `@freeze_time('2026-12-30 12:00:00')` antes de `app/folha/tests/test_gestao_folha.py:1025`, mantendo a igualdade exata. O SQL específico da queda permanece [nao verificado].

## 02/01 09:00 · sessao 337334de5446 · EVENTO-ADIADO-SEM-FIM · sonda · origem=Code

RESUMO: achado | proximo: lista ao DP e medir guardas no vigia | onde: app/chamados/reconciliador.py:1843

Usei os anexos reproduzidos no pedido. Os arquivos avulsos não estavam na cópia. [nao verificado]

**1. O que adia o evento**

- Órfã com marco aceso, ainda viva e sem resposta, aguardando o fim do turno. O relógio libera. `app/chamados/reconciliador.py:1394-1411`
- CSF com lavra fora do cartório ou sem código reconhecido. O cartório precisa produzir lavra aplicável, ou o chamado ser resolvido pela porta humana. `app/ponto/supra_juiz.py:685-696`
- Marco pendente ou prazo ainda em curso. A passagem do tempo e a nova lavra liberam. `app/ponto/supra_juiz.py:698-709`
- Dia sem encerramento, turno aberto sem prazo ou sem previsto. Depende de batida ou correção do cadastro pelo DP. `app/ponto/turnos.py:2216-2226`
- Cobrança órfã de regeneração. O emissor deve rejulgar contra a escala corrigida. `app/escala/services/regeneracao.py:21-26`
- Conversa preservada. Quando é a única guarda, só adia se existe resposta redirecionada de outro dia, fora da origem, sem caráter de conversa. Validação, devolução ou reuso da pergunta podem liberar. `app/chamados/reconciliador.py:1842-1849`
- A baixa ocorre quando nenhuma guarda devolve adiamento e nenhuma etapa falha. `app/chamados/reconciliador.py:1725-1732`
- 1039 e 382 podem cair nas guardas de CSF ou no relógio da órfã. O motivo exato não consta da sonda. [nao verificado]
- 822 e 474 têm respostas antigas sem decisão. Falta verificar o redirecionamento exigido para adiar. O chamado resolvido de 923 está fora das candidatas vivas do CSF. `app/chamados/reconciliador.py:1828-1849`

**2. O que deixa de funcionar**

- Rejunção, retratação, premissa, órfãs, lastro, emissão de perguntas e decisão de HE continuam rodando. `app/chamados/reconciliador.py:1700-1718,1782-1804`
- O recálculo financeiro tem baixa própria. O retrato da folha só espera pedido financeiro ainda não recalculado ou fecho não derivado. `app/chamados/reconciliador.py:1753-1765`; `app/folha/management/commands/lavrar_retrato_folha.py:58-66`
- Uma guarda permanente pode impedir indefinidamente o fecho específico. A fábrica só revisita datas do lote. O vigia de reconciliação também exclui pessoas que têm evento pendente. `app/chamados/services/fabrica_da_celula.py:290-304`; `app/chamados/management/commands/reconciliar_chamados.py:69-108`
- Correção efetiva das perguntas, HE e valores da folha dessas cinco pessoas. [nao verificado]

**3. O DP enxerga?**

- Resolver, lado **Resolver**, verbo **Validar**. Chamados vivos com crédito da resposta entram nessa fila. `app/chamados/services/resolver.py:27-58`; `app/chamados/catalogo/natureza.py:41-64`
- Na fila por causa, gaveta **Respondido, esperando decisão**, dono DP. `app/chamados/services/fila_por_causa.py:98,243`
- A resposta de 02/11, referente a agosto, fica fora do período inicial da Resolver se ancorada naquele dia. Existe **Ver todos**. Sua presença efetiva hoje é [nao verificado]. `app/chamados/views_resolver.py:155-170`; `app/templates/chamados/resolver.html:72`
- Competência trancada tem Pauta própria ao DP. Chamado encerrado pode perder a porta da fila viva. `app/chamados/services/competencia_trancada.py:241-263`; `app/chamados/services/raiox.py:72-89`

**4. Texto do log**

- Correto seria **“colaborador(es) com baixa adiada por guarda”**, discriminando o motivo. O teto de execução de 45 segundos é outra condição. `app/chamados/reconciliador.py:1544,1727-1738`; `app/chamados/management/commands/consumir_eventos_celula.py:37`

**5. Custo**

- Mantido o estoque informado por 24h, são 7.200 passadas por pessoa agrupada e 531.360 visitas a eventos. Tempo de CPU e consultas reais [nao verificado].
- As 1.448 inserções recusadas informadas podem ser evitadas consultando primeiro `evento_chave`. Na ausência, manter INSERT, restrição única, savepoint e recuperação por `IntegrityError`. Preservar a fusão do contexto. `app/chamados/services/nota.py:102-118`; `app/chamados/models.py:1934-1935`

**6. Entrada de obra**

- Já executa as etapas. A decisão sobre respostas continua sendo do DP. Impacto informado: 5 pessoas, 100 pessoas-dia, 369 eventos e 20 respostas segurando. Dinheiro errado exportado [nao verificado].
- **Registro na fila**, com lista ao DP e discriminação das guardas no vigia existente. A dependência de juiz em obra ainda não foi demonstrada. `CLAUDE.md:260-285`; `app/chamados/management/commands/reconciliar_chamados.py:129-130`

PERGUNTAS DE LEI: 0

## 02/01 08:44 · sessao 88acdcfadbe5 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: colher a prova na pista | onde: app/colaboradores/views.py:405

**1. Os Status APP concordam nos sete casos.**

| Caso | Gaveta e Vincular | Prova |
|---|---|---|
| Sem conta | Sem login, vermelho | painel_colaborador.html:137, painel_vinculo.html:98 |
| Conta ligada | Nome, verde | painel_colaborador.html:130-133, painel_vinculo.html:93-94 | [nao verificado]
| Conta bloqueada | Bloqueado + nome, vermelho | painel_colaborador.html:134-135, painel_vinculo.html:95-96 |
| Celular com token válido, sem navegador | Instalado | canal.py:22-23, painel_vinculo.html:111-112 |
| Navegador ativo, sem aparelho | desde dd/mm/aaaa | views.py:340,405 |
| Inscrição desligada, sem token | Não instalado | views.py:340,405 |
| Token só com espaços, sem navegador ativo | Não instalado | canal.py:22-25 |

**2.** Zero consultas adicionais. A inscrição já foi lida e o juiz recebe sempre um conjunto ou uma tupla. `views.py:333-340,405`, `core/canal.py:22-30`.

**3.** Os dois leitores de produção encontrados passam o contexto correto. `views.py:393-405,1233-1235`.
- O teste sintético da fase omite `tem_app` e `colab_user`. Exibe Sem login e Não instalado. `test_fase_12x36_tela.py:897-898`. [nao verificado]
- **Fila 1.** O teste de situação cria contas reais, mas omite esses campos e exibe Sem login. Isso já ocorria na BASE. `test_selo_situacao_e_lampada.py:63-66,119-130`. [nao verificado]
- A renderização sintética da ficha foi corrigida com `is_active=True`. Sem esse atributo, exibiria Bloqueado. `test_gaveta_da_ficha.py:167`, `painel_colaborador.html:130-137`.

**4.** Onboarding, instalação e último acesso podem coexistir com a conta bloqueada. O desligamento bloqueia a conta e preserva esses registros. `desligamento.py:250-253`, `credenciais.py:192-208`.
- **Fila 2.** A aba Mensagens ainda pode dizer “No app dele agora” por mensagens não lidas, mesmo com acesso bloqueado. Condição anterior à peça. `painel_colaborador.html:188-189`, `pergunta_no_app.py:143-166`. Ocorrência entre os 310 desligados [nao verificado].

**5.** O teste novo exige texto e marcação vermelha para Bloqueado nas duas respostas. `test_gaveta_da_ficha.py:134-143`, `hasner-ponto.css:475`. [nao verificado]
- Na BASE, o caso do celular falha em `painel_vinculo.html:109-112`; os dois bloqueados falham em `painel_colaborador.html:130-133` e `painel_vinculo.html:93-94`. Os outros dois casos já passariam.
- **Fila 3.** O `replace('✓ ', '')` esconde sinais de certo indevidos. A comparação textual também aceita cores erradas nos casos comuns. `test_gaveta_da_ficha.py:131-132`.

**6.** A mensagem do commit confere com o diff fornecido. A mudança de produto é de leitura e apresentação. `views.py:405`, `painel_colaborador.html:130-137`, `painel_vinculo.html:93-115`. [nao verificado]

Hash e execução dos testes [nao verificado]. [nao verificado]

_3552 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
