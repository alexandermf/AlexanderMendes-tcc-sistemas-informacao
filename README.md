# PROJETO FINAL I - METODOLOGIA
# Alexandre Neves Louzada
# Alexander Mendes Ferreira

Documentação do TCC.

Estrutura do Capítulo 1:

1. Motivação

A justificativa para o desenvolvimento deste projeto apoia-se firmemente nos pilares da importância e da viabilidade técnica. Em termos de importância, a automação do tratamento de dados permite reduzir significativamente o tempo de preparação das informações, aumentando a produtividade da equipe e a capacidade de resposta analítica da organização para uma tomada de decisão ágil em um mercado altamente competitivo. A viabilidade é garantida pela adequação ao cronograma do semestre e pelo acesso às ferramentas de nuvem necessárias para a implementação do sistema.  

Para sustentar a relevância do trabalho, a motivação cruza três dimensões essenciais. Na dimensão organizacional, o projeto mitiga ineficiências causadas por extrações e tratamentos manuais de dados, um gargalo operacional que gera atrasos estratégicos. Na dimensão tecnológica, a iniciativa propõe superar as limitações de rotinas descentralizadas, substituindo-as por um pipeline de dados orquestrado que garante governança e consistência (KIMBALL; ROSS, 2013). Por fim, na dimensão acadêmica, o trabalho atende à necessidade de estudos práticos sobre processos automatizados na extração e consumo de dados em nuvem integrados a ferramentas de Business Intelligence corporativas.  

1.2 Problema

No dinâmico mercado de beleza e cosméticos, a área de inteligência de negócios lida diariamente com volumes massivos de dados que precisam ser processados agilmente para guiar as decisões estratégicas. Contudo, gestores e analistas frequentemente enfrentam gargalos operacionais devido à dependência de rotinas manuais de extração e à ausência de orquestração no tratamento de bases fragmentadas. Diante deste cenário, este trabalho visa responder à seguinte questão: Como automatizar e orquestrar a consolidação de métricas estratégicas no contexto de uma corporação de cosméticos por meio de um pipeline de dados em nuvem utilizando PySpark?.  

1.4 Objetivos

Objetivo Geral -
Desenvolver um pipeline de dados (ETL) automatizado e orquestrado em nuvem utilizando PySpark para a consolidação de métricas estratégicas, aplicado no contexto da área de inteligência de negócios de uma corporação multinacional de cosméticos.  

Objetivos Específicos -
  -Analisar o processo atual de extração e tratamento de dados, identificando os gargalos operacionais.    
  
  -Modelar a arquitetura do pipeline em nuvem com armazenamento colunar otimizado no formato Parquet.  

  Implementar o pipeline distribuído e a rotina autônoma de orquestração utilizando PySpark.  

  Avaliar o desempenho da solução desenvolvida, comparando o tempo de processamento e a escalabilidade em relação ao método anterior.  

  Desenvolver um dashboard analítico (Power BI) para a visualização e validação das métricas estratégicas consolidadas.  

  2. REFERENCIAL TEÓRICO

  Este capítulo apresenta a base científica necessária para sustentar a investigação, focando em artigos e livros consagrados da área.  

  2.1 Engenharia de Dados e Processos de ETL -
  
  A Engenharia de Dados é o pilar que sustenta a disponibilização de dados qualificados para a análise. Segundo Reis e Housley (2022), o ciclo de vida dos dados envolve a ingestão, transformação e orquestração. O processo de ETL (Extract, Transform, Load) permite que dados brutos sejam convertidos em informações úteis, reduzindo a ineficiência operacional causada por processos manuais.  

  2.2 Arquiteturas em Nuvem e Formatos de Armazenamento - 
  
  A computação em nuvem oferece a escalabilidade necessária para o processamento de grandes volumes. Para otimizar o acesso, utiliza-se o formato Apache Parquet, um armazenamento colunar que reduz o tempo de I/O e melhora a performance de consultas analíticas em comparação a formatos tradicionais como CSV. 

  2.3 Processamento Distribuído com PySpark - 
  
  O Apache Spark é um motor unificado para processamento de dados em larga escala que utiliza o processamento em memória para garantir velocidade. A interface PySpark permite a construção de pipelines complexos de forma distribuída, sendo essencial quando o volume de dados supera a capacidade de máquinas locais.  

  2.4 Business Intelligence e Suporte à Decisão -
  
  O Business Intelligence (BI) atua como a camada de consumo que transforma dados processados em insights visuais. Como apontado por Kimball e Ross (2013), a modelagem dimensional é fundamental para que as métricas estratégicas sejam consumidas de forma ágil por gestores, apoiando diretamente a tomada de decisão.  

  REFERÊNCIAS BIBLIOGRÁFICAS

  KIMBALL, R.; ROSS, M. The Data Warehouse Toolkit: The Definitive Guide to Dimensional Modeling. 3. ed. Indianapolis: Wiley, 2013.

  REIS, J.; HOUSLEY, M. Fundamentals of Data Engineering. Sebastopol: O'Reilly Media, 2022.

  ZAHARIA, M. et al. Apache Spark: a unified engine for big data processing. Communications of the ACM, v. 59, n. 11, 2016.
