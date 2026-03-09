## Governaça e conformidade

**Bloqueios de recursos**:<br>
Proteja os recursos do Azure de exclusão ou modificação acidental. <br>
Gerenciar bloqueios na assinatura, grupo de recursos ou níveis de recursos individuais dentro do Portal do Azure.

# Criando um bloqueio (exclusão)

Dentro do resource group *AI-102_Lab_DIO*

<img src="img/02-bloqueio_de_recursos-resource.png" />

<img src="img/03-bloqueio_de_recursos-locks.png" />

Aqui temos duas opções de bloqueio <br>

<img src="img/01-bloqueio_de_recursos.png" />

<img src="img/04-bloqueio_de_recursos-locks.png" />

Ao tentar excluir, aparece uma mensagem informando que está com **Locks**

<img src="img/07-bloqueio_de_recursos-VNET1_locks.png" />

Movendo a Virtual Network para outro recurso 

<img src="img/08-bloqueio_de_recursos-VNET1_move.png" />

<img src="img/09-bloqueio_de_recursos-VNET1_move.png"/>

<img src="img/10-bloqueio_de_recursos.png"/>

<img src="img/06-bloqueio_de_recursos.png"/>

Quando move um serviço que tem **Locks** a outro resource group, eles não são herdados.





