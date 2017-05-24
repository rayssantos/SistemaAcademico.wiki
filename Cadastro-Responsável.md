### Cadastro responsável

### DESCRIÇÃO
O sistema irá cadastrar as informações do responsável pelo aluno no banco de dados do sistema acadêmico.

### ATORES
1. Secretário

### PRÉ-CONDIÇÕES
1. Cadastrar aluno 

2. Cadastrar curso


### FLUXO PRINCIPAL

1. A secretária responsável pelo cadastramento acessa o sistema com seu perfil de usuário;

2. Acessa a tela de cadastros 

3. A secretária inseri informações sobre o responsável (Nome, CPF, Endereço, Data de nascimento)

4. Salvar todos os dados

5. O cadastro é gerado após a confirmação do sistema através da mensagem "Cadastro efetuado com sucesso!"

### FLUXOS ALTERNATIVOS
1. Responsável já tem cadastro no sistema

2. Caso o responsável já tenha cadastro no sistema, é exibido a mensagem de alerta "Já possui cadastro".

3. CPF não registrado;

4. Caso o responsável esteja com o CPF inativo



### ESTRUTURA DE DADOS 
1. Nome 

2. CPF 

3. CPF 

4. Telefone 

5. Endereço

### REGRAS DE NEGÓCIO 
RN1. É indispensável que o responsável tenha CPF

RN2. O Sistema deve negar a realização do cadastro caso houver cadastro feito com CPF utilizado