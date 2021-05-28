## QUEM SOMOS NÓS?

A FarmaFácil é uma empresa criada por Luca Hummel, Luca Yuki e Marcelo Coelho e possui o objetivo de facilitar o delivery de produtos farmacêuticos. O foco principal da FarmaFácil é desenvolver um sistema que acolherá farmácias pelo Brasil inteiro e disponibilizará essa plataforma para que os clientes comprem produtos que necessitam utilizando cartão de crédito e estes serão entregues no endereço desejado. Além de conectar o cliente e a farmácia também conectaremos o entregador ao estabelecimento, facilitando a procura e escolha desses profissionais.

Pretendemos facilitar a venda de produtos farmacêuticos, agilizando e melhorando tanto para o estabelecimento quanto para o cliente essa relação de compra e venda de produtos.

Quem nós somos: 

**Luca Amelio Hummel **
- Sou apaixonado por inovação e novas tecnologias, estando em constante aprimoramento das minhas habilidades e atualização nesse mercado. Adepto das metodologias ágeis, busco a otimização do tempo para entrega de demandas. Tenho um bom relacionamento com as pessoas, promovendo um ambiente leve e amistoso.

** Luca Yuki Tsutsumi **
- Introduzido ao mundo da tecnologia desde cedo, minha admiração pelo mundo da inovação vem desde pequeno. Fiz o curso técnico em eletrotécnica no ensino médio onde me apaixonei pela programação em Arduino, e agora na graduação estou à procura de mais conhecimento sobre toda área da tecnologia de informação.

** Marcelo Henrique Lobascz Coelho **

- Iniciei minha vida acadêmica estudando engenharia mecânica, mas desde pequeno sempre gostei de tudo relacionado a software e hoje cursando sistemas de informação me vejo mais motivado a aprender sobre toda essa área. Costumo criar amizades por onde passo, aproveitar oportunidades que encontro pelo caminho e querendo deixar uma marca no mundo. 


## **PROCESSO DE NEGÓCIOS**

![FarmaFacil - DiaAtivi](https://user-images.githubusercontent.com/49925583/112651420-2165f500-8e2b-11eb-9aa4-6c2a32cdf40f.PNG)


Vídeo explicando o processo de negócio: https://youtu.be/L73zSXdb1co

## **MODELO DE NEGÓCIOS - DOMÍNIO**

![FarmaFacil - DiaDominio1](https://user-images.githubusercontent.com/49925583/119157295-6ec9a180-ba2b-11eb-9ee7-44b3748b74c8.PNG)

Em nossa modelagem aplicamos o padrão de análise "Order and Shipment of a Product", como nosso negócio tem como base o delivery de produtos farmacêuticos  foi de extrema importância aplicarmos esse tipo de análise. Por meio deste padrão observamos que quando estamos trabalhando com delivery é essencial ter o status do pedido desde a realização até a entrega do mesmo e a localização do entregador durante todo o trajeto de transporte também é importante para se ter ciência de onde o pedido está.

Portanto, o padrão de análise que utilizamos foi muito satisfatório e nos ajudou a entender como funciona um modelo de pedido e transporte de um produto.

## **CICLO DE VIDA DA ENTIDADE PEDIDO - DIAGRAMA DE ESTADO**

![FarmaFacil - DiaEstadoPedi](https://user-images.githubusercontent.com/49925583/112651419-2165f500-8e2b-11eb-88ac-0e60ac87ce7d.PNG)

O time modelou o diagrama de estado da entidade "Pedido", concluímos que esta entidade possui estados como: Pendente, Confirmado, Aguardando pagamento, Cancelado, Pago, Em preparo, Aguardando retirada, Em transporte, Recebido, Esperando avaliação e avaliado. Todos esses estados ocorrem durante a realização do pedido até a sua entrega ao cliente.


## **PROTÓTIPOS**

Nossa equipe desenvolveu os três protótipos falados anteriormente, fizemos um protótipo para o Cliente, para a Farmácia e para o Entregador. Utilizamos a ferramenta Figma para desenvolver cada tela e criar a navegação entre elas. Em nossas telas fizemos wireframes mais robustos e desenvolvidos para que a representação das telas fiquem mais claras e de mais fácil entendimento.

Para acessar nossos protótipos: https://www.figma.com/file/uE7PJXDyl4Y18CqCeTBJkG/DS2-FarmaFacil?node-id=0%3A1
Também desenvolvemos um vídeo mostrando a navegação e explicando o protótipo: https://youtu.be/2nRO5CJKjGo

Para mudar o tipo de usuário do protótipo mude a página na coluna esquerda (com conta logada):
![Capturar](https://user-images.githubusercontent.com/49925583/115114620-b493d580-9f66-11eb-8215-a6eb3deba102.PNG)

Para mudar o tipo de usuário do protótipo mude a página clicando e segurando no ícone do Figma (sem conta logada):
![Sem título](https://user-images.githubusercontent.com/49925583/115382670-53a90f00-a1ab-11eb-9519-88bb664c9869.png)

Algumas imagens:

Cliente

![ProtCli](https://user-images.githubusercontent.com/49925583/115114703-09cfe700-9f67-11eb-90a2-ac6b7ec858ec.PNG)

Farmácia

![ProtFarm](https://user-images.githubusercontent.com/49925583/115409492-2dde3300-a1c8-11eb-8959-5b73dfafbdc4.PNG)

Entregador

![ProtEntreg](https://user-images.githubusercontent.com/49925583/115114715-194f3000-9f67-11eb-94d1-ffae57f82fdb.PNG)

## **CASOS DE USO**

A nossa equipe identificou os casos de uso principais do nosso sistema, aqueles que de fato enfatizam os objetivos e perspectivas dos usuários. Sendo assim, identificamos seis casos de usos para os nossos três tipos de usuários (Cliente, Farmácia e Entregador) que descrevem os principais objetivos deles dentro de nossa plataforma, como podemos ver no diagrama de casos de uso a seguir:

![FarmaFacil - DiaCasos](https://user-images.githubusercontent.com/49925583/118285223-9b1f7400-b4a7-11eb-8644-787fafebaff6.PNG)

CDU01 - Realizar Pedido
Um cliente já cadastrado com todas suas informações já cadastradas, realiza o seu login, busca e escolhe uma farmácia. Busca e escolhe os produtos que quer comprar. O cliente define suas quantidades e realiza o pedido. Cliente realiza pagamento com cartão de crédito. Cliente sai com um pedido cadastrado e pago.

CDU02 - Avaliar pedido
Um cliente já cadastrado com todas suas informações já cadastradas, realiza o seu login, clica em avaliar pedido, insere os dados de sua avaliação e clica em enviar avaliação. Cliente conclui todas as etapas do pedido.

CDU03 - Confirmar Pedido
Farmácia escolhida pelo cliente já está cadastrada com todas as informações cadastradas, realiza o seu login. Farmácia recebe um novo pedido. Farmácia busca pedido. Farmácia aceita pedido. Cliente tem o pedido confirmado e é cobrado para pagar.

CDU04 - Liberar Pedido
Farmácia escolhida pelo cliente já está cadastrada com todas as informações cadastradas, realiza o seu login. Farmácia recebeu confirmação do pagamento. Pedido tem status "Em preparo". Farmácia prepara o pedido. Pedido está preparado. Farmácia libera pedido para entrega. Pedido tem status de "Aguardando Retirada".

CDU05 - Realizar Cadastro
Entregador clica em cadastrar. Entregador insere os dados solicitados. Entregador envia seus dados solicitando cadastro. Entregador sai com uma nova conta.

CDU06 - Finalizar Entrega
Um Entregador já está cadastrado com todas as suas informações cadastradas, realiza o seu login. Busca pedido por local. Aceita entrega de pedido. Farmácia recebe dados do entregador. Entregador retira pedido no estabelecimento. Pedido tem status de "Em transporte". Entregador confirma a entrega. Pedido tem status de "Recebido".


## **DIAGRAMAS DE SEQUÊNCIA INICIAL**

![RealizarPedido](https://user-images.githubusercontent.com/49925583/120007473-52d87980-bfb0-11eb-8e82-417276132c8e.PNG)

![AvaliarPedido](https://user-images.githubusercontent.com/49925583/120007491-5835c400-bfb0-11eb-8f50-f0f80643d11c.PNG)
![ConfirmarPedido](https://user-images.githubusercontent.com/49925583/120007507-5d930e80-bfb0-11eb-9334-f14f783daadc.PNG)
![LiberarEntrega](https://user-images.githubusercontent.com/49925583/120007518-61bf2c00-bfb0-11eb-882b-8fafa4fd8085.PNG)
![RealizarCadastro](https://user-images.githubusercontent.com/49925583/120007524-6388ef80-bfb0-11eb-8364-c90eb11b10ca.PNG)
![FinalizarEntrega](https://user-images.githubusercontent.com/49925583/120007556-6a176700-bfb0-11eb-8df5-7f7a572e7b1a.PNG)

## **DIAGRAMAS DE SEQUÊNCIA - CASOS DE USO**

![RealizarPedido - DS](https://user-images.githubusercontent.com/49925583/120006520-58818f80-bfaf-11eb-8ab2-221308d279be.PNG)
![AvaliarPedido - DS](https://user-images.githubusercontent.com/49925583/120006518-58818f80-bfaf-11eb-85eb-eef33c5d9a00.PNG)
![ConfirmarPedido - DS](https://user-images.githubusercontent.com/49925583/120006516-57e8f900-bfaf-11eb-958b-75a612fc890a.PNG)
![LiberarEntrega - DS](https://user-images.githubusercontent.com/49925583/120006515-57e8f900-bfaf-11eb-8720-ea1f7a810ec6.PNG)
![RealizarCadastro - DS](https://user-images.githubusercontent.com/49925583/120006510-57506280-bfaf-11eb-9f86-76d362cc7d8c.PNG)
![FinalizarEntrega - DS](https://user-images.githubusercontent.com/49925583/120006522-591a2600-bfaf-11eb-9ddd-8ae5c459c518.PNG)

*Para melhor leitura dê zoom na página*

## **MODELO DE CLASSES DE PROJETO**

![ClassesDeProjeto](https://user-images.githubusercontent.com/49925583/120005896-b5c91100-bfae-11eb-99f6-2d928f8e4df8.PNG)

Se não estiver conseguindo ver: https://drive.google.com/file/d/1azHYH5MZiEXKBjtt3sYzPOKBD7OLNPhj/view?usp=sharing

## **DIAGRAMA DE COMPONENTES**

![componentes](https://user-images.githubusercontent.com/49925583/120005740-861a0900-bfae-11eb-8edd-94d1bfd2a453.PNG)

## **DIAGRAMA DE PACOTES**

![pacotes](https://user-images.githubusercontent.com/49925583/120005601-5f5bd280-bfae-11eb-889f-9586fcf65635.PNG)