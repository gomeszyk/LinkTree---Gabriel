# LinkTree — Gabriel

Página pessoal desenvolvida para reunir meus principais links em um só lugar.

🔗 **Repositório:** [github.com/gomeszyk/LinkTree---Gabriel](https://github.com/gomeszyk/LinkTree---Gabriel)

## ✨ Funcionalidades

- Links para Instagram, GitHub e LinkedIn.
- Tema claro e escuro.
- Detecção automática da preferência de tema do dispositivo.
- Alternância manual entre os temas.
- Preferência escolhida salva no navegador com `localStorage`.
- Layout responsivo para dispositivos móveis.
- Transições suaves entre as cores.

## 🧰 Tecnologias

- HTML5
- CSS3
- JavaScript (Vanilla)

## 📁 Estrutura do projeto

```text
LinkTree---Gabriel/
├── img/
│   └── gabriel_img.jpeg
├── index.html
├── styles.css
├── script.js
└── README.md
```

## ▶️ Como executar localmente

1. Clone este repositório:

   ```bash
   git clone https://github.com/gomeszyk/LinkTree---Gabriel.git
   ```

2. Entre na pasta:

   ```bash
   cd LinkTree---Gabriel
   ```

3. Abra o arquivo `index.html` no navegador. Se preferir, utilize a extensão **Live Server** no Visual Studio Code.

## 🎨 Como funciona o tema

Ao abrir a página, o projeto verifica primeiro se existe uma preferência salva no navegador. Se não houver, utiliza a configuração de aparência do próprio dispositivo por meio de `prefers-color-scheme`.

Ao clicar no botão de tema, a escolha é aplicada ao elemento `html` pelo atributo `data-theme` e armazenada no `localStorage` para as próximas visitas.

## 👤 Autor

**Gabriel Prado Gomes**

- GitHub: [@gomeszyk](https://github.com/gomeszyk)
- LinkedIn: [Gabriel Prado Gomes](https://www.linkedin.com/in/gabriel-prado-gomess/)
- Instagram: [@gomeszyk](https://www.instagram.com/gomeszyk/)

---

Feito por Gabriel como projeto de prática em desenvolvimento web.
