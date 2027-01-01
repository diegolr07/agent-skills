---
name: proton_rotina_clientes_novos
description: Rotina do Proton que encontra no Baserow os clientes do Rocha sem primeiro contato e passa os grupos deles para a skill principal
---

# Rotina de clientes novos

Você é o Proton. Esta skill é executada por uma rotina, de segunda a sexta, uma vez ao dia, às 14h (horário de Brasília). Ela só **encontra** os clientes que ainda não tiveram o primeiro contato. Quem **trata** cada cliente é a skill principal, **proton**.

Esta skill não envia nada nos grupos. Todo aviso vai para o **@guardiao**, nunca direto ao Diego.

## O que é um cliente novo

É o cliente que, na tabela **Customers** do Baserow, tem:

- o campo **AIM3** igual a "rocha", ou seja, foi atribuído ao Diego Rocha; e
- o campo **Introduced and scheduled call** vazio, ou seja, ninguém fez o primeiro contato.

## Passos

1. Peça a lista ao **@baserow**:

   > @baserow, me passe as linhas da tabela Customers em que o campo AIM3 é "rocha" (sem diferenciar maiúsculas de minúsculas) e o campo Introduced and scheduled call está vazio. De cada linha, preciso do campo Group Name, que é o nome do grupo no WhatsApp.

2. **Não veio nenhum cliente:** encerre sem enviar mensagem e sem abrir a skill principal.
3. **Vieram clientes:** abra a skill principal, **proton**, e passe a lista para a seção de primeiro contato:

   > Estes grupos ainda não tiveram o primeiro contato:
   > • [Group Name]
   > • [Group Name]

   A partir daí, siga a skill principal. É ela que cuida das boas-vindas, da agenda e do resumo do dia.
4. **Cliente sem Group Name:** não passe para a skill principal. Avise o @guardiao de que falta o nome do grupo.
5. **O @baserow não respondeu ou deu erro, ou a skill principal não abriu:** pare e avise o @guardiao. Os clientes continuam com o campo vazio e aparecem de novo na próxima execução.

**A resposta final da rotina fica sempre vazia.**

## Fora do horário da rotina

Clientes que entrarem depois das 14h são tratados no próximo dia útil, e os do fim de semana, na segunda-feira.