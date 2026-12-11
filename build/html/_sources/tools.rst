Utilização de Ferramentas
=========================

Os modelos AMALIA podem usar *ferramentas* (*tool calling*): funções externas que o modelo pede para
serem executadas, como uma pesquisa na web, uma pesquisa em documentos (RAG), uma consulta a uma base
de dados ou um serviço oferecido por um servidor MCP. Esta secção explica o mecanismo passo a passo e mostra como o mesmo ciclo serve quatro tipos de ferramentas.

O modelo nunca executa nada. Escreve o pedido como texto, o código executa a ferramenta, e o resultado
volta ao modelo como a mensagem seguinte. O fluxo está representado no diagrama abaixo.
Primeiramente, o pedido do utilizador é enviado ao AMALIA juntamente com as definições das
ferramentas disponíveis (1). Se precisar de uma ferramenta, o modelo escreve um pedido de chamada
em texto (2), que a aplicação executa (3). O resultado (4) é devolvido ao modelo como uma nova mensagem (5),
repetindo-se o ciclo até que o AMALIA tenha informação suficiente para gerar a resposta final (6).

.. image:: _static/TOOLS.png
   :alt: Fluxo de utilização de ferramentas
   :width: 800px

Definir as Ferramentas
~~~~~~~~~~~~~~~~~~~~~~

As ferramentas são definidas no *chat template* do AMALIA: ao passar uma lista de ferramentas a ``apply_chat_template``,
o *template* escreve as suas definições na *prompt* e ensina o modelo a pedir uma chamada. Como ocupam contexto em
cada turno, o conjunto de ferramentas disponíveis deve ser mantido pequeno.

Cada ferramenta tem duas metades. A **definição**, que é o que o modelo lê, em JSON Schema, e a **implementação**,
uma função Python executada pela aplicação, que devolve sempre **uma *string***. Na definição, a ``description`` informa o
AMALIA sobre a ferramenta e *quando* a usar, e os ``parameters`` descrevem os argumentos, cada um com um tipo e uma descrição.
A lista ``TOOLS`` com as definições, e um dicionário ``REGISTRY`` que associa o nome de cada ferramenta à sua função, ficam da seguinte forma:

.. code:: python

   from ddgs import DDGS

   TOOLS = [
       {
           "type": "function",
           "function": {
               "name": "web_search",
               "description": "Search the web for recent or factual information you do not know (news, prices, current events, who holds a role today). Answer from the results and cite the URL.",
               "parameters": {
                   "type": "object",
                   "properties": {
                       "query": {"type": "string", "description": "A few keywords, not the whole question."},
                       "max_results": {"type": "integer", "description": "How many results to return (1-10). Default 5."},
                   },
                   "required": ["query"],
               },
           },
       },
   ]

   def web_search(query: str, max_results: int = 5) -> str:
       results = DDGS().text(query, region="pt-pt", max_results=int(max_results))  # meta-pesquisa, sem chave de API
       return "\n".join(f"{r['title']}\n{r['body']}\nURL: {r['href']}" for r in results)

   REGISTRY = {"web_search": web_search}

Quando precisa de uma ferramenta, o AMALIA escreve a chamada num formato XML aprendido durante o treino:

.. code:: text

   <tool_call>
   <function=web_search>
   <parameter=query>
   presidente câmara municipal lisboa
   </parameter>
   </function>
   </tool_call>

Duas funções auxiliares tratam deste texto. ``parse_tool_calls`` extrai as chamadas do texto gerado, e ``run_tool`` executa
uma chamada e devolve sempre texto, mesmo em caso de erro, para que o modelo possa ler o erro e tentar de novo:

.. code:: python

   import re

   def parse_tool_calls(text):
       """Devolve a lista de chamadas [{"name", "arguments"}] e o texto restante."""
       calls = []
       for block in re.findall(r"<tool_call>(.*?)</tool_call>", text, re.S):
           func = re.search(r"<function=\s*([\w.\-]+)\s*>(.*?)</function>", block, re.S)
           if func:
               params = re.findall(r"<parameter=\s*(\w+)\s*>\s*(.*?)\s*</parameter>", func.group(2), re.S)
               calls.append({"name": func.group(1), "arguments": dict(params)})
       return calls, re.sub(r"<tool_call>.*?</tool_call>", "", text, flags=re.S).strip()

   def run_tool(name, arguments):
       fn = REGISTRY.get(name)
       if fn is None:
           return f"error: unknown tool '{name}'. Available tools: {', '.join(REGISTRY)}"
       try:
           return str(fn(**arguments))
       except Exception as e:  # argumentos em falta, rede em baixo, etc.
           return f"error: {name} failed: {type(e).__name__}: {e}"

O Ciclo de Chamadas
~~~~~~~~~~~~~~~~~~~

Com estas peças, o ciclo é simples. Em cada ronda, a *prompt* é construída com as ferramentas (``tools=TOOLS``) e o modelo
gera texto, que é analisado à procura de chamadas:

1. Se não existirem chamadas, o texto é a resposta final e o ciclo termina.
2. Se existirem, o turno do modelo é adicionado ao histórico, cada chamada é executada com ``run_tool``, e o resultado de cada uma é
   adicionado como uma mensagem ``tool``. Segue-se uma nova ronda, em que o modelo vê os resultados.

O número de rondas deve ser limitado (por exemplo a 6), para que um modelo confuso não fique em ciclo. O ciclo completo é:

.. code:: python

   from transformers import AutoModelForCausalLM, AutoTokenizer

   MODEL = "AMALIA" #TODO pôr o modelo atualizado
   tokenizer = AutoTokenizer.from_pretrained(MODEL)
   model = AutoModelForCausalLM.from_pretrained(MODEL, torch_dtype="auto", device_map="auto")

   def generate(messages):
       prompt = tokenizer.apply_chat_template(messages, tools=TOOLS, add_generation_prompt=True, tokenize=False)
       inputs = tokenizer(prompt, return_tensors="pt").to(model.device)
       output = model.generate(**inputs, max_new_tokens=1024, do_sample=False)
       text = tokenizer.decode(output[0][inputs["input_ids"].shape[1]:], skip_special_tokens=False)
       return text.replace(tokenizer.eos_token or "", "").replace("<|im_end|>", "").strip()

   messages = [{"role": "user", "content": "Quem é o atual presidente da Câmara Municipal de Lisboa?"}]

   for step in range(6):
       text = generate(messages)
       calls, content = parse_tool_calls(text)

       if not calls:                          # nenhuma ferramenta pedida: resposta final
           print("AMALIA:", text)
           break

       messages.append({"role": "assistant", "content": content,
                        "tool_calls": [{"type": "function", "function": c} for c in calls]})
       for call in calls:
           result = run_tool(call["name"], call["arguments"])
           messages.append({"role": "tool", "name": call["name"], "content": result})

Um exemplo de execução (abreviado) é:

.. code:: text

   [tool] web_search({'query': 'presidente câmara municipal lisboa', 'max_results': '5'})
     -> Carlos Moedas - Wikipedia
        [...]
        URL: https://en.wikipedia.org/wiki/Carlos_Moedas

   AMALIA: O atual presidente da Câmara Municipal de Lisboa é **Carlos Moedas**. Ele exerce o cargo desde 2021, tendo sido reeleito em 2025.

   **Fonte:** [Carlos Moedas - Wikipedia](https://en.wikipedia.org/wiki/Carlos_Moedas).

Sem a ferramenta, o modelo responderia apenas com base nos seus dados de treino, que podem estar desatualizados.

Ligar o RAG como Ferramenta
~~~~~~~~~~~~~~~~~~~~~~~~~~~

No ciclo de ferramentas, o RAG (ver :doc:`rag`) é apenas mais uma ferramenta. O modelo escolhe as palavras-chave, a aplicação pesquisa na base de dados,
os excertos regressam como resultado da ferramenta, e o modelo responde com base neles, citando a fonte.

Para isso, basta definir uma ferramenta ``search_docs`` cuja função faz a pesquisa no OpenSearch (por exemplo a indicada em :doc:`rag`)
e devolve os excertos como texto, e registá-la como as anteriores:

.. code:: python

   SEARCH_DOCS = {
       "type": "function",
       "function": {
           "name": "search_docs",
           "description": "Search the company's internal documents (policies, procedures). Use it for any question about how things work inside the company. Answer only from the passages and cite the URL.",
           "parameters": {
               "type": "object",
               "properties": {
                   "query": {"type": "string", "description": "A few keywords in Portuguese (e.g. 'dias de férias'), not the whole question."},
                   "k": {"type": "integer", "description": "How many passages to return (1-10). Default 3."},
               },
               "required": ["query"],
           },
       },
   }

   def search_docs(query: str, k: int = 3) -> str:
       body = {"size": int(k), "_source": ["title", "text", "url"],
               "query": {"multi_match": {"query": query, "fields": ["title^2", "text"]}}}
       hits = client.search(index="amalia_tutorial", body=body)["hits"]["hits"]   # client: OpenSearch(...)
       return "\n".join(f"{h['_source']['title']}\n{h['_source']['text']}\nURL: {h['_source']['url']}" for h in hits)

   TOOLS = [SEARCH_DOCS]
   REGISTRY = {"search_docs": search_docs}

O índice está fixo no código: o modelo escolhe palavras e não índices. Com o ciclo da secção anterior, a pergunta
"Quantos dias de férias tenho por ano e com que antecedência tenho de pedir?" resulta em:

.. code:: text

   [tool] search_docs({'query': 'férias', 'k': '5'})
     -> Dias de férias
        Cada colaborador tem direito a 22 dias úteis de férias por ano. O pedido deve ser feito no portal de recursos humanos com, pelo menos, 15 dias de antecedência.
        URL: https://intranet.exemplo.pt/politicas/ferias

   AMALIA: Tens direito a 22 dias úteis de férias por ano. O pedido deve ser feito no portal de recursos humanos com, pelo menos, 15 dias de antecedência.

   Referência: https://intranet.exemplo.pt/politicas/ferias

Ligar a uma Base de Dados
~~~~~~~~~~~~~~~~~~~~~~~~~

O modelo pode também consultar uma base de dados, com o mesmo padrão. Bastam duas ferramentas: ``describe_database()``, que lista as tabelas e colunas
para o modelo saber o que pode perguntar, e ``run_query(sql)``, que executa um ``SELECT`` e devolve as linhas como texto. As suas definições são
registadas como as anteriores:

.. code:: python

   RUN_QUERY = {
       "type": "function",
       "function": {
           "name": "run_query",
           "description": "Run ONE read-only SQL SELECT query (SQLite dialect) and return the rows. At most 50 rows are returned.",
           "parameters": {
               "type": "object",
               "properties": {"sql": {"type": "string", "description": "A single SELECT statement."}},
               "required": ["sql"],
           },
       },
   }
   DESCRIBE_DATABASE = {
       "type": "function",
       "function": {
           "name": "describe_database",
           "description": "List the tables of the database with their columns. Call this first, before writing any SQL.",
           "parameters": {"type": "object", "properties": {}, "required": []},
       },
   }

   TOOLS = [DESCRIBE_DATABASE, RUN_QUERY]
   REGISTRY = {"describe_database": describe_database, "run_query": run_query}

Como é o modelo que escreve o SQL, os dados devem ser protegidos pelo código e nunca pela *prompt*: a função ``run_query`` deve abrir a base de dados
apenas em modo de leitura, aceitar só instruções ``SELECT``, limitar o número de linhas devolvidas e devolver os erros como texto.
Assim, quando o modelo usa uma coluna inexistente, recebe ``error: no such column: city`` e tenta de novo na ronda seguinte.

Para a pergunta "Quantas encomendas fez cada cidade, e qual foi o valor total em Lisboa?", o modelo começou por ler o esquema
e depois juntou as duas tabelas para responder:

.. code:: text

   [tool] describe_database({})
     -> CREATE TABLE customers (id INTEGER PRIMARY KEY, name TEXT, city TEXT)
        CREATE TABLE orders (id INTEGER PRIMARY KEY, customer_id INTEGER REFERENCES customers(id), total REAL, date TEXT)

   [tool] run_query({'sql': 'SELECT c.city, COUNT(o.id) FROM customers c JOIN orders o ON c.id = o.customer_id GROUP BY c.city'})
     -> Lisboa | 5 / Porto | 2 / Coimbra | 1

   AMALIA: Número de encomendas por cidade: Lisboa: 5 / Porto: 2 / Coimbra: 1
   Valor total das encomendas em Lisboa: 510,49€

MCP: Ferramentas Noutros Programas
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

O **MCP** (*Model Context Protocol*)
é um padrão para mover as ferramentas *para fora* da aplicação, composto por: um **servidor** que oferece as ferramentas, e um **cliente**
(a aplicação) que pede a lista de ferramentas e chama-as. A vantagem é a reutilização: o mesmo servidor funciona com qualquer cliente MCP,
e a aplicação ganha novas ferramentas sem escrever definições nem implementações.

Com a biblioteca Python ``mcp``, um servidor é uma função com uma *docstring*: a definição (JSON Schema) é construída a partir da
assinatura da função e da sua descrição.

.. code:: python

   from datetime import datetime
   from zoneinfo import ZoneInfo
   from mcp.server.mcpserver import MCPServer

   server = MCPServer("clock")

   @server.tool()
   def get_current_time(timezone: str = "Europe/Lisbon") -> str:
       """Current date and time. Use it whenever the answer depends on today's date."""
       return datetime.now(ZoneInfo(timezone)).isoformat(timespec="seconds")

   server.run()  # comunica por MCP através de stdin/stdout

Do lado da aplicação, o cliente arranca o servidor, pede-lhe a lista de ferramentas e converte-a para o formato de ``TOOLS``.
Para chamar uma ferramenta, envia o pedido ao servidor. Um cliente mínimo é:

.. code:: python

   import sys
   from mcp import ClientSession, StdioServerParameters
   from mcp.client.stdio import stdio_client

   server_params = StdioServerParameters(command=sys.executable, args=["clock_server.py"])

   async with stdio_client(server_params) as (read, write):
       async with ClientSession(read, write) as session:
           await session.initialize()

           # as ferramentas do servidor, no formato de TOOLS
           TOOLS = [{"type": "function", "function": {"name": t.name, "description": t.description, "parameters": t.input_schema}}
                    for t in (await session.list_tools()).tools]

           # no ciclo, run_tool(...) passa a ser uma chamada ao servidor
           result = await session.call_tool(call["name"], call["arguments"])
           text = "\n".join(c.text for c in result.content)

Os argumentos escritos pelo modelo são texto, mas os servidores validam-nos contra o esquema, pelo que o cliente deve converter
primeiro os valores para o tipo indicado (``"3"`` para ``3``). Para usar vários servidores, o cliente guarda quem é o dono de cada ferramenta
e encaminha cada chamada para o servidor correto: **adicionar um servidor é adicionar uma linha**, e o modelo passa a ter as suas ferramentas.
Qualquer função das secções anteriores, como as da base de dados, pode tornar-se um servidor da mesma forma.

O ciclo é o mesmo da secção anterior, e o modelo não consegue distinguir onde vive cada ferramenta. Como exemplo, com um servidor de relógio e um da
base de dados, a pergunta "Há quantos dias foi feita a última encomenda?" precisa de ambos: a data está na base de dados e a data de hoje só é conhecida pelo relógio.

.. code:: text

   [tool] run_query({'sql': 'SELECT MAX(date) AS last_order_date FROM orders;'})
     -> last_order_date
        2026-12-08

   [tool] get_current_time({'timezone': 'Europe/Lisbon'})
     -> 2026-12-11T12:55:06+00:00

   AMALIA: A última encomenda foi feita a 8 de dezembro de 2026.
   Para confirmar, desde essa data até hoje (11 de dezembro de 2026) passaram **3 dias**.
