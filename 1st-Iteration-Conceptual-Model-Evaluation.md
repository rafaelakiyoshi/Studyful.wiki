# Work Reengineering

Next, we describe how students study today. That is, how students study without _Studyful_: 

The student comes home and then decides to study to do their homework, or for the exams. He opens his agenda, dairy or notebook to see what school subjects he must study today. This student is organized, so he knows how far he studied at the last study session. He answers the questions available in the book and concludes by simply counting the number of hits on the questions he got. For any help in the subjects, the students searches for information on other sites, such as: Youtube, Brainly.


_Studyful _proposes two ways of study. One of them, we adopt the reality of technology and allow access to content through the student smartphone.

1) The student arrives from school and decides to study. It opens the _Studyful_ to see your tracking metrics. The student decides to solve questions that fit their level of difficulty. The platform suits the student for a better experience and shows metrics of success and achievements to the user without the need for student to do the work of jotting down his own progress. Thereafter, the student is free to begin his studies without further efforts. 


2) Another way to use studyful if to enable the student to have an optimized smartphone experience. For this, the student, on the way home, or inside the bus, or in any other means of transport.

# Conceptual Model Design v1

_Studyful_ is a product, because students and collaborators can create content for the community through _Studyful_ itself. Students will use the _Studyful_ to test their knowledge, generating insight into their effort. However, for these same reasons, _Studyful_ became a process. Because _Studyful_ changes the way of study, it can be characterized as a process. 

## Products and Processes

The primary product of _Studyful_ is:
* Questions, and their tools are:
    *  Question Filter by School Subject (For Students)
    *  Question Filter by Creator Name (For Students)
    *  Question Filter by Subject-matter (For Students)
    *  Question Filter by Difficulty (For Students)

## Presentation Rules for Product
* The questions are represented by tables in the application. These Tables have a name, an author, a difficulty level and a classification. Users can create as many questions as they want, and they can separate them by subject. 

* By clicking on an issue, the question card will open, it will be displayed on the user's screen. 
* The questions text is placed in the center of the screen. Your alternatives and associated text should all be visible on the same screen. 
* Whe clicking on an alternative the answer button should be released for the click. Alternatives should be presented as a check box on the left side, below the text of the question. 

Some initial designs, made in paper, are shown bellow:



## Design Rules for windows

* Only the selected primary product should appear in the center of the screen. Other products that can be accessed should have their icons available in a side menu for later access.

* Secondary information such as system status, application errors, and additional user actions should be presented through dialog boxes.

* Dialog boxes can not be resized and your text may not require user scroll to be read in full.

* The information displayed on the screen is fixed in size and can not be resized by tools within the application.

* For mobile devices, the side menu should be hidden and then displayed only when a specific button is pressed, set in the upper navigation bar.

* For mobile devices, the selected primary product must occupy the entire screen space. Without the side menu, only the top navigation bar.


## Identify Major Displays

Modals are informative texts regarding user actions within the system. These warnings do not prevent the use of the application, by preventing the click in other regions until they are closed, and serve only to transmit information.

* Modal of warnings.
* Modal of correctness.
* Modal of errors.

Other identifying components within Studyful are the elements of the Question. They serve to identify the metadata of an issue, among them:

* Statement of the question.
* Response alternatives.
* Answer buttons.
* Level of Difficulty of Question
* Note of the question.


## Define and Design Major Navigation Pathways

In order to navigate between the questions the user should firstly:

* Select the content of the questions you want answered, or

* Start the resolution in random mode, you can see any questions available in Studyful.

* When you start your studies, the questions are laid out on the screen one by one. When you answer a question, a new one appears on the screen.

* The user can choose can not answer an issue. By choosing this, it selects the next option.

* Back and forth actions have the effect of returning the immediately preceding issue and skipping a question, respectively.

* To access other primary products. The user must turn to the side menu and then select the product that he wants to access.

* Accessing the View metrics option gives the user access to their performance. These metrics include: seeing your placement relative to other users; how many correct answers have you got; how well the user is in the various subjects of the enemy;

* Question filters allow the user to select a specific set of questions from those available in Studyful. The user selects the metadata required for the search and then performs the search. Return search is a question-type primary product that matches the information entered by the user.

# Conceptual Model Mockups

You can access our interactive mockup v1 by clicking in the link below: 
https://marvelapp.com/693a978/screen/41556704


We decided to make a mockup for the following features: Answer Questions and Question Filter. We made our mockups on a toll called [MarvelApp](https://marvelapp.com/). With this tool, we could create a quick prototype for the previus Conceptual Model. 

The Mockups photos are shown below.

![mock](https://i.imgur.com/X19BVTo.png)


# Model Evaluation

### Participants

#### Using Personas

|Name|Description|
|---|---|
|Pedro|   |
|Maria|Estudante do Segundo ano do Ensino médio. Tem notas um pouco acima da média e decidiu focar mais nos estudos para  passar no curso de Física na Universidade de Brasília.|
|João|Estudante do Terceiro ano do Ensino médio. Tem notas um pouco abaixo da média, porém tem o sonho de cursar medicina. em uma universidade Federal.|
|Joaquim|Joaquin já terminou os estudos no ensino médio. Nunca fez o Enem mas gostaria de ser advogado|
|Thayná|Cursa o terceiro ano no ensino médio, tem medo de não passar no enem. Sabe manusear o smartphone mas não é boa com computadores.|
|Milena|Cursa o segundo ano do ensino médio de uma escola pública, é uma boa aluna e já fez o enem para treinar.|
|Pablo Vittor|Estudante do Terceiro ano do Ensino médio. Tem notas um pouco abaixo da média, porém tem o sonho de cursar Artes Cênicas. em uma universidade Federal.|

#### Using Real People

|Name|Description|
|---|---|
|Matheus Gabriel|Ensino Médio Finalizado, Concursado nos bombeiros porém gostaria de passar no Enem enquanto não é chamado|
|Francisco Allysson|Ensino médio Finalizado, Cursando Engenharia Aeroespacial porém gostaria de fazer o Enem de Novo|


### Template

**Observe Briefing**

Você foi convocado para fazer parte do teste de usabilidade da plataforma Studyful. Por isso, seu dever é conduzir os usuários na realização das tarefas prescritas e na resolução dos questionários. De forma alguma influencie os usuários, e anote sempre que encontrar algum erro, defeito ou falha.

**Bem-Vindo**

Estamos conduzindo um estudo para o desenvolvimento da aplicação Studyful com uma interface amigável e consistente. Escolhemos você para participar deste estudo pois acreditamos que seja um dos principais usuários que contemplará a aplicação.
Sua participação será extremamente útil para nós, fazendo evoluir a nossa usabilidade para com os usuários alvos.

**Introdução**

O objetivo principal desta aplicação é a resolução de questões por parte dos usuários, bem como a visualização de um feedback de aprimoramento dentro da plataforma. O que você verá é apenas um protótipo de uma parte específica da aplicação.
Basicamente, você terá de seguir os seguintes passos:
Preencha o questionário
Receba um treinamento básico de como funciona a aplicação
Realize as atividades no protótipo
Preencha o questionário final


Muito obrigado pela sua Colaboração!

**Pretest Questionnarie**

https://docs.google.com/forms/d/e/1FAIpQLSdXfHSA7LSAO8oFdIQr1V1vIGCdRVhvrX8-HskVMj2U2G5wZw/viewform?usp=sf_link

**Test Task 1 (Resolução de questão)**


1. Da tela inicial, realize questões da Matéria português. 
2. Agora você está na tela para responder questões. Selecione a alternativa que corresponde a resposta correta.
3.Após selecionar a alternativa, confirme a resposta. 
4. Agora que você respondeu a uma questão, finalize a sessão de estudos.
5. Descreva o significado das estatísticas apresentadas ao fim da sessão. 
6. Retorne a tela inicial.

**Data Collection Sheet - Task 1 (Resolução de questão)**

|Passo|Correto?|Erros|
|---|---|---|
|Da tela inicial, realize questões da Matéria português. |   |   |
|Selecione a alternativa que corresponde a resposta correta.|   |   |
|confirme a resposta.|   |   |
|finalize a sessão de estudos.| | |
|Descreva os gráficos| | |
|Retorne a tela inicial.| | 

**Posttest Questionnarie**

https://goo.gl/forms/LnXht4Z9pvED5cqg2

### Collected Data

|Passo|Correto?|Erros|
|---|---|---|
|Da tela inicial, realize questões da Matéria português. |   |   Maria,Joaquim,Thayná,Milena,Pablo,Matheus,Francisco|
|Selecione a alternativa que corresponde a resposta correta.|   |   |
|confirme a resposta.|   |   Maria,João,|
|finalize a sessão de estudos.| | |
|Descreva os gráficos| | Maria,João,Thayná,Milena,Pablo,,Matheus,Francisco|
|Retorne a tela inicial.| | Maria,João,Joaquim,Thayná,Milena,Pablo,,Matheus,Francisco|

![data1](https://i.imgur.com/FK9G1xG.png)
![data2](https://i.imgur.com/OyFnBpe.png)
![data3](https://i.imgur.com/8xMBBf0.png)
![data4](https://i.imgur.com/FZRRkKX.png)
![data5](https://i.imgur.com/IkCkMrl.png)