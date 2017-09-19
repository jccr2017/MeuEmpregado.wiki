

1-**Diagrama de Casos de Uso**

![](https://3.bp.blogspot.com/-v86Yr_cqF_8/Wbh8vk5EoaI/AAAAAAAAACM/icwdJW-_saQo0xall-EOGiANDF9z3hNIACLcBGAs/s1600/UseCase%2BDiagram0.jpg)

--------------------------------------------------------------------------------------------------------------

1.1-**Descrição de casos de uso**

1.1.1- **Caso de Uso: **
Avaliar Funcionário.

**Ator(es):**
Empregador.

**Pré-Condições:**
 O empregador deve ter contratado um funcionário, para poder avalia-lo.

**Fluxo Principal:**
O empregador procura determinado funcionário.
O empregador seleciona determinado funcionário.
O empregador avalia o funcionário em questão.

** Fluxo Alternativo**
O empregador procura determinado funcionário.
O empregador seleciona determinado funcionário.
O empregador não avalia o funcionário em questão.

** Fluxo de Exceção**
O empregador procura determinado funcionário.
O empregador não consegue achar o funcionário que ele queria achar.
O sistema retorna uma mensagem de erro.

-----------------------------------------------------------------------------------------------------------
1.1.2-**Caso de Uso: **
Procurar funcionário por filtro.

**Ator(es):**
Empregador.

**Pré-Condições:**
 O empregador deve ter contratado um funcionário, para poder acha-lo no sistema.

**Fluxo Principal:**
O empregador seleciona um atributo para filtrar a pesquisa, referente a um funcionário.
O empregador recebe uma lista de funcionários que atendem ao atributo de sua pesquisa.
O empregador seleciona determinado funcionário.

** Fluxo Alternativo**

 Fluxo Alternativo(1):
O empregador procura determinado funcionário usando a barra de rolagem da página.
Verifica a lista de funcionários retornada pelo sistema.
Não usa a caixa de pesquisa.

 Fluxo Alternativo(2):
O empregador não escreve nenhum dado na caixa de pesquisa.
O empregador clica no botão procurar.
O sistema retorna uma mensagem dizendo que ele precisa , preencher a caixa de pesquisa.

** Fluxo de Exceção:**
O empregador procura determinado funcionário cadastrado recentemente.

O sistema não consegue retornar o funcionário.
 


------------------------------------------------------------------------------------------------------------------
1.1.3-**Caso de Uso: **
Contratar Funcionário.

**Ator(es):**
Empregador.

**Pré-Condições:**
 O empregador deve se cadastrar,entrar em sua conta, e clicar na opção listar funcionários,enviar solicitação
de contratação para o funcionário, e o funcionário terá de aceitar a solicitação de contratação. 

**Fluxo Principal:**
O empregador solicita a listagem dos funcionários.
O empregador visualiza os atributos dos funcionários.
O empregador acha um funcionário que atende as suas especificações.
O empregador envia uma solicitação de contratação para o funcionário em questão.
Então o empregador recebe a resposta de sua solicitação.
O funcionário aceitou ser contratado.
O empregador contratou o funcionário.

** Fluxo Alternativo **

 Fluxo Alternativo(1):
O empregador solicita a listagem dos funcionários.
O empregador visualiza os atributos dos funcionários.
O empregador acha um funcionário que atende as suas especificações.
O empregador envia uma solicitação de contratação para o funcionário em questão.
Então o empregador recebe a resposta de sua solicitação.
O funcionário não aceita ser contratado.
O empregador não consegue contratar o funcionário.


** Fluxo de Exceção**
O empregador solicita a listagem dos funcionários.
O empregador visualiza os atributos dos funcionários.
O empregador acha um funcionário que atende as suas especificações.
O empregador envia uma solicitação de contratação para o funcionário em questão.
O funcionário não consegue responder a solicitação do empregador.
O sistema exibe mensagem de erro.



-------------------------------------------------------------------------------------------------------------------
1.1.4-**Caso de Uso: **
Demitir Funcionário.

**Ator(es):**
Empregador.

**Pré-Condições:**
 O empregador deve se cadastrar,entrar em sua conta, e clicar na opção funcionários contratados.

**Fluxo Principal:**
O empregador solicita a listagem dos funcionários empregados.
O empregador acha o funcionário que ele deseja demitir.
O empregador demiti determinado funcionário.


** Fluxo Alternativo**

O empregador solicita a listagem dos funcionários empregados.
O empregador acha o funcionário que ele deseja demitir.
O empregador demiti determinado funcionário.
O empregador solicita a listagem dos funcionários.
O empregador contrata o funcionário que havia acabado de demitir.


** Fluxo de Exceção**
O empregador solicita a listagem dos funcionários empregados.
O empregador acha o funcionário que ele deseja demitir.
O empregador não consegue demitir o funcionário.
O sistema exibe uma mensagem de erro.


---------------------------------------------------------------------------------------------------------------------
1.1.5-**Caso de Uso: **
Aceitar ou recusar contratação.

**Ator(es):**
Funcionário.

**Pré-Condições:**
O funcionário deve receber, uma solicitação referente a um emprego do empregador.

**Fluxo Principal:**
O empregador manda uma mensagem de solicitação, de resposta em relação a sua oferta de emprego, para o funcionário.
O funcionário aceita a solicitação do empregador, e é contratado.



** Fluxo Alternativo**
O empregador manda uma mensagem de solicitação, de resposta em relação a sua oferta de emprego, para o funcionário.
O funcionário rejeita a solicitação do empregador, e não é contratado.


** Fluxo de Exceção**
O empregador manda uma mensagem de solicitação, de resposta em relação a sua oferta de emprego, para o funcionário.
O funcionário aceita a solicitação do empregador.
O sistema apresenta uma mensagem de erro.
O sistema não concretiza a contratação do funcionário.

------------------------------------------------------------------------------------------------------------------------
2-**Protótipo de Tela**

![Prot](https://camo.githubusercontent.com/5c4ecc9c8f510641dab800c85051101fe9c005f3/68747470733a2f2f692e696d6775722e636f6d2f65793731644b6c2e6a7067)


