# Cum trimitem mesaj cu ajutorul nodemailer?

## 1. Instalam 
```sh
npm init -y
npm i nodemailer
npm i dotenv

```
## 2. Importam
```sh
//package.json

"type": "module"


//script.js

import nodemailer from "nodemailer";
import dotenv from "dotenv";
```

## 3. Setam credentialele
```sh
//.env

EMAIL_USER="server@example.com"
EMAIL_PASS="PASS_FOR_APP" # Google Account -> Security -> Two-Step authentication -> App Password
EMAIL_TARGET="target@example.com"
```

## 4. Transporter (GMAIL)
```sh
//script.js
dotenv.config();

const transporter = nodemailer.createTransport({
  service: "gmail",
  auth: {
    user: process.env.EMAIL_USER,
    pass: process.env.EMAIL_PASS,
  },
});
```

## 5. Pregatim mesajul (SendMail)
```sh
(async () => {
  try {
    await transporter.verify();
    console.log("Serverul poate receptiona mesajele!");

    const info = await transporter.sendMail({
      from: `"Server" <${process.env.EMAIL_USER}>`, 
      to: process.env.EMAIL_TARGET,
      subject: "Test",
      text: "Hello world!",
    //   html: "<b>Hello world!</b>",
    });

    console.log("Mesajul e trimis: %s", info.messageId);
  } catch (err) {
    console.error("Eroare:", err);
  }
})();
```
## 6. Executam scriptul
```sh
node .\script.js
```

### Documentare
https://nodemailer.com/
