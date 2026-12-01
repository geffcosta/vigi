# Gerar o APK oficial do Vigi

O Vigi é distribuído como **APK**, fora da Play Store. O APK oficial é
compilado pelo GitHub Actions (workflow **Release APK**) e assinado com a chave
do projeto. A assinatura importa: o Android só aceita instalar uma versão nova
**por cima** da anterior se as duas forem assinadas pela mesma chave.

## 1. Criar a chave (uma única vez)

Com Docker (não precisa instalar o Java):

```bash
mkdir -p ~/vigi-keystore && cd ~/vigi-keystore
docker run --rm -it -v "$PWD":/k -w /k eclipse-temurin:17 \
  keytool -genkeypair -v -keystore vigi-release.jks \
  -keyalg RSA -keysize 2048 -validity 10000 -alias vigi
chmod 600 vigi-release.jks
```

Ou, com o JDK instalado, o mesmo `keytool` direto. Anote a senha.

> **Guarde o arquivo `vigi-release.jks` e a senha em pelo menos dois lugares
> fora do repositório.** Se forem perdidos, quem já instalou o Vigi precisa
> desinstalar e reinstalar a cada atualização. O arquivo **nunca** é versionado
> (o `.gitignore` bloqueia `*.jks`, `*.keystore` e `key.properties`).

## 2. Cadastrar os secrets no GitHub

Em **Settings → Secrets and variables → Actions → New repository secret**:

| Secret | Valor |
|---|---|
| `VIGI_KEYSTORE_BASE64` | `base64 -w0 vigi-release.jks` |
| `VIGI_KEYSTORE_PASSWORD` | senha do keystore |
| `VIGI_KEY_ALIAS` | `vigi` |
| `VIGI_KEY_PASSWORD` | senha da chave (igual à do keystore no formato PKCS12) |
| `GOOGLE_SERVICES_JSON_BASE64` | *opcional*: `google-services.json` em base64, para o push FCM |

No Windows (PowerShell), o texto do keystore sai de:

```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("vigi-release.jks")) | Set-Clipboard
```

## 3. Gerar o APK

**Actions → Release APK → Run workflow** (branch `main`), ou crie uma tag
`vX.Y.Z`. O workflow:

1. confere que os secrets de assinatura existem (sem eles, **falha de
   propósito**: não gera APK oficial com a chave de debug);
2. roda `flutter test`;
3. compila `flutter build apk --release`;
4. publica o `app-release.apk` como artefato **vigi-release** (zip, guardado
   por 90 dias).

Baixe o artefato na página da execução, extraia o `.zip` e instale o APK.

## 4. Build local

Copie `android/key.properties.example` para `android/key.properties`, preencha
e rode:

```bash
flutter build apk --release
```

Sem `key.properties` e sem as variáveis `VIGI_KEYSTORE_*`, o Gradle assina com a
chave de debug e avisa no log. Esse APK serve só para testes.

## 5. Instalar

1. Se havia um Vigi assinado com **outra chave** (por exemplo, de testes),
   desinstale-o antes.
2. Passe o APK para o celular e toque nele. Permita **instalar apps
   desconhecidos** quando o Android pedir.
3. Na primeira abertura, siga a tela **Permissões**.
4. Se o Android bloquear o SMS: **Configurações → Apps → Vigi → ⋮ → Permitir
   configurações restritas**, e depois permita o SMS.

## 6. Versão

O número da versão está em `pubspec.yaml` (`version: 2.1.0+3`). O número depois
do `+` precisa subir a cada APK que for instalado sobre outro.
