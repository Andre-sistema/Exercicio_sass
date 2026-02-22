# 🏗 EngiStore - Exercício SASS

## 📌 Sobre o Projeto

Este projeto consiste na conversão de um layout originalmente
desenvolvido em CSS para uma arquitetura modular utilizando SASS (SCSS),
conforme solicitado na atividade do curso.

O objetivo foi aplicar boas práticas de organização, reutilização de
código e separação de responsabilidades através do uso de variáveis,
módulos e estrutura escalável.

------------------------------------------------------------------------

## 🎯 Objetivos Atendidos

✔ Conversão completa de CSS para SCSS\
✔ Utilização de variáveis SASS\
✔ Organização modular com `@use`\
✔ Separação por responsabilidades (base, layout, components, utils)\
✔ Geração de CSS compilado\
✔ Estrutura organizada para escalabilidade

------------------------------------------------------------------------

## 🧠 Tecnologias Utilizadas

-   HTML5
-   SASS (SCSS)
-   CSS3
-   Git & GitHub

------------------------------------------------------------------------

## 📂 Estrutura do Projeto

📁 sass\
┣ 📂 base\
┃ ┣ \_reset.scss\
┃ ┗ \_base.scss\
┣ 📂 layout\
┃ ┣ \_layout.scss\
┃ ┗ \_sobre.scss\
┣ 📂 components\
┃ ┣ \_menu.scss\
┃ ┣ \_products.scss\
┃ ┗ \_buttons.scss\
┣ 📂 utils\
┃ ┗ \_variables.scss\
┗ main.scss

📁 css\
┗ style.css (arquivo compilado)

------------------------------------------------------------------------

## 🛠 Conceitos Aplicados

### 🔹 Variáveis SASS

Centralização de cores, tipografia e medidas:

-   \$color-primary
-   \$color-secondary
-   \$container-width

------------------------------------------------------------------------

### 🔹 Modularização

Uso de `@use` para importar módulos e organizar responsabilidades de
forma escalável.

------------------------------------------------------------------------

### 🔹 Organização por Camadas

-   utils → Variáveis globais\
-   base → Reset e estilos globais\
-   layout → Estrutura principal\
-   components → Componentes reutilizáveis

------------------------------------------------------------------------

## 🚀 Como Executar o Projeto

### 1️⃣ Instalar o SASS globalmente

npm install -g sass

### 2️⃣ Compilar o SASS

sass sass/main.scss css/style.css

Ou modo watch:

sass sass/main.scss css/style.css --watch

------------------------------------------------------------------------

## 📈 Melhorias Aplicadas em Relação ao CSS Original

-   Código mais organizado\
-   Melhor reaproveitamento\
-   Redução de repetição\
-   Arquitetura escalável\
-   Separação clara de responsabilidades

------------------------------------------------------------------------

## 👨‍💻 Autor

Projeto desenvolvido como exercício prático para aplicação de conceitos
de SASS e organização profissional de código front-end.
