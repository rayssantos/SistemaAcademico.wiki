### Cadastro de Turmas

### DESCRIÇÃO
O sistema cadastrará as turmas no banco de dados do sistema 

### ATORES
1. Secretário


### PRÉ-CONDIÇÕES
1. Cadastrar aluno


### Fluxo principal
1.Secretário acessa o cadastro de turmas

2. O Sistema exibe as turmas já cadastradas (exibir todos os campos do cadastro)

3. Usuário seleciona opção "Cadastrar turma"

4. Sistema exibe a tela de cadastro de turma(NÚMERO, CURSO, DISCIPLINA, PROFESSOR, CARGA HORÁRIA)

5. Usuário preenche todos os campos  e seleciona a opção "salvar"

6. Sistema valida se a turma está cadastrado no sistema. 

7. O Sistema exibe mensagem  "Turma cadastrada com sucesso"

### FLUXOS ALTERNATIVO

Caso a turma desejada já esteja cadastrada, o sistema deverá reproduzir um alerta "Turma já cadastrada"

### ESTRUTURA DE DADOS
1. CURSO

2. NOME DO PROFESSOR

3. NOME DA DISCIPLINA

4. CARGA HORÁRIA

### REGRAS DE NEGÓCIO

RN1. O sistema não deve cadastrar turmas com o mesmo id

