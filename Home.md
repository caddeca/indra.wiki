1.Descritivo de todo o funcionamento do robo
2.Ao realizar a execução do robo BACEN o processo de unificação das bases O9 e CA é executado através da extração dos arquivos RECJUD1 e RECJUD2
3.Na extração o arquivo RECJUD2 não estava sendo executado por não estar no escopo da classe Impersonate
4.Tratamento de erro em query que convertia datas nulas  
5.Procedures criadas
6.Chamada de 3 métodos em classe BasicDal dando a opção de executar procedure em robo
7.Otimização de método em identificação de contrato no processo de unificação
8.Criação de classe de teste unitário para a execução de todos os processos e principais operações dos processos
9.Criação de classe para mensuração de tempo em metodos em execução
10.Implementação de execução (extração de dados) em máquina local dos arquivos RECJUD1 e RECJUD2, obtendo copia dos arquivos em produção
11.Código programado em webservice a captação dos dados é efetuada através de raspagem do site até a chegada do botão exportação  
12.O site do banco central, os acionadores, estão incongruentes com o código programado
13.Efetuado o tratamento de erro no acesso ao site pelo robo em 3 pontos: alteração de parâmetros, inserção de dominio no usuário de autenticação e redirecionamento de página no acesso
14.Efetuado o tratamento em index < 0 em identificador para raspagem dos acionadores no site
15.Alteração de fluxo para não execução de obterwicket que não era acionado 
16.O Banco central criou validações em site dificultando a possibilidade de resgatar a planilha
17.Mudança de captação dos dados para processo manual (captação de planilha manualmente)
18.Identificação de processo manual integrando com a entrada do processo automatico de captação dos dados no site do BACEN
19.Captação dos dados em planilha, overload e adaptação dos métodos para integração com o processo manual
20.Erro ao captar registro (cnpj) em arquivo csv, os registros estão vindo com breaklines (\n \t....) impedindo a comparação do CNPJ CSV com os CNPJs vindos do BACEN
    -Criar uma planilha só com um cnpj para carregamento e verificação 
    -Definir classe CSV.Read para tratamento desses erros que impossibilitam o cruzamento dos cnpjs