# TP2-Sistema-de-Gestao-de-Frotas-de-Uma-Instituicao
Implementação do sistema de gestão de frotas em python - TP2 de POO / 2026

### Integrantes do Grupo:
- Arissa Saraiva - 241030028 - Eng. Electrónica
- Fabiana Chicanha - 241010019 - Eng. Informática
- Hérman Ernesto - 241010012 - Eng. Informática
- Isaac Chicolomuenho - 241030022 - Eng. Electrónica
- Steven Orlando - 241030016 - Eng. Electrónica
- Vanessa Pedro - 241010000 - Eng. Informática

### Descrição do projeto: 
Este trabalho consiste na implementação de um Sistema de Gestão de Frotas de uma Instituição, com o propósito de organizar e gerir informações relacionadas com pessoas, veículos e atividades associadas ao funcionamento de uma frota.
O sistema foi desenvolvido com base no Diagrama de Classes UML elaborado no TP1, aplicando os princípios da Programação Orientada a Objetos, como a abstração, o encapsulamento, a herança e a modularização. Foram implementadas as classes e os respetivos métodos de cadastro, consulta, edição e eliminação, bem como validações para garantir a integridade dos dados.

### Testes e validação:
No ficheiro main.py foram realizadas as instanciações de, pelo menos, dois objetos por classe, incluindo as respetivas subclasses, e executados testes para verificar o funcionamento dos métodos, atributos, getters, setters, validações e operações implementadas.

### Tecnologias utilizadas
- Python 3 – Linguagem de programação.
- PyCharm – como ambiente de desenvolvimento.
- GitHub – Armazenamento e partilha do código-fonte.

### Execução
Para executar o projecto, é necessário ter o Python 3 instalado e configurado no ambiente de desenvolvimento. A execução é realizada através do ficheiro principal main.py, responsável por iniciar o programa e executar os testes das classes implementadas.

### Estrutura do projeto: 
O projeto está organizado em vários módulos Python, sendo cada ficheiro responsável pela implementação de uma classe específica. A classe Pessoa constitui o topo da hierarquia, da qual derivam as classes Estudante e Funcionario, sendo a classe Motorista uma especialização de Funcionario. As restantes classes representam os elementos relacionados com a gestão da frota, nomeadamente Autocarro, Rota, Paragem, Instituicao, Abastecimento e Manutencao.

Os ficheiros das classes encontram-se organizados na pasta src, juntamente com o ficheiro main.py.
Na pasta principal do projeto encontram-se a pasta src, o Diagrama de Classes UML atualizado e o ficheiro README.md
