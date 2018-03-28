### Histórico da Revisão
| Data | Versão | Descrição | Autor |
|---|---|---|---|
| 07/03/2018| 0.1 |Criação do documento | Geovanni Oliveira |  
| 12/03/2018| 0.2 |início do preenchimento do template | Geovanni Oliveira |  
| 27/03/2018| 0.3 |adição dos tópicos de: , Atividades e comportamentos do usuário, Características da plataforma,Princípios gerais do projeto | Eduardo Vital, Geovanni Oliveira e Henrique Lopes |  
| 27/03/2018| 0.4 |adição das tarefas dos usuários  | Eduardo Vital ,Geovanni Oliveira, Henrique Lopes |  
-------------------------------------------------------------------------------------------------

### Índice Analítico
* [**1 Introdução**](#1-introdução)
  * [1.1 Finalidade](#11-finalidade)
  * [1.2 Problema](#12-problema)
  * [1.3 Formulação do problema](#13-formulação-do-problema)
* [**2 Abordagem do problema**](#2-abordagem-do-problema)
  * [2.1 Escopo](#21-escopo)
  * [2.2 Sentença de posição do produto](#22-sentença-de-posição-do-produto)
* [**3 Descrição dos envolvidos e dos usuários**](#3-descrição-dos-envolvidos-e-dos-usuários)
  * [3.1 Resumo dos envolvidos](#31-resumo-dos-envolvidos)
  * [3.2 Resumo dos usuários](#32-resumo-dos-usuários)
  * [3.3 Principais necessidades dos usuários](#33-principais-necessidades-dos-usuários)
  * [3.4 Alternativas e concorrência](#34-alternativas-e-concorrência)
* [**4 Perspectiva do produto**](#4-perspectiva-do-produto)
  * [4.1 Descrição da solução](#41-descrição-da-solução)
  * [4.2 Principais capacidades](#42-principais-capacidades)

# Visão
## 1 Introdução
### 1.1 Finalidade
Conter os fatores mais relevantes que levarão à construção do MapaFGA, um aplicativo de guia para localidades na Faculdade UnB do Gama (FGA). Esse projeto será desenvolvido pelos estudantes da disciplina Tópicos Especiais em Engenharia de Software, ministrada pelo professor André Barros da Universidade de Brasília, campus Gama/DF (FGA). Serão apresentadas no presente documento todas as principais características, finalidades e motivações para o desenvolvimento dessa aplicação, assim como as limitações envolvidas.

### 1.2 Problema
Não saber chegar em um local em que é necessário que você esteja é um fator que não deixa pessoas felizes, perder tempo andando por todo lugar procurando o local que é necessário chegar e não encontrar, perguntar para pessoas e as vezes ir para um lugar totalmente errado, ter que continuar perguntando ou se arriscando até encontrar. 
Não existem ferramentas que ajudem as pessoas a resolver esse problema. Portanto é necessário uma ferramenta que auxilie as pessoas com esse problema.

### 1.3 Formulação do Problema
|                 |              |
| :-------------: |:-------------| 
| O problema é | Não saber a localização de um determinado lugar na Faculdade UnB do Gama  |
| Afeta | Alunos, funcionários e visitantes |
| Cujo impacto é | Chegar atrasado no local devido ao tempo gasto com procura, estresse e mau humor |
| Uma boa solução seria | um aplicativo que auxiliasse as pessoas a chegar no lugar destinado |  

## 2 Abordagem do Problema
### 2.1 Escopo
O MapaFga será um mapa guia do espaço físico da **FGA**, onde as pessoas que convivem em seu cotidiano nesse local, serão auxiliadas ao tentar encontrar uma determinada localidade, de forma simples e intuitiva, para que os usuários tenham uma boa experiência ao utilizar o aplicativo para facilitar tarefas do dia-a-dia.
Os usuários poderão procurar uma sala por nome e o aplicativo mostrará sua posição atual em relação à sala desejada.

### 2.2 Sentença de Posição do Produto
|         |            |
| :-------------------- |:-------------| 
| Para | pessoas que estão/vão  na Faculdade UnB do gama |
| Que | precisem encontrar um determinado local |
| O aplicativo | um mapa  |
| Que | facilitará o encontro da localidade desejada |
| Ao contrário de | ter que ficar andando e perguntando para as pessoas |
| Nosso produto | fornecerá a informação de como chegar no local |

## 3 Descrição dos Envolvidos e dos Usuários
### 3.1 Resumo dos Envolvidos
| Responsabilidade | Descrição | Nomes |
| :-------------: |:-------------:|:-------------:| 
| Desenvolvedor(es) | Desenvolver e testar o sistema proposto de acordo com o escopo apresentado e os requisitos levantados | Eduardo Vital, Geovanni Oliveira e Henrique Lopes |
| Avaliador | Avaliar a solução proposta para o trabalho da disciplina de Tópicos Especiais em Engenharia de software do Curso de Engenharia de Software da Universidade de Brasília | André Barros |
|  |  |  |  

### 3.2 Resumo dos Usuários
| Nome | Descrição |
| :------------- |:-------------|
| Estudante | pessoa que convive com freqüência na faculdade, migrando de sala dependendo da seqüência da aula |  
| Funcionário | pessoa que trabalha na faculdade e que está diariamente lá para cumprir seu trabalho |  
| Visitante | eventualmente frequenta a faculdade |
|  |  |  
|  |  |

### 3.3 Principais necessidades dos usuários
  A principal necessidade do usuário é saber a localização de onde ele necessita ir e como chegar nesse determinado local, o que é necessário fazer, quanto ele precisa deslocar-se e quanto tempo levará para ir até lá.

### 3.4 Atividades e comportamentos do usuário

Atualmente o público alvo  da aplicação são aqueles que não conhecem as salas e outros locais  da universidade de forma completa. Eles obtêm informações sobre salas perguntando para outras pessoas que já conhecem a estrutura física da faculdade, como estudantes veteranos ou funcionários. Esse processo pode ser demorado, já que pode ser necessário abordar várias pessoas até que se saiba a localização de uma determinada sala, e também pela necessidade de repetir esse processo cada vez que uma sala desconhecida precisa ser localizada. Isso pode gerar atrasos em compromissos pontuais na faculdade.  


### 3.5 Alternativas e Concorrência
| Nome | Descrição | Site |
| :-------------: |:-------------:|:-------------:| 
| não há | não há | não há |   
|  |  |  |  

### 3.6 Análise de tarefas

**Papel**
Calouro.  

**Deixa**  
Precisa ir para a aula de Cálculo 1  

**Passos**  

1. Entra no prédio principal da faculdade
2. Procura a sua grade horária de aulas onde visualiza a sala de sua próxima aula
3. Procura um funcionário da faculdade mais próximo
4. Pergunta onde está localizada a sala que deseja ir
5. O funcionário explica a localização da escadaria e a direção em que deve ir para chegar até a sala
6. O aluno encontra a sala

**Papel**.  
Professor.  

**Deixa**  
Precisa ir para a sala em que irá lecionar a matéria de Fundamentos de Redes  

**Passos**

1. Entra no prédio principal da faculdade
2. Procura a sua grade horária de aulas onde visualiza a sala de sua próxima aula
3. Procura um funcionário da faculdade mais próximo
4. Pergunta onde está localizada a sala que deseja ir
5. O funcionário explica a localização da escadaria e a direção em que deve ir para chegar até a sala
6. O aluno encontra a sala


**Papel**
 Veterano  

**Deixa**  
Precisa ir para o laboratório LDS ter aula de Tópicos Especiais em Engenharia de Software  

**Passos**

1. Entra no prédio UED
2. Procura a sua grade horária de aulas onde visualiza a sala de sua próxima aula
3. Procura um funcionário da faculdade na entrada do prédio
4. Pergunta onde está localizada a sala que deseja ir
5. O funcionário explica a localização do laboratório em que a aula será ministrada
6. O aluno encontra o laboratório

## 4 Perspectivas do Produto
### 4.1 Descrição da Solução
O sistema deverá conter um sistema de busca pelo nome da sala e devolver a posição onde o usuário se encontra e onde é a localização desejada, dessa forma é necessário um mapa com o caminho necessário, assemelhando-se à um GPS

### 4.2 Principais Capacidades
| Capacidade | Descrição |  
| :------------- |:-------------|  
| Auxiliar a encontrar um local na faculdade | O sistema será pensado para que o usuário tenha uma experiência boa ao encontrar uma localização desejada |  
|  |  |  
|  |  |  

### 4.2 Características da plataforma
	A plataforma consiste em um aplicativo móvel para iOS que possui um mapa interativo dos prédios da FGA e que guia pessoas que precisam encontrar um local desconhecido na Faculdade Unb do Gama (FGA). Cada sala de ambos os prédios podem ser acessados um clique, e as informações da sala serão disponibilizadas de acordo com seu semestre atual, horário acessado e localização. 
Não é necessário login do sistema para acesso a todas as funcionalidades disponíveis, e também não é necessário internet para o aplicativo fornecer os dados.

### 4.3 Princípios gerais do projeto
Prover um mapa interativo da Faculdade UnB do Gama que ajude frequentadores e visitantes a localizarem dependências desconhecidas da faculdade. Consultas à literaturas serão feitas, para aplicar o processo de Engenharia de Usabilidade  de Mayhew dentro do projeto MapaFga.