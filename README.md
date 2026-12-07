# Projeto Finanças — Prova Final

* **Aluno:** Guilherme Santos Rocha
* **Matrícula:** 202421329
* **Curso:** Engenharia de Software
* **Disciplina:** Back End
* **Professor:** Alvaro Leiroz
* **Repositório GitHub:** https://github.com/GuiRochaDev/financasFinal.git

## Questões Objetivas

* **Questão 1 — Letra D** 
* **Questão 2 — Letra B** 
* **Questão 3 — Letra C** 
* **Questão 4 — Letra A** 

## Questões Discursivas

### Questão 5 

**Resposta:**
O back end nao e apenas o banco de dados; o banco e somente a camada de armazenamento. O back end e toda a parte da aplicacao que roda no servidor e engloba o recebimento das requisicoes, as regras de negocio, validacoes de dados, seguranca/autenticacao e a comunicacao com o banco de dados.
Em uma API REST, a comunicacao cliente-servidor funciona por meio do protocolo HTTP: o cliente envia uma requisicao para uma URL informando um verbo HTTP e, quando necessario, dados no corpo. O servidor  processa essa requisicao, aplica as regras, acessa o banco de dados e devolve uma resposta HTTP contendo um status code e os dados solicitados.
Na requisicao GET /api/transacoes/:
- Recurso: transacoes (/api/transacoes/)
- Verbo HTTP: GET (consulta/leitura de dados)
- Formato da resposta: JSON (lista de objetos representando as transacoes)
- Status code esperado: 200 OK


### Questão 6

**a)**
  Um relacionamento 1:N significa que um registro de um lado pode se relacionar com varios registros do outro lado, enquanto cada registro do lado "muitos" pertence a apenas um registro do lado "um". 
  No financas, um Usuario tem varias transacoes e uma Categoria aparece em varias transacoes, mas cada Transacao pertence a um unico usuario e a uma unica categoria. 
  A ForeignKey fica no model Transacao (lado N), porque cada transacao precisa apontar para o unico usuario e a unica categoria a que pertence; nao seria possivel guardar varios IDs de transacoes em uma unica coluna de Usuario ou Categoria.


**b)** 
Com on_delete=models.CASCADE, ao apagar um usuario, todas as transacoes vinculadas a esse usuario sao apagadas automaticamente em cascata do banco de dados, evitando registros orfaos apontando para um usuario inexistente.

**c)** 
O comando makemigrations le as alteracoes feitas nos arquivos models.py e gera os arquivos de migracao (o plano de mudancas em Python dentro da pasta migrations/), sem alterar o banco de dados ainda. Ja o comando migrate le esses arquivos de migracao e executa de fato os comandos SQL no banco de dados para criar, modificar ou remover tabelas e colunas.


### Questão 7

O serializer faz a tradução entre o Django e o JSON nos dois sentidos: quando a API responde, ele converte os objetos do banco em JSON; quando a API recebe dados, ele pega o JSON enviado pelo cliente, valida e transforma em objeto para salvar no banco. Trocamos o JsonResponse feito na mão pelo serializer porque montar dicionários manualmente dá muito código repetido e dificulta formatar campos e validar dados. O is_valid() checa se os dados recebidos respeitam as regras do model e do serializer, e o serializer.errors guarda as mensagens de erro quando algo está errado para devolver ao cliente com status 400

### Questão 8

Nas funções com @api_view, o programador precisa escrever tudo na mão (cada verbo HTTP, buscas no banco, status codes e URLs), o que vale a pena em rotas muito específicas ou fora do padrão. Já no ModelViewSet com Router, basta informar o queryset e o serializer_class que o DRF cria todo o CRUD e as rotas sozinho, sendo ideal para cadastros padrão.   A rota GET /api/usuarios/{id}/saldo/ não é um CRUD puro porque não retorna apenas um registro salvo no banco, mas executa uma regra de negócio com cálculo. Para calcular o saldo, filtramos as transações daquele usuário, somamos os valores de todas as receitas e subtraímos a soma de todas as despesas. Para criar essa rota dentro do ViewSet, usamos o decorador @action (com detail=True).

### Questão 9

a) A imagem é o molde pronto com o sistema, Python, dependências e código do projeto; o container é essa imagem rodando de fato (uma instância em execução).

b) O Dockerfile define o passo a passo para montar a imagem de uma aplicação (como o back end Django), enquanto o docker-compose.yml orquestra vários containers juntos (como web e db), configurando portas, rede, volumes e ordem de subida.

c) O .env guarda as senhas e chaves reais usadas pelo projeto, e o .env.example é só um modelo com valores fictícios para mostrar quais variáveis precisam ser preenchidas. O .env não vai para o GitHub por segurança, para não vazar senhas e chaves secretas.

d) Porque o Docker empacota o código junto com a versão exata do Python, bibliotecas e banco de dados dentro de containers isolados, fazendo o sistema rodar igual em qualquer computador.   