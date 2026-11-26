# OPTES - Ontologia do Portal da Transparência do ES

O propósito da ontologia é representar os conceitos relacionados aos dados publicados no Portal da Transparência do Poder Executivo do Estado do Espírito Santo, incluindo os conceitos administrativos, orçamentários, financeiros e contábeis necessários à interpretação dessas informações (*what*); de modo a estabelecer uma conceituação explícita e compartilhada que apoie a compreensão das bases por usuários humanos, a integração semântica entre diferentes conjuntos de dados e a posterior representação dos dados por meio de tecnologias da Web Semântica (*for what*); visando reduzir ambiguidades na interpretação dos dados, favorecer sua interoperabilidade semântica com dados internos e externos e ampliar as possibilidades de integração, consulta e reutilização automatizada das informações publicadas (*why*).

## Resumo do repositório
O repositório está organizado em três diretórios principais:
- src: contém a ontologia de referência, desenvolvida na linguagem Tonto. É nesse diretório que ficam os arquivos-fonte que definem a modelagem conceitual da ontologia
- out: contém o script responsável por gerar os artefatos da ontologia a partir da ontologia especificada em Tonto e gerar documentação PYLODE baseada nos arquivos .ttl
- mapeamento: contém os mapeamentos entre as colunas dos arquivos originais das bases de dados do Portal da Transparência do Espírito Santo e as entidades e os atributos correspondentes na ontologia Tonto

## Resumo dos pacotes
A arquitetura da ontologia é modularizada em pacotes independentes que separam conceitos transversais das especificidades de cada conjunto de dados publicado no Portal da Transparência, promovendo reuso e extensibilidade:

### Pacote nucleo

O pacote `nucleo` atua como o alicerce conceitual e estrutural do ecossistema da ontologia. Ele centraliza entidades transversais que não são específicas de conjuntos de dados, pois podem ser compartilhadas por múltiplos conjuntos de dados. Isso evita redundâncias e garante alinhamento semântico entre os módulos. Entre os principais domínios conceituais modelados no núcleo estão:

* **Estrutura Administrativa e Institucional:** `EntidadePublica`, `OrgaoPublico`, `UnidadeDeOrgaoPublico`, `OrgaoPublicoOrcamentario`, `UnidadeOrcamentaria` e `UnidadeGestora`.


* **Atores e Instituições:** `PessoaFisica`, `PessoaJuridica`, o subtipo `Banco` e estruturas de anonimização de dados pessoais (`DadosPessoaisAnonimizados` e `DadosPessoaisAnonimizadosExpandido`).


* **Recorte Territorial:** Hierarquia geográfica composta por `Regiao`, `MicroRegiao` e `Municipio`.


* **Instrumentos e Classificações Transversais:** `Convenio`, `PoderDaFederacao`, `EsferaOrcamentaria` e `FonteOrcamentaria`.



### Pacote bases
O pacote `bases` contém as ontologias de domínio específicas para cada conjunto de dados selecionado do Portal da Transparência. Cada módulo importa o pacote `nucleo` e especializa seus conceitos por meio de *roles*, *roleMixins* e *subkinds* para capturar o contexto específico das bases de dados:

#### [base-receitas](https://dados.es.gov.br/dataset/portal-da-transparencia-receitas): 
Modela o domínio da **Receita Orçamentária** (`ReceitaOrcamentaria`) e suas classificações. A ontologia representa:

* **Registro de Receita**: O registro formal da receita (`RegistroDeReceitaOrcamentaria`) e os respectivos valores monetários brutos, líquidos e de dedução (`ValorAtreladoNaReceita`).


* **Unidade Gestora:** Os papéis desempenhados pelas unidades gestoras na operação (`UnidadeGestoraEmitenteDeReceita` e `UnidadeGestoraBeneficiadaDeReceita`) e as relações materiais derivadas (`emitidaPor` e `emitidaPara`).


* **Classificações:** As estruturas de classificação contábil e orçamentária por meio do relator `ClassificacaoDoRegistroDeReceitaOrcamentaria`, integrando `NaturezaDaReceita`, `FonteDaReceita` e `ContaContabil`.

#### [base-despesas](https://dados.es.gov.br/dataset/portal-da-transparencia-despesas-execucao-orcamentaria-e-financeira): 
Modela o domínio da **Despesa Orçamentária** (`DespesaOrcamentaria`) no escopo de execução, classificação e vigência de uma despesa. A ontologia contempla:

* **Estágios da Execução:** Partição disjunta e completa dos estágios legais de execução da despesa (`DespesaDeEmpenho`, `DespesaDeLiquidacao` e `DespesaDePagamento`), além da distinção temporal entre despesas pagas no exercício vigente (`DespesaDeExercicioVigente`) e inscrições em Restos a Pagar (`DespesaDeExercicioAnterior`), modeladas via eventos de transição (`TerminoDoExercicioVigenteDaDespesa` e `CriacaoDeDespesaNaoPaga`).


* **Registros de uma Despesa:** Especialização de `RegistroDeDespesaOrcamentaria` em quatro tipos de arquivos publicados na base de despesas: `RegistroDeDespesa`, `RegistroDeRestosAPagar`, `RegistroDeOrcamentoDeDespesa` e `RegistroDeOrcamentoDeExecucao`, cada qual com seus respectivos dados.


* **Classificações:** Articulação entre as classificações institucional (`ClassificadorInstitucionalDeDespesa`), funcional (`ClassificadorFuncionalDeDespesa`), programática (`ClassificadorPorEstruturaProgramaticaDeDespesa`), por natureza (`ClassificadorPorNaturezaDeDespesa`), por fonte de recursos (`FonteDaDespesa`) e por esfera orçamentária (`EsferaOrcamentariaNaDespesa`).

## Como contribuir para a ontologia

A contribuição para esta ontologia deve seguir a lógica de modelagem adotada em Tonto, **recomendada a leitura do [repositório](https://github.com/nemo-ufes/tonto)**, e a organização do repositório em pacotes e arquivos. Toda atualização deve preservar a consistência semântica com a ontologia de fundamentação UFO/OntoUML, manter clareza conceitual nas anotações (`@pt-br` e referências normativas) e assegurar alinhamento estrito com os dados públicos disponíveis do portal da transparência do ES.

## Processo de construção da ontologia

O desenvolvimento dos pacotes da ontologia segue uma abordagem iterativa, incremental e orientada tanto pela fundamentação normativa quanto pela evidência dos dados reais publicados no portal. O fluxo metodológico está descrito no documento que descreve a [metodologia](../documentacaoOntologia/metodo/doc-entrega-bases.pdf)
