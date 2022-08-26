- item 1- Após rodar o comando para  criar a imagem docker,  você deve baixar o insôminia [link](https://insomnia.rest/download), e rodar em primeiro lugar a rota para popular a base de dados:

Rota utilizada: http://127.0.0.1:8000/   
![finalizando a carga](https://user-images.githubusercontent.com/55951781/186998440-b4806a90-4fdf-4fbd-9472-e743d9f00e16.jpg)


Ela iniciará o processo de ingerir os dados na sua base de dados postgress que vc criou usando a imagem docker, na interface do insominia não aparecera mensagem, mas vc conseguirá acompanhar no terminal o processo acontecendo, conforme imagens abaixo:   

A direita o insominia e a esquerda o processo de ingestão, elçe demora alguns segundos até inserir todos os dados, coloquei como uma rota, justamenta para que a pessoa possa acompanhar o processo que está sendo realizado:   
![carregando a base de dados](https://user-images.githubusercontent.com/55951781/186998595-4e604e06-752d-4d31-9f01-362f3727bc21.jpg)


![dados sendo inseridos](https://user-images.githubusercontent.com/55951781/186998739-4b8c6853-dfdf-41ef-bab1-70a4fda2685f.jpg)


Processo finalizado imagem Insominia:   
![finalizando a carga](https://user-images.githubusercontent.com/55951781/186998769-cd3733f6-4d9f-450a-9a9a-73a91671542f.jpg)

Imagem terminal:
![finalizando carga](https://user-images.githubusercontent.com/55951781/186998809-2ada9439-954e-49ac-b9ab-e4ff05d85930.jpg)


Ao finalizar a carga, você poderá abrir o banco de dados local e conseguirá ver as seguintes tabelas:   
**Association,Country,Period,Indicators,IncomeGroups,GrossDomesticProduct e Region**, embora o csv disponibilizado com o fonte de dados, tivesse todo os dados unificados, quando iniciei a modelagem, considerando o fato de qwue p projeto possa ser escalável, considerei fazer uma modelagem mais refinada, separando bem as entidades, para facilitar caso no futuro seja incluído um novo indicador além do PIB, LINK DA MODELAGEM:https://github.com/MagdaSousa/Minerva/wiki/Modelagem
![image](https://user-images.githubusercontent.com/55951781/186998940-81ff342d-7665-469b-9639-3a5326ecbc6d.png)


-item 2: Após a modelagem, podemos iniciar os testes nas rotas:

` Rota : Disponibiliza Todos os dados relacionados a um país informado (indicadores e descrição,`
`com exceção da coluna SpecialNotes). input: Nome ou código do país`

` **GET **  http://127.0.0.1:8000/api/gdp/country/<nome_ou_codigo_do_pais> `   
 Segue lista com os nomes e codigos disponíveis : [Países]{https://github.com/MagdaSousa/Minerva/wiki/Glossario)

**Execução:**
![image](https://user-images.githubusercontent.com/55951781/186999469-6284abed-2607-45bf-8821-707ceb1ed0dc.png)




`Rota: Taxa de crescimento do PIB por país. input: Nome ou código do país
`** GET** http://127.0.0.1:8000/api/gdp/rate/country/<nome_ou_cod>`

![image](https://user-images.githubusercontent.com/55951781/187000005-2e6f4bc2-4359-4dee-abff-a95de283d189.png)



`Rota:Ranking dos 10 países (Nome e código) com maior e menor média de`
    `crescimento do PIB (GDP growth annual ) com o período sendo fornecido`
    `como parâmetro na API.`


**GET** http://127.0.0.1:8000/api/gdp/rank/<periodo inicial>&<periodo final>
![image](https://user-images.githubusercontent.com/55951781/187000211-dd7900a6-2022-4e61-9973-636541f69956.png)




Rota: Consulta do PIB dos países por região (ordem alfabética). input: Região

GET http://127.0.0.1:8000/api/gdp/region/<nome da região>, conforme lista: [regiões](https://github.com/MagdaSousa/Minerva/wiki/Glossario)

![image](https://user-images.githubusercontent.com/55951781/187000477-007fae7d-dd19-454b-9750-6c104986b687.png)















