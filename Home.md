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
![Captura de tela 2023-09-29 040443](https://github.com/Gvelecico/code-review/assets/101369072/4a29dd64-31b7-4a7f-8db7-00c4ee6e7c94)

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


![Captura de tela 2023-09-29 150350](https://github.com/Gvelecico/code-review/assets/101369072/d3551f67-1e23-4e9a-b99c-db66d00e245e)

# 2  Projeto Orientado a Objetos

2.1 Diagrama de Classes Principal


![Captura de tela 2023-09-29 150507](https://github.com/Gvelecico/code-review/assets/101369072/68c5cc5c-0497-4d7f-a29e-14051ccc7c54)

2.2 Diagrama de Classes de interação

![Captura de tela 2023-09-29 150546](https://github.com/Gvelecico/code-review/assets/101369072/79e6d0fd-b58f-4af2-981d-8d31f0485a14)

2.3 Diagrama de Seqüência – Inserir dinheiro

![Captura de tela 2023-09-29 150712](https://github.com/Gvelecico/code-review/assets/101369072/149b1b9e-4e7f-4867-a429-654ebff3147d)

2.4 Diagrama de Seqüência – Solicitar bilhete

![Captura de tela 2023-09-29 150905](https://github.com/Gvelecico/code-review/assets/101369072/fbc7b205-8042-4ddf-aaec-b26a49440c72)

2.5 Diagrama de Seqüência – Solicitar troco

![Captura de tela 2023-09-29 150941](https://github.com/Gvelecico/code-review/assets/101369072/ecf8d601-56d4-42e8-9ae8-5957825473ba)


