# Modelo de Caso de Uso

## Descrição do Sistema

O **TechFix** é um sistema de assistência técnica que permite aos clientes abrir e acompanhar chamados relacionados a problemas em equipamentos. O sistema também permite que técnicos realizem diagnósticos e registrem informações sobre os serviços, enquanto administradores podem gerenciar clientes, técnicos, chamados e relatórios.

## 1. Diagrama de Caso de Uso

<img width="493" height="963" alt="Diagrama2" src="https://github.com/user-attachments/assets/01eeab4a-21e9-441d-a339-7cd2dd2b2943" />

---

## 2. Especificações de Caso de Uso

### 2.1 Abrir Chamado

**Objetivo:**
Permitir que o cliente registre uma solicitação de assistência técnica para um equipamento que apresenta algum problema.

**Ator principal:**
Cliente

**Pré-condições:**

* O cliente deve possuir cadastro no sistema.
* O cliente deve estar autenticado.
* O sistema deve estar disponível.

**Pós-condições:**

* O chamado é registrado no sistema.
* O chamado recebe um identificador único.
* O chamado fica disponível para acompanhamento.

**Fluxo principal:**

1. O cliente acessa o sistema.
2. O cliente seleciona a opção **"Abrir chamado"**.
3. O sistema apresenta o formulário de abertura de chamado.
4. O cliente informa os dados do equipamento e descreve o problema.
5. O cliente envia a solicitação.
6. O sistema valida os dados informados.
7. O sistema registra o chamado.
8. O sistema gera um identificador para o chamado.
9. O sistema informa ao cliente que o chamado foi aberto com sucesso.

**Fluxos alternativos:**

**A1 — Dados obrigatórios não preenchidos**

1. O cliente tenta enviar o formulário com informações obrigatórias ausentes.
2. O sistema informa quais campos precisam ser preenchidos.
3. O cliente corrige as informações.
4. O fluxo retorna à etapa de envio da solicitação.

**A2 — Falha no registro**

1. O sistema não consegue registrar o chamado.
2. O sistema informa ao cliente que ocorreu um erro.
3. O cliente pode tentar realizar a operação novamente.

**Regras de negócio:**

* Todo chamado deve possuir um identificador único.
* Todo chamado deve estar associado a um cliente.
* O chamado deve possuir uma descrição do problema.
* O status inicial de um novo chamado deve ser **"Aberto"**.

### 2.2 Realizar Diagnóstico

**Objetivo:**
Permitir que o técnico analise o equipamento informado em um chamado e registre o diagnóstico do problema.

**Ator principal:**
Técnico

**Pré-condições:**

* O técnico deve estar cadastrado no sistema.
* O técnico deve estar autenticado.
* Deve existir um chamado disponível para atendimento.
* O chamado deve estar atribuído ao técnico.

**Pós-condições:**

* O diagnóstico é registrado no chamado.
* O status do chamado é atualizado.
* As informações do diagnóstico ficam disponíveis para consulta.

**Fluxo principal:**

1. O técnico acessa o sistema.
2. O técnico seleciona a opção "Visualizar chamados".
3. O técnico seleciona um chamado.
4. O sistema apresenta os dados do cliente e do equipamento.
5. O técnico realiza a análise do problema.
6. O técnico registra o diagnóstico no sistema.
7. O técnico informa os procedimentos necessários para solucionar o problema.
8. O sistema salva as informações.
9. O sistema atualiza o status do chamado para **"Aguardando orçamento"**.
10. O sistema confirma o registro do diagnóstico.

**Fluxos alternativos:**

**A1 — Problema não identificado**

1. O técnico realiza a análise do equipamento.
2. O problema não pode ser identificado naquele momento.
3. O técnico registra uma observação no chamado.
4. O chamado permanece aguardando análise adicional.

**A2 — Informações insuficientes**

1. O técnico verifica que não possui informações suficientes para realizar o diagnóstico.
2. O sistema permite que o técnico registre uma solicitação de informações adicionais.
3. O chamado permanece pendente até que as informações necessárias sejam obtidas.

**Regras de negócio:**

* Somente o técnico responsável pelo chamado pode registrar o diagnóstico.
* O diagnóstico deve estar associado a um chamado existente.
* O diagnóstico deve conter uma descrição do problema identificado.
* O status do chamado deve ser atualizado após o registro do diagnóstico.

### 2.3 Aprovar Orçamento

**Objetivo:**
Permitir que o cliente analise e aprove o orçamento referente ao serviço de assistência técnica.

**Ator principal:**
Cliente

**Pré-condições:**

* O cliente deve estar autenticado.
* Deve existir um chamado relacionado ao cliente.
* O diagnóstico do equipamento deve ter sido realizado.
* O orçamento deve estar disponível para aprovação.

**Pós-condições:**

* A decisão do cliente é registrada no sistema.
* Caso aprovado, o serviço pode prosseguir.
* Caso recusado, o chamado é atualizado de acordo com a decisão do cliente.

**Fluxo principal:**

1. O cliente acessa o sistema.
2. O cliente consulta seus chamados.
3. O cliente seleciona um chamado com orçamento disponível.
4. O sistema apresenta o diagnóstico e os valores do orçamento.
5. O cliente analisa as informações.
6. O cliente seleciona a opção **"Aprovar orçamento"**.
7. O sistema registra a aprovação.
8. O sistema atualiza o status do chamado para **"Aprovado"**.
9. O sistema informa ao cliente que o orçamento foi aprovado.

**Fluxos alternativos:**

**A1 — Cliente recusa o orçamento**

1. O cliente analisa o orçamento.
2. O cliente seleciona a opção **"Recusar orçamento"**.
3. O sistema registra a recusa.
4. O sistema atualiza o status do chamado para **"Orçamento recusado"**.
5. O sistema informa ao cliente que a decisão foi registrada.

**A2 — Orçamento expirado**

1. O cliente tenta aprovar um orçamento que não está mais disponível.
2. O sistema informa que o orçamento expirou.
3. O sistema não registra a aprovação.

**Regras de negócio:**

* Somente o cliente associado ao chamado pode aprovar ou recusar o orçamento.
* O orçamento deve estar disponível para aprovação.
* A decisão do cliente deve ser registrada no sistema.
* Um orçamento aprovado permite que o atendimento prossiga para a execução do serviço.
