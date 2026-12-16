# Marinho Materiais e Terraplanagem — Landing page

Landing page B2B da Marinho Materiais e Terraplanagem (Paranaguá, Curitiba e região): areia, pedra, pó de pedra, aterro, limpeza de terrenos e terraplanagem.

- Cena 3D animada no topo e montes de material em 3D nos cards (Three.js r160, em `assets/vendor/`)
- Formulário de orçamento que abre a mensagem pronta no WhatsApp
- Página estática: `index.html` + pasta `assets/`, sem build

## Como editar o WhatsApp

No `index.html`, no início do último bloco `<script>` de configuração:

```js
const WHATSAPP = "5541996435707";
const PHONE_LABEL = "(41) 99643-5707";
```

## Ver localmente

```powershell
python -m http.server 5517
```

Depois abra http://localhost:5517
