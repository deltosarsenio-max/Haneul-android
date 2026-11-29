# Haneul — projeto Android

Este projeto empacota o Haneul (HTML) em um aplicativo Android usando WebView.

## Gerar o APK automaticamente na nuvem (sem instalar Android Studio)

O projeto inclui o workflow `.github/workflows/android-apk.yml`, que compila o APK no GitHub Actions.

1. Entre em https://github.com e crie uma conta, caso ainda não tenha.
2. Crie um repositório novo, por exemplo `haneul-android`.
3. Envie **todo o conteúdo desta pasta** para o repositório (não envie apenas o ZIP como um único arquivo).
4. Abra a aba **Actions** do repositório e selecione **Build Haneul APK**.
5. Toque em **Run workflow** e confirme em **Run workflow**.
6. Aguarde o processo terminar com um sinal verde. Abra a execução concluída e baixe o artefato **Haneul-APK-debug**.
7. Extraia o ZIP baixado do artefato. Dentro dele estará `app-debug.apk`.
8. Transfira o APK para o celular e instale. O Android poderá pedir autorização para instalar apps dessa fonte.

O workflow também inicia automaticamente quando você envia alterações para as branches `main` ou `master`.

## Gerar localmente com Android Studio

1. Abra esta pasta no Android Studio.
2. Aguarde a sincronização do Gradle.
3. Instale Android SDK Platform 35 se solicitado.
4. Selecione **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. O APK de depuração será gerado em `app/build/outputs/apk/debug/app-debug.apk`.

## Informações

- Nome: Haneul — Coreano
- Application ID: `br.com.haneul.app`
- `minSdk`: 29 (Android 10 ou superior)
- `targetSdk` / `compileSdk`: 35
- Tipo gerado pelo workflow: APK debug (adequado para testes e instalação manual; não é uma versão assinada para publicação na Play Store).

## Limitações atuais do aplicativo

O app usa uma WebView para abrir o HTML local. Recursos de conversação e correção por IA dependem de integração externa; a interface atual não contém uma integração de IA própria para corrigir fotos de escrita Hangul.


## Haneul 2.0 — atualização

- Progresso diário calculado a partir da data de início salva no aparelho (30 dias de conteúdo).
- Cinco palavras novas por dia, com romanização, significado e áudio via síntese de voz do Android.
- Tarefas diárias armazenadas por data; o histórico não é sobrescrito ao virar o dia.
- Flashcards mantêm a chave de progresso `hanProgress` da versão anterior e passam a incluir o vocabulário expandido.
- Treinador de pronúncia usa o reconhecedor de fala do Android em `ko-KR`, com solicitação de permissão do microfone. O retorno compara a transcrição com a palavra-alvo; não é uma avaliação fonética profissional.

### Atualização do APK

Instale por cima da versão anterior, sem desinstalar, para preservar os dados locais do WebView. Se o Android informar conflito de assinatura, não desinstale ainda: será necessário gerar a atualização com a mesma chave de assinatura da versão já instalada para manter os dados.
