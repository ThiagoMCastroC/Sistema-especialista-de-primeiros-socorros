% SISTEMA ESPECIALISTA DE TRIAGEM DE PRIMEIROS SOCORROS 

:- dynamic sim/1, nao/1.

% INTERFACE E PONTO DE ENTRADA
iniciar :-
    limpar_memoria,
    exibir_cabecalho,
    (   hipotese(Urgencia, Diagnostico, Conduta, Trilha)
    ->  exibir_resultado(Urgencia, Diagnostico, Conduta, Trilha)
    ;   exibir_inconclusivo
    ).

exibir_cabecalho :-
    nl,
    writeln('======================================================================'),
    writeln('         SISTEMA ESPECIALISTA DE TRIAGEM DE PRIMEIROS SOCORROS        '),
    writeln('======================================================================'),
    writeln('AVISO: Prototipo academico de apoio a decisao. Em qualquer emergencia'),
    writeln('grave ou duvida, ligue imediatamente para o SAMU (192) ou Bombeiros (193).'),
    writeln('----------------------------------------------------------------------'),
    writeln('Instrucoes: Digite s. (sim), n. (nao) ou porque. (explicar pergunta).'),
    writeln('======================================================================').

exibir_resultado(Urgencia, Diagnostico, Conduta, Trilha) :-
    nl,
    writeln('======================================================================'),
    writeln('                        RESULTADO DA TRIAGEM                          '),
    writeln('======================================================================'),
    format('CLASSIFICACAO : ~w~n', [Urgencia]),
    format('QUADRO PROVAVEL: ~w~n', [Diagnostico]),
    writeln('----------------------------------------------------------------------'),
    writeln('CONDUTA RECOMENDADA:'),
    format('  ~w~n', [Conduta]),
    writeln('----------------------------------------------------------------------'),
    writeln('COMO CHEGUEI A ESSA CONCLUSAO (Trilha de Inferencia):'),
    exibir_trilha(Trilha),
    writeln('======================================================================'),
    nl.

exibir_inconclusivo :-
    nl,
    writeln('======================================================================'),
    writeln('                        TRIAGEM INCONCLUSIVA                          '),
    writeln('======================================================================'),
    writeln('Os sintomas informados nao correspondem a nenhuma regra especifica'),
    writeln('desta base de conhecimento. Mantenha a vitima em observacao e procure'),
    writeln('orientacao medica profissional (ou ligue 192 em caso de agravamento).'),
    writeln('======================================================================'),
    nl.


% MOTOR DE INFERENCIA COM MEMORIZACAO E EXPLICABILIDADE

limpar_memoria :-
    retractall(sim(_)),
    retractall(nao(_)).

verificar(Sintoma) :-
    sim(Sintoma), !.
verificar(Sintoma) :-
    nao(Sintoma), !, fail.
verificar(Sintoma) :-
    perguntar(Sintoma, Resposta),
    Resposta == s.

negar(Sintoma) :-
    nao(Sintoma), !.
negar(Sintoma) :-
    sim(Sintoma), !, fail.
negar(Sintoma) :-
    perguntar(Sintoma, Resposta),
    Resposta == n.

perguntar(Sintoma, Resposta) :-
    pergunta(Sintoma, TextoPergunta),
    format('~n[?] ~w~n    Responda (s. / n. / porque.): ', [TextoPergunta]),
    catch(read(Entrada), _, Entrada = entrada_invalida),
    tratar_entrada(Entrada, Sintoma, Resposta).

tratar_entrada(porque, Sintoma, Resposta) :- !,
    motivo(Sintoma, TextoMotivo),
    format('    -> JUSTIFICATIVA: ~w~n', [TextoMotivo]),
    perguntar(Sintoma, Resposta).

tratar_entrada(s, Sintoma, s) :- !,
    assertz(sim(Sintoma)).

tratar_entrada(n, Sintoma, n) :- !,
    assertz(nao(Sintoma)).

tratar_entrada(_, Sintoma, Resposta) :-
    writeln('    [!] Entrada invalida. Digite exatamente s., n. ou porque. (seguido de ponto).'),
    perguntar(Sintoma, Resposta).

exibir_trilha([]).
exibir_trilha([confirmado(Atomo)|Resto]) :-
    descricao_evidencia(Atomo, Descricao),
    format('  [+] CONFIRMADO: ~w~n', [Descricao]),
    exibir_trilha(Resto).
exibir_trilha([descartado(Atomo)|Resto]) :-
    descricao_evidencia(Atomo, Descricao),
    format('  [-] DESCARTADO: ~w~n', [Descricao]),
    exibir_trilha(Resto).


% BASE DE CONHECIMENTO 

estavel_para_triagem_secundaria :-
    verificar(consciente),
    negar(dificuldade_respirar),
    negar(sangramento_intenso).

% 1. Parada Cardiorrespiratoria (PCR)
hipotese(
    'CRITICA (Risco Iminente de Vida)',
    'Suspeita de Parada Cardiorrespiratoria (PCR)',
    'Ligue imediatamente para o SAMU (192). Coloque a vitima de costas em superficie rigida e inicie compressoes toracicas continuas (100 a 120 por minuto) no centro do peito ate a chegada do socorro.',
    [descartado(consciente), descartado(respirando)]
) :-
    negar(consciente),
    negar(respirando).

% 2. Inconsciencia com Respiracao Preservada
hipotese(
    'CRITICA (Emergencia Medica)',
    'Inconsciencia com Respiracao Preservada (Desmaio / Sincope)',
    'Ligue para o SAMU (192). Coloque a vitima de lado (Posicao Lateral de Seguranca) para evitar engasgo com saliva ou vomito, afrouxe roupas apertadas e monitore a respiracao.',
    [descartado(consciente), confirmado(respirando)]
) :-
    negar(consciente),
    verificar(respirando).

% 3. Engasgo Grave (Obstrucao Total das Vias Aereas)
hipotese(
    'CRITICA (Emergencia Imediata)',
    'Engasgo Grave (Obstrucao Total das Vias Aereas)',
    'Execute imediatamente a Manobra de Heimlich (compressoes abdominais para dentro e para cima acima do umbigo). Se a vitima perder a consciencia, inicie RCP e ligue 192.',
    [confirmado(consciente), confirmado(dificuldade_respirar), confirmado(incapaz_tossir_falar)]
) :-
    verificar(consciente),
    verificar(dificuldade_respirar),
    verificar(incapaz_tossir_falar).

% 4. Crise Respiratoria ou Engasgo Parcial
hipotese(
    'ALTA (Atencao Medica Urgente)',
    'Dificuldade Respiratoria Aguda ou Engasgo Parcial',
    'Mantenha a vitima sentada e calma. Se for engasgo parcial, incentive-a a tossir com forca (NAO faca manobra de Heimlich nem bata nas costas). Se persistir falta de ar, acione o SAMU (192).',
    [confirmado(consciente), confirmado(dificuldade_respirar), descartado(incapaz_tossir_falar)]
) :-
    verificar(consciente),
    verificar(dificuldade_respirar),
    negar(incapaz_tossir_falar).

% 5. Hemorragia Grave
hipotese(
    'CRITICA (Emergencia Medica)',
    'Hemorragia Externa Grave',
    'Ligue para o SAMU (192). Faca compressao direta e firme sobre o ferimento usando um pano limpo ou gaze. Nao remova panos encharcados; adicione outros por cima e mantenha a pressao.',
    [confirmado(consciente), descartado(dificuldade_respirar), confirmado(sangramento_intenso)]
) :-
    verificar(consciente),
    negar(dificuldade_respirar),
    verificar(sangramento_intenso).

% 6. Suspeita de Fratura ou Luxacao
hipotese(
    'MODERADA (Encaminhamento Hospitalar)',
    'Suspeita de Fratura Ossea ou Luxacao',
    'Nao tente colocar o osso ou articulacao no lugar. Imobilize o membro na posicao em que se encontra usando talas improvisadas e encaminhe a vitima ao pronto-socorro.',
    [confirmado(consciente), descartado(dificuldade_respirar), descartado(sangramento_intenso),
     confirmado(trauma_queda_impacto), confirmado(deformidade_ou_incapacidade_mover)]
) :-
    estavel_para_triagem_secundaria,
    verificar(trauma_queda_impacto),
    verificar(deformidade_ou_incapacidade_mover).

% 7. Entorse ou Contusao Leve
hipotese(
    'LEVE (Cuidados Locais e Observacao)',
    'Entorse ou Contusao Muscular Leve',
    'Aplique repouso no membro afetado, faca compressa fria (gelo envolto em pano) por 15 minutos e mantenha a regiao elevada. Procure avaliacao medica se a dor piorar.',
    [confirmado(consciente), descartado(dificuldade_respirar), descartado(sangramento_intenso),
     confirmado(trauma_queda_impacto), descartado(deformidade_ou_incapacidade_mover), confirmado(dor_inchaco_local)]
) :-
    estavel_para_triagem_secundaria,
    verificar(trauma_queda_impacto),
    negar(deformidade_ou_incapacidade_mover),
    verificar(dor_inchaco_local).

% 8. Queimadura de 2o ou 3o Grau
hipotese(
    'MODERADA A ALTA (Avaliacao Medica Necessaria)',
    'Queimadura Profunda (2o ou 3o Grau)',
    'Resfrie a area apenas com agua corrente em temperatura ambiente por 10 a 15 minutos. NAO estoure bolhas, nao passe pomadas, manteiga ou pasta de dente, e procure atendimento medico.',
    [confirmado(consciente), descartado(dificuldade_respirar), descartado(sangramento_intenso),
     descartado(trauma_queda_impacto), confirmado(contato_calor_quimico), confirmado(bolhas_ou_pele_esbranquicada)]
) :-
    estavel_para_triagem_secundaria,
    negar(trauma_queda_impacto),
    verificar(contato_calor_quimico),
    verificar(bolhas_ou_pele_esbranquicada).

% 9. Queimadura de 1o Grau / Solar
hipotese(
    'LEVE (Cuidados Locais)',
    'Queimadura Superficial (1o Grau ou Solar)',
    'Resfrie a pele com agua fria ou compressas umidas, aplique hidratante neutro sem alcool e ofereca bastante agua para hidratacao oral.',
    [confirmado(consciente), descartado(dificuldade_respirar), descartado(sangramento_intenso),
     descartado(trauma_queda_impacto), confirmado(contato_calor_quimico),
     descartado(bolhas_ou_pele_esbranquicada), confirmado(vermelhidao_ardencia_local)]
) :-
    estavel_para_triagem_secundaria,
    negar(trauma_queda_impacto),
    verificar(contato_calor_quimico),
    negar(bolhas_ou_pele_esbranquicada),
    verificar(vermelhidao_ardencia_local).

% 10. Insolacao / Exaustao Termica
hipotese(
    'MODERADA (Resfriamento e Observacao)',
    'Insolacao ou Exaustao pelo Calor',
    'Leve a pessoa imediatamente para um local fresco e ventilado, remova excesso de roupas, aplique panos umidos no pescoco e axilas e ofereca agua fresca em pequenos goles se estiver bem alerta.',
    [confirmado(consciente), descartado(dificuldade_respirar), descartado(sangramento_intenso),
     descartado(trauma_queda_impacto), descartado(contato_calor_quimico),
     confirmado(exposicao_sol_calor), confirmado(tontura_pele_quente_seca)]
) :-
    estavel_para_triagem_secundaria,
    negar(trauma_queda_impacto),
    negar(contato_calor_quimico),
    verificar(exposicao_sol_calor),
    verificar(tontura_pele_quente_seca).

% 11. Corte Superficial ou Escoriacao
hipotese(
    'LEVE (Cuidados Basicos de Higiene)',
    'Corte Superficial ou Escoriacao Leve',
    'Lave bem o ferimento com agua corrente e sabao neutro para remover sujeiras, seque suavemente com gaze limpa e cubra com curativo adesivo.',
    [confirmado(consciente), descartado(dificuldade_respirar), descartado(sangramento_intenso),
     descartado(trauma_queda_impacto), descartado(contato_calor_quimico),
     descartado(exposicao_sol_calor), confirmado(ferimento_superficial_pele)]
) :-
    estavel_para_triagem_secundaria,
    negar(trauma_queda_impacto),
    negar(contato_calor_quimico),
    negar(exposicao_sol_calor),
    verificar(ferimento_superficial_pele).


% DICIONARIO DE PERGUNTAS E JUSTIFICATIVAS

pergunta(consciente, 'A vitima esta acordada e responde quando chamada ou tocada?').
motivo(consciente, 'Avaliar o nivel de consciencia e o primeiro passo para descartar parada cardiaca ou desmaio.').
descricao_evidencia(consciente, 'Vitima consciente e responsiva').

pergunta(respirando, 'Ha movimento visivel do torax ou fluxo de ar na boca/nariz?').
motivo(respirando, 'Confirmar se ha necessidade imediata de iniciar manobras de reanimacao (RCP).').
descricao_evidencia(respirando, 'Presenca de movimentos respiratorios').

pergunta(dificuldade_respirar, 'A vitima apresenta falta de ar intensa ou sinais de sufocamento?').
motivo(dificuldade_respirar, 'Verificar se as vias aereas estao livres antes de investigar outras lesoes.').
descricao_evidencia(dificuldade_respirar, 'Dificuldade respiratoria ou sufocamento').

pergunta(incapaz_tossir_falar, 'A vitima leva as maos ao pescoco sem conseguir tossir ou emitir som?').
motivo(incapaz_tossir_falar, 'Diferenciar um engasgo parcial de uma obstrucao total que exige manobra de Heimlich.').
descricao_evidencia(incapaz_tossir_falar, 'Incapacidade total de tossir ou falar').

pergunta(sangramento_intenso, 'Ha sangramento abundante, continuo ou em jato que nao para facilmente?').
motivo(sangramento_intenso, 'Identificar risco de choque hipovolemico por perda rapida de sangue.').
descricao_evidencia(sangramento_intenso, 'Sangramento abundante ou continuo').

pergunta(trauma_queda_impacto, 'O problema foi causado por queda, pancada forte ou torcao?').
motivo(trauma_queda_impacto, 'Direcionar a triagem para lesoes musculoesqueleticas ou osseas.').
descricao_evidencia(trauma_queda_impacto, 'Historico recente de queda, impacto ou torcao').

pergunta(deformidade_ou_incapacidade_mover, 'O membro parece torto, fora do lugar ou totalmente impossivel de movimentar?').
motivo(deformidade_ou_incapacidade_mover, 'Distinguir uma possivel fratura ou luxacao de uma entorse simples.').
descricao_evidencia(deformidade_ou_incapacidade_mover, 'Deformidade visivel ou incapacidade de movimentacao').

pergunta(dor_inchaco_local, 'Ha dor localizada e inchaco leve ou moderado na regiao atingida?').
motivo(dor_inchaco_local, 'Confirmar sinais inflamatorios tipicos de contusao ou entorse leve.').
descricao_evidencia(dor_inchaco_local, 'Dor e inchaco localizados').

pergunta(contato_calor_quimico, 'Houve contato com fogo, liquido quente, superficie aquecida, sol intenso ou produto quimico?').
motivo(contato_calor_quimico, 'Identificar lesoes termicas ou quimicas na pele.').
descricao_evidencia(contato_calor_quimico, 'Exposicao direta a fonte de calor ou agente quimico').

pergunta(bolhas_ou_pele_esbranquicada, 'A pele apresenta bolhas, aspecto esbranquicado ou carbonizado?').
motivo(bolhas_ou_pele_esbranquicada, 'Determinar se a queimadura atingiu camadas profundas (2o ou 3o grau).').
descricao_evidencia(bolhas_ou_pele_esbranquicada, 'Presenca de bolhas ou alteracao profunda da pele').

pergunta(vermelhidao_ardencia_local, 'A pele esta apenas avermelhada, quente e ardendo, sem bolhas?').
motivo(vermelhidao_ardencia_local, 'Confirmar queimadura superficial de 1o grau para orientar cuidados locais.').
descricao_evidencia(vermelhidao_ardencia_local, 'Vermelhidao e ardencia superficial sem bolhas').

pergunta(exposicao_sol_calor, 'A pessoa ficou exposta a calor intenso ou esforco fisico sob o sol recentemente?').
motivo(exposicao_sol_calor, 'Investigar quadros sistemicos causados por hipertermia.').
descricao_evidencia(exposicao_sol_calor, 'Exposicao prolongada ao calor ou sol').

pergunta(tontura_pele_quente_seca, 'Ha tontura, dor de cabeca, fraqueza ou pele muito quente e seca?').
motivo(tontura_pele_quente_seca, 'Confirmar sinais classicos de insolacao ou exaustao pelo calor.').
descricao_evidencia(tontura_pele_quente_seca, 'Tontura, fraqueza ou pele muito quente').

pergunta(ferimento_superficial_pele, 'Existe um corte raso ou arranhao restrito a camada superficial da pele?').
motivo(ferimento_superficial_pele, 'Validar que se trata de um ferimento menor passivel de higienizacao basica.').
descricao_evidencia(ferimento_superficial_pele, 'Corte raso ou escoriacao superficial').
