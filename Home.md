# 1 Engenharia de Requisitos

As estações de trem freqüentemente fornecem máquinas de vender bilhetes que imprimem
um bilhete quando um cliente insere a quantia correta para pagar a passagem. As
máquinas mantêm uma soma total da quantidade de dinheiro que coletou durante toda
sua operação. 


# 1.1 Catálogo dos Atores 

| Ator       | Descrição | 
|------------|-------|
| Cliente      | Usuário da máquina de vender bilhetes.| 

# 1.2 Diagrama dos Casos de Uso
![1](https://github.com/Gvelecico/code-review/assets/101369072/8e705edb-6c8e-434f-88a4-740122958899)


# 1.3  Especificação dos Casos de Uso 
CSU01 – Inserir dinheiro 
| Identificador      | CSU01| 
|------------|-------|
| Nome     | Cliente| 
| Atores      | Uma quantia de dinheiro é inserida na máquina. É importanteressaltar que essa quantia sempre é representada por uma únicanota de papel-moeda.
| Complexidade     | Médio| 
| Regras de Negócio     | N/D| 
| Pré-condições     | N/D| 
| Pós-condição     | O valor inserido é adicionado ao saldo total disponível.| 
| Pontos de Inclusão     | N/D| 
| Pontos de Extensão    | N/D| 

| Fluxo Principal   | | 
|------------|-------|
| Ações do Ator      | Ações do Sistema| 
| 1. O Cliente insere uma nota de papelmoeda     | | 
|    | 2. O Sistema mostra uma mensageminformando para o Cliente aguardaralguns instantes.| 
|    | 3. O Sistema valida a nota de papel-moeda inserida| 
|    | 4. O Sistema adiciona o valor ao saldodisponível.| 
|    | 5. O Sistema informa que a nota de papelmoeda foi aceita.| 
|    | 6. O sistema informa o saldo atual. Casode Uso é encerrado| 

| Fluxo de Exceção 1: 3a. O Sistema não valida a nota de papel-moeda.  | | 
|------------|-------|
| Ações do Ator      | Ações do Sistema| 
| |1. O Sistema devolve a nota de papelmoeda | 
|    | 2. Enquanto o Cliente não retirar a nota depapel-moeda, o Sistema informa que anota de papel-moeda é inválida.| 
| 3. O Cliente retira a nota de papel-moeda   | | 
|    | 4. Volta ao passo 6 do Fluxo Principal.| 


1.3.2 CSU02 – Solicitar bilhete

| Identificador      | CSU02| 
|------------|-------|
| Nome   | Solicitar bilhete| 
| Atores     | Cliente |
| Sumário    | Um único bilhete de transporte é impresso| 
| Complexidade     | Fácil| 
| Regras de Negócio     | N/D| 
| Pós-condição     | Um bilhete é impresso e seu valor é debitado do saldo disponível.| 
| Pontos de Inclusão     | N/D| 
| Pontos de Extensão    | N/D| 


| Fluxo Principal   | | 
|------------|-------|
| Ações do Ator      | Ações do Sistema| 
| 1. O Cliente solicita impressão do bilhetede transporte.    | | 
|    | 2. O Sistema verifica o saldo e emite obilhete.| 
|    | 3. O sistema informa o saldo atual. Casode Uso é encerrado.| 


| Fluxo de Exceção 1: 2a. O saldo é insuficiente para emissão do bilhete.  | | 
|------------|-------|
| Ações do Ator      | Ações do Sistema| 
| 1. O Cliente solicita impressão do bilhete de transporte. |2. O Sistema informa que o saldo é insuficiente. | 
|    | 3. Volta ao passo 3 do Fluxo Principal.| 


1.3.2 CSU03 – Solicitar troco

| Identificador      | CSU03| 
|------------|-------|
| Nome     | Solicitar troco| 
| Sumário    | O troco é devolvido. Vale ressaltar que o troco também é emnota de papel-moeda.| 
| Complexidade     | Fácil| 
| Regras de Negócio     | N/D| 
| Pré-condições     | Controle| 
| Pós-condição     | O valor inserido é adicionado ao saldo total disponível.| 
| Pontos de Inclusão     | N/D| 
| Pontos de Extensão    | N/D| 

| Fluxo Principal   | | 
|------------|-------|
| Ações do Ator      | Ações do Sistema| 
| 1. O Cliente solicita devolução do saldorestante como troco.   | | 
|    | 2. O Sistema verifica o saldo e devolve aquantidade do saldo em notas de papelmoeda| 
|    | 3. O Sistema zera o valor do saldo.| 
|    | 4. O sistema informa o saldo atual. Casode Uso é encerrado.| 


# 1.4  Protótipos

1.4.1 Tela principal

![2](https://github.com/Gvelecico/code-review/assets/101369072/77d27d3a-ff95-49f2-ad76-c31eeb4184b0)



# 2  Projeto Orientado a Objetos

2.1 Diagrama de Classes Principal

![3](https://github.com/Gvelecico/code-review/assets/101369072/be5d253a-5a92-4249-918f-9bef5cecf6aa)



2.2 Diagrama de Classes de interação

![4](https://github.com/Gvelecico/code-review/assets/101369072/ca2d6655-060f-4b0b-88f6-60e419718694)


2.3 Diagrama de Seqüência – Inserir dinheiro

![5](https://github.com/Gvelecico/code-review/assets/101369072/bc24d4f8-b137-4f6c-906a-c64b4f2bdf12)

2.4 Diagrama de Seqüência – Solicitar bilhete

![6](https://github.com/Gvelecico/code-review/assets/101369072/f85a27e6-8d5f-4c2b-8bf0-c9cef3188a7e)


2.5 Diagrama de Seqüência – Solicitar troco


![7](https://github.com/Gvelecico/code-review/assets/101369072/ced7564a-6b00-4a93-b179-700e7d2765bd)


