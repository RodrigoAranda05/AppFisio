# Pagamentos Fisio — app Android

App de controle de pagamentos das pacientes: Mês, Calendário, Pacientes e Resumo.
Funciona sem internet e guarda os dados dentro do próprio app, no celular.
A internet só é usada para abrir o WhatsApp nos lembretes.

## Como gerar o APK

### Opção A — Android Studio (no computador)

1. Instale o Android Studio (gratuito): https://developer.android.com/studio
2. Descompacte esta pasta e, no Android Studio, vá em **File → Open** e escolha a pasta `PagamentosFisio`.
3. Espere ele terminar de carregar (na primeira vez, ele baixa o que falta sozinho, o que leva alguns minutos).
4. Menu **Build → Build App Bundle(s) / APK(s) → Build APK(s)**.
5. Quando aparecer o aviso, clique em **locate**. O arquivo é o `app-debug.apk`.

### Opção B — GitHub (sem instalar nada)

1. Crie uma conta em https://github.com e um repositório novo (pode ser privado).
2. Envie todos os arquivos desta pasta para o repositório (botão **Add file → Upload files**;
   arraste o conteúdo da pasta, incluindo a pasta `.github`).
3. Abra a aba **Actions**. O processo "Gerar APK" roda sozinho (leva uns 5 minutos).
4. Quando ficar verde, clique nele e baixe **PagamentosFisio-apk** (vem num .zip com o APK dentro).

## Como instalar no celular

1. Passe o `app-debug.apk` para o celular (WhatsApp para você mesma, Google Drive, cabo USB…).
2. Toque no arquivo. O Android vai pedir para **permitir instalar apps desta fonte**. Permita.
3. Pronto: o ícone "Pagamentos Fisio" aparece junto com os outros apps.

## Importante sobre os dados

Os dados ficam só neste celular. **Se desinstalar o app ou "Limpar dados" dele nas configurações,
tudo é apagado.** Para atualizar para uma versão nova, instale o APK novo por cima (sem desinstalar):
os dados são mantidos.

## Onde mexer

- Telas e funcionamento: `app/src/main/assets/index.html`
- Nome do app: `app/src/main/res/values/strings.xml`
- Ícone: `app/src/main/res/drawable/ic_launcher_foreground.xml`
- Versão (aumente a cada atualização): `versionCode` e `versionName` em `app/build.gradle.kts`
