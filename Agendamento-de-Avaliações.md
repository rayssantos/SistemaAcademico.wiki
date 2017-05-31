DESCRIÇÃO

Marcar uma avaliação a ser feita por alguma turma
ATORE(S)

Professor
PRÉ-CONDIÇÕES

Cadastrar aluno
Cadastrar turma
Cadastrar disciplina
Cadastrar professor
FLUXO PRINCIPAL

Usuário acessa a tela de agendar avaliação
Sistema mostra a seleção das turmas na qual o professor dá aula
Usuário seleciona a(s) turma(s) para a qual será marcada uma avaliação e clica em agendar uma prova
Abre uma janela para o usuário inserir a disciplina, os assuntos e a data que ocorrerá a prova
Usuário clica em "Finalizar agendamento"
Validar RN1 (Validar data)
Sistema atualiza as avaliações para os alunos poderem consultar
FLUXOS ALTERNATIVOS

Fluxo alternativo - Passo 6 (Validar data)

Usuário digita uma data no passado ou em um feriado ou num horário que já existe uma prova marcada
O sistema exibe mensagem "Data não permitida"
O sistema NÃO efetua o agendamento
ESTRUTURA DE DADOS

NOTAS DO ALUNOS
REGRAS DE NEGÓCIO

RN1 (Validar data)

O sistema não pode permitir marcar uma data no passado ou em feriados
Não pode marcar duas provas no mesmo horário