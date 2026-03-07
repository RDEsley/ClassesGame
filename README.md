<div align="center">

# 3️⃣ Escrevendo as Classes de um Jogo

**Desafio de programação orientada a objetos: crie uma classe genérica que represente um herói de aventura com método de ataque.**

[![OOP](https://img.shields.io/badge/POO-Classes_%26_Objetos-3776AB?style=for-the-badge&logo=python&logoColor=white)]()
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Finalizado-25D366?style=for-the-badge)]()

</div>

---

## 📌 Sobre o Projeto

Este projeto é um **desafio de programação orientada a objetos** que propõe a criação de uma classe genérica representando um herói de aventura. O objetivo é praticar conceitos fundamentais de OOP: propriedades, métodos e lógica condicional para exibir diferentes ataques conforme o tipo do personagem.

> 🎯 Foco em Classes, Objetos, Métodos e Estruturas de Decisão.

---

## 📋 O Que Deve Ser Utilizado

| Conceito | Descrição |
|---|---|
| 📦 Variáveis | Armazenamento de dados |
| 🔢 Operadores | Manipulação e comparação |
| 🔁 Laços de Repetição | Iteração quando necessário |
| ❓ Estruturas de Decisão | Condicionais para lógica de ataque |
| ⚙️ Funções | Organização e reutilização |
| 🏛️ Classes e Objetos | Modelagem do herói |

---

## 🎯 Objetivo

Criar uma classe genérica que represente um herói de aventura com as seguintes **propriedades**:

- `nome`
- `idade`
- `tipo` (ex: guerreiro, mago, monge, ninja)

Além disso, deve haver um **método `atacar`** que:

- Exibe a mensagem: **"o {tipo} atacou usando {ataque}"**
- O `{tipo}` deve vir da propriedade da classe
- O `{ataque}` deve seguir uma descrição diferente conforme o tipo:

| Tipo | Ataque |
|---|---|
| mago | usou magia |
| guerreiro | usou espada |
| monge | usou artes marciais |
| ninja | usou shuriken |

---

## 📤 Saída Esperada

Ao final, deve ser exibida a mensagem:

```
o {tipo} atacou usando {ataque}
```

**Exemplos:**

```
o mago atacou usando magia
o guerreiro atacou usando espada
o monge atacou usando artes marciais
o ninja atacou usando shuriken
```

---

## 🚀 Como Executar

### Pré-requisitos

- ✅ Interpretador ou compilador da linguagem utilizada (JavaScript, Python, Java, etc.)

### Passo a Passo

```bash
# 1. Clone o repositório
git clone https://github.com/RDEsley/Jogo_Heroi.git

# 2. Acesse a pasta do projeto
cd Jogo_Heroi

# 3. Execute o arquivo principal (ajuste conforme a linguagem)
# Exemplo JavaScript: node index.js
# Exemplo Python: python main.py
# Exemplo Java: java Main
```

---

## 📂 Estrutura do Projeto

```
Jogo_Heroi/
├── Heroi.js          # ou Heroi.py, Heroi.java
├── index.js          # ou main.py, Main.java
└── README.md
```

**Classe sugerida:**

```
Heroi
├── nome: string
├── idade: number
├── tipo: string (mago | guerreiro | monge | ninja)
└── atacar(): void
```

---

## 📖 Aprendizados

Durante o desenvolvimento deste projeto, foram praticados:

- 🏛️ Criação de **classes** e instanciação de **objetos**
- 📦 Uso de **propriedades** para modelar entidades
- ⚙️ Implementação de **métodos** com lógica condicional
- ❓ **Estruturas de decisão** (if/else ou switch) para mapear tipo → ataque
- 🔤 Concatenação de strings para montagem de mensagens
- 📐 Organização e legibilidade de código

---

## 🪪 Licença

Este projeto está sob a licença **MIT**. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

## 👨‍💻 Desenvolvedor

<div align="center">

<img src="https://github.com/RDEsley.png" width="100" style="border-radius:50%" alt="Richard Oliveira"/>

**Richard Oliveira**

*Desenvolvedor | Apaixonado por tecnologia e boas interfaces*

[![Portfólio](https://img.shields.io/badge/Portfólio-25D366?style=for-the-badge&logo=vercel&logoColor=white)](https://certificates-richard-oliveira.vercel.app)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/RDEsley)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/richardesley/)

</div>

---

<div align="center">

⭐ **Se este projeto te ajudou, deixe uma estrela!** ⭐

*Feito com 💚 e muito código...*

</div>
