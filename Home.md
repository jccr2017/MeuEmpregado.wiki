

1.Diagrama de Caso de Uso

![](https://camo.githubusercontent.com/99253a1fba6e1ebe8a5460bf510b7d53da817eab/68747470733a2f2f692e696d6775722e636f6d2f67514c6f6f344b2e706e67)



2.Especificação de Caso de Uso

Neste caso de uso será feito o gerenciamento do quadro de funcionários, o empregador vai colocar alguns dados simples, como: A função que ele está procurando, o estado que ele procura o empregado e a cidade. Estes dados vão ser filtrados e comparados no banco de dados. Após a pesquisa ser feita, os resultados compatíveis vão ser mostrados na tela.

2.1 Atores

Empregador, Administrador e Funcionário

2.2 Pré-Condições

Empregador, empregados e função precisam estar cadastrados no sistema para serem mostrados na lista.

2.3 Fluxo Principal

Empregador seleciona a opção "Procurar Empregado".
Sistema carrega tela "Procurar Empregado".
Empregador seleciona opção "Função" e seleciona a função que procura.
Empregador seleciona o estado em que mora.
Empregador digita a cidade em que mora.
Empregador seleciona o botão "Pesquisar".
Sistema apresenta lista de empregados encontrados com o filtro dado.
Empregador seleciona empregado.
Sistema apresenta informações de contato do empregador.
Empregador entra em contato com o empregado.
Empregador contrata empregado.
2.4 Fluxo Alternativos

Fluxo Alternativo (1): Empregador não cadastrado. A) Empregador seleciona "Cadastrar Empregador". B) Sistema carrega tela de cadastro. C) Empregador preenche campos do cadastro. D) Empregador seleciona "Salvar". E) Sistema salva novo empregador.

Fluxo Alternativo (3): Função não cadastrada. A) Administrador seleciona "Cadastrar Função". B) Sistema carrega tela de cadastro. C) Administrador preenche campos do cadastro. D) Administrador seleciona "Salvar". E) Sistema salva nova função.

Fluxo Alternativo (7): Empregado não cadastrado. A) Empregado seleciona "Cadastrar Empregado". B) Sistema carrega tela de cadastro. C) Empregado preenche campos do cadastro. D) Empregado seleciona "Salvar". E) Sistema salva novo empregado.

2.5 Validações e Restrições

Só aparecerão na lista os empregados do mesmo estado e cidade e função selecionadas no combo box.

Protótipos de Telas

![Prot](https://camo.githubusercontent.com/5c4ecc9c8f510641dab800c85051101fe9c005f3/68747470733a2f2f692e696d6775722e636f6d2f65793731644b6c2e6a7067)


