# Proposta de Solução  
## Estratégia  
  A ideia é dividir o conteúdo do PPC em subseções, para facilitar a visualização do conteúdo, tanto pelos estudantes do curso quanto por pessoas que queiram conhecer o curso mais profundamente. As formas de divisões às quais chegamos são as seguintes:
* Por semestre;
* Por área geral de conhecimento. -> Ementa
* O semestre será apresentado através da animação do chimpanzé com um resumo e características. Carousel e um menu de bolinhas em baixo.
* A ementa de cada disciplina será apresentada de forma textual abaixo do semestre. 
  
Estas divisões serão dispostas de uma das seguintes formas:  
Mapa mental para representar as divisões que imaginamos serem as melhores possíveis para posteriormente usarmos como escopo das divisões do nosso sistema.  
Índice lateral que ajudará na localização no conteúdo geral do PPC, que estará disposto em uma única página ou páginas diferentes, que serão atualizadas sem carregamento.

Estrutura da Aplicação WEB (divisão por área geral)
* Saber o que é o curso (o que é engenharia de software) -> Index
* Abordagem do curso (áreas abordadas pelo curso) -> Disciplinas
* Pré requisitos 
* Egresso

***

## Infraestrutura
### Ferramentas
O projeto será desenvolvido com o uso da ferramenta Visual Studio Code.  
Os componente criados com aplicação direta na presença web deverão ser arquivados no diretório [master/docs](https://github.com/dhiineres/integracao2017/tree/master/docs).
### Bibliotecas
* Bootstrap
* AJAX
* [Popper.js](https://popper.js.org)

***
### Conceito da Pagina
[Conceito](https://githubuniverse.com/experience/)
#### Index
![](https://image.ibb.co/fiiVik/Index.png)
As seções do PPC que serão apresentadas na página principal, falando de uma forma geral, são Apresentação, Contexto (exposição de diversos fatores que possibilitam e justificam a existência do curso de Bacharelado em Engenharia de Software) e Objetivos do curso para com a formação dos estudantes que ingressarem no curso, bem como para a sociedade da qual eles fazem parte.  
> O layout é formado por 3 grandes seções, cada uma se dividindo em: Imagem (ou imagens, caso a seção se torne muito grande) relacionada ao assunto sobre o qual a seção se trata, o título da seção, uma breve descrição sobre o que se trata a seção e o corpo principal do texto, que tem o PPC como fonte.  
> PPC Pages 1-14


#### Egresso
![](https://image.ibb.co/cpRGOk/Egresso.png)
As seções do PPC que serão apresentadas na página de egressos serão Expectativas do egresso (habilidades que ele obterá no decorrer do curso e o perfil que desenvolverá como profissional, ao se formar bacharel) e Princípios nos quais o curso de Bacharelado em Engenharia de Software se baseia para garantir que o estudante atinja as expectativas.

> No topo da página é descrito o perfil do egresso, contido no PPC. Abaixo, um Carrossel tem áreas de conhecimento específicas do SWEBOK (Software Engineering Body of Knowledge), contendo uma simples descrição da área. Quando o visitante da página escolher uma área do carrossel, as habilidades que dizem respeito à área escolhida serão listadas abaixo. Abaixo do carrossel serão descritos os princípios norteadores do curso.  
> PPC Pages 15-22


#### Disciplinas
![](https://image.ibb.co/n7yfik/Disciplinas.png)
Esta página, que será talvez a página mais visualizada pelos visitantes do portal, haverá as seções de disciplinas do curso, contendo ementas, bibliografia e outras informações (obrigatoriedade, carga horária, pŕe-requisitos, etc) sobre as disciplinas.

> No topo da página é descrita a estratégia usada pela equipe desenvolvedora do PPC para definir as disciplinas que estão previstas no curso. Abaixo há um carrossel, as seções do qual correspondem às seções do SWEBOK, além da disciplina de prática em engenharia de software e disciplinas externas (interdisciplinaridade, núcleo livre, estágio não obrigatório, etc). Selecionada uma área do carrossel, que contém uma breve descrição, abaixo serão listadas as disciplinas com suas informações básicas, que ao serem clicadas revelarão a ementa e bibliografia utilizada. Abaixo dessas informações está descrita a situação das atividades supervisionadas.  
> PPC Pages 36-118


#### NDE (Núcleo Docente Estruturante)
Esta página contém as seções Núcleo Docente estruturante, avaliação do processo de ensino e aprendizagem, avaliação do projeto de curso e política de qualificação.
>
>PPC Pages 23-30

#### Rodapé
Requisitos legais e normativos

> PPC 31-35