
# Impressão do carnê

### DESCRIÇÃO
O sistema irá gerar um pdf em forma de boleto contendo o carnê para impressão

### ATORES
1.Secretário

2.Sistema externo

### PRÉ-CONDIÇÕES
1. Cadastro aluno


### FLUXO PRINCIPAL
1. O usuário,nesse caso, o secretário, após fazer todo cadastro do aluno e curso clica em botão para gerar mensalidade("finalizar matricula")
 
2. O sistema externo pega todas as informações, calcula e gera os valores mensais

3. O usuário, após clicar para gerar as mensalidade, clica no botão imprimir

### FLUXOS ALTERNATIVOS
1. O sistema não irá gerar nenhuma mensalidade caso o aluno ou responsável não esteja cadastrado no sistema

2.O sistema não irá gerar a mensalidade caso a forma de pagamento não for selecionada

### ESTRUTURA DE DADOS 
1.Cadastro usuário

2.Cadastro responsável


### REGRAS DE NEGÓCIO

RN1 É necessário que o responsável do aluno esteja cadastrado no sistema pois os dados do mesmo precisam constar na mensalidade
