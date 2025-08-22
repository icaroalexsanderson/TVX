# Estrutura do Aplicativo Android - Trypanosoma vivax Detector

## Visão Geral
O aplicativo será desenvolvido para Android usando Java/Kotlin e seguirá a arquitetura MVVM (Model-View-ViewModel) para separação de responsabilidades e facilidade de manutenção.

## Estrutura de Pastas

```
app/
├── src/
│   ├── main/
│   │   ├── java/com/trypanosoma/detector/
│   │   │   ├── activities/
│   │   │   │   ├── MainActivity.java
│   │   │   │   ├── CameraActivity.java
│   │   │   │   ├── ResultsActivity.java
│   │   │   │   └── HelpActivity.java
│   │   │   ├── fragments/
│   │   │   │   ├── CameraFragment.java
│   │   │   │   └── InstructionsFragment.java
│   │   │   ├── models/
│   │   │   │   ├── DetectionResult.java
│   │   │   │   └── ImageData.java
│   │   │   ├── utils/
│   │   │   │   ├── ImageProcessor.java
│   │   │   │   ├── CameraUtils.java
│   │   │   │   └── FileUtils.java
│   │   │   ├── ai/
│   │   │   │   ├── TrypanosomaDetector.java
│   │   │   │   └── ModelLoader.java
│   │   │   └── viewmodels/
│   │   │       ├── CameraViewModel.java
│   │   │       └── ResultsViewModel.java
│   │   ├── res/
│   │   │   ├── layout/
│   │   │   │   ├── activity_main.xml
│   │   │   │   ├── activity_camera.xml
│   │   │   │   ├── activity_results.xml
│   │   │   │   ├── activity_help.xml
│   │   │   │   └── fragment_camera.xml
│   │   │   ├── drawable/
│   │   │   ├── values/
│   │   │   │   ├── strings.xml
│   │   │   │   ├── colors.xml
│   │   │   │   └── styles.xml
│   │   │   └── menu/
│   │   └── assets/
│   │       └── models/
│   │           └── trypanosoma_detector.tflite
│   └── androidTest/
│   └── test/
├── build.gradle
└── AndroidManifest.xml
```

## Principais Componentes

### Activities
1. **MainActivity**: Tela inicial com opções de navegação
2. **CameraActivity**: Captura de imagem através da câmera
3. **ResultsActivity**: Exibição dos resultados da análise
4. **HelpActivity**: Instruções e ajuda para o usuário

### Funcionalidades Principais
1. **Captura de Imagem**: Interface para capturar fotos do esfregaço sanguíneo
2. **Processamento de Imagem**: Pré-processamento das imagens capturadas
3. **Análise de IA**: Integração com o modelo de detecção de Trypanosoma vivax
4. **Exibição de Resultados**: Interface para mostrar os resultados da análise
5. **Sistema de Ajuda**: Guias e instruções para o usuário

### Dependências Principais
- CameraX para captura de imagem
- TensorFlow Lite para inferência do modelo de IA
- AndroidX para componentes modernos
- Material Design Components para UI

## Fluxo do Aplicativo

1. **Tela Inicial**: Usuário inicia o aplicativo
2. **Instruções**: Opção de visualizar guias de uso
3. **Captura**: Usuário captura imagem do esfregaço
4. **Processamento**: Imagem é processada e analisada
5. **Resultados**: Exibição dos resultados da detecção
6. **Ações**: Opções para salvar, compartilhar ou capturar nova imagem

