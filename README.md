<div align="center">
  <h1>PDFTron Sign App</h1>

  <p>
    <a href="#english"><img alt="English" src="https://img.shields.io/badge/lang-English-1f6feb"></a>
    <a href="#portugues"><img alt="Português" src="https://img.shields.io/badge/lang-Português-2ea043"></a>
  </p>
</div>

<a id="english"></a>
## English

PDFTron Sign App demonstrates how to build a signing workflow where users can:
- request signatures by placing fields on documents
- sign documents
- review signed documents

It uses the [PDFTron PDF SDK](https://www.pdftron.com/) (WebViewer) and Firebase as the sample backend.

### Demo video

[![Video thumbnail](https://img.youtube.com/vi/tSpYY8IenJw/maxresdefault.jpg)](https://youtu.be/tSpYY8IenJw)

### What’s new (latest release)

[Quick recap video](https://youtu.be/Q6-8s9uAe1s)

- Ability to add date fields
- Ability to see when the document was requested and signed
- Updated WebViewer to 10.0

### Install

[Setup video](https://youtu.be/R5zBs28_TVQ)

```bash
npm install
```

### Firebase configuration

This sample uses Firebase to store PDFs and signature metadata. You can swap Firebase for any backend, but to use this project as-is, create a Firebase app at [Firebase](https://firebase.google.com/).

Then create a `.env` file in the project root:

```bash
REACT_APP_API_KEY=your_key_goes_here
REACT_APP_MESSAGING_SENDER_ID=your_key_goes_here
REACT_APP_APP_ID=your_key_goes_here
REACT_APP_AUTH_DOMAIN=your_domain_goes_here
REACT_APP_DATABASE_URL=your_database_go_here
REACT_APP_PROJECT_ID=your_project_id
REACT_APP_STORAGE_BUCKET=your_storage_bucket
```

Keep `.env` private (do not commit it).

The values above can be found in your Firebase app settings.
![Screenshot](https://github.com/PDFTron/pdftron-sign-app/blob/master/firebase.png)

Make sure you create a storage bucket and enable authentication for Email and Google.
![Screenshot](https://github.com/PDFTron/pdftron-sign-app/blob/master/firebase_authentication.png)

After setting up your storage bucket and Firestore, give authenticated users read and write permissions.

Storage rules (PDF documents):
![Screenshot](https://github.com/PDFTron/pdftron-sign-app/blob/master/firebase-storage-rules.png)

Firestore rules (signing metadata):
![Screenshot](https://github.com/PDFTron/pdftron-sign-app/blob/master/firebase-firestore-rules.png)

Update `Firestore Database` rules to:

```js
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```

Update `Storage` rules to:

```js
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /{allPaths=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```

### CORS

You need to set up CORS to allow WebViewer to access files stored in your bucket. Example `cors.json`:

```json
[
  {
    "origin": ["*"],
    "method": ["GET"],
    "maxAgeSeconds": 3600
  }
]
```

Apply it with `gsutil` following:
`https://cloud.google.com/storage/docs/configuring-cors`

### Run

```bash
npm start
```

### Project structure

```text
src/
  app/             - Redux store configuration
  components/      - React components
    Assign/              - Add users to a document that needs to be signed
    Lists/               - List files for signing and review
    MergeAnnotations/    - Merge signatures and flatten them onto a PDF
    PasswordReset/       - Reset password
    PrepareDocument/     - Place signatures/text/date fields to prepare a document for signing
    Profile/             - Profile info and sign out
    SignDocument/        - Sign PDF
    SignIn/              - Sign in
    SignUp/              - Sign up
    ViewDocument/        - Review a signed document
    AssignUsers          - Combines Profile + Assign
    Header               - Header when user is not logged in
    Preparation          - Combines Profile + PrepareDocument
    Sign                 - Combines Profile + SignDocument
    View                 - Combines Profile + ViewDocument
    Welcome              - Combines Profile, SignList, Preparation, SignedList
  App              - Navigation + authentication
  index            - Entry point + React-Redux wiring
  firebase/        - Firebase auth + document/PDF storage helpers
tools/             - Copies PDFTron dependencies into /public on post-install
```

### Firestore document structure (example)

```text
docRef: docToSign/c4Y72M0d0pZx3476jxJFxrFA3Qo21593036106369.pdf"
email: "andrey@email.com"
emails: ["julia@email.com"]
signed: true
signedBy: ["julia@email.com"]
requestedTime: July 17, 2020 at 12:01:24 PM UTC-7
signedTime: July 17, 2020 at 12:01:24 PM UTC-7
uid: "c4Y72M0d0pZx3476jxJFxrFA3Qo2"
xfdf: ["<?xml version=\"1.0\" encoding=\"UTF-8\" ?><xfdf xmlns=\"http://ns.adobe.com/xfdf/\" xml:space=\"preserve\">...</xfdf>"]
```

- docRef: string (storage reference to the PDF)
- email: string (requestor email)
- emails: string[] (users who must sign)
- signed: boolean (whether all users have signed)
- requestedTime: Timestamp (when signature was requested)
- signedTime: Timestamp (when the document was signed)
- uid: string (requestor UID)
- xfdf: string[] (form field values / signature appearances per user)

### API documentation

See [API documentation](https://www.pdftron.com/documentation/web/guides/ui/apis).

### License

See [license](./LICENSE).

---

<a id="portugues"></a>
## Português

O PDFTron Sign App demonstra como construir um fluxo de assinatura onde usuários podem:
- solicitar assinaturas colocando campos nos documentos
- assinar documentos
- revisar documentos assinados

Ele usa o [PDFTron PDF SDK](https://www.pdftron.com/) (WebViewer) e o Firebase como backend de exemplo.

### Vídeo de demonstração

[![Miniatura do vídeo](https://img.youtube.com/vi/tSpYY8IenJw/maxresdefault.jpg)](https://youtu.be/tSpYY8IenJw)

### O que há de novo (última release)

[Vídeo rápido de recap](https://youtu.be/Q6-8s9uAe1s)

- Possibilidade de adicionar campos de data
- Possibilidade de ver quando o documento foi solicitado e assinado
- Atualização do WebViewer para 10.0

### Instalação

[Vídeo de setup](https://youtu.be/R5zBs28_TVQ)

```bash
npm install
```

### Configuração do Firebase

Este exemplo usa Firebase para armazenar PDFs e metadados de assinatura. Você pode trocar por qualquer backend, mas para rodar este projeto como está, crie um app no [Firebase](https://firebase.google.com/).

Depois crie um arquivo `.env` na raiz do projeto:

```bash
REACT_APP_API_KEY=your_key_goes_here
REACT_APP_MESSAGING_SENDER_ID=your_key_goes_here
REACT_APP_APP_ID=your_key_goes_here
REACT_APP_AUTH_DOMAIN=your_domain_goes_here
REACT_APP_DATABASE_URL=your_database_go_here
REACT_APP_PROJECT_ID=your_project_id
REACT_APP_STORAGE_BUCKET=your_storage_bucket
```

Mantenha o `.env` privado (não faça commit).

Os valores acima ficam nas configurações do seu app no Firebase.
![Screenshot](https://github.com/PDFTron/pdftron-sign-app/blob/master/firebase.png)

Crie um storage bucket e habilite autenticação por Email e Google.
![Screenshot](https://github.com/PDFTron/pdftron-sign-app/blob/master/firebase_authentication.png)

Depois de configurar o storage bucket e o Firestore, permita leitura e escrita para usuários autenticados.

Regras do Storage (PDFs):
![Screenshot](https://github.com/PDFTron/pdftron-sign-app/blob/master/firebase-storage-rules.png)

Regras do Firestore (metadados):
![Screenshot](https://github.com/PDFTron/pdftron-sign-app/blob/master/firebase-firestore-rules.png)

Atualize as regras do `Firestore Database` para:

```js
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```

Atualize as regras do `Storage` para:

```js
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /{allPaths=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```

### CORS

Você precisa configurar CORS para permitir que o WebViewer acesse arquivos no bucket. Exemplo de `cors.json`:

```json
[
  {
    "origin": ["*"],
    "method": ["GET"],
    "maxAgeSeconds": 3600
  }
]
```

Aplique com `gsutil` seguindo:
`https://cloud.google.com/storage/docs/configuring-cors`

### Rodar

```bash
npm start
```

### Estrutura do projeto

```text
src/
  app/             - Configuração da store (Redux)
  components/      - Componentes React
    Assign/              - Adiciona usuários a um documento para assinatura
    Lists/               - Lista arquivos para assinar e revisar
    MergeAnnotations/    - Mescla assinaturas e “flatten” no PDF
    PasswordReset/       - Reset de senha
    PrepareDocument/     - Posiciona assinaturas/campos para preparar o documento
    Profile/             - Dados de perfil e sign out
    SignDocument/        - Assinar PDF
    SignIn/              - Login
    SignUp/              - Cadastro
    ViewDocument/        - Revisar documento assinado
    AssignUsers          - Combina Profile + Assign
    Header               - Header quando o usuário não está logado
    Preparation          - Combina Profile + PrepareDocument
    Sign                 - Combina Profile + SignDocument
    View                 - Combina Profile + ViewDocument
    Welcome              - Combina Profile, SignList, Preparation, SignedList
  App              - Navegação + autenticação
  index            - Entry point + wiring do React-Redux
  firebase/        - Helpers de auth e storage no Firebase
tools/             - Copia dependências do PDFTron para `/public` no post-install
```

### Estrutura do documento no Firestore (exemplo)

```text
docRef: docToSign/c4Y72M0d0pZx3476jxJFxrFA3Qo21593036106369.pdf"
email: "andrey@email.com"
emails: ["julia@email.com"]
signed: true
signedBy: ["julia@email.com"]
requestedTime: July 17, 2020 at 12:01:24 PM UTC-7
signedTime: July 17, 2020 at 12:01:24 PM UTC-7
uid: "c4Y72M0d0pZx3476jxJFxrFA3Qo2"
xfdf: ["<?xml version=\"1.0\" encoding=\"UTF-8\" ?><xfdf xmlns=\"http://ns.adobe.com/xfdf/\" xml:space=\"preserve\">...</xfdf>"]
```

- docRef: string (referência do PDF no storage)
- email: string (email de quem solicitou)
- emails: string[] (quem precisa assinar)
- signed: boolean (se todos assinaram)
- requestedTime: Timestamp (quando foi solicitado)
- signedTime: Timestamp (quando foi assinado)
- uid: string (UID do solicitante)
- xfdf: string[] (valores dos campos/assinaturas por usuário)

### Documentação da API

Veja a [documentação da API](https://www.pdftron.com/documentation/web/guides/ui/apis).

### Licença

Veja a [licença](./LICENSE).

![](https://onepixel.pdftron.com/webviewer-ui)
