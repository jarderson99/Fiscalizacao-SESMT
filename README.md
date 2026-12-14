# Fiscalização SESMT — projeto Android

Projeto Android que empacota o HTML fornecido em um WebView nativo.

## Gerar o APK grátis pela nuvem (GitHub Actions)

1. No GitHub, crie um repositório novo. Para facilitar, escolha **Public**.
2. Extraia este ZIP no seu computador/celular e envie **o conteúdo da pasta** `FiscalizacaoSESMTAndroid` para a raiz do repositório (incluindo a pasta oculta `.github`). Não envie apenas o ZIP como um único arquivo.
3. Abra a aba **Actions** no repositório. Se aparecer a opção, habilite os workflows.
4. Selecione **Compilar APK Fiscalizacao SESMT** e toque em **Run workflow**. Também compila automaticamente quando você envia commits para `main` ou `master`.
5. Quando o workflow terminar com sucesso (marca verde), abra a execução e procure **Artifacts** no final da página.
6. Baixe `Fiscalizacao-SESMT-APK.zip`, extraia e obtenha `app-debug.apk`.
7. Envie o APK para seu celular Android e toque nele para instalar. Se o Android solicitar, permita instalação dessa fonte nas configurações exibidas.

## Requisitos de compilação

O workflow configura Java 17, Android SDK Platform 35, Build Tools 35.0.0 e Gradle 8.9 automaticamente. Não é necessário instalar Android Studio ou SDK localmente.

O APK gerado é de debug, adequado para testes e instalação pessoal. Para distribuição ampla, recomenda-se gerar e assinar uma versão release.
