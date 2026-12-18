# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 20:47** · publicado em **18/12/2026 20:48** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 20:47 · sessao f0337a98ae8f · APP-MENSAGENS-MSG-0 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code adequar o duble do teste de memoria e conferir RED-CERTO | onde: app/chamados/tests/test_e4b_c4v11_memoria.py:88

**Cura construída nos três arquivos autorizados.**

O [r.md completo](/tmp/tmp.KetQxGq2mR/r.md) contém o diagnóstico, os nove casos de teste, a análise individual dos testes existentes e os dois mutantes. [nao verificado]

- **C2:** consulta as cobranças vivas do dia pelos juízes existentes antes de emitir ou renascer uma cobrança. [reconciliador.py:1101](/home/ronald/wt-codex-app-mensagens-msg-0-203400/app/chamados/reconciliador.py:1101)
- **E6:** prepara a fixture pelo cartório e confere as duas cobranças vivas e a eleição pelo C8 antes da fotografia. [test_envio_justificativa_unico.py:208](/home/ronald/wt-codex-app-mensagens-msg-0-203400/app/ponto/tests/test_envio_justificativa_unico.py:208)
- **M1:** [retira a consulta nova](/tmp/tmp.KetQxGq2mR/m_sem_consulta_c2.patch). Deve fazer cair o RED das duas cobranças vivas e E7.
- **M2:** [ignora o motivo](/tmp/tmp.KetQxGq2mR/m_sem_motivo_c2.patch). Deve fazer cair o controle da cobrança de outro assunto. [test_emissao_reemite_c2.py:171](/home/ronald/wt-codex-app-mensagens-msg-0-203400/app/chamados/tests/test_emissao_reemite_c2.py:171)

**Bloqueio confirmado:** o teste isolado de memória retornou `ImportError` porque seu dublê do catálogo não disponibiliza `MOTIVOS`. O arquivo está fora do aval desta volta. [test_e4b_c4v11_memoria.py:88](/home/ronald/wt-codex-app-mensagens-msg-0-203400/app/chamados/tests/test_e4b_c4v11_memoria.py:88) [nao verificado]

Sintaxe Python, `git diff --check` e `git apply --check` dos dois mutantes passaram. Suite Django, mordidas dos mutantes e aplicabilidade dos 17 mutantes anteriores **[nao verificado]**. [nao verificado]

## 18/12 20:47 · sessao 96f213526cfc · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 4 | proximo: localizar as falhas do controle, completar a medida e fechar as tres lacunas de lei | onde: app/docs/CORTES.md:767

Os quatro bloqueios são os três pontos de julgamento financeiro ainda incompletos e a insuficiência da medida para homologar a troca. A fatia 2 deve continuar na obra existente. A fatia 3 fica sem construção enquanto se completa a cobertura. (`CLAUDE.md:193-204,233-239`; `app/docs/CORTES.md:767`; `x_1_medida.txt:32-47`)

## 1. Perguntas de lei de x₂

### 1.1. Fatia 4 — crédito em jornada aberta

**A lei escrita responde parcialmente.** O montante do déficit tem regra. A sua composição com indenização anterior e o conflito com um par anteriormente pago permanecem sem resposta.

| Lei candidata | Alcance e limite |
|---|---|
| L-031 e complemento | Determinam o suprimido indenizável, sem tolerância. Não determinam como reconciliar dois períodos que já receberam valoração. `app/docs/LEIS.md:79-80` |
| L-032 | Determina a retirada da pausa da jornada. Não resolve o conflito com um período anteriormente pago. `app/docs/LEIS.md:82` |
| L-131 | Atribui o déficit ao período posterior ao último vão reconhecido. Não especifica como recompor indenizações anteriores numa jornada aberta. `app/docs/LEIS.md:154` |
| L-097 e L-115 | Determinam o tratamento da cauda e da saída posicional. Não determinam a composição financeira da intrajornada creditada. `app/docs/LEIS.md:117,158` |
| L-095 | Disciplina a lavratura. Não determina o valor financeiro a recompor. `app/docs/LEIS.md:115` |
| Corte LEI-DO-MIOLO-CEDE-A-LAMPADA | Resolve a pergunta de intervalo e o efeito da validação. Não resolve a sobreposição de créditos. `app/docs/CORTES.md:460` |

A main já distingue a pausa que começa exatamente no fim do par pago daquela que cai dentro dele. No segundo caso, contabiliza o conflito. No crédito admitido, transporta trabalhadas, minutos fora da janela e base HE, sem transportar o déficit indenizável calculado no par. (`app/ponto/motor_calculo_v2.py:2813-2857`)

**Veredito:** permanece a lacuna da fatia 4. O volume financeiro independente desse crédito está [nao verificado].

### 1.2. Fatia 2 — duração sem horário e cauda depois da base HE

**A dedução integral está decidida. Sua distribuição entre base e cauda está em aberto.**

- A L-032 determina descontar o intervalo cadastrado. (`app/docs/LEIS.md:82`)
- O corte TURNO-CURTO determina que, para pausa exclusivamente por duração, o desconto sem batida ocorre quando a jornada ultrapassa quatro horas. (`app/docs/CORTES.md:719`)
- A L-097 determina que a cauda integra o trabalhado e recebe sua classificação própria de HE. Não localiza temporalmente a pausa declarada apenas em minutos. (`app/docs/LEIS.md:117`)
- A L-031 determina o déficit indenizável. A L-035 e a L-036 determinam a régua noturna. Nenhuma delas distribui uma pausa sem horário entre os segmentos da jornada. (`app/docs/LEIS.md:79-80,85-86`)
- A CCT PR000251/2026 disciplina o intervalo e a pré-anotação. Suas cláusulas 35 e 36 não fornecem essa distribuição. (`app/docs/LEIS.md:649-650`)

Exemplo de jornada efetiva de 780 minutos, base HE bruta de 720 e pausa declarada de 60. O trabalhado líquido devido pela pré-assinalação é 720 minutos. A base líquida depende de onde se encontra a pausa.

**Veredito:** falta resposta para a distribuição escalar. A pendência `DURACAO_SEM_DISTRIBUICAO_BASE_HE` do script é procedente. (`app/ponto/motor_calculo_v2.py:1950-1975,3065-3083`; x₂, `decidir2`)

### 1.3. Fatia 3 — déficit dentro de período fundido

**DECIDIDO PELA LEI L-131 | contestável**, para vãos entre períodos distintos.

Cadastro devido de 60 minutos, blocos 08h–12h, 12h15–14h e 14h15–16h30. São 480 minutos trabalhados, 30 gozados e 30 indenizáveis. A distribuição correta da indenização é **0/0/30**, conforme a própria lei. (`app/docs/LEIS.md:154`; `app/docs/BACKLOG.md:2903`)

Para o último gozo dentro de um único período fundido, permanece a lacuna.

- A L-131 identifica o período posterior ao vão, mas não individualiza esse destinatário quando o vão está contido no próprio período. (`app/docs/LEIS.md:154`)
- A L-031 determina o déficit e a L-032 determina a dedução. Não resolvem o destinatário. (`app/docs/LEIS.md:80,82`)
- A L-115 resolve geometria e a L-095 resolve lavratura, sem atribuir esse déficit interno. (`app/docs/LEIS.md:115,158`)

O RED 3 confirma a resposta da L-131 para os períodos separados. A main distribui 0/45/45 e a troca distribui 0/0/30. (`x_1_medida.txt:2`; `app/ponto/motor_calculo_v2.py:3253-3297`)

## 2. Fatia 2 — julgamento por classe

### Gabarito pela regra

Os exemplos abaixo são construídos para julgar cada classe. Os cadastros, regimes convencionais, ajustes individuais e batidas originais dos colaboradores dos anexos estão [nao verificado].

Considero cadastro válido, sem SDF, sem crédito da fatia 4 e sem cauda HE nos exemplos. `T` representa trabalhadas, `I` indenizadas e `N` minutos noturnos de relógio.

O gabarito utiliza o art. 71, com pisos de zero até 240 minutos, 15 acima de 240 até 360 e 60 acima de 360. Para pausa batida a menor, vale o devido cadastrado, inclusive 30 minutos quando há ajuste individual, e o déficit exato, sem tolerância. Para SDF cadastrado, aplica-se a regra própria. (`app/escala/models.py:6-21`; `app/docs/LEIS.md:79-82,649-652`)

Todas as classes abaixo incluem `CONTINUA_AVALIADA`.

| Classe | Dias nas comps 10/11/12 | Cadastro e batidas do exemplo | Resposta pela regra |
|---|---:|---|---|
| PAUSA_NOMINAL | 803/862/715 | 07–19, pausa fixa 12–13. E07 S19. | T660, I0. L-031/L-032. |
| DURACAO_PARCIALMENTE_NOTURNA + PAUSA_NOMINAL | 511/569/427 | 19–07, duração 60 sem horário. E19 S07. | T660, I0. N depende da posição da pausa. L-032 e CORTES:719. |
| PAUSA_NOMINAL + RECORTE_NOTURNO | 80/96/84 | 19–07, pausa fixa 01–02. E19 S07. | T660, I0. Deduzir 60 minutos noturnos de relógio. L-032/L-035/L-036. |
| MINIMO | 1705/1840/1553 | 07–19, devido 60. E07 S12 E12h58 S19. | T662, I2. L-031 complemento. |
| MINIMO + RECORTE_NOTURNO | 431/524/419 | 19–07, devido 60. E19 S01 E01h58 S07. | T662, I2. Deduzir 58 minutos noturnos de relógio. L-031/L-035/L-036. |
| DURACAO_PARCIALMENTE_NOTURNA + MINIMO | 43/30/24 | 14–02, duração 60. E14 S18 E18h58 S02. | T662, I2. A pausa batida é diurna. L-031. |
| DURACAO_PARCIALMENTE_NOTURNA + MINIMO + RECORTE_NOTURNO | 44/41/28 | 14–02, duração 60. E14 S23 E23h58 S02. | T662, I2. Deduzir 58 minutos noturnos de relógio. L-031. |
| PAUSA_EM_PARTE + PAUSA_NOMINAL | 16/26/24 | 07–19, pausa fixa 12–13. E12h50 S17. | Bruto250, desconto10, T240, I0. L-032 e O272. |
| PAUSA_EM_PARTE + PAUSA_NOMINAL + RECORTE_NOTURNO | 1/0/0 | 18–06, pausa fixa 22–23. E22h58 S06. | Bruto422, desconto2, T420, I0 e N−2. L-032 e O272. |
| MINIMO + UMA_PONTA | 3/12/9 | 07–19, pausa 12–13. E07 S12 S19, bordas reconhecidas e retorno sem validação. | T720, I60. Pergunta de intervalo permanece. CORTES:460 e L-033. |
| L084_COM_PAUSA + PAUSA_NOMINAL | 0/1/0 | 07–19, pausa 12–13. E14 S02. | T720, sem desconto nominal; conservar valoração da main conforme corte L-084. |
| L084_COM_PAUSA + PAUSA_NOMINAL + RECORTE_NOTURNO | 0/1/1 | 13–01, pausa 23–00. E17 S05. | T720, sem dedução nominal noturna; conservar resposta da main conforme corte L-084. |

Fontes do gabarito e dos números: `app/docs/LEIS.md:79-86,118`; `app/docs/CORTES.md:460,719`; `app/docs/BACKLOG.md:1754,2903`; `x_1_medida.txt:50-111`.

### Confronto com o código

**PAUSA_NOMINAL — troca correta.** O RED 2 contém precisamente o defeito estrutural: a main entrega T720/I60 e a troca entrega T660/I0. Os ramos contínuos da main somam o gozo reconhecido e indenizam o déficit, sem aplicar a pré-assinalação nesse caso. (`x_1_medida.txt:1`; `app/ponto/motor_calculo_v2.py:3068-3093,3530-3550`)

**PAUSA_NOMINAL com RECORTE_NOTURNO — troca correta quando a janela cadastrada determina a localização.** Retirar 60 minutos de relógio pode significar retirar 60 minutos legais ou 68,5714 minutos legais conforme a régua de hora noturna. Ambos os sinais aparecem na medida. (`app/docs/LEIS.md:85-86`; `app/ponto/motor_calculo_v2.py:1089-1125`; `x_1_medida.txt:58-59,78-79,100-101`)

**DURACAO_PARCIALMENTE_NOTURNA com PAUSA_NOMINAL — resposta financeira incompleta da troca.** Os deltas de −60 trabalhadas e −60 indenizadas são corretos para o B1 elegível. A localização temporal da pausa permanece desconhecida. No exemplo 19–07 sob CLT 12x36, há 420 minutos brutos noturnos e o líquido pode estar entre 360 e 420, dependendo do gozo. (`app/docs/LEIS.md:82,85`; `app/docs/CORTES.md:719`)

O script desconta a duração escalar e entrega segmentos vazios ao escritor. Este calcula o noturno com desconto apenas dos segmentos informados. Portanto a troca implicitamente conserva todos os minutos noturnos brutos. Esse é um defeito da troca como julgamento completo. O erro noturno efetivo de cada dia parcialmente noturno está [nao verificado]. (`app/ponto/motor_calculo_v2.py:1089-1125,2167-2181`; x₂, `decidir2` e `fabricar_continuo`)

Há contraprova determinável em jornada inteiramente noturna: E22 S05, duração cadastrada de 60 minutos. Pela pré-assinalação são 360 trabalhados e 360 noturnos de relógio. A mesma troca escalar produziria 360 trabalhados e 420 noturnos de relógio. A execução desse caso está [nao verificado]. (`app/docs/LEIS.md:82,85`; `app/ponto/motor_calculo_v2.py:1089-1125`)

**MINIMO, com suas quatro combinações — troca correta quanto à retirada da tolerância.** A main ainda zera o déficit de até dez minutos. A L-031 complemento manda indenizar o déficit exato. Assim, diferenças de 0,0077, 0,0361, 1,4859 ou 6,7465 minutos não são, por sua grandeza, defeitos da troca. (`app/docs/LEIS.md:80`; `app/ponto/motor_calculo_v2.py:3084-3085,3541-3542`; `x_1_medida.txt:50-63,70-83`)

A condição é que os instantes de gozo e o devido estejam corretos. A retirada da tolerância, isoladamente, altera a indenização e pode repercutir na HE pelo limite com suprimido. Alterações de trabalhadas ou noturno exigem conferir também os segmentos reconstruídos pela instrumentação. Sua causa individual está [nao verificado]. (`app/ponto/motor_calculo_v2.py:2018-2055,2087-2113`)

**PAUSA_EM_PARTE — troca correta quanto ao recorte.** A pausa descontável é a parte atingida pela janela efetiva. O caso observado de −2 trabalhadas, −2 minutos noturnos de relógio e −60 indenizados é compatível com essa regra. A identidade das batidas do caso real está [nao verificado]. (`app/docs/BACKLOG.md:1754`; `app/ponto/motor_calculo_v2.py:2098-2143`; `x_1_medida.txt:68-69`)

**UMA_PONTA — vale indenizar quando falta validação.** A pausa de três batidas não recebe automaticamente o tratamento B1 de ausência das duas pontas. O corte manda manter a indenização quando a resposta falta ou é recusada. A troca segue esse princípio. Os aumentos observados de 60 ou 72 minutos não permitem identificar o devido e o valor anterior de cada dia. (`app/docs/CORTES.md:460`; `app/docs/LEIS.md:80,83`; `x_1_medida.txt:66-67,86-87,108-109`)

**L084_COM_PAUSA — main correta pelo corte vigente.** O aval de 18/12 manda perguntar ao juiz único e conservar a main nesses dias. A divergência pausa × cadastro nessa classe foi encaminhada à ATA-X-TURNO-PAUSA, somente registrada. (`app/docs/BACKLOG.md:1930,2903`; `app/docs/LEIS.md:118`)

Existem três dias com a combinação L084 e PAUSA_NOMINAL que apresentam delta. O script acumula classes por dia e exclui L084 por chamada. É necessário verificar se a alteração ocorreu na chamada excluída ou em outra chamada atribuída àquele dia. A causa exata dos três deltas está [nao verificado]. Se houve dedução nominal no próprio caso L084 excluído pelo corte, o defeito pertence à troca. (`x_1_medida.txt:88-91,110-111`; x₂, `elegibilidade` e `classe_do_dia`)

## 3. ENTRADA-DE-OBRA

### Quanto afeta

| Competência | Colabs com delta F2 | Dias-colab com delta F2 | Colabs com delta mensal | Colabs com delta no exportador | Dias não lidos por fatia |
|---|---:|---:|---:|---:|---:|
| 10 | 438 | 3.637 | 427 | 424 | 660 |
| 11 | 473 | 4.002 | 458 | 454 | 186 |
| 12 | 465 | 3.284 | 452 | 449 | 0 |
| Total | 1.376 pares colab-comp | 10.923 | 1.337 pares | 1.327 pares | 846 |

Não houve delta em grade, exportada ou guardada na cobertura informada. A quantidade de pessoas únicas entre competências está [nao verificado]. (`x_1_medida.txt:32-47`)

### Fatia 2

- **Já faz?** Não integralmente. O RED 2 demonstra o erro da pré-assinalação. O próprio código demonstra a tolerância indevida da indenização. (`x_1_medida.txt:1`; `app/ponto/motor_calculo_v2.py:3084,3541`)
- **Quanto afeta?** Ultrapassa amplamente o limiar da ENTRADA-DE-OBRA. A quantidade exata de divergências estruturais corretas para cura ainda depende de retirar os efeitos indevidos ou pendentes da troca. (`CLAUDE.md:233-239`; `x_1_medida.txt:34,39,44`)
- **Cabe na origem?** Sim, no juiz de batida existente, utilizando o leitor cadastral existente. Uma validação de cadastro não corrige a valoração incorreta de um cadastro válido. (`app/core/juizes.py:1214-1221`; `app/ponto/juiz_batida.py:136-188,225`; `app/docs/CORTES.md:767`)

**Destino: continua como fatia da INTERVALO-PRE-ASSINALADO-CONTRATO.** Cadastro inválido e batida problemática seguem para os respectivos donos pela L-099. A validação de intervalo abaixo do piso e a lista ao DP já possuem obra pousada. (`app/docs/LEIS.md:124`; `app/docs/BACKLOG.md:2903,2948`)

### Fatia 3

**Suspender construção e completar a medida.**

O resultado é zero em 58.367 dos 59.213 dias-colab. Restam 846 dias sem comparação, pertencentes a 28 pares colaborador-competência. O RED 3 demonstra que existe cenário em que a main erra a L-131. A incidência desse cenário nos 846 dias e as saídas `SEM_JULGAMENTO_COMPLETO` estão [nao verificado]. (`x_1_medida.txt:2,32-47`; `app/docs/LEIS.md:154`)

Se a cobertura restante confirmar zero e as pendências forem resolvidas, a fatia encerra sem pouso pela ENTRADA-DE-OBRA. Há precedente explícito desse tratamento para a dobra legada do Partido. (`CLAUDE.md:233-239`; `app/docs/BACKLOG.md:3342`)

## 4. FALHA_CONTROLE

**Há um acesso concretamente vulnerável no script. A atribuição dos 28 AttributeError a esse acesso permanece [nao verificado].**

O `FIM` informa cobertura integral do censo da fatia 4. No script, esse censo é publicado depois da execução A e antes da execução A0. Logo, os 28 pares chegaram à publicação posterior à passagem pela main. A0 já executa a instrumentação, embora com as trocas desativadas. (`x_1_medida.txt:47`; x₂, `executar`, `publicar_censo4` e laço principal) [nao verificado]

O caminho vulnerável é este:

1. O juiz pode devolver `acesa=True` com `instante_luz=None`, pois o estado da lâmpada e o instante são derivados separadamente. (`app/ponto/marcos.py:20-29`; `app/ponto/juiz_batida.py:89-122`)
2. A main exige a existência dos instantes antes de reconhecer a pausa. (`app/ponto/juiz_batida.py:385-395`)
3. O script `evidencia_fixa_pela_ata`, quando ambas as lâmpadas estão acesas, chama `instante_real` sem essa guarda. Esta chama `ao_minuto`, que executa:

   ```python
   m.localizar(instante).replace(second=0, microsecond=0)
   ```

4. `localizar(None)` devolve `None`. O acesso a `.replace` então levanta `AttributeError`. (`app/ponto/motor_calculo_v2.py:73-79`)

Esse caminho é um defeito possível da instrumentação. O anexo contém informação insuficiente para atribuir uma falha da porta real de produção aos 28 casos. [nao verificado]

A menor alteração no script para recuperar a pilha, sem mensagens de exceção, identificadores de colaboradores ou valores locais, é acrescentar ao `except` que publica `FALHA_CONTROLE`:

```python
import traceback

for frame, linha in traceback.walk_tb(exc.__traceback__):
    print(f"{frame.f_code.co_filename}:{linha}")
```

A pilha inteira é importante porque os métodos fabricados pelo script reutilizam o nome do arquivo original e deslocam linhas pelo enxerto. A execução dessa alteração e o sítio efetivo das 28 falhas estão [nao verificado].

## 5. Aval para tocar o motor

| Cura | Exige alteração em `motor_calculo_v2.py`? | Aval |
|---|---|---|
| Diagnosticar o AttributeError da sonda | Não | Alteração no instrumento x₂. |
| Corrigir a localização financeira da pausa no contrato | Sim, na migração do leitor | CORTES:767 autoriza decisão no juiz e leitura pelo motor em um único sítio. |
| Retirar a derivação financeira própria dos ramos contínuos | Sim | CORTES:767 autoriza essa refatoração no contrato novo. |
| Aplicar diretamente os enxertos de x₂ | Sim | Falta aval para esse desenho. |
| Escolher resposta para as três lacunas de lei | Pode exigir alteração | Falta primeiro a resposta do Ronald e depois o enquadramento da mudança. |

O corte vigente é **INTERVALO-REFATORA-NO-JUIZ-1812-1615**, que encerra c73 como medida, exige mapa e contrato novo, coloca a decisão em `periodos_do_dia` e determina que o motor leia a resposta em um único sítio. (`app/docs/CORTES.md:767`)

O aval anterior da INTERVALO-V2 também está registrado, com escopo literal da pré-assinalação. Qualquer mudança adicional no motor exige aval explícito do Ronald, conforme a zona inviolável e a PARADA 2. (`app/docs/BACKLOG.md:2903`; `CLAUDE.md:119,189-192`)

**Conclusão:** a próxima etapa autorizada é completar o diagnóstico e a medida, incorporando os casos pela regra ao contrato novo do juiz existente. O corte de refatoração já existe. As três lacunas financeiras permanecem abertas. (`app/docs/CORTES.md:767`; `CLAUDE.md:193-204`)

Nenhum arquivo foi criado, editado ou apagado.

## 18/12 20:47 · sessao b1efde71317f · PISTA-PESO · verificador · origem=Code

RESUMO: verde | proximo: construir pouso A | onde: x_3_brief.md:4 [nao verificado]

**A. Conferência.** Os fundamentos conferem.

- Servidor com padrão 8, executor com duas vagas fixas e sem controle da soma dos pesos. `x_4_servidor.sh:15-26`, `x_5_roda.sh:25-37`.
- Certificação em parallel 8 preservada. `bin/suite.sh:201-204`, `app/docs/PROMPTS.md:2835`.
- O estado percorre todo `runs`, com dois processos por entrada terminada ou rodando e um por entrada na fila. `x_4_servidor.sh:34-40`.
- Os cinco simuladores de ping e o mutante da divisão conferem. `bin/tests/test_suite_pista_c16.sh:89,365`, `bin/tests/test_suite_pouso_na_pista.sh:133`, `bin/tests/test_suite_rota_pista.sh:59,477`, `bin/tests/test_acorda.sh:386`.

**B. Escopo.** A divisão em entregas preserva os dois avais. A FIFO estrita aperfeiçoa a ordem pretendida pelo executor atual. A retenção está expressamente autorizada pelo segundo aval. As correções finais de instalação e desligamento conferem com o contrato das 20:44. `x_5_roda.sh:10-23`, `x_7_os_dois_avais.txt:1-2`, `x_8_contrato_e_corte.txt:13`, `x_2_texto_da_sessao.md:23`.

**C. Leis.** Nenhuma oposição identificada. O desenho atende à origem, ao escopo literal, ao RED e ao rito pétreo. Os dois selos fechados cabem ao Codex no pouso B, com opus final e APROVA-DIFF. `CLAUDE.md:11-33,293-307`, `bin/codex_pergunta.sh:338-359`.

**D. Pronto.** Verificável pelos REDs e mutantes do selo de admissão, certificação, hashes instalados, teste dos painéis indisponíveis e medição das quatro grandezas por pista durante duas horas antes e depois. O fechamento exige efeito real registrado no RELATO. `x_3_brief.md:34-57`, `x_1_aval.txt:1`, `.claude/skills/raias-e-pouso/SKILL.md:68-73`.

**[nao verificado]** Núcleos, carga, CPU, memória, swap, simultaneidade das suítes, tempos observados, falha efetiva do NOC, 5566 entradas, 1,7 GB, tamanhos e igualdade dos scripts instalados. Tampouco está comprovada a conclusão das medições. Isso permite construir, mas impede declarar a obra concluída.

perguntas de lei: 0

## 18/12 20:46 · sessao 2f61c9bda575 · PISTA-PESO · verificador · origem=Code

RESUMO: verde | proximo: construir pouso A | onde: bin/suite.sh:514

**A. Conferência**

- O estado percorre todo `runs`, com dois processos por job terminado ou em voo e um por job na fila. A retenção está autorizada. `x_4_servidor.sh:34-40`.
- O executor usa duas vagas por padrão, independentemente do peso. O servidor adota parallel 8 quando omitido. `x_5_roda.sh:25-35`, `x_4_servidor.sh:15-27`.
- Os cinco simuladores do ping antigo conferem, inclusive a classificação dos dois selos pétreos. `bin/codex_pergunta.sh:345-358`, `bin/tests/test_suite_pista_c16.sh:89`, `bin/tests/test_suite_pouso_na_pista.sh:133`, `bin/tests/test_suite_rota_pista.sh:59,477`, `bin/tests/test_acorda.sh:386`.
- A referência original `RELATO:3` foi atualizada para `app/docs/RELATO.md:5` no anexo x_8.
- Horários, tamanhos 2632/3461 bytes, identidade das cópias, 5566 entradas, 1,7 GB e todas as medições de carga, memória, CPU, duração e NOC [nao verificado]. Isso não altera a decisão de construir.

**B. Escopo**

As entregas separadas preservam os dois avais. A admissão fica no servidor, o cliente atual aceita a gramática ampliada e a correção da rota fica devida no pouso B, assim como os painéis em entrega própria. A ordem de instalação e reversão coincide com o contrato das 20:44 fornecido em x_8. `bin/suite.sh:501-516`, `x_2_texto_da_sessao.md:23`, `x_3_brief.md:20-31`.

**C. Lei**

Nenhuma oposição encontrada. O corte está registrado em `app/docs/LEIS.md:557`. A divisão técnica cabe na PARADA 5. Concorrência exige revisão e mutantes. Os selos fechados do pouso B exigem construção pelo Codex, opus final e APROVA-DIFF. `CLAUDE.md:171-179,293-307`, `.claude/skills/paradas-e-avais/SKILL.md:40-46`.

O cancela permanece limitado à volta superada da mesma obra, com registro no RELATO. `app/docs/RELATO-ARQUIVO.md:45752`.

**D. Pronto**

- Pouso A: selo adversarial, RED, mutantes, inteira certificada e hashes instalados conferidos. `x_3_brief.md:20-31`, `CLAUDE.md:22-37`. [nao verificado]
- Obra completa: pousos A e B, painéis entregues, quatro medidas por pista durante 2 h antes e 2 h depois, registradas no RELATO. `app/docs/CORTES.md:780` (anexo x_8).

Resultados das provas e medições completas [nao verificado].

perguntas de lei: 0

## 18/12 20:45 · sessao b52c7157bd09 · - · - · origem=Ronald (tmux)

**FALHA_CONTROLE.** O acesso concreto vulnerável é `m.localizar(instante).replace(...)`, na função `ao_minuto` do script x₂. Uma lâmpada pode ter `acesa=True` e `instante_luz=None`, pois esses campos são derivados independentemente. A main verifica a existência dos instantes ao reconhecer a pausa, mas o script chama `instante_real` sem essa guarda quando ambas as lâmpadas estão acesas. Como `localizar(None)` devolve `None`, o acesso a `.replace` levanta `AttributeError`. A ocorrência desse caminho nos 28 casos permanece [nao verificado]. (`app/ponto/marcos.py:20-29`; `app/ponto/juiz_batida.py:89-122`, `385-395`; `app/ponto/motor_calculo_v2.py:73-79`)

O censo da fatia 4 cobriu todo o universo informado em x₁, indicando que a passagem A chegou à publicação do censo. A0 já executa os métodos instrumentados com a troca desativada. O sítio exato e a fase exata da falha permanecem [nao verificado].

A apuração ocorre antes do bloco que encapsula exceções em `RuntimeError`, permitindo que um `AttributeError` da instrumentação escape diretamente. (`app/ponto/services/fechamento.py:413-418`, `991-994`, `1099`, `1573-1576`)

Mudança mínima no `except` de `FALHA_CONTROLE` do script x₂, sem imprimir mensagens de exceção, valores ou variáveis locais:

```python
import traceback

# Dentro do except existente
for frame, linha in traceback.walk_tb(exc.__traceback__):
    print(f"{frame.f_code.co_filename}:{linha}")
```

A pilha inteira permite identificar tanto o acesso defeituoso quanto seu chamador. A execução desse diagnóstico permanece [nao verificado].

## 18/12 20:44 · sessao 84fa8e06836c · - · - · origem=Ronald (tmux)

**Fatia 2 tem defeitos comprováveis da main e uma limitação financeira da troca.** A regra da pausa real batida a menor elimina a tolerância de dez minutos, inclusive para déficits fracionários. A main ainda aplica essa tolerância. (`app/docs/LEIS.md:80`; `app/ponto/motor_calculo_v2.py:3084,3541`)

A pausa pré-assinalada exclusivamente por duração pode reduzir 60 minutos trabalhados e eliminar 60 minutos indenizados em um dia que exige intervalo. Em jornada parcialmente noturna, os minutos de incidência do adicional permanecem indeterminados sem posição temporal da pausa. A troca deixa os segmentos vazios e o escritor conserva o noturno bruto. (`app/docs/CORTES.md:719`; `app/docs/LEIS.md:82,85-86`; `app/ponto/motor_calculo_v2.py:1089-1125`; anexo x₂, `decidir2`)

Em dia L-084, o corte manda conservar a resposta da main e encaminhar a divergência cadastral. Os três dias classificados simultaneamente L084 e PAUSA_NOMINAL com delta exigem revisão da classificação/exclusão da sonda. O acesso por chamada e a agregação por dia impedem identificar a origem exata desses deltas pelo anexo. (`app/docs/BACKLOG.md:2903,1930`; `app/docs/PROMPTS.md:3996`; anexo x₁)

Os doze casos representativos e suas respectivas respostas foram encaminhados ao agente principal. Os cadastros e batidas exatos dos colaboradores medidos permanecem [nao verificado].

## 18/12 20:44 · sessao e1e2d87a3acf · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: certificar os REDs e mutantes pelo Code e obter aval para a cura financeira | onde: app/ponto/motor_calculo_v2.py:2663

## 1. Construção

- `parear_turnos` registra o candidato autorizado dentro do ramo `_separa` e executa integralmente a separação, inclusive o `continue`. Preserva o predicado de elegibilidade e seus limites. (`app/ponto/turnos.py:1439-1471`, `1243-1252`)
- O fecho normal da saída volta a ter um único caminho após a guarda do marco degenerado. (`app/ponto/turnos.py:1501-1508`)
- Após O68b e O95, a fronteira exige uso exclusivo das identidades e sobrevivência das duas pontas nas formas aberta e órfã. (`app/ponto/turnos.py:1515-1537`)
- **Declaração exclusiva:** o candidato materializado recebe `PAR_FECHADO_COM_AVISO` e executa `continue`. O descartado recebe `PAR_SEPARADO_PELO_TETO` quando os fatos civis justificavam a declaração da main. O escritor existente permanece como autoridade. (`app/ponto/turnos.py:1461-1466`, `1538-1542`, `176-180`)
- `pares_separados_pelo_teto` continua determinando a sobrevivência da ocorrência C9. O68b e O95 podem consumir a ponta e, assim, retirar a ocorrência da lista. (`app/ponto/turnos.py:188-219`)

### Propriedade do caminho separado

Para uma entrada sem candidato da classe autorizada, `pendentes` permanece vazio. Cada separação conserva a declaração, os dois turnos, a limpeza do estado e o `continue` do caminho original. Os demais fechos seguem pelas guardas existentes. A fronteira final não tem candidato a materializar. Essa é a demonstração estrutural da propriedade solicitada. (`app/ponto/turnos.py:1448-1471`, `1482-1508`, `1515-1545`)

Certificação por execução [nao verificado].

## 2. REDs e controles

As previsões abaixo decorrem da leitura da BASE e do redesenho. A execução dos REDs está [nao verificado].

| Caso | Resposta exigida e motivo do RED |
|---|---|
| Pausa deslocada, última S 22:30 | 840 min com aviso em D e 720 em D+1. Na BASE, a exceção alcança a absorção e o vão subsequente chega a 1.590 min. `app/ponto/tests/test_teto_vira_aviso.py:516-537` |
| N8, última S 12:00 | 840 min com aviso e 90 em D+1. A expectativa anterior de fusão foi invertida pela decisão do LAÇO. O teste também exige uma única chamada ao escritor. `app/ponto/tests/test_teto_vira_aviso.py:230-251` |
| Diurno seguinte, sem marcos, marcos iguais e D+2 | 870 min em D e 180 no dia do segundo par. Preservada a cobrança do pareador e acrescentada a cobrança do dia financeiro. `app/ponto/tests/test_teto_vira_aviso.py:471-514` |
| O95 | Conserva o fecho de 450 min e a ausência de C9. O RED adicional cobra o carimbo de separado correspondente ao julgamento civil. `app/ponto/tests/test_teto_vira_aviso.py:253-265` |
| O68b | Conserva o fecho de 930 min na véspera e a ausência de C9. O RED adicional cobra o carimbo civil de separado. `app/ponto/tests/test_teto_vira_aviso.py:267-279` |
| PK repetido em E ou S | Conserva as pontas separadas e exige a declaração C9 que faltava na BASE. `app/ponto/tests/test_teto_vira_aviso.py:281-300` |
| N7, V1 e V2 | Controles preservados de recuperação, pertença e C9. `app/ponto/tests/test_teto_vira_aviso.py:131-197` |
| Limites 732/733, 1.560/1.561 e previsto de 23 h | Expectativas existentes preservadas. `app/ponto/tests/test_teto_vira_aviso.py:105-129` |
| Onze pares, três domingos e dobra | Expectativas existentes preservadas. `app/ponto/tests/test_teto_vira_aviso.py:22-75`, `445-449`, `588-595` |

## 3. Mutantes

Aplicar cada bloco independentemente sobre a construção entregue. Diffs gerados com três linhas de contexto e sintaxe Python conferida. Aplicação por `git apply` e morte dos mutantes [nao verificado].

### M1 — A exceção volta a alcançar a pausa deslocada

Mordida esperada em N8 e `test_pausa_deslocada_preserva_par_diurno_pela_porta`. A absorção volta a consumir as pontas do segundo par. (`app/ponto/tests/test_teto_vira_aviso.py:243-251`, `531-537`)

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1446,22 +1446,16 @@
                 from escala.servico_jornada import turno_cruza_meia_noite
                 _vespera_fecho = _vespera(cur)
                 _separa = _vao_fecho > _teto_fecho
-                if _separa:
-                    _aviso_pendente = False
-                    if _vao_fecho <= ENVELOPE_FECHO_SEGUNDOS:
-                        _dia_fecho = _data_do_turno(cur["entrada"], _vespera_fecho, b, cont_max_s)
-                        _m_jornada = (marcos_por_dia or {}).get(_dia_fecho)
-                        _teto_jornada, _do_dia_jornada = _teto_do_fecho(_m_jornada, cur["entrada"], b)
-                        _aviso_pendente = (_do_dia_jornada
-                                           and _vao_fecho > _teto_jornada
-                                           and turno_cruza_meia_noite(*_m_jornada[:2]))
-                    if _aviso_pendente:
-                        # Guarda tambem os fatos da separacao civil, caso as pontas
-                        # sejam consumidas pelos pos-passes. So uma situacao sera declarada.
-                        separado = (_m_fecho, _teto_fecho) if _excesso_do_dia else None
-                        pendentes.append((cur["entrada"], b, _dia_fecho, _m_jornada,
-                                          _teto_jornada, _vao_fecho, separado))
-                    elif _excesso_do_dia:
+                _aviso_pendente = False
+                if _separa and _vao_fecho <= ENVELOPE_FECHO_SEGUNDOS:
+                    _dia_fecho = _data_do_turno(cur["entrada"], _vespera_fecho, b, cont_max_s)
+                    _m_jornada = (marcos_por_dia or {}).get(_dia_fecho)
+                    _teto_jornada, _do_dia_jornada = _teto_do_fecho(_m_jornada, cur["entrada"], b)
+                    _aviso_pendente = (_do_dia_jornada
+                                       and _vao_fecho > _teto_jornada
+                                       and turno_cruza_meia_noite(*_m_jornada[:2]))
+                if _separa and not _aviso_pendente:
+                    if _excesso_do_dia:
                         _declara_excesso_do_teto(cur["entrada"], b, _m_fecho, _teto_fecho,
                                                 _vao_fecho, PAR_SEPARADO_PELO_TETO)
                     turnos.append(_mk(cur, None, _vespera(cur), cont_max_s))
@@ -1502,8 +1496,15 @@
                     _declara_degenerado(cur["entrada"], b)
                     turnos.append(_mk({"entrada": None, "batidas": [b]}, b, _vespera(None, b), cont_max_s))
                     continue
-                cur["batidas"].append(b)
-                turnos.append(_mk(cur, b, _vespera_fecho, cont_max_s))
+                if _aviso_pendente:
+                    separado = (_m_fecho, _teto_fecho) if _excesso_do_dia else None
+                    pendentes.append((cur["entrada"], b, _dia_fecho, _m_jornada,
+                                      _teto_jornada, _vao_fecho, separado))
+                    turnos.append(_mk(cur, None, _vespera_fecho, cont_max_s))
+                    turnos.append(_mk({"entrada": None, "batidas": [b]}, b, _vespera(None, b), cont_max_s))
+                else:
+                    cur["batidas"].append(b)
+                    turnos.append(_mk(cur, b, _vespera_fecho, cont_max_s))
                 cur = None
                 _ult_iv_s = None
             else:
```

### M2 — Fronteira sem conferir as pontas livres

Mordida esperada nos controles O95, O68b e PK repetido. O mutante reutiliza uma ponta consumida ou compartilhada. (`app/ponto/tests/test_teto_vira_aviso.py:262-300`)

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1524,19 +1524,15 @@
                 usos_e.append(i)
             if chave_s in chaves:
                 usos_s.append(i)
-        if len(usos_e) == 1 and len(usos_s) == 1:
+        if usos_e and usos_s:
             i, j = usos_e[0], usos_s[0]
             aberto, orfa = turnos[i], turnos[j]
-            if (aberto.aberto and aberto.entrada is not None and aberto.saida is None
-                    and _identidade_batida(aberto.entrada) == chave_e
-                    and orfa.entrada is None and orfa.saida is not None
-                    and _identidade_batida(orfa.saida) == chave_s):
-                turnos[i] = aberto._replace(data_turno=dia, saida=orfa.saida, aberto=False,
-                                           batidas=aberto.batidas + orfa.batidas,
-                                           cross_meianoite=data_local(orfa.saida.timestamp) != dia)
-                del turnos[j]
-                _declara_excesso_do_teto(aberto.entrada, orfa.saida, marcos, teto_s, vao_s, PAR_FECHADO_COM_AVISO)
-                continue
+            turnos[i] = aberto._replace(data_turno=dia, saida=orfa.saida, aberto=False,
+                                       batidas=aberto.batidas + orfa.batidas,
+                                       cross_meianoite=data_local(orfa.saida.timestamp) != dia)
+            del turnos[j]
+            _declara_excesso_do_teto(aberto.entrada, orfa.saida, marcos, teto_s, vao_s, PAR_FECHADO_COM_AVISO)
+            continue
         if separado is not None:
             marcos_civis, teto_civil = separado
             _declara_excesso_do_teto(entrada, saida, marcos_civis, teto_civil, vao_s, PAR_SEPARADO_PELO_TETO)
```

### M3 — Declaração dupla

Mordida esperada em N8, precisamente em `assert_called_once_with`. Mesmo que a guarda do escritor impeça a segunda gravação, o teste detecta a segunda chamada. (`app/ponto/tests/test_teto_vira_aviso.py:240-251`, `app/ponto/turnos.py:176-180`)

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1536,7 +1536,6 @@
                                            cross_meianoite=data_local(orfa.saida.timestamp) != dia)
                 del turnos[j]
                 _declara_excesso_do_teto(aberto.entrada, orfa.saida, marcos, teto_s, vao_s, PAR_FECHADO_COM_AVISO)
-                continue
         if separado is not None:
             marcos_civis, teto_civil = separado
             _declara_excesso_do_teto(entrada, saida, marcos_civis, teto_civil, vao_s, PAR_SEPARADO_PELO_TETO)
```

## 4. Vermelhos esperados no motor

### Bloqueio 2 — Herança de seis horas

`test_x2_pertenca_dos_pares_seguintes_pela_porta`, na conferência financeira de `app/ponto/tests/test_teto_vira_aviso.py:505-514`.

| Subcaso | Dia exigido | Dia previsto pelo código atual |
|---|---|---|
| Diurno seguinte | D+1 | D |
| Sem marcos | D+1 | D |
| Marcos iguais | D+1 | D |
| D+2 — controle | D+2 | D+2 |

A causa é a herança após a saída do primeiro par fechado. (`app/ponto/motor_calculo_v2.py:2663-2693`, `2707`)

### Bloqueio 3 — HE sem decisão

Cada teste cobra zero HE automática na fixture de dia comum. Os números dos contraexemplos permanecem registrados nos comentários e abaixo. [nao verificado]

| Teste | HE50/HE100 esperadas pela regra | HE50/HE100 previstas pelo código atual | [nao verificado]
|---|---:|---:|
| `test_n9_janela_desligada_contraexemplo_do_diff` (`app/ponto/tests/test_teto_vira_aviso.py:643-654`) | 0/0 | 120/168 |
| `test_n9_janela_sem_vigencia_contraexemplo_do_diff`, desde `None` (`app/ponto/tests/test_teto_vira_aviso.py:656-666`) | 0/0 | 120/168 |
| Mesmo teste, desde dia posterior (`app/ponto/tests/test_teto_vira_aviso.py:656-666`) | 0/0 | 120/168 |
| `test_n9_saida_desligada_contraexemplo_do_diff` (`app/ponto/tests/test_teto_vira_aviso.py:668-675`) | 0/0 | 48/0 |
| `test_n9_janela_integral_afastada_pela_l084` (`app/ponto/tests/test_teto_vira_aviso.py:677-707`) | 0/0 | 120/708 |

A derivação decorre das guardas da janela e do cálculo de excedente. (`app/ponto/motor_calculo_v2.py:1562-1567`, `1743-1758`, `1928-1948`, `3147-3162`)

A dobra devida mantém seu controle de 432 min. (`app/ponto/tests/test_teto_vira_aviso.py:588-595`)

Execução individual dos vermelhos esperados [nao verificado].

## 5. Motor — trecho conferido em leitura

`app/ponto/motor_calculo_v2.py:2663-2693`, com miolo da decisão de virada omitido.

```python
data_jornada = _dia_turno_juiz.get(entrada_local, entrada_local.date())
_na_virada = False
if _prev_fim is not None and _prev_dj is not None:
    _gap_h = (entrada_local - _prev_fim).total_seconds() / 3600
    if 0 <= _gap_h <= 6:
        cobertura = (
            data_jornada == entrada_local.date() > _prev_dj
            and _prev_fim.date() == _prev_dj
            and (_prev_fim, _prev_dj) in fechamentos_do_partido
            and pares_da_fatia.get(_par) == data_jornada
        )
        ...
        if dia_da_virada is not None:
            data_jornada = dia_da_virada
        elif not cobertura:
            data_jornada = _prev_dj
_prev_dj = data_jornada
```

A atribuição de `_prev_fim` em `app/ponto/motor_calculo_v2.py:2707` habilita a herança após um fecho. O dia resultante é publicado em `dia_da_jornada` na linha 2744.

## 6. LEI-AKITA e conferência

- Origem e juiz único: `app/ponto/turnos.py:1448-1471`.
- Testemunha de produção: `app/ponto/turnos.py:1983-1998`.
- Escritor: `app/ponto/turnos.py:176-180`.
- Leitores do censo: `_vespera`, pausa deslocada, adaptador, motor e C9. (`app/ponto/turnos.py:1289-1292`, `1482-1495`, `app/ponto/adaptador_motor.py:71-86`, `app/ponto/motor_calculo_v2.py:2663-2693`, `app/ponto/services/teto_na_lista.py:61-94`)

Arquivos entregues: `app/ponto/turnos.py` e `app/ponto/tests/test_teto_vira_aviso.py`. Ambos passaram pela análise sintática com `ast.parse`, sem Django.

Identidade Git da BASE, REDs executados, mutantes executados, suíte inteira, DIFF financeiro de frota e certificação pelo Code e opus [nao verificado]. [nao verificado]

## 18/12 20:44 · sessao d0a09ab0558e · - · - · origem=Ronald (tmux)

**Perguntas de lei**

1. **Fatia 4 — pendente.** L-031 e complemento determinam o déficit indenizável, L-032 determina o desconto, L-131 atribui o déficit após o último vão reconhecido, L-115 reconhece saída posicional, L-097 separa trabalhado e HE e L-095 determina lavratura única. Nenhuma determina como conciliar o déficit de um par creditado em jornada aberta com indenização anterior ou com uma pausa interna a um par anteriormente pago. O código reconhece expressamente esse conflito. (`app/docs/LEIS.md:79-82,115,117,154,158`; `app/ponto/motor_calculo_v2.py:2813-2825,2836-2857`)

2. **Fatia 2 — pendente quanto à distribuição escalar.** L-032 e CORTES:719 respondem quanto descontar da duração integral, inclusive a exceção até quatro horas. L-097 determina a composição da base HE, mas nem ela nem a L-031 localizam uma pausa cadastrada exclusivamente por duração. L-035/L-036 determinam a régua noturna, sem localizar o intervalo. O valor da dedução pertencente à base HE permanece indeterminado quando há cauda. (`app/docs/LEIS.md:79-82,85-86,117`; `app/docs/CORTES.md:719`)

3. **Fatia 3 — parcialmente respondida.** L-131 estabelece o destinatário após o último vão reconhecido, inclusive o caso de três períodos com indenização 0/0/30. A lacuna específica permanece quando o último gozo está **dentro** de um período fundido, pois inexiste período separado após o vão. L-031 define o montante e L-032 determina descontar a pausa, sem individualizar esse destinatário. (`app/docs/LEIS.md:80,82,154`; `app/docs/BACKLOG.md:2903`)

**Autorização do motor.** CORTES:767 autoriza o desenho da refatoração da INTERVALO, com decisão no juiz existente, leitura pelo motor em um único sítio e ausência de derivação própria. Determina que c73 termine exclusivamente como medida. Seu escopo não cobre pousar as trocas do instrumento, resolver lacunas financeiras por escolha do construtor ou corrigir falha alheia à obra. Qualquer alteração adicional no motor exige aval explícito. (`CLAUDE.md:119,189-192`; `app/docs/CORTES.md:767`)

**L-084.** O BACKLOG registra que nesses dias vale a main. A classe pausa × cadastro foi destinada à ATA-X-TURNO-PAUSA, somente registrada e sem construtor. (`app/docs/BACKLOG.md:1930,2903`)

## 18/12 20:42 · sessao 8b94cce78735 · PISTA-PESO · leitura · origem=Code

RESUMO: bloqueia 3 | proximo: reduzir | onde: x_5_brief.md:23

## 1. Decisão pela lei viva

**DECIDIDO PELA LEI — PRINCIPIO, MENOS-E-MAIS: reduzir o escopo técnico, cumprindo integralmente os dois avais.** (CLAUDE.md:158-180, x_9_avais.txt:1-2)

- **PISTA-PESO-SCRIPTS:** o mesmo `onde:` aparece nas duas rodadas, com duas divergências técnicas na primeira e dois bloqueios na segunda. A leitura está justificada pelo LAÇO. (x_3_scripts_7a.md:14-17, x_4_scripts_8a.md:14-17, CLAUDE.md:212-219)
- **PISTA-PESO:** o `onde:` mudou entre as conferências. A condição automática do LAÇO por repetição de arquivo não se configura. (x_1_peso_7a.md:1, x_2_peso_8a.md:1, CLAUDE.md:212-219)

A decisão anterior de conservar ambas as pistas fechadas até publicar o cliente criou uma dependência circular. Essa exigência pode sair. (x_6_laco_anterior.md:15, x_5_brief.md:23, bin/suite.sh:815-819)

Quanto afeta, em colaboradores e minutos por competência, conforme LACO-MEDE-IMPACTO: [nao verificado]. O aval desta obra estabelece medidas operacionais próprias, por pista. (app/docs/CORTES.md:717, x_9_avais.txt:1)

## 2. O que os avais exigem

| Obrigação literal | Fonte |
|---|---|
| Admissão por peso nas duas pistas, preservando a certificação em parallel 8. | x_9_avais.txt:1 |
| NOC e vercodex consultando as pistas em paralelo, com prazo individual e indicação de "sem resposta". | x_9_avais.txt:1 |
| Servidor e executor provenientes do repositório versionado. | x_9_avais.txt:1 |
| Quatro medidas por pista, 2 h antes e depois, registradas no RELATO. | x_9_avais.txt:1 |
| Retenção do histórico, condicionada à varredura integral pelo `estado`. | x_9_avais.txt:2 |

A condição da retenção está satisfeita. O `estado` percorre todos os diretórios antes de selecionar os oito últimos terminados. (x_7_servidor.sh:34-40)

A entrega dos painéis continua devida. Pode ter pouso próprio. Sua conclusão está [nao verificado]. (x_9_avais.txt:1, x_5_brief.md:4) [nao verificado]

### Acrescentado ao brief

| Acréscimo | Decisão pela redução |
|---|---|
| FIFO estrita, contador persistente, precedência do legado, prazo de 60 s para pasta sem PID. | Preservar a ordem da fila. Retirar a implementação prescrita e o prazo arbitrário. (x_5_brief.md:21, x_8_roda.sh:11-23) |
| Reserva atômica, recuperação de dono morto e tratamento de Docker inconclusivo. | Preservar as garantias. Deixar o mecanismo ao construtor. (x_5_brief.md:22, x_8_roda.sh:25-34,54-65) |
| Fechamento simultâneo das duas pistas até o deploy do cliente. | Retirar. A compatibilidade permite instalação independente. (x_5_brief.md:23, bin/suite.sh:501-516) |
| Retenção de 200 terminados e regra especial para a idade dos cancelados. | Manter 200 como limite técnico e simplificar o tratamento dos cancelados. (x_5_brief.md:24) |
| SHA256 no próprio ping. | Pode sair. Conferir os hashes na instalação satisfaz o versionamento sem exigir cálculo por consulta. (x_5_brief.md:26, x_9_avais.txt:1) |
| Fórmula específica de estimativa, múltiplos de 8 e milésimos. | Retirar a fórmula prescrita. Preservar a estimativa ponderada, a escolha de rota e a precisão do limite existente. (x_5_brief.md:27, bin/tests/test_suite_pista_c16.sh:224-233,365-366) |
| Obra opcional no verbo `cancela`, `SSH_CONNECTION` obrigatório e formato detalhado do log. | Retirar essas prescrições. Preservar a autoria, o registro da sessão e a trilha exigida pelo contrato. (x_5_brief.md:31, app/docs/RELATO-ARQUIVO.md:45752) |
| ID gerado pelo próximo segundo livre. | Preservar formato e unicidade. Deixar a geração ao construtor. (x_5_brief.md:29, x_7_servidor.sh:24-27, bin/suite.sh:670-674) |

O contrato do `cancela` é anterior aos dois avais e continua obrigatório. O servidor atual devolve 64 para ID desconhecido, publica `rc` antes da limpeza e nunca executa a limpeza do banco prevista no contrato. É bug provado no caminho da obra. (app/docs/RELATO-ARQUIVO.md:45752, x_7_servidor.sh:47-54, CLAUDE.md:23-25)

A cronologia precisa de todos os acréscimos, volta por volta, está [nao verificado].

## 3. Compatibilidade e ordem dos pousos

| Cliente | Servidor | Compatibilidade |
|---|---|---|
| Atual | Atual | Contrato existente. (bin/suite.sh:501-516, x_7_servidor.sh:10-40) |
| Atual | Novo | Compatível pelo formato especificado no brief. A expressão do ping aceita campos adicionais antes da data e o estado preserva sua gramática. (bin/suite.sh:502-516, x_5_brief.md:26,59) |
| Novo | Atual | Inelegível pelo desenho do brief, pois faltam os campos de peso. (x_7_servidor.sh:10, x_5_brief.md:27) |
| Novo | Novo | Contrato previsto. Implementação e execução [nao verificado]. (x_5_brief.md:26-27) |

A compatibilidade do cliente atual com o servidor novo basta para ordenar os pousos. Durante esse intervalo, o cliente ainda estima pelas duas vagas antigas, mas o servidor novo decide efetivamente a admissão pelo peso. (bin/suite.sh:514-547, x_5_brief.md:20)

### Ordem mínima

1. **Pouso A:** versionar servidor, executor e seus selos. Certificar com o `suite.sh` atual da própria cópia, contra as pistas atuais. (CLAUDE.md:171-174, bin/suite.sh:815-819)
2. Fechar efetivamente uma pista, drenar seus processos e jobs antigos, instalar o par novo, conferir e reabrir. Repetir na outra. (x_7_servidor.sh:25-27, x_5_brief.md:23)
3. **Pouso B:** alterar o cliente e seus selos. Agora a própria cópia pode certificar contra as pistas novas e abertas. (bin/suite.sh:792-798,815-819, x_5_brief.md:27)
4. Entregar os painéis em pouso independente, completando o aval. (x_9_avais.txt:1) [nao verificado]

**Uma pista por vez é possível.** A exclusão entre executores antigos e novos precisa valer dentro de cada pista, onde eles compartilham `runs`, worktrees e containers. O cliente atual também tenta a outra pista elegível quando recebe recusa sem ID. (x_8_roda.sh:5-9,48-65, bin/suite.sh:637-656)

Se a exigência de exclusão for simultânea entre as duas máquinas, é necessário drenar ambas antes de reabrir a primeira. O aval define a capacidade individual de cada pista. (x_9_avais.txt:1)

Na volta, a ordem é inversa. Certificar e publicar primeiro a reversão do cliente, ainda com servidores novos disponíveis, depois restaurar cada pista separadamente. O desligamento somente termina após conferir ambas. (bin/suite.sh:502-516,815-819, app/docs/PISTA.md:174-179)

## 4. Bloqueios dos laudos

| Bloqueio | Procede? | Menor mudança |
|---|---|---|
| x_2, pouso circular | **Sim.** O pouso exige o cliente da própria cópia e não dispõe de VM. (bin/suite.sh:397-410,815-819) | Dividir servidor e cliente em dois pousos. |
| x_2, falha no primeiro rename | **Sim.** O servidor antigo continua aceitando `pede`. (x_7_servidor.sh:11-27) | Distinguir falha anterior ao fechamento efetivo de falha posterior. |
| x_4, falha no primeiro rename | **Sim.** É o mesmo bloqueio anterior. (x_5_brief.md:23,52) | Aplicar a mesma correção. |
| x_4, cancelamento pendente | **Sim.** Durante a limpeza, `rc` inexiste. Consultar somente `rc` permite lançamento indevido. (x_5_brief.md:31,55-56, x_8_roda.sh:49-60) | Garantir que o cancelamento pendente também impeça o lançamento, sob exclusão concorrente. |

Há ainda um motivo concreto para simplificar a decisão 8. No selo existente, com 16 núcleos, duração de 1801 s e um job rodando há 2 s, a fórmula antiga produz 1800 s. Aplicar a fórmula prescrita no brief, considerando pesos 8, daria 2699,5 s. Convém deixar a fórmula ao construtor, preservando as asserções de limite e de precisão. (bin/tests/test_suite_pista_c16.sh:89-100,114-117,224-233, x_5_brief.md:27)

## 5. Texto final para colar no brief

### Decisões substitutas

- **2. Fila.** Preservar a ordem de chegada, inclusive na virada do ano. Pedido anterior ainda inconclusivo não pode perder sua vez por corrida de lançamento. A recuperação de pedido abandonado permite que a fila prossiga. (x_5_brief.md:21, x_8_roda.sh:11-23)

- **3. Reserva.** Admissão e reserva são indivisíveis. A soma dos pesos reservados nunca excede os núcleos. Dono morto não libera peso enquanto seu container existir ou sua saída for inconclusiva. Peso superior à capacidade é recusado antes do aceite. (x_5_brief.md:22, x_9_avais.txt:1)

- **4. Instalação e volta.** Pousar primeiro servidor e executor, mantendo o cliente atual. Instalar uma pista por vez. Após o fechamento efetivo, recusar novos pedidos e cancelamentos, preservar consultas e drenar todas as operações anteriormente admitidas. Trocar executor somente após comprovar a drenagem. Conferir o par instalado antes de reabrir. Falha anterior ao fechamento conserva a versão anterior. Falha posterior impede a reabertura. Na volta, restaurar o histórico sem sobrescrita e preservar a recusa dos pedidos novos suspensos durante a troca. Somente então reabrir pelo servidor anterior. (x_7_servidor.sh:11-40, x_5_brief.md:23, bin/suite.sh:501-516,815-819)

- **5. Retenção.** Conservar em `runs` os jobs inconclusivos e os 200 terminados visíveis mais recentes. Arquivar os demais sem apagar recibos. As consultas por ID continuam funcionando nos dois locais, e `estado` conserva os oito últimos terminados visíveis. Arquivamento e consultas concorrentes preservam os recibos. (x_5_brief.md:24, x_7_servidor.sh:28-45)

- **6. Custo.** O estado e a espera pela vez não geram processos por entrada do histórico. (x_7_servidor.sh:34-40, x_8_roda.sh:11-23)

- **7. Protocolo.** Preservar os formatos do ID, estado, recibo e log, conforme o contrato do cancelamento. O ping informa capacidade, pesos em voo e na fila e fechamento, mantendo a data no final. Conferir os hashes instalados. (x_5_brief.md:26, bin/suite.sh:502-516,670-674)

- **8. Rota.** A vaga imediata considera o peso efetivo do pedido, inclusive o padrão 8. Sem vaga imediata, estimar a espera pela capacidade, pesos e duração dos recibos válidos, preservando a escolha da menor espera e o limite exato de hoje. Sem medida válida para estimar, com pista fechada, incompatível ou incapaz de comportar o pedido, a pista fica inelegível. Preservar todas as garantias vigentes de certificação e retorno. (bin/suite.sh:514-547,589-606,665,792-798, x_7_servidor.sh:15-23)

- **10. Identidade.** Cada pedido aceito recebe ID exclusivo no formato atual, inclusive sob concorrência e diante de IDs arquivados. (x_5_brief.md:29, x_7_servidor.sh:24-27)

- **11. Desligamento.** Ronald decide expressamente a volta, inclusive por regressão comprovada. A sessão reverte e certifica primeiro o cliente com as pistas novas disponíveis. Após publicação bem-sucedida, restaura cada pista conforme a decisão 4. Confere os hashes, os recibos anteriores e um pedido completo. Falha impede declarar o desligamento concluído. As quatro medidas do aval são registradas por pista. (app/docs/PISTA.md:174-179, x_9_avais.txt:1, bin/suite.sh:815-819)

- **12. Cancela.** Cumprir integralmente o contrato existente. ID inexistente ou inexato sai rc 2. O cancelamento encerra o container e limpa exclusivamente os bancos do job. Uma vez concluído, o ID desaparece do estado e a espera informa `cancelado`, rc 130. Cancelamento pendente impede lançamento, inclusive com `rc` ausente. Falha informa o passo, mantém a limpeza retomável e jamais libera peso antes de confirmar a saída do container. A sessão registra a volta superada no RELATO e o servidor registra autoria, horário, ID e medida antes e depois. (app/docs/RELATO-ARQUIVO.md:45752, x_5_brief.md:31, x_8_roda.sh:49-60)

### RED que entra ou muda

| Caso | Garantia cobrada |
|---|---|
| Compatibilidade entre pousos | Cliente atual aceita servidor novo. Cliente candidato recusa versão incompatível e certifica pela própria cópia após instalação. (x_5_brief.md:59-60, bin/suite.sh:815-819) |
| Falha antes do fechamento | Servidor anterior permanece operacional e a troca do executor não prossegue. (x_7_servidor.sh:11-27) |
| Falha depois do fechamento | Entrada permanece recusada até troca ou volta segura. (x_5_brief.md:52) |
| Instalação e volta concorrentes | Preservar os casos de pedido suspenso, executor em voo, consulta antiga e colisão no histórico, exercitados por pista. (x_5_brief.md:47-51) |
| Falha na reversão do cliente | Nenhum servidor anterior é reinstalado enquanto a reversão estiver inconclusiva. (x_5_brief.md:53, bin/suite.sh:502-516) |
| Cancelamento pendente | Falha na limpeza, `rc` ausente e tentativa concorrente de lançamento resultam em zero container novo. Repetição conclui a limpeza uma vez. (x_5_brief.md:55-56) |
| Pasta sem PID | Preserva precedência enquanto inconclusiva. Recupera quando comprovadamente abandonada. (x_5_brief.md:44) |
| Estimativa | Vaga ponderada correta, menor espera, 1800 s aceitos e 1800,5 s recusados. Vaga imediata dispensa histórico de duração. (bin/suite.sh:514-539, bin/tests/test_suite_pista_c16.sh:224-233,365-366) |
| Painéis | Uma pista sem resposta não impede obter o resultado da outra e aparece explicitamente como "sem resposta". (x_9_avais.txt:1) |

### RED que sai como obrigação específica

- Prazo fixo de 60 s, mecanismo de contador e escolha do segundo exato do ID. Permanecem precedência, recuperação e unicidade. (x_5_brief.md:21,29,44,54)
- Valores de 1600 e 1100 s derivados exclusivamente da fórmula proposta. Permanecem os testes das decisões observáveis de rota. (x_5_brief.md:57, bin/tests/test_suite_pista_c16.sh:224-233)
- Exigência de manter as duas pistas fechadas enquanto se publica ou reverte o cliente. (x_5_brief.md:23,30,53, bin/suite.sh:502-516)
- Corte especial pela idade dos cancelados e exigência de liberar peso imediatamente durante falha parcial da limpeza. Permanecem a retenção, a consulta do recibo, a retomada e a segurança da admissão. (x_5_brief.md:24,56,58)

**Portão preservado.** RED, censo, mutantes, inteira de pouso, opus final completo e APROVA-DIFF. Nos selos existentes, adaptar os dublês e as âncoras atingidas, preservando as asserções. (CLAUDE.md:171-174,293-307, x_5_brief.md:64) [nao verificado]

## 6. Pergunta de lei

**Perguntas de lei: 0.**

Foram lidas:

- Escopo literal, origem e cura de bug no caminho. (CLAUDE.md:11-25,31-34, app/docs/LEIS.md:59-65)
- PRINCIPIO, MENOS-E-MAIS e LEI-PELO-CODEX. (CLAUDE.md:158-233)
- Autonomia de decisão técnica e encaixe por dependência. (.claude/skills/paradas-e-avais/SKILL.md:40-46)
- Contratos de instrumento e cancelamento. (app/docs/PISTA.md:174-179, app/docs/RELATO-ARQUIVO.md:45752)
- Certificação em 8, rota de pouso e cláusula pétrea. (app/docs/PROMPTS.md:2835,3453, CLAUDE.md:293-307)

A lei responde às obrigações. A sequência de instalação, a representação da fila e a implementação da exclusão concorrente são decisões técnicas da sessão e do construtor. (.claude/skills/paradas-e-avais/SKILL.md:40-46)

**Próximo:** reconferir o brief reduzido e liberar o pouso A após conferência verde. (CLAUDE.md:214-227) [nao verificado]

Hash efetivo da cópia, identidade dos scripts instalados, medidas de produção e resultados dos REDs: [nao verificado]. Nenhum arquivo foi alterado.

## 18/12 20:36 · sessao 99b0a1322557 · ESCADA-PELA-COTA-1312-1825 · construtor · origem=Code

RESUMO: verde | bloqueia 0 | proximo: certificacao Code e opus final | onde: bin/disjuntor.py:2909

A escada automática arma em 98%, desarma abaixo desse limite e avisa quando a cota está ilegível. [Implementação](../bin/disjuntor.py#L2909)

**Resultados locais**

| Teste | Resultado | [nao verificado]
|---|---|
| RED contra a base | rc 4, negativa ausente a 98% |
| Disjuntor, parte 1 | rc 0, 178 jobs |
| Disjuntor, parte 2 | rc 0, 136 jobs |
| Orçamento de contexto | rc 0 |

Os quatro mutantes novos caíram: limite em 99%, comparação `>`, armamento com cota ilegível e remoção do ramo da cota. `bin/tests/test_disjuntor.sh:2263-2271`

A chamada sem raiz foi isolada no seu local efetivo, `bin/tests/test_orcamento_contexto.sh:798`.

**[r.md completo](/tmp/tmp.yW5Y1nLVNi/r.md)** — diff por função, RED, inventário dos mutantes, textos pendentes e verificações restantes.

Sem commit. Certificação independente pelo Code e opus final pendentes. Produção [nao verificado]. [nao verificado]

## 18/12 20:36 · sessao 140995dd9db4 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: limitar o alcance de B4 e reproduzir a regressão diagnóstica de B3 | onde: app/ponto/management/commands/marcar_abandono_provisorio.py:56

## B4 — Abandono provisório

### 1. Quais faltas passam a nascer e quando?

O comando exige simultaneamente:

- Entrada de turno aberto ocorrida há **pelo menos 72 horas**.
- Diferença de **pelo menos quatro dias** entre hoje e o dia de referência.
- Lançamento dos dias seguintes à referência até ontem, inclusive.

A F3 altera a referência para `data_turno`. As duas condições temporais continuam existindo. `app/ponto/management/commands/marcar_abandono_provisorio.py:46-81`.

No cenário R5, a entrada física é em 20/10 às 00h50 e pertence ao turno de 19/10.

| Execução | BASE | F3 |
|---|---|---|
| 23/10, 00h49 | Nenhuma | Nenhuma |
| 23/10, 00h50 | Nenhuma | 20, 21 e 22/10 |
| 24/10, 00h00 | 21, 22 e 23/10 | 20, 21, 22 e 23/10 |

Fonte: `app/ponto/tests/test_abandono_nucleo.py:83-94`, `app/ponto/management/commands/marcar_abandono_provisorio.py:49-81`, x_2 fornecido.

Portanto, há duas ampliações: antecipação da elegibilidade em um dia civil e inclusão permanente de uma data adicional. Quando a entrada pertence ao próprio dia civil, os resultados permanecem iguais. `app/ponto/turnos.py:293-317`, `app/ponto/tests/test_abandono_nucleo.py:96-105`.

Com corte 21, a falta adicional de 20/10 pertence à competência 10. A BASE começaria seus lançamentos na competência 11. A entrada física também pertence à competência 10. `app/ponto/janelas.py:22-45`.

### 2. Alcança FechamentoMensal, DiaPago e TXT?

**Pode alcançar o gravado do fechamento e de DiaPago. A diferença monetária causada pela falta provisória está [nao verificado].**

O caminho de escrita é:

| Etapa | Comportamento |
|---|---|
| `garantir_ausencia` | A porta admite o lançamento em exportada e grava a ausência. `app/ponto/services/ausencia.py:421-444,666,714-723` |
| `post_save` | Dispara o julgamento da célula. `app/ponto/signals.py:97-113,180-183` |
| Cartório | A proteção de competência fechada depende de vínculo e das condições específicas de batida sem par. Uma célula vigente sem essas condições pode seguir para lavra. `app/ponto/services/cartorio.py:1287-1304,1648-1657` |
| `carimbar` | Grava `CelulaDia.ausencia`. Quando ata ou veredito mudam, agenda o recálculo mensal. `app/ponto/portas/celula.py:1500,1557-1577,1817-1840` |
| Recálculo | Executa `recalcular_fechamento_mes` após o commit, na competência do fato. `app/ponto/services/fechamento.py:2245-2288` |

A falta nasce em `aguardando_decisao`. A folha considera ausências aprovadas, enquanto a cobrança considera também as abertas. O nascimento da falta pode suspender cobranças, mas não acrescenta diretamente minutos de desconto. `app/ponto/services/ausencia.py:1044-1063`, `app/ponto/turnos.py:2599-2609`.

A guarda financeira efetiva depende da competência:

- **09/2026 exportada:** `GUARDA_COMPETENCIA` barra o recálculo antes da escrita mensal e de DiaPago. `app/ponto/services/fechamento.py:39-54,854-857,1106-1131,1932-1944`.
- **Demais competências exportadas:** o recálculo pode atualizar `FechamentoMensal`, substituir linhas de `DiaPago` e publicar Pauta DP quando houver diferença. `app/ponto/services/fechamento.py:1397-1448,1461-1462,1559-1560`, `app/ponto/services/dia_pago.py:394-395`.
- **TXT entregue:** conserva conteúdo e hash. A gravação de uma nova versão ocorre na porta de exportação. `app/folha/models.py:174-188`, `app/folha/views.py:260-281`.

**A BASE já podia alcançar competências exportadas.** A porta de ausência registra expressamente que o comando já possuía dispensa da antiga recusa. O que a F3 amplia é o conjunto de dias alcançados e o momento do lançamento. `app/ponto/services/ausencia.py:421-444`, `app/ponto/management/commands/marcar_abandono_provisorio.py:53-81`, x_2.

Exportação efetiva da competência 10 no cenário R5, diferenças monetárias e alteração de projeções em produção [nao verificado].

### 3. Quem executa em produção?

**Comando de RH executado sob ordem**, conforme a classificação oficial `FORA_DE_PIPELINE`. `app/config/crons.py:825,1520`.

O comando exige `--apply` para efetivar as escritas. `app/ponto/management/commands/marcar_abandono_provisorio.py:18-20,93-99`.

Identidade do executor, frequência efetiva e eventual disparo externo em produção [nao verificado].

### 4. O que dizem as leis vivas?

| Lei ou corte | Resposta |
|---|---|
| L-085 | A jornada pertence ao dia de início. Fundamenta contar pelo dia julgado. `app/docs/LEIS.md:119` |
| LEIS-AGRUPA-87-0612-1900, item 7 | Quando parou no meio, os dois lados usam o dia do turno. `app/docs/CORTES.md:690` |
| L-073 | Exige respeito ao instante do corte temporal. Não especifica 72 horas ou quatro dias de abandono. `app/docs/LEIS.md:102` |
| L-092, L-052 e L-113 | A L-113 altera as proteções anteriores. Fora da guarda temporária, admite recálculo de exportada, preservado o TXT anterior. `app/docs/LEIS.md:95,127,160-161` |
| ESPELHO-ONLINE-0312-1810 | Determina atualização da folha online e comunicação das diferenças ao DP, sem TXT automático de reposição. `app/docs/CORTES.md:688` |
| PRINCÍPIO 7b e PARADA 2 | Bloqueiam ampliação de alcance sobre exportada e exigem aval para tocar seu gravado. `CLAUDE.md:162-167,189-197` |

**DECIDIDO PELA LEI L-085, L-113 e seção 7b:** contar pelo dia do juiz, respeitar os cortes temporais existentes e preservar o alcance anteriormente autorizado sobre competências exportadas.

Os limiares específicos de 72 horas e quatro dias estão no comando. Lei específica que autorize ampliá-los sobre exportadas [nao verificado]. `app/ponto/management/commands/marcar_abandono_provisorio.py:49-61`.

### 5. Menor mudança e RED

Manter a contagem e a geração de faltas pelo `data_turno`. Antes de `garantir_ausencia`, aplicar um filtro exclusivamente aos lançamentos adicionais em relação à BASE.

O predicado de alcance anterior é:

```python
alcancado_antes = (hoje - civil).days >= 4 and dia > civil
```

Para cada dia adicional, consultar `competencia_do_fato` e o juiz existente `competencia_entregue`. Se estiver entregue, pular o lançamento. A referência civil serve ao cotejo com o alcance da BASE. `app/ponto/management/commands/marcar_abandono_provisorio.py:49-81`, `app/ponto/services/fechamento.py:1991-1994`, `app/folha/export.py:668-707`.

A decisão deve compartilhar a trava de entrega utilizada na escrita da ausência. O encaixe com a ordem das travas do comando está [nao verificado]. `app/folha/export.py:599-619`, `app/ponto/services/ausencia.py:75-85`.

**RED proposto:** repetir R5 com corte 21 e TXT vigente na competência 10.

| Execução | Esperado |
|---|---|
| Aos 71h59 | Nenhuma falta |
| Aos 72h | 21 e 22/10 |
| Em 24/10 | 21, 22 e 23/10 |

Segundo controle, com competência 11 também exportada: aos 72h nenhuma falta. Em 24/10, as três faltas já alcançadas pela BASE.

O R5 original, em competência aberta, deve conservar 20, 21 e 22/10. `app/ponto/tests/test_abandono_nucleo.py:83-105`, `app/folha/models.py:174-188`.

Execução dos REDs propostos [nao verificado].

## B3 — `_completude`

### 6. Preexistência, regressão e classificação

**O pareamento com marcos fixos de `d0` já existia na BASE**, conforme x_2. O juiz histórico recebe adicionalmente marcos por dia, papéis da ata e segmentação por vínculo. `app/ponto/management/commands/reconciliar_fantasmas.py:82-108`, `app/ponto/turnos.py:1898-1961`.

O contraexemplo original do x_1 demonstra um defeito preexistente. Com `d0` terça-feira e atribuição local equivocada à segunda-feira, a condição `t.data_turno == d0` excluía aquele turno nas duas versões. `app/ponto/management/commands/reconciliar_fantasmas.py:107-110`.

**Existe, entretanto, um contraexemplo estático de piora introduzida pela F3.**

| Dia | Escala | Intervalo |
|---|---|---|
| Segunda | 23h–07h | 03h–04h |
| Terça | 13h–22h | 17h–18h |
| Quarta | 04h–10h30 | 07h–08h |

Batidas: E23h segunda, S07h terça, E00h50 quarta, S10h30 quarta.

Ao consultar `_completude` da segunda, o pareador local usa seus marcos fixos. Atribui o segundo par à terça, pois a saída cabe no limite de 11h daquele turno. O histórico atribui à quarta porque a escala de terça não cruza a meia-noite. `app/ponto/turnos.py:73-89,223-238,293-317,1283-1290`.

- **BASE:** `_eh_abertura` consulta quarta-feira. As distâncias da entrada aos marcos de abertura e volta são 190 e 430 minutos. Reconhece nova abertura.
- **F3:** consulta a terça-feira indevidamente julgada. As distâncias são 710 e 410 minutos. A abertura deixa de ser reconhecida.
- **Resultado:** a completude de segunda absorve S10h30 e passa de `ok` para incompleta por morfologia, com desvio de 210 minutos do fim previsto.

`app/escala/utils.py:174-205`, `app/ponto/management/commands/reconciliar_fantasmas.py:44,98-132`.

Reprodução independente desse cenário pela porta e ocorrência na frota [nao verificado].

**O efeito é diagnóstico.** A decisão de reconciliar usa núcleo e premissa separadamente. O diagnóstico pode mudar a saída do cron e o texto persistido na ocorrência e na auditoria do `--apply`. `app/ponto/management/commands/reconciliar_fantasmas.py:186-195,228-305`, `app/config/crons.py:427`.

**Parecer pelo PRINCÍPIO 7b:** o defeito preexistente isolado seria elegível à fila. B3 permanece bloqueante pela dúvida concreta de regressão introduzida e pelo contrato de autoridade da própria obra. O RED precisa percorrer a porta real do reconciliador. `CLAUDE.md:162-170`, `app/docs/BACKLOG.md:1925`.

A confirmação em produção, a execução dos testes e a identidade criptográfica da cópia estão [nao verificado]. [nao verificado]

## 18/12 20:35 · sessao e4cc8d49e996 · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: separar o pouso dos servidores do pouso do cliente | onde: bin/suite.sh:815

**A. Conferência**

- Confirmados o teto 8, as duas vagas fixas, a varredura integral de `runs` e o custo de dois processos por entrada rodando ou terminada e um por entrada na fila. `bin/suite.sh:201-204,514-547`, `x_4_servidor.sh:34-40`, `x_5_roda.sh:25-35`.
- As correções do peso padrão, dos cinco pontos de simulação do ping e dos selos pétreos procedem. `bin/suite.sh:665`, `bin/codex_pergunta.sh:345-358`, `x_2_texto_da_sessao.md:7-8,19`.

**B. Escopo**

Os dois avais cobrem admissão, retenção, versionamento e painéis. A FIFO estrita cabe na condição literal de admissão. `x_7_os_dois_avais.txt:1-2`, `x_3_brief.md:20-24`. A entrega dos painéis continua pendente [nao verificado].

**C. Dois bloqueios**

1. **Pouso circular.** O cliente candidato recusa servidores antigos e pistas fechadas. O brief só reabre as pistas depois do deploy do cliente. Porém, o pouso exige certificação prévia pelo cliente da própria cópia, sem VM. A sequência é inexequível. Pousar os servidores primeiro, instalá-los, reabrir e então certificar o cliente candidato. `x_3_brief.md:23,27`, `bin/suite.sh:401-410,815-819`, `CLAUDE.md:171-174`, `app/docs/PROMPTS.md:3453`.
2. **Falha no fechamento.** Se o primeiro rename falhar, o servidor anterior continua aceitando pedidos, contrariando o caso que exige pista fechada. Distinguir falha anterior e posterior ao fechamento efetivo. `x_3_brief.md:23,52`, `x_4_servidor.sh:11-27`.

A cláusula pétrea e o contrato do cancela conferem com o brief atualizado. `CLAUDE.md:293-307`, `app/docs/RELATO-ARQUIVO.md:45752`.

**D. Pronto**

Verificável pelo selo de admissão e seus mutantes, certificação real, hashes das duas instalações, teste de painel com timeout e quatro medidas por pista durante 2 h antes e depois. `x_3_brief.md:64-65`, `x_1_aval.txt:1`. [nao verificado]

Carga, CPU, memória, swap, tempos de 32/13 s, falso zero, 5566 entradas, 1,7 GB e tamanhos/identidade dos scripts [nao verificado]. Essas medidas não alteram os bloqueios identificados pelo código.

perguntas de lei: 0

## 18/12 20:35 · sessao 2fd82f38aad2 · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir fechamento e cancelamento pendente | onde: x_3_brief.md:23

**A. Conferência**

- A condição do aval está provada. O estado percorre `runs` inteiro, abrindo dois processos por entrada terminada ou em voo e um por entrada na fila. A retenção está autorizada. `x_1_aval.txt:1`, `x_4_servidor.sh:34-40`.
- Conferem o parallel padrão 8, as duas vagas fixas e a divisão por 2. `x_4_servidor.sh:15-23`, `x_5_roda.sh:25-34`, `bin/suite.sh:514-547`.
- Os 2632/3461 bytes, a identidade dos quatro arquivos, as 5566 entradas, 1,7 GB e todas as medidas de carga e duração nas pistas são [nao verificado]. Nenhuma altera a decisão de corrigir.
- Ressalva factual: somente a primeira etapa da espera percorre `runs` a cada 5 s. A espera posterior pelas vagas usa outro laço. `x_5_roda.sh:11-34`.

**B. Escopo**

Cabe nos dois avais. A entrega separada do NOC e vercodex continua devida. A retenção de 200 terminados e a FIFO são decisões técnicas. `x_2_texto_da_sessao.md:2-4`, `x_3_brief.md:20-24`, `x_7_os_dois_avais.txt:1-2`.

Persistem dois bloqueios:

1. Se falhar o primeiro rename da instalação, o servidor anterior continua aceitando pedidos. Isso contradiz o caso que exige pista fechada após falha de rename. `x_3_brief.md:23,52`.
2. Com limpeza pendente, `cancelando` existe e `rc` ainda inexiste. O lançamento precisa consultar também `cancelando` sob a trava por job, impedindo novo container durante a limpeza. `x_3_brief.md:31,55-56`.

**C. Lei**

A autoria dos selos fechados e o rito pétreo conferem. `CLAUDE.md:293-307`, `bin/codex_pergunta.sh:338-359`, `bin/disjuntor.py:4113-4122`. O pouso no hash informado permanece [nao verificado].

O contrato de desligamento e cancela cabe nas leis existentes, corrigidos os bloqueios acima. `app/docs/RELATO.md:10450,10339` (anexo x_8), `app/docs/RELATO-ARQUIVO.md:45752`, `app/docs/PISTA.md:174-180`.

**D. Pronto**

Verificável pelo selo adversarial, RED, mutantes, inteira verde, APROVA-DIFF, hashes instalados nas duas pistas e medições de 2 h antes e depois por pista, registradas no RELATO. `x_3_brief.md:63-65`, `x_7_os_dois_avais.txt:1`. Resultados ainda [nao verificado]. [nao verificado]

perguntas de lei: 0

## 18/12 20:35 · sessao 276bd75837c7 · LIMPEZA-3-ORIGEM-1212-2010 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 1

## 1. Fidelidade ao aval

A regra operacional reproduz o item (1) do aval (`x_2_aval.txt:1`).

| Cláusula | Conferência |
|---|---|
| Limpeza pelo criador, no mesmo ato, preservando as duas mais novas | Literal. |
| Limpeza no pouso | Literal. | [nao verificado]
| Ref anterior à remoção em `refs/rescaldo` | Preservada. |
| `git worktree remove` sem `--force` | Literal. |
| Sem script operacional novo | Preservada. |
| Vetos a processo vivo, cópia suja, ausência de ref, branch, volume e dado de produção | Todos presentes. |

Fonte de todas as cláusulas: `.claude/skills/raias-e-pouso/SKILL.md:75`.

O proibido de mexer em `bin/retencao_disco.py` foi respeitado pelo diff. Trata-se de restrição desta obra. A LIMPEZA-3-DISCO tem autorização própria para modificar esse arquivo (`x_1_diff.patch:1-40`, `app/docs/BACKLOG.md:3364`).

## 2. Conflitos com regras vivas

**B1 — BLOQUEIA — conflito entre ordens de remoção.**

- A regra nova proíbe remover cópia suja e exige ref de volta (`.claude/skills/raias-e-pouso/SKILL.md:75`).
- A regra de descarte por inventário recusado manda executar `worktree remove --force` (`.claude/skills/codex-e-agentes/SKILL.md:44-47`).
- O wrapper efetivamente emite essa ordem, exigindo lease livre (`bin/codex_pergunta.sh:1208-1214`).

**Estado que falha:** uma cópia excedente, recusada pelo inventário, suja, com lease livre e sem ref de volta. Uma regra manda preservá-la e a outra manda descartá-la.

**Destino:** resolver o alcance das duas regras pelo corte. A ausência de reversão e a dúvida bloqueiam pelo `CLAUDE.md:162-167`.

Demais compatibilidades:

- O limite de duas cópias tem autorização expressa posterior ao corte de uma cópia por obra (`app/docs/CORTES.md:669`, `x_2_aval.txt:1`).
- No pouso, a limpeza deve respeitar a sequência merge, commit e deploy, sem intervenção entre eles (`app/docs/LEIS.md:135`).
- A limpeza continua sujeita aos vetos existentes, inclusive quando eles deixam uma obra acima do teto de duas cópias (`.claude/skills/raias-e-pouso/SKILL.md:75`).

## 3. Mordida do selo

Por inspeção do juiz em `bin/tests/test_copias_por_obra.sh:12-27`:

| Frase | Apagada | Trocada | Mutante incluído |
|---|---|---|---|
| Título | Vermelho | Vermelho | 1 |
| Limite de duas | Vermelho | Vermelho | 2 |
| Limpeza no pouso | Vermelho | Vermelho | 3 | [nao verificado]
| Ref, remoção sem força e sem script | Vermelho | Vermelho | Apenas no 1 |
| Proibições | Vermelho | Vermelho | Apenas no 1 |

Mutantes existentes em `bin/tests/test_copias_por_obra.sh:47-55`.

**B2 — BLOQUEIA — selo sem mordida sobre a vigência da regra.**

Estado errado que passa:

- Preservar o título e colocar a linha 75 integralmente dentro de um comentário HTML.
- Escrever como regra vigente que todas as cópias podem ser mantidas.

O juiz procura substrings no arquivo inteiro. Os três mutantes continuam dando vermelho, e o selo de preservação das linhas também aceita esse estado (`bin/tests/test_copias_por_obra.sh:20-27`, `:47-55`, `bin/tests/test_claude_md_regras_preservadas.sh:122-129`).

**Destino:** cura na obra. O selo é entrega obrigatória do aval (`x_2_aval.txt:1`, `CLAUDE.md:164`).

## 4. Referências

**`claude_md_linhas.ref` — confere.**

SHA-256 calculados pela mesma convenção do leitor (`bin/tests/test_claude_md_regras_preservadas.sh:122-123`):

| Linha da skill | Hash abreviado | Referência |
|---|---|---|
| 74 | `bf0e4b9640b08064…` | `bin/tests/claude_md_linhas.ref:642` |
| 75 | `dbd184a88fe83d2e…` | `bin/tests/claude_md_linhas.ref:774` |

Os hashes completos conferem. O diff acrescenta exatamente dois hashes e retira zero (`x_1_diff.patch:15-34`).

**B3 — BLOQUEIA — referência nominal incompleta.**

O nome `LIMPEZA-3-ORIGEM-1212-2010` está ausente de `bin/tests/claude_md_regras.ref:121-122`. O leitor determina acrescentar nomes novos no mesmo commit, embora emita apenas aviso quando faltam (`bin/tests/test_claude_md_regras_preservadas.sh:10-11`, `:54-55`, `:149-150`).

**Estado que falha:** regra nova publicada sem seu nome na referência nominal. [nao verificado]

**Destino:** completar a entrega no mesmo commit (`CLAUDE.md:164`). [nao verificado]

## 5. Quem lê

| Leitor da skill | Local |
|---|---|
| Agentes pelo gatilho de worktree e pouso | `CLAUDE.md:76-81` | [nao verificado]
| Selo novo | `bin/tests/test_copias_por_obra.sh:9-29` |
| Selo de instrumento com efeito | `bin/tests/test_instrumento_so_com_efeito.sh:11-31` |
| Preservação das regras | `bin/tests/test_claude_md_regras_preservadas.sh:93-96` |
| Selos de modelo de agente | `bin/tests/test_agente_no_modelo.sh:357-365`, `:433-440` |
| Selo de segredo | `bin/tests/test_segredo_fora_do_argv.sh:34-40` |
| Selo da suite | `bin/tests/test_suite_sh.sh:20-24` |
| Selo de teto de construtores | `bin/tests/test_teto_construtores_fonte_unica.sh:15` |

O leitor do `.ref` é `bin/tests/test_claude_md_regras_preservadas.sh:125-147`. O mesmo arquivo contém seu escritor, em `:138`.

O selo novo entra automaticamente na régua e na suite de host (`bin/regua.sh:138-145`, `bin/suite_impacto_host.sh:18-48`). Nenhuma quebra de leitor identificada por inspeção dos trechos acima. Execução integral dos selos [nao verificado].

**F1 — FILA — divergência no despacho do construtor.**

O aval e o BACKLOG determinam construção pelo opus. A cláusula pétrea geral posterior à abertura permitida pelo corte 0950 entrega `.claude/` ao Codex (`x_2_aval.txt:1`, `app/docs/BACKLOG.md:2967`, `CLAUDE.md:297-305`).

**Estado que falha:** despacho de subagente opus construtor declarando exclusivamente os três arquivos deste diff. A porta de agentes o recusa (`bin/disjuntor.py:4219-4223`).

**Destino:** fila de ajuste do despacho, por ser divergência externa ao texto novo (`CLAUDE.md:168-170`). Autoria efetiva da construção [nao verificado].

## Pouso e ato [nao verificado]

O ato único permanece esperando `!` do Ronald (`app/docs/CORTES.md:768`, `app/docs/BACKLOG.md:2967`).

PROXIMO vigente, execução em produção, GB liberados, teto efetivo de cópias, suite inteira, opus final e APROVA-DIFF [nao verificado]. [nao verificado]

**Próximo passo:** curar B1–B3 e repetir a verificação antes do rito final (`.claude/skills/cura-e-selos/SKILL.md:44-51`).

## 18/12 20:34 · sessao d1a01b9c332a · - · - · origem=Ronald (tmux)

**B4 — há alcance adicional de escrita, mas o efeito financeiro da falta provisória não está demonstrado.** (`app/ponto/management/commands/marcar_abandono_provisorio.py:53-81`; `app/ponto/turnos.py:2599-2609`)

- A porta cria a falta em competência exportada. A antiga recusa foi retirada, e o comando já tinha dispensa expressa. (`app/ponto/services/ausencia.py:421-444,663-665,714-723`)
- A falta nasce aguardando decisão. A folha considera exclusivamente ausências aprovadas, portanto o lançamento provisório não invalida diretamente a projeção mensal nem acrescenta minutos de falta. (`app/ponto/services/ausencia.py:580-592,1044-1063,164-177,218-234`; `app/folha/export.py:71-92,125-141`)
- O signal julga a célula. O cartório protege dias fora do vínculo em competência fechada e atas com batida sem par nas condições especificadas. Uma célula vigente sem batida nem ata de batida sem par pode ser lavrada. (`app/ponto/signals.py:97-113,180-183`; `app/ponto/services/cartorio.py:1287-1304,1610-1612,1648-1657`)
- A simples alteração da ausência vinculada à célula não agenda recálculo. Quando a primeira lavra ou o rejulgamento altera ata ou veredito, há disparo do mensal após o commit. (`app/ponto/portas/celula.py:1500,1557-1577,1685-1739,1817-1837`; `app/ponto/services/fechamento.py:2245-2288`)
- A guarda protege somente setembro de 2026 nas empresas com TXT vigente. Bloqueia antes de escrever FechamentoMensal e DiaPago. Fora desse recorte, o evento pode regravar ambos e publicar Pauta DP se valores persistidos mudarem. (`app/ponto/services/fechamento.py:39-54,773-775,854-857,1106-1131,1397-1448,1461-1462,1559-1560,1932-1944`; `app/ponto/services/dia_pago.py:394-395`)
- O TXT entregue conserva conteúdo e hash. A geração de nova versão ocorre pela porta de exportação. (`app/folha/models.py:143-188`; `app/folha/views.py:260-281`)

A BASE já alcançava competências exportadas para os dias candidatos calculados pela data física da entrada, conforme a linha substituída em x_2 e o laço conservado em `app/ponto/management/commands/marcar_abandono_provisorio.py:53-81`.

Testes existentes corroboram o veto da competência 09 e a possibilidade de atualização nas demais exportadas. (`app/ponto/tests/test_bob_b2_abono_feriado_guarda.py:192-205`; `app/ponto/tests/test_razao_sobra_fechamento.py:162-190`; `app/ponto/tests/test_grade_v5_cartorio_rejulga_a_exportada.py:120-132`)

O R5 verifica datas da falta, sem verificar diferenças de FechamentoMensal, DiaPago ou TXT. (`app/ponto/tests/test_abandono_nucleo.py:83-94`) Efeito monetário efetivo em produção [nao verificado].

## 18/12 20:34 · sessao 2d39501f9f35 · - · - · origem=Ronald (tmux)

**B4 — questões 4 e 5**

- **Data:** L-085 determina que a jornada pertence ao dia de início. O corte LEIS-AGRUPA-87-0612-1900, item 7, determina que, quando parou no meio, os dois lados usam o dia do turno. Nenhuma dessas normas especifica os cortes de 72 horas e quatro dias, estabelecidos pelo comando. `app/docs/LEIS.md:119`, `app/docs/CORTES.md:690`, `app/ponto/management/commands/marcar_abandono_provisorio.py:49-71`.
- **Exportada:** L-113 altera expressamente L-092 e L-052. A exportada recalcula normalmente fora da `GUARDA_COMPETENCIA`; a guarda vigente protege a competência 09/2026 quando efetivamente exportada. A folha online gera lista das diferenças ao DP, sem TXT automático de reposição. `app/docs/LEIS.md:127,160-161`, `app/docs/CORTES.md:688`, `app/ponto/services/fechamento.py:39-53`.
- **Escopo da obra:** a conduta 7b bloqueia alcance novo sobre exportada e exige `!` para tocar seu gravado. O corte COMP11-SEM-TRAVA é específico de MOTOR-LE-O-TURNO. `CLAUDE.md:162-167,189-197`, `app/docs/CORTES.md:714`. Exportações reais do cenário B4 [nao verificado].

**Menor mudança proposta:** manter `data_turno` na contagem e geração. Somente para o filtro de compatibilidade da BASE, calcular `civil = timezone.localdate(ult_e.timestamp)`. Antes de `garantir_ausencia`, se `(hoje-civil).days < 4` ou `dia <= civil`, consultar `competencia_entregue` usando a competência de `janela_atual(dia, colab.empresa_id)`. Pular o dia somente se entregue. Assim, as escritas adicionais ficam confinadas às competências não exportadas, preservando o alcance anterior das escritas autorizadas pelo RH. `app/ponto/management/commands/marcar_abandono_provisorio.py:49-81`, `app/ponto/janelas.py:22-73`, `app/folha/export.py:668-709`, `app/ponto/services/ausencia.py:421-444`.

**RED:** R5 com corte 21 e um TXT vigente registrado para competência 10. Aos 71h59, nenhuma falta. Aos 72h, somente 21 e 22/10. Em 24/10, 21, 22 e 23/10, ficando 20 ausente da lista. Com competência 11 também entregue, aos 72h nenhuma falta, em 24/10 as três que a BASE já alcançava. R5 original sem exportação e R6 diurno conservam suas expectativas. `app/ponto/tests/test_abandono_nucleo.py:83-105`, `app/folha/models.py:174-188`. Execução dos REDs [nao verificado].

## 18/12 20:34 · sessao ada865f0f05e · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: bloqueia 3 | proximo: redesenhar | onde: app/ponto/turnos.py:1464

## 1. Decisão do LAÇO

**DECIDIDO PELA LEI L-085, L-123 e PRINCÍPIO 7b: redesenhar | contestavel.** Os dois laudos consecutivos apontam o mesmo arquivo, com aumento de dois para três bloqueios. O disparo do LAÇO procede. (`x_1_laudo_n1e.md:1`, `x_2_laudo_n1g.md:1`, `CLAUDE.md:212-220`).

O redesenho anterior preservou a ocupação dos dias, mas deixou a exceção alcançar a absorção de pausa e alterar a entrada do consumidor financeiro. (`app/ponto/turnos.py:1464-1510`, `app/ponto/motor_calculo_v2.py:2663-2693`).

- **Sai:** a passagem pela absorção habilitada exclusivamente pela exceção, incluindo a expectativa de fundir os quatro marcos do N8. (`app/ponto/turnos.py:1483-1496`, `app/ponto/tests/test_teto_vira_aviso.py:230-241`).
- **Fica:** a classe autorizada, o teto como aviso, o limite de 26 h, a C9 por par e o PRONTO financeiro. (`x_5_aval.txt:2-4`, `app/docs/CORTES.md:710`).
- **MENOS-E-MAIS:** aproveitar o ramo existente de separação e a fronteira final do pareador. (`CLAUDE.md:175-179`, `app/ponto/turnos.py:1464-1472,1522-1547`).
- **ENTRADA-DE-OBRA:** o corte anterior registra impacto em nove colaboradores. A fatia possui autorização expressa posterior pela classe. A abertura de outra obra com base nesses contraexemplos depende de medida de alcance, atualmente [nao verificado]. (`app/docs/CORTES.md:710`, `CLAUDE.md:233-238`, `x_5_aval.txt:2`).

Reduzir a classe aos 14 pares contrariaria o item 1 do aval. O item 2 continua sendo condição de pouso. (`x_5_aval.txt:2-4`, `CLAUDE.md:31-32`). [nao verificado]

## 2. Os três bloqueios

| Bloqueio | Procede? Produtor de produção | PRINCÍPIO 7b |
|---|---|---|
| **1 — Absorção** | Sim, por derivação estática. `turnos_do_colab` alimenta o pareador com DNA e template. A exceção permite consumir a S e a E seguintes antes de registrar o pendente. (`app/ponto/turnos.py:1988-2000,1464-1496`) | Bloqueia por regressão criada pela volta. |
| **2 — Herança de 6 h** | Sim, por derivação estática. O adaptador entrega a saída recém-fechada ao motor, que pode substituir o dia do segundo par por `_prev_dj`. (`app/ponto/adaptador_motor.py:71-86`, `app/ponto/motor_calculo_v2.py:2663-2693,2707`) | Bloqueia por mudança de pertença com consequência financeira. |
| **3 — HE sem decisão** | Sim. O motor recebe o novo par fechado e pode calcular HE pela base integral quando a janela está inaplicável. Há controles escritos pela porta do espelho. (`app/ponto/motor_calculo_v2.py:1562-1567,3044-3165`, `app/ponto/tests/test_teto_vira_aviso.py:593-656`) | Bloqueia por risco financeiro e PRONTO obrigatório ainda sem prova. |

A ocorrência dos três contraexemplos na frota e a execução dos REDs estão [nao verificado]. A regra exige reprodução por porta de produção ou dado real, e determina que a dúvida bloqueia. Portanto, os três permanecem bloqueios. (`CLAUDE.md:162-170`).

No bloqueio 3, os valores esperados nas fixtures são

| Configuração | HE50 | HE100 |
|---|---:|---:|
| Janela integral, piso e extra zero | 0 | 0 |
| Saída desligada | 48 | 0 |
| Janela desligada ou sem vigência | 120 | 168 |
| Janela integral afastada pela L-084 | 120 | 708 |

Valores em minutos, conforme `app/ponto/tests/test_teto_vira_aviso.py:519-536,593-656`. Execução [nao verificado].

## 3. Causa comum e ponto de decisão

1. A causa comum é a mudança do estado de pareamento consumido pelas decisões seguintes. (`app/ponto/turnos.py:1296-1299,1464-1510`, `app/ponto/motor_calculo_v2.py:2707`).
2. Na pausa deslocada, muda a alcançabilidade da absorção. Em x_1, muda a ocupação consultada por `_vespera`. (`app/ponto/turnos.py:1296-1299,1483-1496`).
3. O motor acrescenta uma causa própria, pois a saída efetiva habilita sua herança de seis horas. (`app/ponto/motor_calculo_v2.py:2665-2693`).
4. O ponto único da decisão no pareador deve ser o ramo original `_separa`, antes da pausa deslocada. (`app/ponto/turnos.py:1455-1472`).
5. Ali se registra a elegibilidade pelo teto efetivo, classe existente, L-084, 26 h, identidade e dia julgado. (`app/ponto/turnos.py:1243-1252,1457-1463`).
6. Executa-se incondicionalmente a separação original da main, inclusive seu `continue`. (`app/ponto/turnos.py:1468-1472`).
7. Após O68b e O95, materializa-se exclusivamente o par autorizado cujas pontas sobrevivem livres. (`app/ponto/turnos.py:1522-1547`).
8. A situação C9 final é declarada pelo escritor existente. (`app/ponto/turnos.py:176-219`).
9. Essa fronteira preserva as trajetórias internas do pareador. A preservação do dia financeiro exige resolver também o consumidor da herança. (`app/ponto/motor_calculo_v2.py:2663-2693`). Correção integral [nao verificado].

### REDs indispensáveis

| Geometria | Resultado exigido |
|---|---|
| Pausa deslocada de x_2, 20:00 E / 10:00 S / 10:30 E / 22:30 S | Primeiro par 840 min com aviso; segundo par 720 min em D+1. (`app/ponto/turnos.py:1464-1496`) |
| Variante N8, última S às 12:00 | Primeiro par 840 min com aviso; segundo par 90 min. Inverter a expectativa atual de fusão. (`app/ponto/tests/test_teto_vira_aviso.py:230-241`) |
| x_1, diurno seguinte, sem marcos, marcos iguais e D+2 | Primeiro par 870 min em D; segundo 180 min no seu dia, inclusive no mapa financeiro. (`app/ponto/tests/test_teto_vira_aviso.py:456-487`, `app/ponto/motor_calculo_v2.py:2742-2744`) |
| N7, V1, V2, O68b e O95 | Preservar recuperações, pertença e sobrevivência das pontas. (`app/ponto/tests/test_teto_vira_aviso.py:131-197,243-285`) |
| Origem, três domingos e limites | 14 casos representados, 732/733, 1.560/1.561 e previsto de 23 h. (`app/ponto/tests/test_teto_vira_aviso.py:22-129`) |
| Dinheiro | Janela ativa, desligada, parcial, sem vigência, L-084 e dobra devida pelo ciclo. (`app/ponto/tests/test_teto_vira_aviso.py:519-545,593-656`) |

Execução dos REDs [nao verificado].

## 4. Motor e aval

**O bloqueio 2 exige alcançar o motor caso se preserve o fechamento autorizado e o dia julgado do segundo par.** O ponto é a substituição de `data_jornada` por `_prev_dj`. (`app/ponto/motor_calculo_v2.py:2665-2693`).

O bloqueio 3 também pode exigir cura financeira, caso a medida confirme aumento residual. O sítio exato dessa cura permanece [nao verificado].

**Falta aval explícito para essa mudança nesta fatia.**

- O x_5 autoriza classe, exclusão da dobra devida e medida financeira. (`x_5_aval.txt:2-4`).
- O corte do teto indica expressamente cura fora do motor. (`app/docs/CORTES.md:710`).
- Existe referência a um `! motor-2691` anterior. (`app/docs/CORTES.md:704`). Seu escopo original está associado à autoridade do vão, com exigência de valor igual, e pertence à VAO-DA-JORNADA-JUIZ. (`app/docs/PROMPTS.md:3497,3609`).
- O aval de 2663–2690 possui condição específica de pouso do comboio. Seu cumprimento está [nao verificado]. (`app/docs/PROMPTS.md:3787`).

A extensão desses avais à correção financeira desta fatia carece de autorização literal. (`CLAUDE.md:119,189-192`).

## 5. Medida de frota em leitura

**Universo.** Competências 10, 11 e 12/2026, por empresa e janela real, todos os colaboradores de `universo_da_competencia`, inclusive aqueles sem fechamento anterior. Para o pareamento, partir das batidas apuráveis antes do pareamento, com as bordas existentes e os dias seguintes. (`app/ponto/services/fechamento.py:505-566,746-754`, `app/ponto/turnos.py:3031-3063,1887-1900`, `x_5_aval.txt:4`).

| Medida | Função real | Campos |
|---|---|---|
| Pareamento | `turnos_do_colab` | PKs das pontas e batidas internas, abertura, orfandade, `data_turno`, realizado e composição. (`app/ponto/turnos.py:320-332,1997-2002`) |
| C9 | `pares_separados_pelo_teto` e `teto_na_lista.medir` | Situação, teto, vão, marcos, vínculo, competência, dono e contador. (`app/ponto/turnos.py:188-219`, `app/ponto/services/teto_na_lista.py:61-94`) |
| Dia financeiro | `espelho_do_colab`, lendo `resultado` | `dia_da_jornada`, períodos, minutos trabalhados, HE50/100, noturno, feriado, folga e intrajornada. (`app/ponto/services/espelho.py:1389-1392`, `app/ponto/services/dia_pago.py:197-210`) |
| HE e decisões | `he_pendente_lavrado.apurar`, `gestao_he.estado_por_dia` | Vigência, configuração das pontas, piso, extra declarada, decisões vigentes e minutos pendentes. (`app/ponto/services/he_pendente_lavrado.py:98-159`, `app/ponto/services/gestao_he.py:69-95`) |
| Mensal | `recalcular_fechamento_mes(..., somente_leitura=True, lavrar_dias_pagos=False)` | Todas as rubricas antes/depois e gravado anterior. (`app/ponto/services/fechamento.py:648-670,746,1383-1389`) |

O `diff_frota.medir` atual limita os IDs às linhas mensais existentes. A apuração de pendências também restringe sua consulta aos ativos. Esses recortes são insuficientes, isoladamente, para certificar o universo completo. (`app/ponto/services/diff_frota.py:61-88`, `app/ponto/services/he_pendente_lavrado.py:156-159`).

O resultado deve demonstrar, por colaborador, competência e dia, a diferença de HE paga sem decisão, descontando a dobra efetivamente devida uma única vez, pois ela integra HE100. Incluir os dois pares de 29/11. (`x_5_aval.txt:3-4`, `app/ponto/motor_calculo_v2.py:345-357`).

## Limites da conferência

- DIFF financeiro integral, incidência real dos contraexemplos, mutantes, inteira e opus final [nao verificado].
- A cópia de `CORTES.md` termina na linha 715. As referências às linhas 730–733 dos laudos estão [nao verificado]. O corte das 13:20 foi lido no anexo `x_5_aval.txt:1-5`.
- Identidade Git do hash [nao verificado].

Leitura realizada sem criar, editar ou apagar arquivos.

## 18/12 20:33 · sessao 688af740fd6c · - · - · origem=Ronald (tmux)

**B3. O pareamento defeituoso antecede a fatia, mas existe uma regressão diagnóstica possível introduzida pela troca.** `app/ponto/management/commands/reconciliar_fantasmas.py:82-108`, `app/escala/utils.py:174-205`, x_2 fornecido.

- O pareador local já recebia os marcos fixos de `d0`. O juiz histórico recebe também o mapa por dia, papéis da ata e segmentos por vínculo. No contraexemplo do x_1, a jornada indevidamente atribuída à segunda-feira já desapareceria da consulta de terça-feira antes da fatia, pela seleção `t.data_turno == d0`. `app/ponto/management/commands/reconciliar_fantasmas.py:82-110`, `app/ponto/turnos.py:1898-1961`.

- Há outro contraexemplo deduzido pelo código. Considere segunda 23h–07h com intervalo 03h–04h, terça 13h–22h com intervalo 17h–18h e quarta 04h–10h30 com intervalo 07h–08h. Batidas E23 segunda/S07 terça e E00h50 quarta/S10h30 quarta. O pareador fixo da segunda atribui o segundo par à terça, pois sua saída cabe no envelope até 11h. O histórico atribui à quarta porque terça não cruza a meia-noite. `app/ponto/turnos.py:73-89,223-238,293-316,1283-1290`.

- Antes da troca, a segunda entrada era abertura pelos marcos da quarta (distâncias de 190 e 430 minutos). Depois, pelos marcos da terça erroneamente atribuída, deixa de ser abertura (710 e 410 minutos). O diagnóstico passa de completo para incompleto, incorporando S10h30 à jornada de segunda, 210 minutos além do fim previsto. `app/escala/utils.py:185-205`, `app/ponto/management/commands/reconciliar_fantasmas.py:98-132`. Execução independente e ocorrência em produção [nao verificado].

- O efeito é diagnóstico. Núcleo e premissa decidem a reconciliação, independentemente da completude. O cron chama `--alarme` a cada 15 minutos. No `--apply`, o texto diagnóstico pode integrar a ocorrência persistida e a trilha de auditoria. `app/ponto/management/commands/reconciliar_fantasmas.py:186-195,228-253,261-305,312-317`, `app/config/crons.py:427`, `app/chamados/reconciliador.py:599-606,653-670`.

**Parecer pelo PRINCÍPIO 7b:** a deficiência preexistente isolada é candidata à fila. A possibilidade de regressão diagnóstica nova impede liberar B3 sem conferir o contraexemplo. A regra bloqueia regressão criada, entrega obrigatória descumprida e dúvida, exigindo reprodução pela porta de produção ou dado real para a prova da LEI-AKITA 6. `CLAUDE.md:162-170`. O contrato da obra também exige migrar juízo paralelo ao dia do juiz do par. `app/docs/BACKLOG.md:1925`.

## 18/12 20:32 · sessao d00ca42ad6a6 · APP-MENSAGENS-MSG-0 · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: corrigir reemissao c2 e preparar fixture E6 antes do POST | onde: app/chamados/reconciliador.py:1025

## 1. As duas falhas

O controle de `03088e092` registra 74 testes e duas falhas. Ambos passaram pela conferência da resposta do POST e pelo vínculo bilateral da justificativa pendente com a cobrança vencedora. (`x_1_controle.txt`, `app/ponto/tests/test_envio_justificativa_unico.py:137–143`)

### E6 — Fixture incompleta

- **Esperado:** a linha inteira da cobrança perdedora permanecesse idêntica ao retrato anterior ao POST.
- **Obtido:** o contexto ganhou `_marco_por: lampada_da_celula`. O restante do diff foi truncado. (`x_1_controle.txt`, `app/ponto/tests/test_envio_justificativa_unico.py:142`)

O escritor responsável é `_espelhar_marcos`, que atualiza os marcos faltantes conforme a ata da célula. (`app/ponto/management/commands/detectar_ausencias.py:548–573`)

**Caminho da gravação:**

1. POST web → `app/ponto/urls.py:37` → `app/ponto/views.py:1575–1642`.
2. Seleção da entrada, eleição da cobrança e criação da justificativa → `app/ponto/services/justificativa.py:76–90,163–174`.
3. Signal da justificativa acorda o cartório → `app/ponto/signals.py:197–204,97–114`.
4. Cartório espelha os marcos na cobrança viva → `app/ponto/services/cartorio.py:2132–2168`.
5. `_espelhar_marcos` → `renovar_contexto` → `save` → `app/chamados/services/contexto.py:82–104`.

**Prova da causa:** a fixture insere batidas e cobranças por `bulk_create`, sem os signals. A cobrança perdedora nasce sem `marcos_faltantes`, e seu estado é fotografado antes da primeira lavra completa. O POST provoca a atualização legítima desse contexto. (`app/ponto/tests/test_envio_justificativa_unico.py:48–59,208–216`; `app/ponto/signals.py:90–95`)

### E7 — Defeito estrutural no reemissor

- **Esperado:** duas cobranças vinculadas à célula do dia.
- **Obtido:** três. A igualdade integral da perdedora passou na asserção anterior. (`x_1_controle.txt`, `app/ponto/tests/test_envio_justificativa_unico.py:142–143`)

O caminho comum chega ao cartório pelo mesmo signal do E6. A partir daí:

1. O cartório aciona a fábrica de perguntas → `app/ponto/services/cartorio.py:1159–1171`.
2. A fábrica produz a pergunta → `app/chamados/services/fabrica_da_celula.py:180–221`.
3. Dois candidatos válidos deixam a pergunta sem destino → `app/chamados/services/disputa_emissao.py:241–248`.
4. A pergunta órfã aciona `reatar_pergunta_orfa`, que chega à reemissão c2 → `app/chamados/services/disputa_emissao.py:490–495`; `app/chamados/reconciliador.py:1913–1915,1968–1979`.
5. O c2 procura exclusivamente `batida_ausente` e chama `ChamadoColaborador.abrir` → `app/chamados/reconciliador.py:1025–1038,1100–1112`.
6. A porta vincula a célula e grava o chamado → `app/chamados/models.py:1051–1068`.

**Prova do defeito no código:** a reemissão foi destinada à pergunta cujo dia carece de chamado. Sua consulta ignora as duas cobranças vivas `turno_aberto` do E7. A ambiguidade de destino torna-se oportunidade de emissão adicional. (`app/chamados/reconciliador.py:951–956,1025–1038`; `app/ponto/tests/test_envio_justificativa_unico.py:226–234`)

O controle registra avisos S160 compatíveis com esse percurso. A identificação individual da terceira linha como `batida_ausente` e a execução exata do ramo c2 estão **[nao verificado]**.

## 2. Esses estados existem em produção?

| Caso | Evidência disponível |
|---|---|
| E6 | O código documenta ocorrências históricas de cobranças sem marcos nomeados e ainda admite contexto sem marcos quando sua obtenção falha. (`app/chamados/reconciliador.py:865–903`) |
| E7 | A emissão produtiva tenta criar o fio em regime best-effort. O juiz também reconhece entradas distintas no mesmo dia como fatos distintos. (`app/ponto/management/commands/processar_alertas_turno.py:374–389`; `app/chamados/juizes.py:2533–2543`) |

A ocorrência atual em produção do estado integral de qualquer das fixtures está **[nao verificado]**. Os anexos apresentados contêm resultados de bancos de teste. [nao verificado]

## 3. O que mudou com o ajudante de escala

| Execução | E6 | E7 |
|---|---|---|
| Diagnóstico anterior, x2 | 0 pendentes, esperava 1 | 0 pendentes, esperava 1 |
| `03088e092`, x1 | Falha na integridade da perdedora | Falha na contagem de chamados |

Referência das asserções atuais em `app/ponto/tests/test_envio_justificativa_unico.py:88–101,137–143`.

O ajudante atual cria vínculo de escala e gera células pela porta existente. E6 usa jornada 19–07 e E7 usa 06–15. (`app/ponto/tests/test_envio_justificativa_unico.py:111–128,209,220`)

O mecanismo que explica a diferença é a grade. Sem vínculo, classifica o dia como folga. O cartório pode encerrar as cobranças e rejeitar automaticamente a justificativa. Com vínculo real, o dia adquire os marcos previstos e permite conservar a pendência. (`app/escala/utils.py:1746–1753,1923–1956`; `app/chamados/juizes.py:507–521`; `app/ponto/services/cartorio.py:1713–1714,1843–1859`; `app/ponto/services/justificativa.py:474–487,570`)

**Houve mudança no ponto da falha, com ambos os testes ainda vermelhos.** A comparação direta com `cc1980ceb` está **[nao verificado]**, pois a cópia não disponibiliza histórico Git e o diagnóstico x2 não identifica seu SHA.

## 4. Menor cura na origem

**E7 primeiro.** Em `app/chamados/reconciliador.py:1025–1038`, proteger o nascimento de uma cobrança c2 consultando o C8 sobre o universo canônico de cobranças do dia. Preservar a costura legítima da cobrança existente e a recusa de destino ambíguo. (`app/chamados/juizes.py:2505–2522`; `app/chamados/services/disputa_emissao.py:170–178`)

**E6 depois.** Em `app/ponto/tests/test_envio_justificativa_unico.py:214–215`, preparar a fixture pelo cartório antes de fotografar a perdedora. Conferir como pré-condição os dois chamados vivos e a eleição da cobrança mais nova. A cura anterior do c2 protege também contra uma possível terceira cobrança durante essa preparação. (`app/ponto/services/cartorio.py:2152–2168`; `app/chamados/reconciliador.py:1025–1038`)

**Leis aplicáveis**

- **L-001** — cura na origem. `app/docs/LEIS.md:59`; `CLAUDE.md:11–12`.
- **L-061** — autoridade da lâmpada. `app/docs/LEIS.md:97`; `app/docs/CORTES.md:429`.
- **L-099** — coerência estrutural diante dos dados existentes. `app/docs/LEIS.md:124`.
- **SELO-FECHAR3-QUEM-SOBREVIVE** — eleição da cobrança mais nova pelo C8. `app/docs/CORTES.md:517`.

Preservar integralmente as asserções das linhas 142 e 143. A confirmação de 74/74 verdes após as curas propostas está **[nao verificado]**.

## 18/12 20:32 · sessao d39aa88f1cbb · - · - · origem=Ronald (tmux)

**E6 — Falha de preparação da fixture.** O teste espera que a cobrança perdedora permaneça integralmente igual ao snapshot. O anexo mostra mudança em `contexto_json`, com `_marco_por='lampada_da_celula'`. O escritor é `_espelhar_marcos`, que chama `renovar_contexto` e grava `contexto_json` e `atualizado_em`. `app/ponto/tests/test_envio_justificativa_unico.py:142`, `app/ponto/management/commands/detectar_ausencias.py:548–573`, `app/chamados/services/contexto.py:52,82–104`.

O POST cria a justificativa pendente, acordando o cartório, que espelha os marcos apagados na cobrança existente. Caminho:

- `app/ponto/views.py:1575–1642`
- `app/ponto/services/justificativa.py:76–90,163–174`
- `app/ponto/signals.py:197–204,97–114`
- `app/ponto/services/cartorio.py:2479–2485,1113,2132–2168`

A fixture usa `bulk_create`, omitindo os signals do núcleo e do cartório, além de fabricar cobranças sem marcos e com data JSON divergente da célula. `app/ponto/tests/test_envio_justificativa_unico.py:48–58,208–216`, `app/ponto/signals.py:1–5,45–48,90–95`.

**Produção:** há caminhos que admitem cobranças sem marcos, inclusive falha no mapeamento e ausência de ata. A ocorrência atual da combinação exata fabricada pelo teste permanece [não verificado]. `app/ponto/management/commands/detectar_ausencias.py:480–502`, `app/chamados/reconciliador.py:879–903,1100–1112`.

**Cura proposta:** em E6, criar a velha `batida_ausente` com JSON do dia D, manter o JSON D+1 na nova para preservar o exercício da eleição pelo dia da célula e chamar `cartorio.julgar_celula` antes de capturar `antes`. A chave canônica da velha permite que eventual reemissão C2 encontre a cobrança existente. Confirmar os dois IDs vivos previamente e manter todas as asserções existentes. `app/ponto/tests/test_envio_justificativa_unico.py:208–217`, `app/chamados/reconciliador.py:1025–1029,1100–1112`, `app/chamados/models.py:1005–1024`. Resultado após a cura [não verificado].

A lei exige corrigir a origem, ler a autoridade existente e preservar seu escritor canônico. `app/docs/LEIS.md:59–60`, `app/docs/CORTES.md:64`, `CLAUDE.md:11–16,22–30`.

_4524 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
