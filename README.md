# Prática de Upcasting e Downcasting em Java

Este repositório contém um projeto simples em Java para demonstrar e praticar os conceitos de **Upcasting** e **Downcasting** dentro da Programação Orientada a Objetos (POO). A estrutura de classes é baseada em uma hierarquia de contas bancárias.

### Diagrama de Classes

A hierarquia de classes do projeto é a seguinte:

![Diagrama de Classes](https://i.imgur.com/your-image-url.png)


### Conceitos Demonstrados

#### 1. Upcasting

**Upcasting** ocorre quando uma referência de uma **superclasse** (como `Account`) aponta para um objeto de uma **subclasse** (como `SavingsAccount` ou `BusinessAccount`).

É um processo seguro e implícito, pois uma subclasse **é um tipo de** sua superclasse. Ele é a base do **polimorfismo**, permitindo que você trate objetos de diferentes subclasses de maneira uniforme.

**Exemplo no Código:**

```java
// O objeto SavingsAccount é tratado como um Account
Account account1 = new SavingsAccount(); 

// O objeto BusinessAccount também é tratado como um Account
Account account2 = new BusinessAccount();
