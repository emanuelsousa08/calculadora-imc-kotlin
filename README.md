# Calculadora de IMC

[![Android CI](https://github.com/emanuelsousa08/calculadora-imc-kotlin/actions/workflows/android-ci.yml/badge.svg)](https://github.com/emanuelsousa08/calculadora-imc-kotlin/actions/workflows/android-ci.yml)
![Kotlin](https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7F52FF?logo=kotlin&logoColor=white)
[![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-green)](LICENSE)
![Android](https://img.shields.io/badge/Android-API%2024%2B-3DDC84?logo=android&logoColor=white)

Aplicativo Android para cálculo do Índice de Massa Corporal (IMC), desenvolvido em **Kotlin** utilizando **Jetpack Compose**.

Este projeto é a versão em Kotlin de um aplicativo que desenvolvi originalmente em React Native: [calculadora-imc](https://github.com/emanuelsousa08/calculadora-imc).

O projeto tem como objetivo praticar o desenvolvimento de interfaces Android declarativas e a implementação de funcionalidades básicas de uma aplicação mobile.

## Pré-requisitos

Para executar o projeto, é necessário:

- Android Studio.
- JDK 25 (o Android Studio já inclui um JDK compatível).
- Android SDK com API 37.
- Emulador Android ou dispositivo físico com Android 7.0 (API 24) ou superior.

## Como executar

1. Clone o repositório:

   ```bash
   git clone https://github.com/emanuelsousa08/calculadora-imc-kotlin.git
   ```

2. Acesse o diretório:

   ```bash
   cd calculadora-imc-kotlin
   ```

3. Abra o projeto no Android Studio.

4. Aguarde a sincronização do Gradle e o download das dependências.

5. Selecione um emulador ou conecte um dispositivo Android físico (veja [Executando em um dispositivo físico](#executando-em-um-dispositivo-físico)).

6. Execute o aplicativo pela opção **Run** do Android Studio.

### Executando em um dispositivo físico

Se você não for usar o emulador do Android Studio, pode rodar o aplicativo direto no seu celular (Android 7.0 / API 24 ou superior). Para isso, é preciso ativar a depuração USB:

1. **Ative as opções do desenvolvedor:** em **Configurações → Sobre o telefone**, toque 7 vezes em **Número da versão**. O nome pode variar conforme o fabricante.
2. **Ative a depuração USB:** em **Configurações → Sistema → Opções do desenvolvedor**, ligue a opção **Depuração USB**. O caminho exato pode mudar conforme o fabricante.
3. **Conecte o celular ao computador** com um cabo USB que transmita dados, em modo **Transferência de arquivos**.
4. **Autorize o computador:** aceite o aviso "Permitir depuração USB?" que aparece na tela do celular.
5. No Android Studio, escolha o aparelho na lista de dispositivos, no topo da janela, e clique em **Run**.

Para conferir se o aparelho foi reconhecido, use o comando abaixo (o `adb` fica na pasta `platform-tools` do Android SDK). O aparelho deve aparecer como `device`; se aparecer como `unauthorized`, aceite o aviso no celular.

```bash
adb devices
```

### Gerar APK de depuração

Também é possível gerar o APK utilizando o Gradle Wrapper:

**Windows:**

```bash
gradlew.bat assembleDebug
```

**Linux/macOS:**

```bash
./gradlew assembleDebug
```

O arquivo gerado estará disponível em:

```text
app/build/outputs/apk/debug/app-debug.apk
```

Para instalar o APK manualmente, copie o arquivo para o celular (cabo, Google Drive, e-mail etc.), abra-o pelo gerenciador de arquivos e permita a instalação de fontes desconhecidas quando o sistema pedir.

## Estrutura do projeto

```text
calculadora-imc-kotlin/
├── .github/
│   └── workflows/
│       └── android-ci.yml
├── app/
│   └── src/
│       ├── main/java/com/example/calculadoraimc/
│       │   ├── data/          # repositório e banco SQLite (Room)
│       │   ├── domain/        # cálculo, classificação e máscaras do IMC
│       │   ├── ui/            # telas, ViewModels e componentes
│       │   ├── CalculadoraApplication.kt
│       │   └── MainActivity.kt
│       └── test/              # testes unitários e de integração
├── docs/
│   └── images/
│       ├── formula-imc.svg
│       ├── tela-inicial.jpg
│       ├── preenchimento-campos.jpg
│       ├── resultado.jpg
│       ├── historico.jpg
│       ├── detalhes.jpg
│       └── informacoes.jpg
├── gradle/
├── LICENSE
├── README.md
├── build.gradle.kts
├── settings.gradle.kts
├── gradlew
└── gradlew.bat
```

## Funcionalidades

- **Cálculo do IMC:** utiliza idade, altura e peso informados, aceitando vírgula ou ponto. A altura tem máscara: ao digitar `175`, o aplicativo exibe `1,75 m`.
- **Classificação por faixa etária:** segue os critérios do Ministério da Saúde (SISVAN). Adultos de 20 a 59 anos usam as faixas da OMS, e idosos (60 anos ou mais) usam pontos de corte próprios.
- **Velocímetro animado:** o arco e o número partem do zero e chegam ao resultado, com uma cor para cada faixa. Adultos têm 6 faixas e idosos têm 3.
- **Validação de campos:** mensagens de erro, vibração e animação, com limites realistas (idade de 20 a 120 anos, altura de 0,50 a 2,75 m e peso de 2 a 500 kg).
- **Histórico persistente:** os cálculos ficam salvos em um banco SQLite (Room) e continuam disponíveis depois de fechar o aplicativo.
- **Detalhes e exclusão:** ao tocar em um item do histórico, são exibidos idade, peso, altura, classificação e data, com a opção de excluir o registro.
- **Menu flutuante:** navegação inferior entre Início, Histórico e Informações.
- **Tela de informações:** orientações sobre o uso do IMC, recomendação de procurar um profissional de saúde, versão do aplicativo e link para o repositório.
- **Tela de abertura:** exibe o ícone e o nome do aplicativo enquanto ele inicia.
- **Feedback visual:** destaque do campo ativo, indicador de carregamento ao calcular e animações de transição entre as telas.
- **Compartilhamento:** permite compartilhar o resultado por meio dos aplicativos disponíveis no dispositivo.

## Tecnologias utilizadas

| Tecnologia | Finalidade |
| --- | --- |
| Kotlin | Linguagem de programação |
| Jetpack Compose | Construção da interface |
| Material 3 | Componentes visuais |
| ViewModel e Lifecycle | Estado das telas |
| Coroutines e Flow | Operações assíncronas e dados reativos |
| Room (SQLite) | Persistência do histórico |
| KSP | Geração de código do Room |
| JUnit e Robolectric | Testes unitários e de integração |
| GitHub Actions | Integração contínua |
| Dependabot | Verificação e atualização das dependências |
| Gradle | Automação de build e gerenciamento de dependências |

## Arquitetura

O projeto segue a arquitetura recomendada para Android, com o padrão **MVVM** dividido em três camadas:

```text
ui (Compose + ViewModel)  →  data (Repository + Room/SQLite)  →  domain (regras de negócio)
```

- **`domain`:** Kotlin puro, sem dependência de Android. Contém o cálculo, as regras de classificação do IMC, as máscaras de entrada e os modelos.
- **`data`:** o repositório do histórico e o banco SQLite com Room. As telas não acessam o banco diretamente.
- **`ui`:** telas em Jetpack Compose e ViewModels que mantêm o estado e reagem às ações do usuário.

As dependências são criadas manualmente na classe `CalculadoraApplication`, sem biblioteca de injeção.

## Testes

O projeto possui dois tipos de teste, ambos executados na JVM, sem emulador:

- **Unitários** (`domain`): cálculo, classificação de adultos e idosos, máscaras de entrada e limites dos valores digitados.
- **De integração** (`integration`): banco SQLite em memória com Room, repositório e ViewModels trabalhando juntos, usando o Robolectric.

```bash
# todos os testes
./gradlew testDebugUnitTest

# apenas os unitários
./gradlew testDebugUnitTest --tests "com.example.calculadoraimc.domain.*"

# apenas os de integração
./gradlew testDebugUnitTest --tests "com.example.calculadoraimc.integration.*"
```

No Windows, use `gradlew.bat` no lugar de `./gradlew` no PowerShell. O relatório fica em `app/build/reports/tests/`.

### Integração contínua

A cada push na `main` e a cada pull request, o GitHub Actions executa, em jobs separados, os testes unitários, os testes de integração e o lint. O APK de depuração só é gerado se os três passarem.

O **Dependabot** verifica toda semana as dependências do Gradle e as versões das actions do workflow, abrindo pull requests que passam pelo mesmo CI antes de serem aceitos.

## Capturas de tela

As imagens abaixo demonstram algumas das principais funcionalidades e etapas de utilização do aplicativo.

<table align="center">
  <tr>
    <td align="center"><img src="docs/images/tela-inicial.jpg" width="200" alt="Tela inicial"><br><sub>Tela inicial</sub></td>
    <td align="center"><img src="docs/images/preenchimento-campos.jpg" width="200" alt="Preenchimento dos campos com máscaras"><br><sub>Preenchimento com máscaras</sub></td>
    <td align="center"><img src="docs/images/resultado.jpg" width="200" alt="Resultado com velocímetro"><br><sub>Resultado</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/images/historico.jpg" width="200" alt="Histórico de cálculos"><br><sub>Histórico</sub></td>
    <td align="center"><img src="docs/images/detalhes.jpg" width="200" alt="Detalhes de um cálculo"><br><sub>Detalhes do cálculo</sub></td>
    <td align="center"><img src="docs/images/informacoes.jpg" width="200" alt="Tela de informações"><br><sub>Informações</sub></td>
  </tr>
</table>

## Fórmula do IMC

O cálculo é realizado utilizando a seguinte fórmula:

<p align="center">
  <img
    src="docs/images/formula-imc.svg"
    alt="IMC igual ao peso em quilogramas dividido pela altura em metros ao quadrado"
    width="220"
  />
</p>

Onde:
- **Peso:** informado em quilogramas (kg).
- **Altura:** informada em metros (m).

### Classificação do IMC

O aplicativo segue os critérios do Ministério da Saúde para o Sistema de Vigilância Alimentar e Nutricional (SISVAN), que adota a classificação da Organização Mundial da Saúde (OMS) para adultos. As faixas são as mesmas para homens e mulheres.

**Adultos (20 a 59 anos):**

| IMC | Classificação |
| --- | --- |
| Abaixo de 18,5 | Abaixo do peso |
| De 18,5 a menos de 25,0 | Peso normal |
| De 25,0 a menos de 30,0 | Sobrepeso |
| De 30,0 a menos de 35,0 | Obesidade grau I |
| De 35,0 a menos de 40,0 | Obesidade grau II |
| 40,0 ou mais | Obesidade grau III |

**Idosos (60 anos ou mais):**

| IMC | Classificação |
| --- | --- |
| Até 22,0 | Abaixo do peso |
| Acima de 22,0 e abaixo de 27,0 | Peso normal (adequado) |
| 27,0 ou mais | Sobrepeso |

Menores de 20 anos (adolescentes) e gestantes possuem critérios próprios, que dependem de idade, sexo ou semana de gestação. Por isso, o aplicativo não calcula o IMC para menores de 20 anos e orienta a procurar um profissional de saúde.

## Observações

O IMC é um indicador de referência e não substitui uma avaliação individual realizada por um profissional de saúde. Ele não diferencia massa muscular de gordura e não mostra a distribuição da gordura corporal.

As classificações são destinadas a pessoas com 20 anos ou mais. Para adolescentes e gestantes, procure acompanhamento profissional.

### Fontes

- Ministério da Saúde, SISVAN, notas técnicas (DATASUS): <http://tabnet.datasus.gov.br/cgi/SISVAN/CNV/notas_sisvan.html>
- Ministério da Saúde, [Orientações para a coleta e análise de dados antropométricos em serviços de saúde](https://bvsms.saude.gov.br/bvs/publicacoes/orientacoes_coleta_analise_dados_antropometricos.pdf)
- Organização Mundial da Saúde, [Nutrition Landscape Information System](https://www.who.int/data/nutrition/nlis/info/malnutrition-in-women)

## Licença

Este projeto está licenciado sob os termos da licença [MIT](LICENSE).

Consulte o arquivo `LICENSE` para obter mais informações.

## Autor

**Emanuel Sousa**

- GitHub: [@emanuelsousa08](https://github.com/emanuelsousa08)
- Repositório: [calculadora-imc-kotlin](https://github.com/emanuelsousa08/calculadora-imc-kotlin)
