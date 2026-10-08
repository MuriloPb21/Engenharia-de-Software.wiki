# Modelo de Caso de Uso

## Descrição do Sistema

A **Biblioteca Digital** é um sistema de gerenciamento de obras virtuais que permite que usuários acessem remotamente obras digitalizadas de uma biblioteca. O sistema permite que bibliotecários realizem a inclusão (digitalização), atualização, remoção e consulta de obras. Os usuários podem consultar e realizar a leitura das obras, salvar livros, adicionar comentários, resumir obras utilizando Inteligência Artificial e gerar questionários de um livro ou de um conjunto de livros utilizando Inteligência Artificial.

## 1. Diagrama de Caso de Uso

<img width="360" height="692" alt="Diagrama TG1" src="https://github.com/user-attachments/assets/dc3f2a0c-1d75-43db-89e8-58447a98d757" />

---

## 2. Especificações de Caso de Uso

### 2.1 Gerenciar Obras

**Objetivo:**
Permitir que o bibliotecário realize o gerenciamento das obras disponíveis na Biblioteca Digital, podendo incluir, atualizar, remover e consultar obras.

**Ator principal:**
Bibliotecário

**Pré-condições:**

* O bibliotecário deve possuir cadastro no sistema.
* O bibliotecário deve estar autenticado.
* O sistema deve estar disponível.

**Pós-condições:**

* A obra é incluída, atualizada ou removida conforme a operação realizada.
* As informações da obra ficam atualizadas no sistema.
* A obra fica disponível para consulta quando cadastrada.

**Fluxo principal:**

1. O bibliotecário acessa o sistema.
2. O bibliotecário seleciona a opção **"Gerenciar obras"**.
3. O sistema apresenta as opções de gerenciamento.
4. O bibliotecário seleciona a operação desejada.
5. O sistema apresenta as informações necessárias para a operação.
6. O bibliotecário informa ou altera os dados da obra.
7. O sistema apresenta uma confirmação da operação.
8. O bibliotecário confirma a operação.
9. O sistema atualiza o acervo da Biblioteca Digital.
10. O sistema informa que a operação foi realizada.

**Fluxos alternativos:**

**A1 — Bibliotecário realiza uma consulta**

1. O bibliotecário acessa a opção **"Consultar obras"**.
2. O sistema apresenta as obras disponíveis.
3. O bibliotecário seleciona uma obra.
4. O sistema apresenta as informações da obra.
5. O caso de uso é encerrado.

**A2 — Bibliotecário cancela a operação**

1. O bibliotecário inicia uma operação de inclusão, atualização ou remoção.
2. O bibliotecário seleciona a opção **"Cancelar"**.
3. O sistema não realiza alterações na obra.
4. O sistema retorna à tela de gerenciamento.

**Regras de negócio:**

* Somente bibliotecários podem realizar alterações nas obras.
* Cada obra deve possuir informações que permitam sua identificação.
* Uma obra incluída deve ficar disponível para consulta.
* A remoção de uma obra deve retirá-la da disponibilidade para os usuários.

---

### 2.2 Consultar, Ler e Interagir com Obras

**Objetivo:**
Permitir que o usuário encontre obras na Biblioteca Digital, consulte suas informações, realize a leitura, salve livros e adicione comentários.

**Ator principal:**
Usuário

**Pré-condições:**

* O usuário deve possuir cadastro no sistema.
* O usuário deve estar autenticado.
* O sistema deve estar disponível.
* Deve existir pelo menos uma obra disponível para consulta.

**Pós-condições:**

* A obra selecionada pode ser consultada e lida pelo usuário.
* A obra pode ser salva pelo usuário.
* O comentário realizado fica associado à obra.

**Fluxo principal:**

1. O usuário acessa o sistema.
2. O usuário seleciona a opção **"Consultar obras"**.
3. O sistema apresenta as obras disponíveis.
4. O usuário pesquisa ou seleciona uma obra.
5. O sistema apresenta as informações da obra.
6. O usuário seleciona a opção **"Ler"**.
7. O sistema disponibiliza a obra para leitura.
8. O usuário realiza a leitura da obra.
9. O usuário pode selecionar a opção **"Salvar"** para guardar a obra.
10. O usuário pode adicionar um comentário sobre a obra.
11. O sistema registra as informações realizadas pelo usuário.

**Fluxos alternativos:**

**A1 — Usuário encontra várias obras**

1. O usuário realiza uma consulta.
2. O sistema apresenta mais de uma obra relacionada à consulta.
3. O usuário seleciona uma das obras apresentadas.
4. O sistema apresenta as informações da obra selecionada.
5. O fluxo retorna à etapa de leitura.

**A2 — Usuário decide salvar a obra**

1. O usuário consulta uma obra.
2. O usuário seleciona a opção **"Salvar"**.
3. O sistema registra a obra na lista de livros salvos do usuário.
4. O usuário pode continuar consultando ou lendo a obra.

**A3 — Usuário decide adicionar um comentário**

1. O usuário está consultando ou lendo uma obra.
2. O usuário seleciona a opção **"Adicionar comentário"**.
3. O sistema apresenta o campo para comentário.
4. O usuário escreve o comentário.
5. O usuário confirma o comentário.
6. O sistema associa o comentário à obra.

**Regras de negócio:**

* O usuário pode consultar as obras disponíveis na Biblioteca Digital.
* O usuário pode salvar obras para facilitar seu acesso posteriormente.
* Os comentários devem estar associados à obra correspondente.
* A leitura deve estar disponível para as obras digitalizadas.

---

### 2.3 Gerar Conteúdo com IA

**Objetivo:**
Permitir que o usuário utilize Inteligência Artificial para gerar um resumo ou um questionário com base em uma obra ou em um conjunto de obras.

**Ator principal:**
Usuário

**Pré-condições:**

* O usuário deve possuir cadastro no sistema.
* O usuário deve estar autenticado.
* Deve existir pelo menos uma obra disponível.
* O sistema deve possuir acesso ao recurso de Inteligência Artificial.

**Pós-condições:**

* O resumo solicitado é apresentado ao usuário; ou
* O questionário solicitado é apresentado ao usuário.

**Fluxo principal:**

1. O usuário acessa o sistema.
2. O usuário seleciona uma obra ou um conjunto de obras.
3. O usuário seleciona a opção **"Utilizar IA"**.
4. O sistema apresenta as opções **"Gerar resumo"** e **"Gerar questionário"**.
5. O usuário seleciona uma das opções.
6. O sistema utiliza o conteúdo da obra ou das obras selecionadas.
7. A Inteligência Artificial processa o conteúdo.
8. O sistema apresenta o resultado ao usuário.
9. O usuário consulta o conteúdo gerado.

**Fluxos alternativos:**

**A1 — Usuário seleciona mais de uma obra**

1. O usuário seleciona a opção **"Utilizar IA"**.
2. O usuário seleciona duas ou mais obras.
3. O sistema utiliza o conjunto de obras selecionado.
4. O usuário escolhe gerar um resumo ou questionário.
5. O sistema apresenta o conteúdo gerado com base nas obras selecionadas.

**A2 — Usuário escolhe gerar um questionário**

1. O usuário seleciona uma ou mais obras.
2. O usuário escolhe a opção **"Gerar questionário"**.
3. O sistema utiliza o conteúdo selecionado.
4. A Inteligência Artificial gera as questões.
5. O sistema apresenta o questionário ao usuário.

**Regras de negócio:**

* O conteúdo gerado deve utilizar as obras selecionadas pelo usuário como base.
* O usuário pode gerar um resumo de uma obra ou de um conjunto de obras.
* O usuário pode gerar um questionário de uma obra ou de um conjunto de obras.
* A utilização da Inteligência Artificial deve estar disponível para as obras que podem ser processadas pelo sistema.
