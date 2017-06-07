### Cadastro de disciplina

### DESCRIÇÃO
O sistema cadastra no banco de dados as disciplinas de acordo com o curso e as opções do aluno.

### ATORES

1. Secretário


### PRÉ-CONDIÇÕES
1. Cadastro professores

2.Cadastro disciplina

### FLUXO PRINCIPAL
1. Secretário acessa o cadastro de disciplinas

2. O Sistema exibe as disciplinas já cadastradas (exibir todos os campos do cadastro)

3. Usuário seleciona opção "Cadastrar Disciplina"

4. Sistema exibe a tela de cadastro de disciplinas(NOME, CURSO, PROFESSOR, CARGA HORÁRIA)

5. Usuário preenche todos os campos  e seleciona a opção "salvar"

6. Sistema valida se o usuário está cadastrado no sistema. 

7.  O Sistema exibe mensagem  "Disciplina salva com sucesso"

### FLUXOS ALTERNATIVOS
Caso o usuário não esteja cadastrado em nenhum curso não será possível cadastrar a disciplina

Caso a disciplina desejada já esteja cadastrada, o sistema deverá reproduzir um alerta "Disciplina já cadastrada"

### ESTRUTURA DE DADOS

1. CURSO

2. NOME DO PROFESSOR

3. NOME DA DISCIPLINA

4. NOME DO ALUNO

5. CARGA HORÁRIA

### REGRAS DE NEGÓCIO

RN1. O sistema não deve cadastrar disciplinas com o mesmo nome

RN2. O aluno precisa estar cadastrado em algum curso para poder ter o cadastro de disciplina

RN3. O aluno deverá se cadastrar apenas nas disciplinas que correspondam ao ano atual de seu curso.
