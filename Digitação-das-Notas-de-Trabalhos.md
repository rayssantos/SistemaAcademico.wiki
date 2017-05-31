DESCRIÇÃO

Inserir notas dos trabalhos no sistema
ATORE(S)

Professor
PRÉ-CONDIÇÕES

Cadastrar aluno
Cadastrar turma
Cadastrar disciplina
Cadastrar professor
FLUXO PRINCIPAL

Usuário acessa a tela de gerenciamento de notas de trabalho dos alunos
Sistema mostra a seleção de turmas na qual o professor dá aula (apenas do ano letivo atual)
Usuário seleciona turma na qual está o(s) aluno(s) que terá sua nota inserida
Sistema vai exibir alunos enturmados naquela turma, com um text box para a nota de cada trabalho feita
Usuário digita as notas dos alunos no text box
Usuário clica em "ATUALIZAR NOTA DOS TRABALHOS"
Validar RN1 (Validar nota)
Sistema vai atualizar a tela de gerenciamento de notas de trabalho do aluno
FLUXOS ALTERNATIVOS

Fluxo alternativo - Passo 7 (Validar nota)

Usuário digita uma nota inválida
O sistema exibe a mensagem "Nota inválida!"
O sistema não efetua a atualização e deixa como estava antes
ESTRUTURA DE DADOS

Digitar nota

CPF ALUNO
NÚMERO TURMA
NOTA
REGRAS DE NEGÓCIO

RN1 Validar a amplitude da nota

Sistema não pode aceitar nota maior que 10.0
Sistema não pode aceitar nota menor que 0.0