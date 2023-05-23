# **Bem vindo ao meu projeto de aprendizado em Analise de Dados**
*Esse notebook é um projeto pessoal que estou criando para acompanhar e divulgar o que estou aprendendo no curso Análise de Dados da EBAC.*
## Perfil do profissional de Análise de Dados

O perfil profissional do analista de dados é caracterizado por uma combinação de habilidades técnicas, conhecimento analítico e competências de comunicação. Aqui estão alguns aspectos-chave que compõem o perfil de um analista de dados:

1. Conhecimento técnico: Um analista de dados deve ter habilidades sólidas em áreas como estatística, matemática, programação, bancos de dados e ferramentas de análise de dados. Isso inclui proficiência em linguagens de programação como Python ou R, habilidades em SQL para consultas e manipulação de bancos de dados, conhecimento de ferramentas de visualização de dados e experiência em técnicas de modelagem e mineração de dados.

2. Pensamento analítico: O analista de dados precisa ser capaz de interpretar e analisar grandes conjuntos de dados para extrair insights e identificar padrões relevantes. Isso requer habilidades de pensamento crítico, capacidade de resolver problemas complexos e conhecimento de técnicas estatísticas e de modelagem.

3. Curiosidade e sede de conhecimento: O campo de dados está em constante evolução, e um bom analista de dados deve ter uma mentalidade de aprendizado contínuo. Isso envolve manter-se atualizado com as últimas tendências, ferramentas e técnicas de análise de dados, buscando constantemente novas formas de aprimorar suas habilidades.

4. Capacidade de comunicação: Um analista de dados precisa ter habilidades efetivas de comunicação para transmitir os resultados da análise de dados de forma clara e compreensível para diferentes partes interessadas. Isso inclui a capacidade de contar histórias com dados, apresentar visualizações de dados de forma eficaz e comunicar insights de maneira acessível para uma audiência não técnica.

5. Orientação para negócios: Um bom analista de dados entende o contexto empresarial e tem a capacidade de traduzir os resultados da análise em insights acionáveis que possam beneficiar a organização. Isso envolve compreender as necessidades e objetivos do negócio, colaborar com diferentes equipes e aplicar a análise de dados para impulsionar a tomada de decisões informadas.

6. Ética e confidencialidade: O analista de dados trabalha com informações sensíveis e deve ter um forte senso de ética e responsabilidade em relação à privacidade e segurança dos dados. Isso inclui o cumprimento de regulamentações de proteção de dados e a adoção de práticas de segurança adequadas ao lidar com informações confidenciais.

**Essas características formam o perfil de um analista de dados competente e bem-sucedido. No entanto, é importante lembrar que o perfil pode variar dependendo do setor, organização e escopo específico do trabalho.**

As três verticais dos dados são conhecidas como os **"Três Vs" do Big Data**, que são: volume, velocidade e variedade. Esses Vs representam os desafios associados ao gerenciamento e processamento de grandes conjuntos de dados. E também veja **As três dimensões dos dados.**

**Três Vs" do Big Data:**
1. **Volume:** Refere-se à quantidade de dados gerados e armazenados. Com o avanço da tecnologia e o crescimento exponencial da geração de dados, lidar com grandes volumes de informações tornou-se uma questão crítica. O Big Data envolve a análise e o processamento eficiente de grandes quantidades de dados para obter insights relevantes.
2. **Velocidade:** Refere-se à velocidade em que os dados são gerados, recebidos e processados. Com a adoção de dispositivos conectados, redes sociais e outras fontes de dados em tempo real, as empresas enfrentam o desafio de lidar com dados que chegam em alta velocidade. É necessário ser capaz de processar e analisar os dados rapidamente para obter informações em tempo real e tomar decisões ágeis.
3. **Variedade:** Refere-se à diversidade de tipos e formatos de dados. Os dados podem ser estruturados (como bancos de dados tradicionais), semiestruturados (como XML e JSON) ou não estruturados (como texto livre, áudio, vídeo). A variedade dos dados apresenta desafios adicionais, pois requer técnicas avançadas de análise para extrair valor de diferentes fontes e formatos.

**Esses três Vs do Big Data são fundamentais para entender os desafios enfrentados pelas organizações ao lidar com grandes volumes de dados. Além disso, nos últimos anos, foram adicionados mais Vs, como veracidade (tratamento da qualidade e integridade dos dados) e valor (foco em obter insights acionáveis e valor comercial a partir dos dados).**

**As três dimensões dos dados, são:**
1. Dados Estruturados: São dados organizados em formatos predefinidos e com uma estrutura definida. Geralmente são armazenados em bancos de dados relacionais ou em formatos tabulares, como planilhas. Esses dados possuem campos fixos e podem ser facilmente consultados e analisados por meio de consultas SQL ou outras técnicas de processamento estruturado.
2. Dados Semi Estruturados: São dados que não possuem uma estrutura rígida como os dados estruturados, mas ainda contém algum nível de organização. Esses dados são frequentemente encontrados em formatos como XML, JSON, documentos HTML ou logs de eventos. Embora os dados semiestruturados não se encaixem em um modelo de banco de dados relacional tradicional, eles podem ser consultados e analisados usando técnicas específicas, como XPath ou consultas NoSQL.

3. Dados Não Estruturados: São dados que não possuem uma estrutura definida e não podem ser facilmente organizados em tabelas ou esquemas predefinidos. Exemplos comuns de dados não estruturados incluem texto livre, documentos PDF, áudio, vídeo, imagens e conteúdo de mídias sociais. Esses dados são complexos e exigem técnicas avançadas, como processamento de linguagem natural, aprendizado de máquina e análise de imagens, para serem extraídos, transformados e analisados.

**Essas três verticais representam diferentes tipos de dados com características distintas. A compreensão e o gerenciamento eficaz dessas verticais são essenciais para obter informações valiosas e acionáveis a partir dos dados, permitindo tomadas de decisão mais informadas nas organizações.**

## Variáveis

**O que são variáveis em Python?**

Em Python, as variáveis são usadas para armazenar valores que podem ser acessados e manipulados durante a execução de um programa. Elas são espaços na memória que contêm dados atribuídos a um nome específico. 

Ao atribuir um valor a uma variável em Python, não é necessário declarar explicitamente seu tipo. O tipo da variável é inferido automaticamente com base no valor atribuído a ela. Isso é conhecido como tipagem dinâmica.

**A declaração de uma variável em Python ocorre atribuindo um valor a ela usando o operador de atribuição "=" (sinal de igual). Por exemplo:**

*nome = "João"  # variável "nome" recebe o valor "João"*

*idade = 25  # variável "idade" recebe o valor 25*

*altura = 1.75  # variável "altura" recebe o valor 1.7*

**Nesse exemplo, "nome", "idade" e "altura" são os nomes das variáveis, e "João", 25 e 1.75 são os valores atribuídos a elas.

As variáveis em Python podem ser reatribuídas com novos valores a qualquer momento. Por exemplo:**
*idade = 30  # reatribuição da variável "idade" com o valor 30*

**Além disso, as variáveis podem ser usadas em expressões para realizar cálculos ou manipular os dados armazenados nelas. Por exemplo:**
*idade_em_2023 = idade + 2  # a variável "idade_em_2023" recebe o valor da expressão "idade + 2"*

**Em Python, também é possível atribuir diferentes tipos de dados a uma variável ao longo da execução do programa. Por exemplo, uma variável pode inicialmente armazenar um valor numérico e depois ser reatribuída para armazenar uma string.**

**É importante observar que, ao utilizar variáveis em Python, é necessário seguir as regras de nomenclatura, como evitar caracteres especiais e espaços, começar com uma letra ou underscore, e não utilizar palavras reservadas da linguagem como nomes de variáveis.**

**Desvende as variáveis**

**1. Definição**

*Mecanismo de armazenamento volátil de dados, ou seja, dados salvos em pedacinhos da memória RAM do sistema computacional em uso (notebook, mobile, console de videogame, smartwatch etc.).*

`idade = 30`

`print(idade)`

 `idade = 27 `

`print(idade) `

`nome = "andré"`

`print(nome)`


**2. Tipos nativos**

* Tipos numéricos: inteiros ( int ) e decimais ( float ):

`preco = 1000`

`tipo_preco = type(preco)`

`print(preco)`

`print(tipo_preco)`

`juros = 0.05`

`tipo_juros = type(juros)`

`print(juros)`

`print(tipo_juros)`


* Tipos de texto: strings( str ):

`primeiro_nome = "Daniel"`

`print(primeiro_nome)`

`print(type(primeiro_nome))`

`pais = 'Brasil'`

`print(pais)`

`print(type(pais))`

* Tipos lógicos: booleanos ( boll ):

`usuario_maior_de_idade= True`

`print(usuario_maior_de_idade)`

`print(type(usuario_maior_de_idade))`

* Tipo vazio( NoneType ):

`telefone_fixo= None`

`print(telefone_fixo)`

`print(type(telefone_fixo))`

**Exemplo:** 

O código abaixo atribui valores a três variáveis diferentes, "meu_nome", "idade" e "peso", “estudante” e imprime os valores atribuídos na saída.

_Tipos de texto: strings( str ):_

`meu_nome = "Daniel"`

`print(meu_nome)`

_Imprime o valor da variável "meu_nome" ("Daniel")_

* Tipos numéricos: inteiros ( int )

`idade = 35`

`print(idade)`

_Imprime o valor da variável "idade" (35)_

* Tipos numéricos: decimais ( float ):

`peso = 69.8`

`print(peso)`

_Imprime o valor da variável "cidade" (69.8")_

* Tipos lógicos: booleanos ( boll ):

`estudante = True`

`print(estudante)`

_Imprime o valor da variável "estudante" (True: Verdadeiro)_


Ao executar esse código em Python, você verá a seguinte saída:

**Daniel, 35, 69.8, True .**

Isso ocorre porque o código atribui os valores **"Daniel", 35 e 69.8, True**  às **variáveis "meu_nome", "idade" e "peso", “estudante”,** respectivamente, e então imprime esses valores na saída utilizando a função **print().**