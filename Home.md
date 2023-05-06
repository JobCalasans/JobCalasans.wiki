Welcome to the JobCalasans wiki!
A proposta da viagem realizada no dia 06/05/2023, foi o desenvolvimento de uma API com o google colab e ngrok.com.
!pip install colabcode -q
!pip install fastapi -q

Instalação  
A primeira linha, "!pip install colabcode -q", instala o pacote "colabcode" utilizando o pip. O "colabcode" é um pacote que permite criar um servidor de desenvolvimento de código em tempo real dentro do Google Colab, um ambiente gratuito de Jupyter Notebook que permite escrever e executar códigos Python em um navegador.
A segunda linha, "!pip install fastapi -q", instala o pacote "fastapi" utilizando o pip. O "fastapi" é um framework de desenvolvimento web para Python que permite criar APIs (interfaces de programação de aplicativos) de forma rápida e eficiente.
from colabcode import ColabCode 
from fastapi import FastAPI 
"""
Permite que uma aplicação Web seja executada numa origem e acesse recursos de 
outra origem diferente.
"""
from fastapi.middleware.cors import CORSMiddleware 
from pyngrok import ngrok 
from pydantic import BaseModel
from typing import List
import sqlite3 
from sqlite3 import Error

Importação
Esse código importa vários módulos e pacotes necessários para executar uma aplicação web em Python, usando o framework FastAPI.
A primeira linha importa a classe ColabCode do pacote colabcode. Essa classe permite criar um servidor de desenvolvimento de código em tempo real dentro do Google Colab.
A segunda linha importa a classe FastAPI do pacote fastapi. Essa classe é o coração do framework FastAPI e é usada para criar uma instância da aplicação web.
A terceira linha importa a classe CORSMiddleware do pacote fastapi.middleware.cors. Essa classe é usada para permitir que uma aplicação web seja executada em uma origem (domínio, porta e protocolo) e acesse recursos de outra origem diferente. O CORS é uma medida de segurança que impede que um site malicioso acesse recursos de um site legítimo.
A quarta linha importa a função ngrok do pacote pyngrok. Essa função é usada para criar uma conexão segura (túnel) entre um servidor local e a internet. Isso é útil quando se deseja expor uma aplicação web em execução em um servidor local para acesso externo.

A quinta linha importa a classe BaseModel do pacote pydantic. Essa classe é usada para definir modelos de dados usados na aplicação web. Os modelos de dados definem a estrutura e as restrições dos dados que a aplicação web recebe e envia.
A sexta linha importa a classe List do pacote typing. Essa classe é usada para especificar que um determinado campo do modelo de dados é uma lista.
A sétima linha importa o pacote sqlite3 e a classe Error. O pacote sqlite3 é usado para trabalhar com bancos de dados SQLite em Python. A classe Error é usada para tratar exceções relacionadas ao banco de dados.
Atutenticação
ngrok.set_auth_token("2PPvqIVSpzl5W96ghVTMshju8Ir_7jqg2Hj5VGfnnT3CNPmqd")

Esse código configura a autenticação do ngrok, um pacote usado para criar um túnel seguro entre um servidor local e a internet.
A função set_auth_token() é usada para definir o token de autenticação do ngrok. Esse token é necessário para acessar os recursos do ngrok, como a criação do túnel.
No exemplo dado, o token de autenticação é "2PPvqIVSpzl5W96ghVTMshju8Ir_7jqg2Hj5VGfnnT3CNPmqd". Esse token é específico para uma conta ngrok e é gerado ao se criar uma conta no site oficial do ngrok. Com o token de autenticação configurado, é possível criar um túnel seguro usando o ngrok e expor a aplicação web em execução localmente para acesso externo.
Banco de Dados
try:
  datasource = sqlite3.connect('produto.db')
except Error as e:
  print(e)

Esse código tenta se conectar a um banco de dados SQLite chamado "produto.db" usando a biblioteca sqlite3 em Python.
A função connect() do módulo sqlite3 é usada para estabelecer uma conexão com o banco de dados especificado. No exemplo dado, a função connect() recebe o nome do arquivo de banco de dados como parâmetro.
O código envolve a função connect() em um bloco try-except. O bloco try tenta estabelecer a conexão com o banco de dados, enquanto o bloco except é executado caso ocorra algum erro.
Se a conexão com o banco de dados for estabelecida com sucesso, a variável datasource irá armazenar a conexão e poderá ser usada para executar operações no banco de dados.
Caso ocorra algum erro ao tentar se conectar ao banco de dados, o bloco except irá capturar a exceção e imprimir a mensagem de erro usando a função print(). O as é usado para atribuir o erro a uma variável e, que pode ser usada posteriormente para manipular o erro.
with datasource:
  cursor = datasource.cursor()

Esse código cria um cursor que permite executar comandos SQL no banco de dados SQLite previamente conectado usando o objeto datasource definido anteriormente.
O bloco with é usado para garantir que o recurso (neste caso, a conexão com o banco de dados) seja fechado automaticamente após a conclusão do bloco, independentemente de ocorrer algum erro. Isso evita possíveis vazamentos de recursos e melhora a segurança do código.
A função cursor() é usada para criar um cursor que permitirá executar comandos SQL no banco de dados. A variável cursor irá armazenar o objeto cursor que será usado para interagir com o banco de dados SQLite.
A partir daqui, podem ser executados comandos SQL no banco de dados usando o objeto cursor, como a criação de tabelas, inserção ou consulta de dados, entre outras operações.
from typing_extensions import dataclass_transform
# DDL: Data Definition Language
ddl = """
   create table produto (
      produto_id integer primary key autoincrement,
      nome varchar(100) not null,
      descricao varchar(200) not null,
      preco real,
      imposto real
   )
"""

with datasource:
  cursor.execute(ddl)

Esse código cria uma tabela chamada "produto" no banco de dados SQLite previamente conectado usando o objeto datasource definido anteriormente.
O código começa importando o módulo dataclass_transform do pacote typing_extensions, que é usado para transformar as classes de dados (data classes) do Python em classes que podem ser usadas no banco de dados.
Em seguida, é definida uma string chamada ddl que contém um comando SQL para criar a tabela "produto" com cinco colunas: produto_id, nome, descrição, preço e imposto. A coluna produto_id é definida como chave primária da tabela e é incrementada automaticamente com cada nova linha inserida.
Dentro do bloco with que envolve o objeto datasource, o código executa o comando SQL armazenado na string ddl usando o método execute() do objeto cursor criado anteriormente.

Se o comando for executado com sucesso, a tabela "produto" será criada no banco de dados e poderá ser usada para inserir, atualizar ou excluir dados relacionados a produtos.
dml = "insert into produto (nome, descricao, preco, imposto) values (?,?,?,?)"

with datasource:
  cursor.execute(dml, ('arroz', 'integral', 9.87, 1))
  datasource.commit()

produtos = [
  ('feijao', 'carioca', 10, 0.5),
  ('açucar', 'refinado', 14.23, 1.5)
]

# SQL: Structered Query Language
with datasource:
  for produto in produtos:
    cursor.execute(dml, produto)
  
  sql = "select * from produto"
  produtos = cursor.execute(sql)
  for produto in produtos:
    print(produto)

Esse código insere dados na tabela "produto" criada anteriormente e recupera todos os dados da tabela usando um loop e uma consulta SQL simples.
O código começa definindo uma string dml que contém um comando SQL para inserir uma nova linha na tabela "produto". A instrução usa quatro placeholders "?" para indicar os valores que serão fornecidos mais tarde.
Dentro do bloco with que envolve o objeto datasource, o código executa o comando SQL armazenado na string dml duas vezes, uma para inserir um produto de arroz e outra para inserir uma lista de dois produtos (feijão e açúcar). O método execute() é chamado em cursor e recebe como segundo parâmetro uma tupla ou lista com os valores a serem inseridos nas colunas correspondentes.
Depois que os dados são inseridos, é feita uma consulta SQL para recuperar todos os dados da tabela "produto". Dentro do bloco with, o código executa um loop for que itera sobre o resultado da consulta SQL e imprime cada linha resultante na tela. Observe que o método execute() retorna um objeto Cursor que contém os resultados da consulta, que podem ser iterados para acessar cada linha da tabela.
dml = "update produto set nome = ?, descricao = ?, preco = ?, imposto = ? where produto_id = ?"

with datasource:
  cursor.execute(dml, ('leite', 'desnatado', 5.29, 0.27, 1))
  datasource.commit()

  sql = "select * from produto"
  produtos = cursor.execute(sql)
  for produto in produtos:
    print(produto)

Este código atualiza a tabela "produto" usando um comando SQL UPDATE. O código atualiza o registro que possui o produto_id igual a 1 (que provavelmente foi adicionado anteriormente ao banco de dados).
O código define uma string dml que contém um comando SQL para atualizar a tabela "produto". O comando UPDATE tem uma cláusula WHERE que especifica qual registro deve ser atualizado com base no valor da coluna produto_id.
Dentro do bloco with que envolve o objeto datasource, o código executa o comando SQL armazenado na string dml usando o método execute() e passando uma tupla com os novos valores que serão atualizados na tabela.
Depois que o comando SQL é executado, o código recupera todos os dados da tabela "produto" usando uma consulta SQL simples. Em seguida, um loop for é usado para iterar sobre os resultados da consulta e imprimir cada linha resultante na tela.
id = 1
dml = f"delete from produto where produto_id = {id}"

with datasource:
  cursor.execute(dml)
  datasource.commit()

  sql = "select * from produto"
  produtos = cursor.execute(sql)
  for produto in produtos:
    print(produto)

Este código é responsável por excluir um registro da tabela "produto" com base em um determinado ID (produto_id).
Na primeira linha, o valor do ID é definido como 1.
Na segunda linha, é criada uma string contendo um comando SQL DELETE que será executado na tabela "produto". A string é criada usando a sintaxe f-string (format string) do Python, que permite a incorporação de expressões Python em strings prefixadas com o caractere 'f'.
A terceira linha executa o comando SQL DELETE na conexão com o banco de dados usando o objeto "cursor".
Na quarta linha, o método "commit()" é chamado para confirmar a exclusão na tabela "produto".
Nas linhas finais, um novo comando SQL SELECT é executado para exibir os registros restantes na tabela "produto" após a exclusão. Os registros são recuperados do objeto "cursor" e impressos na tela.

API
app = FastAPI()

app.add_middleware(
    CORSMiddleware,
    allow_origins=['*'],
    allow_credentials=True,
    allow_methods=['*'],
    allow_headers=['*'],
)

class Item(BaseModel):
  nome: str
  descrição: str | None
  preco: float | None
  imposto: float | None
  categorias: List[str] | None

@app.get("/")
async def cumprimentar():
  return {"mensagem": "Olá, Mundo!"}

@app.post("/body/itens")
async def criar_item(item: Item):
  return item

@app.post("/path/itens/{item_id}")
async def proximo_item_id_a_partir_do_path(item_id: int):
  return {"próximo_id": item_id + 1}

@app.post("/body/path/itens/{item_id}")
async def criar_item_id_a_partir_do_body_path(item_id: int, item: Item):
  item_dict = item.dict()
  resp = {"id": item_id, **item.dict}
  return resp

@app.post("/query-string/item")
async def criar_item_id_a_partir_do_query_path(item_id: int, str):
  resp = {"query-string": "não infromado"}
  if item_id:
     resp = {"query-string": item_id}
  return resp

@app.post("/query-string/path/body/item/{path_item_id}")
async def criar_item_id_a_partir_do_query_string_do_path_e_do_body(query_string_item_id: str, path_item_id: int, item: Item):
  resp = {"path_item_id": path_item_id, **item.dict()}
  if query_string_item_id:
     resp.update({"query-string-item-id": query_string_item_id})
  return resp  

Primeiramente, é importado o FastAPI e o middleware CORS, que permite que a aplicação seja executada em uma origem e acesse recursos de outra origem diferente. É definida também a classe Item, que utiliza a biblioteca Pydantic para definir as propriedades de um item.

Em seguida, são definidas as rotas da aplicação. A rota raiz retorna uma mensagem de cumprimento. A rota /body/itens é do tipo POST e recebe um objeto Item no corpo da requisição. Ela simplesmente retorna o objeto recebido como resposta. A rota /path/itens/{item_id} é do tipo POST e recebe o ID do item como parâmetro no caminho da URL. Ela retorna o próximo ID como resposta. A rota /body/path/itens/{item_id} é do tipo POST e recebe tanto o ID do item quanto um objeto Item no corpo da requisição. Ela retorna um dicionário com o ID e as propriedades do item. A rota /query-string/item é do tipo POST e recebe um ID de item como parâmetro na query string. Se o ID for fornecido, ele é retornado como resposta. Caso contrário, é retornado um dicionário informando que o ID não foi fornecido. Por fim, a rota /query-string/path/body/item/{path_item_id} é do tipo POST e recebe o ID do item no caminho da URL, o ID do item na query string e um objeto Item no corpo da requisição. Ela retorna um dicionário com o ID e as propriedades do item, juntamente com o ID da query string (se fornecido).

Executar
cc = ColabCode(port=12000, code=False)
cc.run_app(app=app)

Este código é usado para executar o aplicativo FastAPI criado anteriormente. Ele instancia o objeto ColabCode a partir do módulo colabcode, que é usado para executar o aplicativo em um servidor local e torná-lo acessível na web. O port=12000 define a porta em que o aplicativo será executado. O parâmetro code=False indica que não será gerado um código de acesso para proteger o aplicativo.
Em seguida, é chamado o método run_app do objeto ColabCode, que executa o aplicativo passado como argumento (app=app). Isso faz com que o servidor local seja iniciado e o aplicativo seja executado na porta especificada. O servidor aguarda conexões e processa as solicitações HTTP recebidas pelo aplicativo.
