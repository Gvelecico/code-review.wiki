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
| Atores      | Cliente| 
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



