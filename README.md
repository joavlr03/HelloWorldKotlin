# HelloWorldKotlin

Projeto simples criado para demonstrar a estrutura básica de uma aplicação em **Kotlin** utilizando **Gradle** como ferramenta de build.

---

## 📌 Sobre o Projeto

O **HelloWorldKotlin** é um projeto introdutório que tem como objetivo apresentar:

- Estrutura básica de um projeto Kotlin
- Configuração com Gradle (Kotlin DSL)
- Execução de uma aplicação simples via terminal ou IDE

É ideal para iniciantes que estão começando a aprender Kotlin ou desejam entender como um projeto básico é organizado.

---

## 🚀 Funcionalidade

O projeto contém uma aplicação simples com uma função `main`, que é o ponto de entrada do programa.

Exemplo típico de código presente no projeto:

```kotlin
fun main() {
    println("Hello, World!")
}

Ao executar o projeto, a mensagem é exibida no terminal.

📁 Estrutura do Projeto
HelloWorldKotlin/
├── app/
│   └── src/
│       └── main/
│           └── kotlin/
│               └── Main.kt
├── gradle/
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
├── gradlew
├── gradlew.bat
└── .gitignore
Principais Arquivos

Main.kt → Contém o código principal da aplicação.

build.gradle.kts → Arquivo de configuração do Gradle usando Kotlin DSL.

settings.gradle.kts → Define os módulos do projeto.

gradlew / gradlew.bat → Wrapper do Gradle para execução sem necessidade de instalação global.

🛠️ Pré-requisitos

Para executar o projeto, você precisa ter:

JDK 11 ou superior instalado

Git (opcional, para clonar o repositório)

Não é necessário instalar o Gradle manualmente, pois o projeto utiliza o Gradle Wrapper.

▶️ Como Executar
1️⃣ Clonar o repositório
git clone https://github.com/joavlr03/HelloWorldKotlin.git
cd HelloWorldKotlin
2️⃣ Build do projeto

No Linux ou macOS:

./gradlew build

No Windows:

gradlew.bat build
3️⃣ Executar a aplicação
./gradlew run

A saída esperada será:

Hello, World!
💡 Executando pela IDE

Abra o projeto no IntelliJ IDEA ou Android Studio.

Aguarde a sincronização do Gradle.

Execute a função main.

📚 Objetivo Educacional

Este projeto serve como:

Base para estudos em Kotlin

Exemplo de configuração inicial com Gradle

Ponto de partida para projetos maiores
