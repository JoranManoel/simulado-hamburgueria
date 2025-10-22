
# Sistema de Avaliação da Educação Profissional  
## Avaliação Prática de Desempenho dos Estudantes  

---

## ORIENTAÇÕES GERAIS  

- Desligue e guarde o seu dispositivo inteligente (smartphone, smartwatch ou qualquer dispositivo com acesso à internet).  
- É proibido o uso de internet durante a execução da prova.  
- Antes de iniciar, leia atentamente as instruções e esclareça dúvidas com o avaliador, caso necessário.  
- Utilize corretamente os equipamentos e siga as normas de segurança e meio ambiente.  
- Ao final, devolva este caderno e todos os itens disponibilizados ao avaliador.  
- Em caso de dúvida, dirija-se somente ao avaliador.  

---

## CONTEXTUALIZAÇÃO  

Uma hamburgueria artesanal chamada **BurgerCode** deseja informatizar seu processo de atendimento, pois atualmente os pedidos são anotados manualmente, o que tem gerado erros, lentidão no serviço e falhas no controle de estoque dos ingredientes.  

Com o aumento da clientela, os atendentes enfrentam dificuldades em registrar pedidos e comunicar corretamente as informações à cozinha. Além disso, o acompanhamento dos pedidos e o controle de insumos (pães, carnes, queijos, molhos e bebidas) é feito em planilhas, sem integração entre os setores.  

O objetivo é desenvolver um **sistema informatizado de gestão de pedidos e controle de estoque**, que permita o cadastro de produtos, registro de clientes, emissão de pedidos e acompanhamento do status de preparo e entrega em tempo real.  

---

## DESAFIO  

Desenvolver um **sistema web ou desktop** para gerenciar o processo de pedidos e o controle de estoque da hamburgueria **BurgerCode**.  

O sistema deve permitir:  
- Cadastro de **produtos** (hambúrgueres, acompanhamentos e bebidas) com preço, categoria e ingredientes.  
- Cadastro de **clientes** com informações básicas de contato.  
- Registro e atualização de **pedidos**, vinculando cliente, produtos e status (*Em preparo*, *Pronto* e *Entregue*).  
- Controle automático de **estoque de ingredientes** conforme os pedidos são finalizados.  
- Emissão de alertas automáticos quando o nível de estoque estiver abaixo do limite configurado.  

Um vídeo de briefing com o cliente estará disponível para consulta antes do início da execução da prova.  

---

## RESULTADOS E ENTREGAS ESPERADAS  

| Nº | Nome da Entrega | Tipo de Entrega | Tempo Estimado (min) |
|----|------------------|-----------------|----------------------|
| 1  | Lista de requisitos funcionais | Documentação de requisitos | 10 |
| 2  | Diagrama entidade-relacionamento (DER) | Modelagem de banco de dados | 10 |
| 3  | Script de criação e população do banco de dados | Desenvolvimento de banco de dados | 10 |
| 4  | Interface de autenticação de usuários (login) | Desenvolvimento de sistema | 20 |
| 5  | Interface principal do sistema | Desenvolvimento de sistema | 20 |
| 6  | Interface cadastro de produtos/clientes | Desenvolvimento de sistema | 45 |
| 7  | Interface de gestão de pedidos | Desenvolvimento de sistema | 45 |
| 8  | Descritivo de casos de teste de software | Documentação de testes | 10 |
| 9  | Lista de requisitos de infraestrutura | Documentação técnica | 10 |

---

## DETALHAMENTO DAS ENTREGAS  

### 1. Lista de Requisitos Funcionais  
Descrever os requisitos funcionais do sistema.  
Preencher o item **ENTREGA 01 – Requisitos Funcionais** do arquivo **ANEXO III – documentacao.docx**.  

---

### 2. Diagrama Entidade-Relacionamento (DER)  
Criar o DER representando as entidades **Produto**, **Cliente**, **Pedido** e **ItemPedido**, incluindo seus relacionamentos.  
Entregar em formato **.png** ou **.jpeg**.  

---

### 3. Script de Criação e População do Banco de Dados  
- Nome do banco de dados: `burger_db`.  
- Inserir pelo menos **três registros** em cada tabela criada.  
- Entregar o script no formato **.sql**.  

---

### 4. Interface de Autenticação de Usuários (Login)  
- Implementar tela de login com autenticação de usuários.  
- Em caso de falha, exibir mensagem explicativa e retornar à tela inicial.  
- Design e layout são de livre escolha.  

---

### 5. Interface Principal do Sistema  
- Exibir nome do usuário logado.  
- Permitir logout.  
- Acesso às telas de **Cadastro de Produtos/Clientes** e **Gestão de Pedidos**.  
- Layout livre, priorizando usabilidade e clareza.  

---

### 6. Interface de Cadastro de Produtos/Clientes  
- Permitir listar, cadastrar, editar e excluir produtos e clientes.  
- Implementar campo de busca com atualização dinâmica da tabela.  
- Validar os campos obrigatórios.  
- Exibir mensagem de confirmação após o cadastro bem-sucedido.  

---

### 7. Interface de Gestão de Pedidos  
- Exibir lista de pedidos organizados por status (*Em preparo*, *Pronto*, *Entregue*).  
- Permitir alterar o status de cada pedido.  
- Atualizar automaticamente o estoque de ingredientes conforme pedidos são finalizados.  
- Exibir alerta quando o estoque atingir o limite mínimo configurado.  

---

### 8. Descritivo de Casos de Teste de Software  
- Documentar ferramentas, ambiente e casos de teste para cada requisito funcional.  
- Preencher o item **ENTREGA 8** do **ANEXO III – documentacao.docx**.  

---

### 9. Lista de Requisitos de Infraestrutura  
- Informar:  
  - **SGBD** utilizado e versão.  
  - **Linguagem de programação** utilizada e versão.  
  - **Sistema operacional** utilizado no desenvolvimento.  
- Preencher o item **ENTREGA 9** do **ANEXO III – documentacao.docx**.  

---

## FORMATO DAS ENTREGAS  

A entrega deve ser realizada em uma **pasta compactada (.zip ou .rar)** nomeada com o seu nome completo, contendo:  

- Lista de requisitos funcionais (Entrega 1)  
- Diagrama entidade-relacionamento (Entrega 2)  
- Script do banco de dados (Entrega 3)  
- Pasta “sistema” com os arquivos de código-fonte (Entregas 4 a 7)  
- Casos de teste de software (Entrega 8)  
- Requisitos de infraestrutura (Entrega 9)  

---

## OBSERVAÇÃO FINAL  

Mesmo que alguma tela ou funcionalidade não seja concluída, inclua links ou botões que permitam navegar entre as partes implementadas.  
A interface deve ser simples e intuitiva, podendo usar qualquer tecnologia aprendida no curso.  
